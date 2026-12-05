# backupctl

Bash-CLI, das auf dedizierten Servern **OTOBO-Docker-Installationen** (Config, Datenbank, `var/`) und beliebige
Verzeichnisse mit `restic` verschlüsselt in einen S3-Speicher sichert, wiederherstellt und aufräumt.

## Zusammenarbeit

- Ursprünglich schreibt der User den Code und Claude reviewt. **Seit Phase 0 implementiert Claude
  die Phasen auf ausdrücklichen Wunsch des Users**, der User testet und reviewt.
- **Bei offenen Fragen immer im Chat nachfragen, nicht raten** (ausdrücklicher Wunsch des Users).
  Selbst getroffene kleinere Entscheidungen am Ende einer Phase transparent auflisten.
- Erklärungen auf Deutsch, Code, Kommentare und Ausgaben des Tools auf Englisch.
- Erledigte Schritte unten in der Roadmap abhaken.

## Umgebung

- Ubuntu 24.04, Bash 5.2, restic 0.16.4, Docker
- **Ausrollen nur auf neuen Hosts mit Docker Compose V2** (Container-Namen mit Bindestrich, z. B.
  `otobo-web-1`). Alte Systeme mit `docker-compose` v1 (`otobo_web_1`) sind kein Ziel
- **Nur OTOBO in Docker, keine nativen Installationen.** Die native Variante (`runtime: native`,
  `home`, `runuser`) wurde wieder entfernt, ebenso das Feld `runtime`
- **`yq` ist der Python/jq-Wrapper (kislyuk, `apt install yq`), nicht mikefarah/yq.**
  - Syntax ist jq: `-r` für Rohtext (sonst `"file_test"` mit Quotes)
  - Bash-Werte mit `--arg`, nicht mit `strenv()` übergeben:
    `yq -r --arg p "${profile}" '.profiles[$p].type' "${BACKUPCTL_CONFIG}"`
  - `-e` liefert Exit-Code 1 bei `null`/`false` (Pflichtfelder, `has()`)
  - Kann keine JSON-Lines (mehrere JSON-Objekte hintereinander) lesen
- restic 0.16:
  - kein `--stdin-from-command` (erst ab 0.17), Dumps werden per Pipe übergeben, daher `set -o pipefail`
  - gestreamte Daten (`--stdin`) und Dateien können **nicht** in einem Snapshot landen
  - `--tag` (und `--host`) werden bei expliziten Snapshot-IDs **ignoriert**
  - `--group-by ''` bildet eine einzige Gruppe (weder Host noch Pfade noch Tags)
  - ein fehlgeschlagener Dump in der Pipe erzeugt trotzdem einen Snapshot
  - `restore` kann keine überzähligen Dateien löschen (kein `--delete`)
  - Repos ab 0.14 sind komprimiert (zstd)

## Code-Konventionen

- Einrückung 2 Spaces (`.editorconfig`)
- Funktionsnamen: `backupctl::<bereich>::<name>` (`usage`, `cmd`, `config`, `restic`, `util`, `backup`,
  `restore`, `otobo`)
- Variablen immer als `"${var}"`, Arrays als `"${arr[@]}"`
- `local` und Zuweisung aus `$(…)` trennen, wenn der Exit-Code gebraucht wird
- Fehler/Hinweise auf stderr (`>&2`), Nutzdaten auf stdout
- Funktionen, die in `$(…)` laufen, beenden mit `return 1`, der Aufrufer macht `|| exit 1`
- Kommentar über jeder Funktion: Einzeiler, bei komplexen Funktionen Google-Style-Block
- Werte aus Funktionen über stdout zurückgeben, Aufrufer liest mit `mapfile -t arr < <(…)`
- Skript bleibt sourcebar (Guard am Ende)
- Bei Pipes `A | B` zuerst den Exit-Code von **B** (`PIPESTATUS[1]`) auswerten: Bricht B ab, scheitert
  A danach mit SIGPIPE (141) und wäre sonst fälschlich die gemeldete Ursache (so beim Restore mit
  „Access denied“ aufgefallen)

## Architektur-Entscheidungen

| Thema | Entscheidung |
|---|---|
| Profiltypen | **`otobo` und `dir`**. Die Typen `postgres`/`mariadb` entfallen (Phase 7) |
| Repo-Layout | **Ein Bucket pro Host**, das restic-Repo liegt im festen Unterordner `backupctl`: `s3:<endpoint>/<bucket>/backupctl` (Entscheidung des Users, nicht konfigurierbar). So kann der Bucket auch Daten anderer Tools aufnehmen. Andere Tools dürfen aber nie in dieses Repo sichern (`forget --group-by ''` und `prune` gehen davon aus, dass alle Snapshots von backupctl sind). Historie: erst `<bucket>/<host>`, dann direkt im Bucket (Hostname im Pfad war das Problem), jetzt fester Name. Snapshots nur mit `--tag <profil>` |
| Host | **Keine Host-Logik** (Entscheidung des Users): Der Bucket gehört immer genau einem Server, daher kein `--host`, kein `storage.host`, kein `BACKUPCTL_HOST`. restic speichert trotzdem den System-Hostnamen im Snapshot, backupctl wertet ihn nie aus. `forget` gruppiert mit `--group-by ''`, damit ein geänderter Hostname die Versionen nicht aufteilt. Zwei Server dürfen nie in denselben Bucket sichern |
| S3-Region | Keine, wird nicht gebraucht |
| Profilnamen | Nur `[A-Za-z0-9_-]`, weil sie als restic-Tag und in Config-Pfaden mit Punkt verwendet werden |
| Config-Prüfung | Unbekannte Keys in Profilen, in `retention` und in `monitoring` sind Fehler (Tippfehler fallen sofort auf). Globale Fehler brechen ab, ein ungültiges Profil wird nur übersprungen |
| Verschlüsselung | restic-Repo-Passwort = `credentials.encryption_secret` |
| S3-Login | `credentials.s3_username`/`s3_password` → `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`. **Beide leer (fehlen oder `""`) = Server noch nicht eingerichtet** (Entscheidung des Users): `config::load` prüft die Credentials dann nicht (auch `encryption_secret` darf fehlen) und setzt `BACKUPCTL_S3_CONFIGURED=0`. Alle Kommandos mit Repo-Zugriff (`backup`, `forget`, `snapshots`, `restore`, `prune`) geben nach `config::load` über `config::s3_configured` einen Hinweis aus und enden mit `exit 0`, `profiles` läuft normal. `backup --metrics` entfernt vorher den EXIT-Trap, die `.prom`-Datei bleibt unberührt. Nur einer der beiden leer bleibt ein Config-Fehler |
| Config | Standard `/etc/backupctl/backupctl.yml` (root:root, 600), globale Option `--config PATH` |
| `backup.pl` | **Bewusst nicht verwendet.** Bewertet mit einem großen Kundensystem (DB 5 GB, `var/article` 54 GB, Anhänge im Dateisystem): gzip-Archive verhindern die Deduplizierung, jeden Tag würden ~50 GB neu hochgeladen, ~50 GB Temp-Platz wären nötig, und die Historie wäre bei gleichem Platz viel kürzer. `restore.pl` braucht außerdem eine leere DB. Speicherkosten allein wären kein Argument |
| Verzeichnisse | `type: dir`, immer vom Host. `restic backup <path>` direkt, kein Exclude (bewusst) |
| Fehler | Bei mehreren Profilen weitermachen, Fehler sammeln, am Ende `exit 1`, wenn eins fehlschlug |
| Retention | **Nur eine globale** Policy (`retention`), gilt für alle Profile. `forget --keep N` ersetzt sie durch `--keep-last N` |
| Dir-Restore | Ohne `--target` an den Originalpfad **darüber schreiben** (zusätzliche Dateien bleiben). Vorher Bestätigung, `-y` überspringt sie |
| Bestätigung | `backupctl::util::confirm`: ohne Terminal und ohne `-y` immer Abbruch |
| Zeitplan | systemd-Timer im Repo: `backup --all --metrics`, danach `forget --all` |
| Monitoring | **Nur pro Profil, nur bei `backup --metrics`** (steht nur in der systemd-Unit, interaktive Läufe schreiben nichts). Datei `backupctl.prom` im Verzeichnis `monitoring.metrics_dir` (optional, kein Standard; fehlt es, schreibt `--metrics` nichts und gibt einen Hinweis aus, Entscheidung des Users). `metrics::load` liest den Key selbst, weil es auch im EXIT-Trap vor `config::load` läuft (`BACKUPCTL_METRICS_DIR`). Metriken: `backupctl_backup_success`, `_last_success_timestamp_seconds` (0 = nie), `_last_run_timestamp_seconds`, `_duration_seconds`, Label `profile`. Die Datei ist zugleich der Zustand: alte Werte einlesen, nur Profile aus der Config schreiben (gelöschte verschwinden beim nächsten Lauf). Nach **jedem** Profil atomar schreiben (Temp-Datei ohne `.prom`, `mv`). Scheitert die Vorbereitung (Preflight, Lock, Config, `restic::env`, `init_repo`), setzt ein EXIT-Trap **alle** Config-Profile auf `success=0` (Entscheidung des Users). Schreibfehler/fehlendes Verzeichnis: nur Warnung, Backup unberührt. Lauf-/Kommando-Ebene überwacht der systemd-Collector von node_exporter (`node_systemd_unit_state`) |

### Profiltyp `otobo` (Phase 7)

| Thema | Entscheidung |
|---|---|
| Umfang | `Kernel/Config.pm`, `Kernel/Config/Files/`, `Custom/`, `var/` und die Datenbank. Code und Pakete kommen aus Image bzw. Installation, Pakete stehen außerdem in der DB (`Admin::Package::ReinstallAll`) |
| Docker | Nur Docker. Einziges Feld neben `type` ist `container` (Pflicht, der Web-Container, z. B. `otobo-web-1`) |
| Dateien bei Docker | Host-Pfad von `/opt/otobo` dynamisch über `docker inspect` (Mount mit Destination `/opt/otobo`). restic sichert die Dateien **direkt auf dem Host** (schnell inkrementell, kein Streamen von 56 GB pro Nacht) |
| DB-Typ und Login | **Dynamisch aus `Kernel::Config`** (`DatabaseDSN`, `Database`, `DatabaseUser`, `DatabasePw`). **Dump und Import laufen als DB-root im DB-Container** (Entscheidung des Users, Variante B). Der DB-Container wird über die Compose-Labels gefunden (Service `db` im selben Projekt wie der Web-Container), das Root-Passwort kommt aus seiner Umgebung (`MARIADB_ROOT_PASSWORD`, sonst `MYSQL_ROOT_PASSWORD`). Aus `Config.pm` werden nur DB-Name, User und Passwort gebraucht. **Nur MySQL/MariaDB mit unverschlüsseltem Passwort** |
| Snapshots | **Zwei Snapshots pro Lauf**, DB weiterhin gestreamt (kein Dump auf der Platte). Tags: `<profil>`, `files` bzw. `database`, `run-<UTC-Zeitstempel>`. Das Lauf-Tag verknüpft beide Teile |
| Teilfehler | Schlägt ein Teil fehl, werden **beide** Snapshots des Laufs entfernt, das Profil gilt als fehlgeschlagen. Im Repo gibt es nur vollständige Läufe. **Ausnahme:** restic-Exit-Code 3 beim Datei-Teil (einzelne Dateien nicht lesbar) → Lauf bleibt erhalten, Profil zählt trotzdem als fehlgeschlagen (Meldung, `exit 1`). Eine dauerhaft unlesbare Datei soll nicht jedes Backup verhindern |
| Retention | Auf Lauf-Ebene: Entscheidung anhand der DB-Snapshots (`forget --dry-run --json`), danach alle Snapshots der verworfenen Läufe entfernen. So bleiben Dateien und DB immer paarweise erhalten |
| Restore | Standard: Dateien **und** DB einspielen, dann Cache leeren und Config neu bauen, nach Bestätigung. `--files-only`/`--database-only` schränken ein. `--target DIR` legt Dateien und Dump nur ab, ohne etwas einzuspielen |
| Restore-Ziel | Immer ins **aktuelle** OTOBO-Home (aus dem `/opt/otobo`-Mount des Containers ermittelt), nicht in den Pfad aus dem Snapshot. So funktioniert auch der Umzug auf einen neuen Server bzw. ein anderes Volume |
| Dienste | **backupctl hält nichts an.** Vor dem Restore Hinweis, Daemon/Webserver selbst zu stoppen. Danach `Maint::Cache::Delete` und `Maint::Config::Rebuild` |
| DB-Import | Vorher als root: `CREATE DATABASE IF NOT EXISTS`, `CREATE USER IF NOT EXISTS` + `ALTER USER` mit dem Passwort aus der **wiederhergestellten** `Config.pm`, `GRANT`. Damit klappt der Restore auch auf einem frischen OTOBO ohne Installer. Danach Import über die bestehende DB (Dump ersetzt seine Tabellen, andere Tabellen bleiben) |
| Artikel im Dateisystem | `Ticket::Article::Backend::MIMEBase::ArticleDataDir` wird aus `Kernel::Config` gelesen (Platzhalter wie `<OTOBO_CONFIG_Home>` ersetzt). Liegt es außerhalb von `<home>/var` und existiert, kommt es als zusätzlicher Pfad in den Datei-Snapshot, **unabhängig von `ArticleStorage`** (nach einem Backend-Wechsel liegen alte Artikel oft noch im alten Backend). Container-Pfad über den längsten passenden Mount in den Host-Pfad übersetzen. Kein Mount → nur dieses Verzeichnis überspringen, Rest sichern, Profil gilt als fehlgeschlagen (laut User kommt das normalerweise nicht vor). Restore: in das `ArticleDataDir` der **wiederhergestellten** Config |

## Config-Schema (Ziel ab Phase 7)

```yml
storage:
  endpoint: s3.example.com        # ohne Schema → https, http://… für lokale Tests möglich
  bucket: otobo-example-com      # ein Bucket pro Host, Repo liegt in <bucket>/backupctl

retention:                        # gilt für alle Profile, Werte optional
  keep_daily: 7
  keep_weekly: 4
  keep_monthly: 6

monitoring:                       # optional, ohne metrics_dir schreibt --metrics nichts
  metrics_dir: /var/lib/node_exporter

profiles:
  portal:
    type: otobo                   # Pflicht: otobo | dir
    container: otobo-web-1        # Pflicht bei otobo: Name des Web-Containers

  compose:
    type: dir
    path: /opt/otobo-docker       # Pflicht bei dir, z. B. für docker-compose.yml und .env

credentials:
  encryption_secret: …
  s3_username: …
  s3_password: …
```

`backupctl.yml` im Repo ist nur ein Beispiel. Echte Secrets gehören nie ins Git.

## Kommandos (Soll-Verhalten)

Alle Kommandos brauchen root (`EUID` prüfen) und laden vorher die Config.

| Kommando | Verhalten |
|---|---|
| `profiles` | Profile mit Typ und Ziel (Pfad bzw. Container) |
| `snapshots PROFILE` | `dir`: Snapshots wie bisher. `otobo`: ein Eintrag pro Lauf (Zeit, Lauf, ID Dateien, ID DB) |
| `backup PROFILE... \| --all [--metrics]` | Repo ggf. initialisieren, je Profil sichern, Fehler sammeln. `--metrics` schreibt das Ergebnis je Profil für node_exporter |
| `forget PROFILE... \| --all [--keep N] [--dry-run]` | Retention anwenden (bei `otobo` pro Lauf), danach einmal `prune` |
| `restore PROFILE [SNAPSHOT] [--target DIR] [--files-only] [--database-only] [-y]` | `SNAPSHOT`: ID eines der beiden Teile, Lauf-Tag oder `latest` (Standard) |
| `prune [-y]` | Alle Snapshots im Repo (`<bucket>/backupctl`) löschen, nach Bestätigung. Rest des Buckets bleibt |

## OTOBO-Umgebung ermitteln (Phase 7)

OTOBO-Befehle (Perl, Console) laufen über den „Runner“ `docker exec -i --user otobo --workdir /opt/otobo <container>`.
DB-Befehle laufen als root über `backupctl::otobo::db_root_command` im DB-Container.
Das OTOBO-Home auf dem Host (für restic) liefert `docker inspect` (Mount mit Destination `/opt/otobo` → `Source`).

**Bewusst einfach gehalten:** Perl liest im Web-Container nur `DatabaseDSN`,
`Database`, `DatabaseUser` und `DatabasePw` aus `Kernel::Config` (`BACKUPCTL_OTOBO_DB_SETTINGS`).
Prüfen macht Bash (`backupctl::otobo::db_settings`: nur `DBI:mysql`/`DBI:MariaDB`, kein `{…}`-Passwort,
DB- und User-Name nur `[A-Za-z0-9_]`, weil sie im SQL als Bezeichner landen).

DB-Befehle laufen als root im DB-Container über `docker exec -i <db> sh -c '…'`. Das Skript im Container
wählt `mariadb-dump`/`mysqldump` bzw. `mariadb`/`mysql` und setzt `MYSQL_PWD` aus
`MARIADB_ROOT_PASSWORD`/`MYSQL_ROOT_PASSWORD` der Container-Umgebung. Das Root-Passwort verlässt den
Container nie. Das Passwort des OTOBO-Users geht nur über stdin (SQL von `db_prepare_sql`).

| | Befehl (als root, Standard-Optionen `--default-character-set=utf8mb4 --max-allowed-packet=1G`) | Datei im Snapshot |
|---|---|---|
| Dump | `mariadb-dump --single-transaction --no-tablespaces DB` | `/<profil>.sql` |
| Vorbereiten | `mariadb` mit SQL aus `backupctl::otobo::db_prepare_sql` | |
| Import | `mariadb DB` | |

## Roadmap

### Phase 0: Basis aufräumen ✅
- [x] Bekannte Bugs beheben
- [x] `set -o nounset -o pipefail` (kein `errexit`, weil Fehler gesammelt werden). Steht im
      Source-Guard am Ende, damit `source backupctl` die aufrufende Shell nicht verändert
- [x] Globale Option `--config PATH` in `main` parsen, Default `/etc/backupctl/backupctl.yml` (`BACKUPCTL_CONFIG`)
- [x] `backupctl::util::preflight`: Root-Check, `yq`/`restic` vorhanden, Config lesbar. Wird pro
      Kommando **nach** dem Argument-Parsing aufgerufen, damit `--help` ohne root geht
- [x] Einrückung auf 2 Spaces

### Phase 1: Config-Schicht ✅
- [x] `backupctl::config::load`: gültiges YAML, `storage`/`credentials` vollständig, mindestens ein
      Profil, globale `retention` gültig. Sammelt alle Fehler, dann `return 1`
- [x] `backupctl::config::profiles`: Profilnamen auf stdout
- [x] `backupctl::config::get PATH [DEFAULT]`: Wert per Punkt-Pfad (`profiles.portal.container`).
      Ohne DEFAULT ist der Wert Pflicht (fehlt/leer → Fehler), mit DEFAULT (auch `""`) optional
- [x] `backupctl::config::validate_profile PROFILE`: Name, Existenz, Map, Typ, Pflichtfelder,
      unbekannte Keys, `path` absolut
- [x] `backupctl::config::retention_errors`: globale `retention`, erlaubte Keys (`BACKUPCTL_RETENTION_KEYS`), Werte positive Ganzzahlen
- [x] `backupctl::restic::env`: `RESTIC_REPOSITORY`, `RESTIC_PASSWORD`, AWS-Variablen exportieren

### Phase 2: Lesende Kommandos ✅
- [x] `profiles`: Tabelle NAME/TYPE/TARGET aus einem `yq`-Aufruf, mit `printf` formatiert (kein `column`)
- [x] `snapshots PROFILE`: Profil muss **nicht** in der Config stehen (Snapshots gelöschter Profile
      bleiben abrufbar), nur der Name wird geprüft (`backupctl::config::check_profile_name`)

### Phase 3: Backup ✅
- [x] `backupctl::restic::init_repo`, `backupctl::backup::dir` (Exit-Code 3 = Fehler, Snapshot bleibt)
- [x] DB per Pipe in `restic backup --stdin --json`, Snapshot-ID per Bash-Regex, Aufräumen bei Dump-Fehler
- [x] Fehler sammeln, Zusammenfassung, `exit 1` bei mindestens einem Fehler
- [x] `backupctl::util::lock`: `flock --nonblock` auf `/run/lock/backupctl.lock`

### Phase 4: forget ✅
- [x] `backupctl::config::retention_options`, `--keep N`, ohne Policy Fehler
- [x] Profile müssen nicht in der Config stehen, `--all` nur Config-Profile
- [x] `--group-by host,tags` (inzwischen `--group-by ''`), `restic prune` einmal am Ende, `--dry-run`

### Phase 5: restore ✅
- [x] `backupctl::restic::find_snapshot`: prüft den Tag selbst (restic ignoriert ihn bei IDs)
- [x] `dir`: Originalpfad mit Bestätigung bzw. `--target DIR`
- [x] DB: Dump nach `--target` (`umask 077`) oder `--apply` (wird in Phase 7 ersetzt)

### Phase 6: prune ✅
- [x] Alle Snapshots des Repos nach y/N-Bestätigung entfernen, danach `restic prune`

### Phase 7: Profiltyp `otobo` statt `postgres`/`mariadb` ✅ (lokal mit Fake-OTOBO getestet, echter Test steht aus)
- [x] Typ `otobo` mit Pflichtfeld `container`, Typen `postgres`/`mariadb` entfernt,
      reservierte Profilnamen `files`, `database`, `run-…`. (Die zwischenzeitliche native Variante
      mit `runtime`/`home`/`runuser` wurde wieder entfernt, nur Docker wird unterstützt)
- [x] `backupctl::otobo::runner`: `docker exec -i --user otobo --workdir /opt/otobo <container>`
- [x] `backupctl::otobo::db_container`, `db_root_command`, `db_prepare_sql`: DB-Zugriff als root im DB-Container,
      DB und User vor dem Import anlegen/angleichen (SQL mit Passwort über stdin, nie in einer Befehlszeile)
- [x] `backupctl::otobo::host_home`: Docker über `docker inspect` (Mount `/opt/otobo`), prüft `Kernel/Config.pm` und `var`
- [x] `BACKUPCTL_OTOBO_DB_SETTINGS` + `backupctl::otobo::db_settings`: Perl liest nur die 4 DB-Werte (`DatabaseHost` entfällt, weil root im DB-Container arbeitet),
      Bash prüft (nur `DBI:mysql`/`DBI:MariaDB`, kein `{…}`-Passwort) und startet `mysqldump`/`mysql`.
      Ursprünglich war das ein ~95-Zeilen-Perl-Helper mit Postgres, Passwort-Entschlüsselung und
      Port-Parsing, auf Wunsch des Users als Overengineering zurückgebaut
- [x] `backupctl::restic::backup_stdin` und `backupctl::restic::backup_files` (generisch, geben die
      Snapshot-ID aus). `backup_files` fängt auch stderr ab und meldet unlesbare Dateien lesbar
- [x] `backupctl::backup::otobo`: Lauf-Tag `run-<UTC>`, erst DB, dann Dateien, Teilfehler verwerfen den Lauf,
      Exit-Code 3 behält ihn
- [x] `BACKUPCTL_JQ_RUNS`: gruppiert Snapshots zu Läufen (für `snapshots`, `find_run`)
- [x] `snapshots`: Lauf-Tabelle, wenn die Snapshots Lauf-Tags haben (auch für gelöschte Profile)
- [x] `backupctl::forget::runs`: Entscheidung über `forget --dry-run --json` auf den DB-Snapshots,
      entfernt alle Snapshots verworfener Läufe und verwaiste Datei-Snapshots ohne DB-Teil
- [x] `backupctl::restic::find_run` und `backupctl::restore::otobo`: `latest`, Lauf-Tag oder ID-Präfix eines Teils;
      Dateien per `restic restore <id>:<altes Home> --target <aktuelles Home>`, dann DB, dann
      `Maint::Config::Rebuild` und `Maint::Cache::Delete`. `--files-only`, `--database-only`, `--target DIR`
- [x] `--apply` entfällt (bei `otobo` ist Einspielen der Standard, `--target` nur ablegen)
- [x] `BACKUPCTL_OTOBO_ARTICLE_DIR` + `backupctl::otobo::article_dir`: Artikel außerhalb von `var/`
      (siehe Architektur). `find_run` gibt als 6. Zeile den Artikel-Pfad im Snapshot aus (`-` = keiner),
      `--target` legt ihn unter `DIR/ArticleDataDir` ab

Getestet mit einer Fake-Installation (echte `Kernel/Config.pm` als Perl-Modul, Fake-Clients im
`PATH`, Runner und `docker` durch Funktionen ersetzt): DB-Einstellungen (MySQL, Postgres/verschlüsseltes Passwort/
kaputte `Config.pm` abgelehnt), Backup, Lauf-Tabelle, Restore (`latest`, Lauf, ID-Präfix, fremde ID, `--target`,
`--files-only`, `--database-only`, Umzug in anderes Home), Dump-Fehler, Datei-Fehler, Exit-Code 3,
verwaister Snapshot, `forget` auf Lauf-Ebene, Config-Prüfung. **Nicht getestet:** echtes `docker exec`,
echte DB-Clients, echtes S3.

### Phase 8: Betrieb ✅
- [x] `systemd/backupctl.service` (oneshot: `backup --all`, dann `forget --all`; `forget` läuft nur,
      wenn alle Backups klappten; `RESTIC_CACHE_DIR` über `CacheDirectory`, `Nice`/`IOSchedulingClass=idle`)
- [x] `systemd/backupctl.timer` (02:00, `RandomizedDelaySec=1h`, `Persistent=true`)
- [x] README (Englisch, für Admins): Installation, Config, Profile, Kommandos, Timer, Restore-Anleitung
- [x] Beispiel-Config an das finale Schema angepasst

### Phase 9: Monitoring über node_exporter ✅ (lokal getestet, echter Host steht aus)
- [x] `backup --metrics`, in `systemd/backupctl.service` gesetzt
- [x] `backupctl::metrics::load`/`set`/`print`/`write`/`abort` (Zustand aus der eigenen `.prom`-Datei, nur Config-Profile)
- [x] EXIT-Trap während der Vorbereitung: alle Profile `success=0`, danach `trap - EXIT`
- [x] README: Abschnitt Monitoring mit Beispiel-Alarmregeln
- [x] Verzeichnis über `monitoring.metrics_dir` statt fest `/var/lib/node_exporter`, ohne den Key
      keine Metriken (Hinweis auf stderr). `--metrics` bleibt nötig. `config::load` prüft `monitoring`
      (Map, nur `metrics_dir`, absoluter Pfad)

Getestet in `ubuntu:24.04` mit lokalem Repo: Teilfehler, Erholung, einzelnes Profil (andere bleiben unverändert),
ohne `--metrics` (Datei unberührt), Repo nicht erreichbar und Lock belegt (alle `success=0`, `last_success` bleibt),
gelöschtes Profil verschwindet, kaputte YAML (Datei unberührt, Hinweis), fehlendes Verzeichnis (Backup läuft, Hinweis).
Datei von echtem `prometheus-node-exporter` ohne Fehler gelesen. **Nicht getestet:** Alarmregeln in Prometheus.

### Host-Logik entfernt ✅
- [x] `storage.host`, `BACKUPCTL_HOST` und alle `--host` entfernt (Bucket = Server), Filter in
      `find_snapshot` nur noch nach Tag, `forget` mit `--group-by ''`, `prune` löscht alles im Repo

### Leerer S3-Login ✅
- [x] Beide S3-Credentials leer → Kommandos mit Repo-Zugriff überspringen mit Hinweis und `exit 0`, keine Metriken

### Repo im Unterordner `backupctl` ✅
- [x] `restic::env`: `s3:<endpoint>/<bucket>/backupctl`. Bestehende Repos im Bucket-Root müssen verschoben werden
      (Objekte nach `backupctl/` kopieren, restic-Repos sind nicht an ihren Pfad gebunden)

## Bekannte Probleme im aktuellen Code

- Jeder `yq`-Aufruf kostet ~0,1 s (Python), `load` dauert ~1 s, `validate_profile` ~0,6 s.
  Unkritisch, aber keine `yq`-Aufrufe in engen Schleifen einbauen.
- Bei Fehlern in den Argumenten wird die komplette Usage ausgegeben. Bei `restore` ist die recht lang.
- Das Skript hat ~2.050 Zeilen. Falls es weiter wächst: Hilfetexte in eigene
  Dateien auslagern (dann Installation mehrerer Dateien nötig).
- restic wählt beim `dir`-Backup ggf. einen Datei-Snapshot eines `otobo`-Profils als Parent (gleicher
  System-Hostname, überlappende Pfade). Nur Performance, kein Datenproblem.

## Testen ohne root

Der Root-Check lässt sich beim Testen per `source` überschreiben:

```bash
bash -c 'source ./backupctl; backupctl::util::preflight() { :; }; BACKUPCTL_CONFIG=backupctl.yml; backupctl::cmd::backup --all'
```

Für restic-Kommandos zusätzlich `backupctl::restic::env` durch ein lokales Repo ersetzen:

```bash
export RESTIC_PASSWORD=x; restic init -r /dev/shm/bc-repo
bash -c 'source ./backupctl; backupctl::util::preflight() { :; }; BACKUPCTL_CONFIG=backupctl.yml
  backupctl::restic::env() { export RESTIC_REPOSITORY=/dev/shm/bc-repo RESTIC_PASSWORD=x; }
  backupctl::cmd::snapshots compose'
```

Die `cmd`-Funktionen beenden mit `exit`, deshalb pro Testfall ein eigenes `bash -c`.
`BACKUPCTL_LOCK` beim Testen auf einen Pfad unter `/dev/shm` setzen. OTOBO-Befehle (Runner, Dump,
Import) für lokale Tests durch Funktionen ersetzen, die z. B. `sh -c 'echo dump'` ausgeben.

## Offene Punkte (auf einem echten System prüfen)

- Lädt `Kernel::Config` per `perl -I. -IKernel/cpan-lib` im Container ohne Fehler?
- Steht im Docker-Setup das DB-Passwort in `Config.pm` oder kommt es aus der Umgebung?
- Gibt es im Web-Image den User `otobo` für `docker exec --user otobo`?
- Restore als root: Stimmen Owner und Rechte der wiederhergestellten Dateien im Docker-Volume (UID 1000)?
- Liefert `Kernel::Config->Get("Ticket::Article::Backend::MIMEBase::ArticleDataDir")` den SysConfig-Wert
  (aus `ZZZAAuto.pm`)? Löst OTOBO `<OTOBO_CONFIG_Home>` selbst auf? (backupctl ersetzt es sicherheitshalber selbst)

Prüfbefehle für Docker:

```bash
docker exec otobo-web-1 sh -c 'command -v perl'
docker exec --user otobo -w /opt/otobo otobo-web-1 perl -I. -IKernel/cpan-lib -MKernel::Config -e '
  my $c = Kernel::Config->new;
  print "$_=", ($c->Get($_) // ""), "\n" for qw(DatabaseDSN Database DatabaseUser);
  print "pw_encrypted=", (($c->Get("DatabasePw") // "") =~ /^\{/ ? "yes" : "no"), "\n";'
docker inspect -f '{{range .Mounts}}{{if eq .Destination "/opt/otobo"}}{{.Source}}{{end}}{{end}}' otobo-web-1
```
