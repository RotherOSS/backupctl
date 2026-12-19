# Backupctl

`backupctl` backs up OTOBO Docker installations (Docker Compose V2) and arbitrary directories with
[restic](https://restic.net/) into an S3 storage. Backups are encrypted, deduplicated and compressed,
so after the first run only changed data is uploaded.

## Requirements

- Bash 5, `restic` 0.16 or newer, `yq` (the jq based Python variant from the Ubuntu/Debian package)
- Docker, OTOBO runs in Docker containers

```bash
apt install -y yq restic
```

`backupctl` must run as root.

## Installation

Clone the repository and change into it:

```bash
git clone https://github.com/RotherOSS/backupctl.git
cd backupctl
```

Install the script, the example configuration and the systemd units:

```bash
install -m 755 backupctl /usr/local/sbin/backupctl
install -m 600 backupctl.yml /etc/backupctl.yml   # then edit it, see below

install -m 644 systemd/backupctl.service systemd/backupctl.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now backupctl.timer
```

Only copy `backupctl.yml` on the first installation, `install` overwrites an existing configuration.

## Configuration

The configuration is read from `/etc/backupctl.yml`, another file can be given with
`backupctl --config PATH <command>`. See [backupctl.yml](backupctl.yml) for a commented example.

| Setting | Description |
|---|---|
| `storage.endpoint` | S3 endpoint, without scheme `https` is used |
| `storage.bucket` | S3 bucket, one per server. The repository is stored in its folder `backupctl` |
| `retention.keep_*` | Versions kept by `forget`: `keep_last`, `keep_hourly`, `keep_daily`, `keep_weekly`, `keep_monthly`, `keep_yearly`. Applies to all profiles |
| `monitoring.metrics_dir` | Optional, textfile collector directory of node_exporter, see [Monitoring](#monitoring) |
| `credentials.encryption_secret` | Password of the restic repository. **Without it no backup can be restored, store it safely outside the server** |
| `credentials.s3_username`, `s3_password` | S3 access key and secret. If both are empty, the server isn't set up yet: every command except `profiles` only shows a notice and exits with 0, no metrics are written |

Each server gets its own bucket, the repository is `s3:<endpoint>/<bucket>/backupctl`. All snapshots
in it belong to this server, the host name is not used. **Never let two servers back up into the
same bucket**, `forget` and `prune` would treat their snapshots as one. The rest of the bucket can be
used by other tools, `backupctl` only touches the folder `backupctl`.

### Profiles

| Type | Settings | Backs up |
|---|---|---|
| `otobo` | `container` (web container, e.g. `otobo-web-1`) | Database, `Kernel/Config.pm`, `Kernel/Config/Files`, `Custom`, `var` |
| `dir` | `path` | the directory |

For `otobo` profiles the database name and user are read from `Kernel/Config.pm`, only MySQL/MariaDB
is supported. Dump and import run as database **root** inside the database container (service `db` of
the same Docker Compose project as the web container). The root password is taken from
`MARIADB_ROOT_PASSWORD`/`MYSQL_ROOT_PASSWORD` of that container and never shows up on a command line.
The database is streamed into restic, no dump is written to disk. The OTOBO home on the host is
determined from the volume mounted at `/opt/otobo`.

Before importing, the restore creates the database and its user if they are missing and sets the
password of the user to the one in the restored `Kernel/Config.pm`. So a backup can also be restored
into a freshly installed OTOBO.

Each `otobo` backup creates a **backup run** of two snapshots (database and files) that belong
together. If one part fails, the whole run is removed again. Only if single files can't be read, the
run is kept and the backup is reported as failed.

Articles stored in the file system outside of `var/` (setting
`Ticket::Article::Backend::MIMEBase::ArticleDataDir`) are backed up as well. The directory
must be on a volume or bind mount, otherwise it is skipped and the backup is reported as failed.
On restore the articles are written to the article directory of the restored configuration.

Add a `dir` profile for the directory with `docker-compose.yml` and `.env`
(usually `/opt/otobo-docker`).

## Commands

| Command | Description |
|---|---|
| `backupctl profiles` | List the configured profiles |
| `backupctl backup PROFILE... \| --all` | Create backups |
| `backupctl snapshots PROFILE` | List the backups of a profile, for `otobo` one line per run |
| `backupctl forget PROFILE... \| --all [--keep N] [--dry-run]` | Remove old backups according to `retention`, or keep the last N |
| `backupctl restore PROFILE [ID] [options]` | Restore a backup, see below |
| `backupctl prune [-y]` | Remove **all** backups of this server |

Run `backupctl <command> --help` for all options. All commands exit with 1 if something failed.

Before accessing the repository, every command checks that it can be opened within 30 seconds.
Newer restic versions retry failed requests for minutes, even with a wrong S3 login, so without
this check a wrong `storage` setting or S3 login would look like a hang. The error is then shown
together with the last error reported by restic. Only `backup` creates a missing repository, the
other commands report it as an error.

## Scheduled backups

The systemd timer runs `backup --all --metrics` and then `forget --all` every night between 02:00 and 03:00.
Old versions are only removed if all backups succeeded. A run that takes longer than 20 hours
(`TimeoutStartSec`) is stopped and marked as failed, so a hanging run can't block the following nights.

```bash
systemctl list-timers backupctl.timer      # next run
journalctl -u backupctl.service            # output of the last runs
systemctl start backupctl.service          # run now
```

## Monitoring

The systemd service runs `backup --all --metrics`. After each profile the result is written to
`backupctl.prom` in the directory `monitoring.metrics_dir` of the configuration, for the
[textfile collector](https://github.com/prometheus/node_exporter#textfile-collector) of node_exporter:

```yaml
monitoring:
  metrics_dir: /var/lib/node_exporter   # same as --collector.textfile.directory
```

Without `monitoring.metrics_dir` no metrics are written and the backup shows a notice. Manual runs
without `--metrics` don't write anything. If the directory doesn't exist, a warning is shown and the
backup runs anyway.

| Metric (label `profile`) | Description |
|---|---|
| `backupctl_backup_success` | 1 if the last backup succeeded, 0 otherwise |
| `backupctl_backup_last_success_timestamp_seconds` | End of the last successful backup, 0 if there was none |
| `backupctl_backup_last_run_timestamp_seconds` | End of the last backup |
| `backupctl_backup_duration_seconds` | Duration of the last backup |
| `backupctl_backup_foreign_hosts` | Number of other hosts that backed up the profile into the same repository after the first backup of this host, see below |
| `backupctl_repository_info` (label `repository`) | Always 1, names the repository this host backs up into |

If the backup fails before the first profile (invalid configuration, repository not reachable,
another backupctl process running), all profiles are recorded as failed. Profiles removed from the
configuration disappear from the file with the next run.

**Several servers in one bucket.** Only one server may back up into a bucket. This can happen by
mistake after a disaster recovery, when the old server comes back and keeps running its backups.
Two checks detect it:

- `backupctl_backup_foreign_hosts`: after the backups, `backupctl` looks at the host name restic
  stores in every snapshot. If another host created snapshots of a profile that are newer than the
  first backup of this host, the value is above 0 and the backup log names the host. Older
  snapshots of another host are expected after moving to a new server or renaming it and are
  ignored. This also works if the other server isn't monitored anymore. If the check fails, the
  previous value is kept.
- `backupctl_repository_info`: Prometheus adds the `instance` label, so the same repository on
  several instances means several monitored servers use the bucket.

Example alert rules:

```yaml
- alert: BackupctlProfileFailed
  expr: backupctl_backup_success == 0
- alert: BackupctlProfileTooOld
  expr: time() - backupctl_backup_last_success_timestamp_seconds > 26 * 3600
- alert: BackupctlTimerNotRunning   # systemd collector of node_exporter, also without S3 login
  expr: time() - node_systemd_timer_last_trigger_seconds{name="backupctl.timer"} > 26 * 3600
- alert: BackupctlUnitFailed
  expr: node_systemd_unit_state{name="backupctl.service", state="failed"} == 1
- alert: BackupctlForeignHost
  expr: backupctl_backup_foreign_hosts > 0
- alert: BackupctlBucketSharedByHosts
  expr: count by (repository) (backupctl_repository_info) > 1
```

The age alert also fires if the timer stops running. When `backupctl` is removed from a server on
purpose, remove `backupctl.prom` from the metrics directory as well.

## Restore

Without `ID` the latest backup is restored. Otherwise pass the `ID` shown by `backupctl snapshots`
(for `otobo` profiles `run-…`, the ID of the files or database part works as well). Restoring asks for confirmation,
`-y` skips it. Without a terminal and without `-y` it always aborts.

Existing files and tables are overwritten, files and tables that are not part of the backup are kept.

### OTOBO

1. Stop the OTOBO daemon and make sure nobody uses OTOBO. The web and database containers must
   keep running, the restore uses them:
   ```bash
   cd /opt/otobo-docker && docker compose stop daemon
   ```
2. Restore files and database, then the configuration is rebuilt and the cache deleted:
   ```bash
   backupctl snapshots otobo
   backupctl restore otobo                         # latest run
   backupctl restore otobo run-20261126T020012Z    # specific run
   ```
   `--files-only` or `--database-only` restore only one part.
3. Start the daemon again: `docker compose start daemon`

The files are restored into the **current** OTOBO home, also when the backup was made on another
server or from another path. To restore on a new server:

1. Install Docker, `restic`, `yq` and `backupctl`. Don't start OTOBO yet, the installer doesn't have
   to be run at all.
2. Configure the same `storage` (the bucket of the old server) and `credentials`. If the old
   server keeps running, stop its backups first, only one server may back up into a bucket.
3. `backupctl restore otobo_docker_compose` for `docker-compose.yml` and `.env`, then start OTOBO
   for the first time (`docker compose up -d`), so the database volume is created with the root
   password from the restored `.env`.
4. `backupctl restore otobo`, database and user are created automatically.

The OTOBO version of the new installation should match the backup, upgrade afterwards.

**Database root password:** `backupctl` doesn't take the root password from the backup, it reads it
from `MARIADB_ROOT_PASSWORD`/`MYSQL_ROOT_PASSWORD` of the running database container on the target
system. So the target system may use another root password than the backed up one. But MariaDB only
uses this variable when its data volume is created for the first time, afterwards the real password
is stored in the database. If both don't match, the restore fails with
`Access denied for user 'root'`. This happens when:

- the root password was changed in the database, but not in `.env`, or
- step 3 restored the `.env` of the old server while the database volume of the new server already
  existed, so the container now has the old password while the database still has the new one.

To avoid the second case, restore `.env` before the database volume is created (start OTOBO for the
first time only after step 3), or change the root password in `.env` back to the one the existing
volume was created with and recreate the containers (`docker compose up -d`).

To look into a backup without changing anything, write it into a directory:

```bash
backupctl restore otobo --target /root/restore     # files, database dump and ArticleDataDir/
```

### Directories

```bash
backupctl restore otobo_docker_compose                       # into the original location
backupctl restore otobo_docker_compose --target /root/restore
```

With `--target` the files end up below `DIR/<original path>`.
