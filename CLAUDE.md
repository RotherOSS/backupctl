# backupctl

Bash CLI that backs up **OTOBO Docker installations** (config, database, `var/`) and arbitrary
directories on dedicated servers with `restic` into an S3 storage (encrypted), restores them and cleans
them up.

## Collaboration

- Originally the user writes the code and Claude reviews it. **Since phase 0 Claude implements the
  phases at the explicit request of the user**, the user tests and reviews.
- **Always ask in the chat when something is unclear, don't guess** (explicit request of the user).
  List minor decisions made on your own transparently at the end of a phase.
- Explanations in German; code, comments and the output of the tool in English.
- Check off finished steps in the roadmap below.

## Environment

- Ubuntu 24.04 or later, Bash 5.2, restic **from apt** (0.16.4 on Ubuntu 24.04, 0.18.1 on newer
  hosts, both have to work, so only features of 0.16), Docker
- **Only rolled out on new hosts with Docker Compose V2** (container names with hyphens, e.g.
  `otobo-web-1`). Old systems with `docker-compose` v1 (`otobo_web_1`) are not a target
- **Only OTOBO in Docker, no native installations.** The native variant (`runtime: native`,
  `home`, `runuser`) was removed again, as was the `runtime` field
- **`yq` is the Python/jq wrapper (kislyuk, `apt install yq`), not mikefarah/yq.**
  - The syntax is jq: `-r` for raw text (otherwise `"file_test"` with quotes)
  - Pass Bash values with `--arg`, not with `strenv()`:
    `yq -r --arg p "${profile}" '.profiles[$p].type' "${BACKUPCTL_CONFIG}"`
  - `-e` returns exit code 1 for `null`/`false` (required fields, `has()`)
  - Can't read JSON Lines (several JSON objects in a row)
- restic 0.17+ retries failed backend requests with exponential backoff for minutes, **also
  for a wrong S3 login** (`SignatureDoesNotMatch`, unknown access key). 0.16 fails immediately.
  Exit codes from 0.17: 10 = repository doesn't exist, 12 = wrong password (0.16: always 1)
- restic 0.16:
  - no `--stdin-from-command` (only from 0.17), dumps are passed through a pipe, hence `set -o pipefail`
  - streamed data (`--stdin`) and files can **not** end up in the same snapshot
  - `--tag` (and `--host`) are **ignored** for explicit snapshot IDs
  - `--group-by ''` creates a single group (neither host nor paths nor tags)
  - a failed dump in the pipe still creates a snapshot
  - `restore` can't delete surplus files (no `--delete`)
  - repositories from 0.14 on are compressed (zstd)

## Code conventions

- Indentation 2 spaces (`.editorconfig`)
- Function names: `backupctl::<area>::<name>` (`usage`, `cmd`, `config`, `restic`, `util`, `backup`,
  `restore`, `otobo`, `metrics`, `forget`)
- Always write variables as `"${var}"`, arrays as `"${arr[@]}"`
- Separate `local` and the assignment from `$(…)` when the exit code is needed
- Errors/notices to stderr (`>&2`), payload to stdout
- Functions that run in `$(…)` end with `return 1`, the caller does `|| exit 1`
- Comment above every function: one line, a Google style block for complex functions
- Return values from functions via stdout, the caller reads them with `mapfile -t arr < <(…)`
- The script stays sourceable (guard at the end)
- For pipes `A | B` check the exit code of **B** (`PIPESTATUS[1]`) first: if B aborts, A then fails
  with SIGPIPE (141) and would otherwise be reported as the cause by mistake (noticed during a restore
  with "Access denied")

## Architecture decisions

| Topic | Decision |
|---|---|
| Profile types | **`otobo` and `dir`**. The types `postgres`/`mariadb` were dropped (phase 7) |
| Repository layout | **One bucket per host**, the restic repository is in the fixed folder `backupctl`: `s3:<endpoint>/<bucket>/backupctl` (decision of the user, not configurable). So the bucket can hold data of other tools as well. Other tools must never back up into this repository, though (`forget --group-by ''` and `prune` assume that all snapshots belong to backupctl). History: first `<bucket>/<host>`, then directly in the bucket (the host name in the path was the problem), now a fixed name. Snapshots only with `--tag <profile>` |
| Host | **No host logic** (decision of the user): the bucket always belongs to exactly one server, so no `--host`, no `storage.host`, no `BACKUPCTL_HOST`. restic still stores the system host name in each snapshot, backupctl never evaluates it. `forget` groups with `--group-by ''`, so a changed host name doesn't split the versions. Two servers must never back up into the same bucket. **Detection** (decision of the user): only with `backup --metrics`, after the backup loop, one `restic snapshots --json` for the whole repository and one `yq`: per profile the number of other `hostname` values (the FQDN on all hosts) with snapshots **newer than the oldest snapshot of this host** → `backupctl_backup_foreign_hosts{profile}` plus a notice. So moving to a new server or renaming it doesn't alert. Times are compared in seconds (`epoch` in `BACKUPCTL_JQ_DEFS`), restic stores them with the time zone of each host. Check failed → warning, old values kept (also in the EXIT trap). In addition `backupctl_repository_info{repository} 1`, Prometheus adds `instance` (no `hostname` label, it would be redundant), alert `count by (repository) (…) > 1`. The `hostname` field is only read, never used for filtering or grouping |
| S3 region | None, not needed |
| Profile names | Only `[A-Za-z0-9_-]`, because they are used as restic tags and in dot separated config paths |
| Config validation | Unknown keys in profiles, in `retention` and in `monitoring` are errors (typos show up immediately). Global errors abort, an invalid profile is only skipped |
| Encryption | restic repository password = `credentials.encryption_secret` |
| S3 login | `credentials.s3_username`/`s3_password` → `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`. **Both empty (missing or `""`) = server not set up yet** (decision of the user): `config::load` doesn't check the credentials then (`encryption_secret` may be missing as well) and sets `BACKUPCTL_S3_CONFIGURED=0`. All commands accessing the repository (`backup`, `forget`, `snapshots`, `restore`, `prune`) print a notice via `config::s3_configured` after `config::load` and end with `exit 0`, `profiles` works normally. `backup --metrics` removes the EXIT trap first, the `.prom` file stays untouched. Only one of both empty is still a config error |
| Config | Default `/etc/backupctl.yml` (root:root, 600), global option `--config PATH`. The same on the hosts set up with Ansible (decision of the user, the docs used to say `/etc/backupctl/backupctl.yml` by mistake) |
| `backup.pl` | **Not used on purpose.** Evaluated with a large customer system (DB 5 GB, `var/article` 54 GB, attachments in the file system): gzip archives prevent deduplication, ~50 GB would be uploaded every day, ~50 GB of temporary space would be needed, and the history would be much shorter for the same storage. `restore.pl` also needs an empty database. Storage costs alone wouldn't be an argument |
| Directories | `type: dir`, always from the host. `restic backup <path>` directly, no excludes (on purpose) |
| Errors | With several profiles continue, collect the errors, `exit 1` at the end if one failed |
| Retention | **Only one global** policy (`retention`), applies to all profiles. `forget --keep N` replaces it with `--keep-last N` |
| Dir restore | Without `--target` **overwrite** the original path (additional files are kept). Confirmation first, `-y` skips it |
| Confirmation | `backupctl::util::confirm`: without a terminal and without `-y` always abort |
| Schedule | systemd timer in the repository: `backup --all --metrics`, then `forget --all` |
| Timeouts | **Only the first repository access is limited** (`backupctl::restic::check_repo`: `timeout --foreground 30 restic cat config`, `BACKUPCTL_CONNECT_TIMEOUT`, fixed, decision of the user). On timeout the last `… returned error, retrying after …` line of restic is shown as the cause. Everything after the check runs without a limit, so restic's retries cover short outages during long backups. As a safety net `TimeoutStartSec=20h` in the systemd unit |
| Counting | **Messages of backupctl count backups, not restic snapshots** (decision of the user): an `otobo` backup is one run (two snapshots), a `dir` backup one snapshot. `forget` lists removed runs, runs without database part as `(incomplete)`. `prune` counts per profile (unique `run-…` tags plus snapshots without one); the profile is the tag that is neither `files`, `database` nor `run-…`, **not** `tags[0]` (restic keeps the order, but that isn't guaranteed). Output of restic itself (`restic prune`, `forget` table for `dir`) stays unchanged on purpose, `restic forget <IDs>` in `prune` runs with `--quiet` |
| Missing repository | `check_repo` returns 2. Only `backup` creates it (`init_repo`, never on other errors like a wrong password), all other commands exit 1 via `require_repo` (decision of the user) |
| Monitoring | **Only per profile, only with `backup --metrics`** (only set in the systemd unit, interactive runs write nothing). File `backupctl.prom` in the directory `monitoring.metrics_dir` (optional, no default; without it `--metrics` writes nothing and prints a notice, decision of the user). `metrics::load` reads the key itself, because it also runs in the EXIT trap before `config::load` (`BACKUPCTL_METRICS_DIR`). Metrics: `backupctl_backup_success`, `_last_success_timestamp_seconds` (0 = never), `_last_run_timestamp_seconds`, `_duration_seconds`, `_foreign_hosts`, label `profile`. Without label `profile`: `backupctl_repository_info{repository}`. **No run metric of its own** (decision of the user): a `backupctl_last_run_timestamp_seconds` was added and removed again, the timer is monitored with `node_systemd_timer_last_trigger_seconds{name="backupctl.timer"}` of the systemd collector (works without S3 login and also if backupctl can't read its config), the write time of the file is `node_textfile_mtime_seconds`. The file is the state at the same time: read the old values, write only profiles of the config (removed ones disappear with the next run). Write atomically after **every** profile (temporary file without `.prom`, `mv`). If the preparation fails (preflight, lock, config, `restic::env`, `init_repo`), an EXIT trap sets **all** config profiles to `success=0` (decision of the user). Write errors/missing directory: only a warning, the backup is not affected. The run/command level is monitored by the systemd collector of node_exporter (`node_systemd_unit_state`) |

### Profile type `otobo` (phase 7)

| Topic | Decision |
|---|---|
| Scope | `Kernel/Config.pm`, `Kernel/Config/Files/`, `Custom/`, `var/` and the database. Code and packages come from the image or installation, packages are also stored in the database (`Admin::Package::ReinstallAll`) |
| Docker | Docker only. The only field besides `type` is `container` (required, the web container, e.g. `otobo-web-1`) |
| Files with Docker | Host path of `/opt/otobo` determined dynamically with `docker inspect` (mount with destination `/opt/otobo`). restic backs up the files **directly on the host** (fast and incremental, no streaming of 56 GB every night) |
| DB type and login | **Read dynamically from `Kernel::Config`** (`DatabaseDSN`, `Database`, `DatabaseUser`, `DatabasePw`). **Dump and import run as database root in the database container** (decision of the user, variant B). The database container is found via the Compose labels (service `db` in the same project as the web container), the root password comes from its environment (`MARIADB_ROOT_PASSWORD`, otherwise `MYSQL_ROOT_PASSWORD`). Only database name, user and password are needed from `Config.pm`. **Only MySQL/MariaDB with an unencrypted password** |
| Snapshots | **Two snapshots per run**, the database is still streamed (no dump on disk). Tags: `<profile>`, `files` or `database`, `run-<UTC timestamp>`. The run tag links both parts |
| Partial failures | If one part fails, **both** snapshots of the run are removed, the profile counts as failed. The repository only contains complete runs. **Exception:** restic exit code 3 for the files part (single files not readable) → the run is kept, the profile still counts as failed (message, `exit 1`). A permanently unreadable file shouldn't prevent every backup |
| Retention | On run level: decided based on the database snapshots (`forget --dry-run --json`), then all snapshots of the discarded runs are removed. So files and database are always kept as a pair |
| Restore | Default: restore files **and** database, then delete the cache and rebuild the config, after confirmation. `--files-only`/`--database-only` restrict it. `--target DIR` only writes files and dump to a directory without restoring anything |
| Restore target | Always into the **current** OTOBO home (determined from the `/opt/otobo` mount of the container), not into the path from the snapshot. So moving to a new server or another volume works as well |
| Services | **backupctl doesn't stop anything.** Before the restore a notice to stop the daemon/web server yourself. Afterwards `Maint::Cache::Delete` and `Maint::Config::Rebuild` |
| DB import | First as root: `CREATE DATABASE IF NOT EXISTS`, `CREATE USER IF NOT EXISTS` + `ALTER USER` with the password from the **restored** `Config.pm`, `GRANT`. So the restore also works on a fresh OTOBO without running the installer. Then import over the existing database (the dump replaces its tables, other tables are kept) |
| Articles in the file system | `Ticket::Article::Backend::MIMEBase::ArticleDataDir` is read from `Kernel::Config` (placeholders like `<OTOBO_CONFIG_Home>` replaced). If it is outside of `<home>/var` and exists, it is added as an additional path to the files snapshot, **independent of `ArticleStorage`** (after switching the backend old articles often remain in the old backend). Translate the container path into the host path via the longest matching mount. No mount → skip only this directory, back up the rest, the profile counts as failed (according to the user this normally doesn't happen). Restore: into the `ArticleDataDir` of the **restored** config |

## Config schema (target since phase 7)

```yml
storage:
  endpoint: s3.example.com        # without scheme → https, http://… possible for local tests
  bucket: otobo-example-com       # one bucket per host, the repository is in <bucket>/backupctl

retention:                        # applies to all profiles, all values optional
  keep_daily: 7
  keep_weekly: 4
  keep_monthly: 6

monitoring:                       # optional, without metrics_dir --metrics writes nothing
  metrics_dir: /var/lib/node_exporter

profiles:
  portal:
    type: otobo                   # required: otobo | dir
    container: otobo-web-1        # required for otobo: name of the web container

  compose:
    type: dir
    path: /opt/otobo-docker       # required for dir, e.g. for docker-compose.yml and .env

credentials:
  encryption_secret: …
  s3_username: …
  s3_password: …
```

`backupctl.yml` in the repository is only an example. Real secrets never belong in Git.

## Commands (intended behavior)

All commands need root (check `EUID`) and load the config first.

| Command | Behavior |
|---|---|
| `profiles` | Profiles with type and target (path or container) |
| `snapshots PROFILE` | `dir`: table of restic (column `ID`). `otobo`: one entry per run, columns `TIME`, `ID` (run tag), `FILES`, `DATABASE` (IDs of both parts). The column `ID` is always what `restore` expects (decision of the user, no own table for `dir`) |
| `backup PROFILE... \| --all [--metrics]` | Initialize the repository if needed, back up each profile, collect errors. `--metrics` writes the result of each profile for node_exporter |
| `forget PROFILE... \| --all [--keep N] [--dry-run]` | Apply the retention policy (per run for `otobo`), then `prune` once |
| `restore PROFILE [ID] [--target DIR] [--files-only] [--database-only] [-y]` | `ID`: as in the column `ID` of `snapshots` (for `otobo` the run tag), for `otobo` also the ID of one of both parts, or `latest` (default) |
| `prune [-y]` | Remove all snapshots in the repository (`<bucket>/backupctl`) after confirmation. The rest of the bucket is kept |

## Determining the OTOBO environment (phase 7)

OTOBO commands (Perl, console) run via the "runner" `docker exec -i --user otobo --workdir /opt/otobo <container>`.
Database commands run as root via `backupctl::otobo::db_root_command` in the database container.
The OTOBO home on the host (for restic) comes from `docker inspect` (mount with destination `/opt/otobo` → `Source`).

**Kept simple on purpose:** Perl only reads `DatabaseDSN`, `Database`, `DatabaseUser` and `DatabasePw`
from `Kernel::Config` in the web container (`BACKUPCTL_OTOBO_DB_SETTINGS`). Bash does the checks
(`backupctl::otobo::db_settings`: only `DBI:mysql`/`DBI:MariaDB`, no `{…}` password, database and user
name only `[A-Za-z0-9_]`, because they end up as identifiers in SQL).

Database commands run as root in the database container via `docker exec -i <db> sh -c '…'`. The script
in the container chooses `mariadb-dump`/`mysqldump` or `mariadb`/`mysql` and sets `MYSQL_PWD` from
`MARIADB_ROOT_PASSWORD`/`MYSQL_ROOT_PASSWORD` of the container environment. The root password never
leaves the container. The password of the OTOBO user only goes through stdin (SQL from `db_prepare_sql`).

| | Command (as root, default options `--default-character-set=utf8mb4 --max-allowed-packet=1G`) | File in the snapshot |
|---|---|---|
| Dump | `mariadb-dump --single-transaction --no-tablespaces DB` | `/<profile>.sql` |
| Prepare | `mariadb` with SQL from `backupctl::otobo::db_prepare_sql` | |
| Import | `mariadb DB` | |

## Roadmap

### Phase 0: Clean up the basics ✅
- [x] Fix known bugs
- [x] `set -o nounset -o pipefail` (no `errexit`, because errors are collected). Set in the source
      guard at the end, so `source backupctl` doesn't change the calling shell
- [x] Parse the global option `--config PATH` in `main`, default `/etc/backupctl.yml` (`BACKUPCTL_CONFIG`)
- [x] `backupctl::util::preflight`: root check, `yq`/`restic` installed, config readable. Called per
      command **after** parsing the arguments, so `--help` works without root
- [x] Indentation 2 spaces

### Phase 1: Config layer ✅
- [x] `backupctl::config::load`: valid YAML, `storage`/`credentials` complete, at least one profile,
      global `retention` valid. Collects all errors, then `return 1`
- [x] `backupctl::config::profiles`: profile names on stdout
- [x] `backupctl::config::get PATH [DEFAULT]`: value by dot path (`profiles.portal.container`).
      Without DEFAULT the value is required (missing/empty → error), with DEFAULT (also `""`) optional
- [x] `backupctl::config::validate_profile PROFILE`: name, existence, map, type, required fields,
      unknown keys, `path` absolute
- [x] `backupctl::config::retention_errors`: global `retention`, allowed keys (`BACKUPCTL_RETENTION_KEYS`), values positive integers
- [x] `backupctl::restic::env`: export `RESTIC_REPOSITORY`, `RESTIC_PASSWORD` and the AWS variables

### Phase 2: Read-only commands ✅
- [x] `profiles`: table NAME/TYPE/TARGET from one `yq` call, formatted with `printf` (no `column`)
- [x] `snapshots PROFILE`: the profile does **not** have to be in the config (snapshots of removed
      profiles can still be listed), only the name is checked (`backupctl::config::check_profile_name`)

### Phase 3: Backup ✅
- [x] `backupctl::restic::init_repo`, `backupctl::backup::dir` (exit code 3 = error, the snapshot is kept)
- [x] Database through a pipe into `restic backup --stdin --json`, snapshot ID with a Bash regex, cleanup if the dump fails
- [x] Collect errors, summary, `exit 1` if at least one failed
- [x] `backupctl::util::lock`: `flock --nonblock` on `/run/lock/backupctl.lock`

### Phase 4: forget ✅
- [x] `backupctl::config::retention_options`, `--keep N`, error without a policy
- [x] Profiles don't have to be in the config, `--all` only config profiles
- [x] `--group-by host,tags` (now `--group-by ''`), `restic prune` once at the end, `--dry-run`

### Phase 5: restore ✅
- [x] `backupctl::restic::find_snapshot`: checks the tag itself (restic ignores it for IDs)
- [x] `dir`: original path with confirmation or `--target DIR`
- [x] Database: dump into `--target` (`umask 077`) or `--apply` (replaced in phase 7)

### Phase 6: prune ✅
- [x] Remove all snapshots of the repository after a y/N confirmation, then `restic prune`

### Phase 7: Profile type `otobo` instead of `postgres`/`mariadb` ✅ (tested locally with a fake OTOBO, real test pending)
- [x] Type `otobo` with the required field `container`, types `postgres`/`mariadb` removed,
      reserved profile names `files`, `database`, `run-…`. (The interim native variant with
      `runtime`/`home`/`runuser` was removed again, only Docker is supported)
- [x] `backupctl::otobo::runner`: `docker exec -i --user otobo --workdir /opt/otobo <container>`
- [x] `backupctl::otobo::db_container`, `db_root_command`, `db_prepare_sql`: database access as root in
      the database container, create/align database and user before the import (SQL with the password
      through stdin, never on a command line)
- [x] `backupctl::otobo::host_home`: Docker via `docker inspect` (mount `/opt/otobo`), checks `Kernel/Config.pm` and `var`
- [x] `BACKUPCTL_OTOBO_DB_SETTINGS` + `backupctl::otobo::db_settings`: Perl only reads the 4 database
      values (`DatabaseHost` is not needed, because root works in the database container), Bash checks
      them (only `DBI:mysql`/`DBI:MariaDB`, no `{…}` password) and starts `mysqldump`/`mysql`.
      Originally this was a ~95 line Perl helper with Postgres, password decryption and port parsing,
      reduced at the request of the user as overengineering
- [x] `backupctl::restic::backup_stdin` and `backupctl::restic::backup_files` (generic, print the
      snapshot ID). `backup_files` also captures stderr and reports unreadable files readably
- [x] `backupctl::backup::otobo`: run tag `run-<UTC>`, database first, then files, partial failures
      discard the run, exit code 3 keeps it
- [x] `BACKUPCTL_JQ_RUNS`: groups snapshots into runs (for `snapshots`, `find_run`)
- [x] `snapshots`: run table if the snapshots have run tags (also for removed profiles)
- [x] `backupctl::forget::runs`: decision via `forget --dry-run --json` on the database snapshots,
      removes all snapshots of discarded runs and orphaned file snapshots without a database part
- [x] `backupctl::restic::find_run` and `backupctl::restore::otobo`: `latest`, run tag or ID prefix of
      one part; files via `restic restore <id>:<old home> --target <current home>`, then the database,
      then `Maint::Config::Rebuild` and `Maint::Cache::Delete`. `--files-only`, `--database-only`, `--target DIR`
- [x] `--apply` dropped (for `otobo` restoring is the default, `--target` only writes to a directory)
- [x] `BACKUPCTL_OTOBO_ARTICLE_DIR` + `backupctl::otobo::article_dir`: articles outside of `var/`
      (see architecture). `find_run` prints the article path in the snapshot as 6th line (`-` = none),
      `--target` writes it to `DIR/ArticleDataDir`

Tested with a fake installation (real `Kernel/Config.pm` as Perl module, fake clients in the `PATH`,
runner and `docker` replaced by functions): database settings (MySQL; Postgres/encrypted password/broken
`Config.pm` rejected), backup, run table, restore (`latest`, run, ID prefix, foreign ID, `--target`,
`--files-only`, `--database-only`, move into another home), dump failure, files failure, exit code 3,
orphaned snapshot, `forget` on run level, config validation. **Not tested:** real `docker exec`, real
database clients, real S3.

### Phase 8: Operation ✅
- [x] `systemd/backupctl.service` (oneshot: `backup --all`, then `forget --all`; `forget` only runs if
      all backups succeeded; `RESTIC_CACHE_DIR` via `CacheDirectory`, `Nice`/`IOSchedulingClass=idle`)
- [x] `systemd/backupctl.timer` (02:00, `RandomizedDelaySec=1h`, `Persistent=true`)
- [x] README (English, for admins): installation, config, profiles, commands, timer, restore guide
- [x] Example config adapted to the final schema

### Phase 9: Monitoring via node_exporter ✅ (tested locally, real host pending)
- [x] `backup --metrics`, set in `systemd/backupctl.service`
- [x] `backupctl::metrics::load`/`set`/`print`/`write`/`abort` (state from its own `.prom` file, only config profiles)
- [x] EXIT trap during the preparation: all profiles `success=0`, then `trap - EXIT`
- [x] README: section Monitoring with example alert rules
- [x] Directory via `monitoring.metrics_dir` instead of a fixed `/var/lib/node_exporter`, without the
      key no metrics (notice on stderr). `--metrics` is still needed. `config::load` checks `monitoring`
      (map, only `metrics_dir`, absolute path)

Tested in `ubuntu:24.04` with a local repository: partial failure, recovery, single profile (others stay
unchanged), without `--metrics` (file untouched), repository not reachable and lock taken (all
`success=0`, `last_success` kept), removed profile disappears, broken YAML (file untouched, notice),
missing directory (backup runs, notice). File read by a real `prometheus-node-exporter` without errors.
**Not tested:** alert rules in Prometheus.

### Host logic removed ✅
- [x] `storage.host`, `BACKUPCTL_HOST` and all `--host` removed (bucket = server), `find_snapshot`
      only filters by tag, `forget` with `--group-by ''`, `prune` removes everything in the repository

### Empty S3 login ✅
- [x] Both S3 credentials empty → commands accessing the repository skip with a notice and `exit 0`, no metrics

### Repository in the folder `backupctl` ✅
- [x] `restic::env`: `s3:<endpoint>/<bucket>/backupctl`. Existing repositories in the bucket root must be
      moved (copy the objects to `backupctl/`, restic repositories are not bound to their path)


### Timeout for the repository access ✅
- [x] `backupctl::restic::check_repo` (30 s, last restic error as cause), `require_repo` in `snapshots`,
      `restore`, `forget`, `prune`, `init_repo` only initializes a missing repository
- [x] `TimeoutStartSec=20h` in `systemd/backupctl.service`

Tested with restic 0.16.4 and 0.18.1: wrong S3 secret (0.16 immediately, 0.18 after 30 s with the
cause, metrics `success=0`), missing repository (all commands exit 1, `backup` initializes), wrong
password (no `init`), normal run, Ctrl+C during the check.

### Backups instead of snapshots in the output ✅
- [x] `snapshots`/`restore`: column and argument `ID` (for `otobo` the run tag, IDs of both parts still work)
- [x] `forget`/`prune` count backups (runs), `(incomplete)` runs listed, profile in `prune` not from `tags[0]`

### Detection of several hosts per bucket ✅
- [x] `backupctl::metrics::check_hosts` → `backupctl_backup_foreign_hosts{profile}`, `backupctl::metrics::repository_info`
      → `backupctl_repository_info{repository}`, `backupctl::restic::repository` (shared with `restic::env`)
- [x] `BACKUPCTL_JQ_DEFS` (`profile`, `epoch`), used by `prune` and `check_hosts`
- [x] Column `HOST` in the `otobo` table of `snapshots`
- [x] README: metrics and alert rules

Tested with restic 0.16.4 and 0.18.1 (snapshots of other hosts via `--host`/`--time`): only own backups (0),
disaster recovery with older snapshots of the old host (0), old host keeps backing up (1 + notice),
other time zone newer/older (1/0), without `--metrics` (no check, no file), check fails (old value
kept), EXIT trap (`success=0`, `foreign_hosts` and `repository_info` kept).
## Known issues in the current code

- Every `yq` call costs ~0.1 s (Python), `load` takes ~1 s, `validate_profile` ~0.6 s.
  Not critical, but don't add `yq` calls to tight loops.
- On argument errors the complete usage is printed. For `restore` it is quite long.
- The script has ~2,100 lines. If it keeps growing: move the help texts into separate files (then
  installing several files is needed).
- For a `dir` backup restic may choose a files snapshot of an `otobo` profile as parent (same system
  host name, overlapping paths). Only a performance issue, not a data problem.

## Testing without root

The root check can be overridden with `source` for testing:

```bash
bash -c 'source ./backupctl; backupctl::util::preflight() { :; }; BACKUPCTL_CONFIG=backupctl.yml; backupctl::cmd::backup --all'
```

For restic commands also replace `backupctl::restic::env` with a local repository:

```bash
export RESTIC_PASSWORD=x; restic init -r /dev/shm/bc-repo
bash -c 'source ./backupctl; backupctl::util::preflight() { :; }; BACKUPCTL_CONFIG=backupctl.yml
  backupctl::restic::env() { export RESTIC_REPOSITORY=/dev/shm/bc-repo RESTIC_PASSWORD=x; }
  backupctl::cmd::snapshots compose'
```

The `cmd` functions end with `exit`, so use a separate `bash -c` per test case. Set `BACKUPCTL_LOCK`
to a path below `/dev/shm` for testing. For local tests replace OTOBO commands (runner, dump, import)
with functions that print e.g. `sh -c 'echo dump'`.

macOS ships Bash 3.2, which can't parse the script (`[[ -v "arr[key]" ]]`). Test in a container
instead, e.g. `docker run --rm -v "$PWD/backupctl:/src/backupctl:ro" ubuntu:24.04` with
`apt install yq restic`.

## Open points (check on a real system)

- Does `Kernel::Config` load with `perl -I. -IKernel/cpan-lib` in the container without errors?
- Is the database password in `Config.pm` in the Docker setup, or does it come from the environment?
- Does the web image have the user `otobo` for `docker exec --user otobo`?
- Restore as root: are owner and permissions of the restored files in the Docker volume correct (UID 1000)?
- Does `Kernel::Config->Get("Ticket::Article::Backend::MIMEBase::ArticleDataDir")` return the SysConfig
  value (from `ZZZAAuto.pm`)? Does OTOBO resolve `<OTOBO_CONFIG_Home>` itself? (backupctl replaces it
  itself to be safe)

Check commands for Docker:

```bash
docker exec otobo-web-1 sh -c 'command -v perl'
docker exec --user otobo -w /opt/otobo otobo-web-1 perl -I. -IKernel/cpan-lib -MKernel::Config -e '
  my $c = Kernel::Config->new;
  print "$_=", ($c->Get($_) // ""), "\n" for qw(DatabaseDSN Database DatabaseUser);
  print "pw_encrypted=", (($c->Get("DatabasePw") // "") =~ /^\{/ ? "yes" : "no"), "\n";'
docker inspect -f '{{range .Mounts}}{{if eq .Destination "/opt/otobo"}}{{.Source}}{{end}}{{end}}' otobo-web-1
```
