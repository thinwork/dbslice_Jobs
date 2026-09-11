<p align="center">
  <img src="images/mascote.png" alt="dbSlice mascot" width="120">
</p>

<h1 align="center">dbSlice — Job Samples - 2.3</h1>

<p align="center">
  Ready-to-adapt CLI job files for <a href="https://dbslice.net"><b>dbSlice</b></a> —
  the desktop tool for table replication, migration and synchronization between databases.
</p>

<p align="center">
  <a href="https://dbslice.net">Website</a> ·
  <a href="mailto:support@dbslice.net">Support</a> ·
  <a href="README.pt-BR.md">Leia em português</a>
</p>

---

## What is dbSlice?

**dbSlice** replicates, migrates and synchronizes tables **between databases** — same
engine or not (SQL Server, PostgreSQL, MySQL/MariaDB, SQLite, Oracle, Firebird,
InterSystems IRIS/Caché) — from a small Windows desktop app, with a **headless CLI
mode** for scheduled/unattended runs. No server, no agent, no elevated privileges.

## What this repository is

A public collection of **sample `job.json` files** — the format the dbSlice CLI reads
to run a task without opening the UI — plus a bit of supporting content, for anyone
who already licensed dbSlice or is evaluating it. Copy an example, point it at your
own connection profiles, and run:

```
dbSlice examples/04-sync-insert-new-only.json
```

> **This repository contains no credentials, connection strings or real data —
> and it never should.** A dbSlice job references a connection profile **by name**
> (the same profile you configure once in the app, with its password protected by
> DPAPI). If you fork or adapt these files for your own use, **do not commit hosts,
> ports, users, passwords or production table/column names** here. See
> [Security notes](#security-notes) below.

## Quick start

1. In the app, create the connection profile(s) referenced by the sample
   (**Tools → Preferences**, or the connections tree), matching the `environment` +
   `db` pair used in the JSON — or just edit those two fields to match your own
   profiles.
2. Run it:
   ```
   dbSlice examples\01-export-json.json examples\01-export-json.log
   ```
   Exit code `0` = success, `1` = failure, `2` = the job file itself is invalid
   (or no license is active).
3. Prefer a wizard? Open **Tools → CLI jobs** in the app to build, test and run the
   same file visually, then **Copy CLI command**.

![CLI jobs editor](images/jobs-editor.png)

## Examples

| File | Job type | What it shows |
|---|---|---|
| [`01-export-json.json`](examples/01-export-json.json) | Export | A table → a JSON file |
| [`02-export-csv-from-query.json`](examples/02-export-csv-from-query.json) | Export | A free-form `SELECT` → CSV, plus an e-mail report on completion |
| [`03-export-excel-report.json`](examples/03-export-excel-report.json) | Export | A filtered (`where`) table → an `.xlsx` report, e-mailed to a distribution list |
| [`04-sync-insert-new-only.json`](examples/04-sync-insert-new-only.json) | Insert | Only the rows missing on the target get inserted; existing rows are untouched |
| [`05-sync-clone-upsert.json`](examples/05-sync-clone-upsert.json) | Clone | Insert new rows **and** update the ones that changed (`Upsert`) |
| [`06-sync-force-reload-migration.json`](examples/06-sync-force-reload-migration.json) | Sync (`ForceLoad`) | Truncate-and-reload a reporting replica every night |
| [`07-status-reconciliation.json`](examples/07-status-reconciliation.json) | Status | Read-only diff: what's missing on each side, no data is written |
| [`08-sync-mask-sensitive-columns.json`](examples/08-sync-mask-sensitive-columns.json) | Clone + `ofuscar` | Refresh a QA/training environment from production **with non-key columns masked** |
| [`09-big-transfer-sqlite-to-cloud.json`](examples/09-big-transfer-sqlite-to-cloud.json) | Clone | A large local SQLite table (100k rows/page) cloned into a cloud SQL Server target |

## Job file format (summary)

```jsonc
{
  "nome": "label shown in the log/e-mail",
  "tipo": "Export | Sync | Insert | Clone | Status",
  "mode": "Upsert",                 // Sync only — Upsert | InsertNew | InsertOnly | UpdateOnly | ForceLoad

  "origem": {
    "environment": "DEV",           // the connection profile's environment (as in the app)
    "db": "userapp",                // the connection profile's name
    "type": "TABLE | VIEW | QUERY",
    "object": "customers",          // table/view (when type != QUERY)
    "query": "SELECT ...",          // free-form SELECT (when type = QUERY)
    "key": "id",                    // key column (keyset pagination)
    "where": "active = 1"           // optional filter, read side only
  },

  "destino": { "...": "same shape as origem — required for Sync/Insert/Clone/Status" },

  "diretory": "./out/",             "file": "output.json",  "format": "JSON",   // Export only
  "pageSize": 20000,
  "createTargetIfMissing": false,   // Sync/Insert/Clone
  "ofuscar": false,                 // mask every non-key/non-FK column on write
  "alertemail": false,  "email": ["ops@example.com"]
}
```

`Insert` and `Clone` are shortcuts for `Sync` with `mode: "InsertNew"` and
`mode: "Upsert"`. Export formats: `JSON`, `CSV`, `XML`, `MARKDOWN`, `EXCEL`,
`SQL INSERT`, `SQL UPDATE`, `SQL MERGE`, `SQL DDL`, `SQL IN ID`, `CSV ID LIST`,
`C# DTO`, `C# MODEL`, `C# MAPPER`.

The app itself can generate a commented, ready-to-edit template for any job type:

```
dbSlice --new export   my-export.json
dbSlice --new sync     my-sync.json
dbSlice --help
```

## Security notes

- A job file **never contains a connection string or a password** — only the
  `(environment, db)` pair that names an already-configured profile. Credentials
  stay in the app's local `connections.json`, encrypted with DPAPI.
- `ofuscar: true` masks every column except the primary key and foreign keys
  (strings → `ab****`, numbers → `0`, dates → `1900-01-01`) — handy for moving data
  to a non-production environment.
- Before submitting a pull request here: check that your sample doesn't leak a
  real hostname, IP, company name, table/column name from production, or an
  e-mail address that isn't a placeholder (`@example.com`).

## Contributing

Pull requests with new, **generic** examples are welcome — a new job type
combination, a trickier `where`/`query`, a scheduler integration snippet
(Task Scheduler, cron, CI). Keep samples self-contained and free of any real
infrastructure detail.

## About dbSlice

Built by **Thinwork Tecnologia da Informação**. Runs as a standard Windows user —
no service, no scheduled task, no elevated privileges, no telemetry. Interface in
English, Português (Brasil), Español and Deutsch.

- Website: <https://dbslice.net> / <https://dbslice.com.br>
- Support: <support@dbslice.net> · Brasil: <suporte@dbslice.com.br>
- X: [@dbsliceapp](https://x.com/dbsliceapp) · [LinkedIn](https://www.linkedin.com/company/thinwork-tecnologia) · [YouTube](https://www.youtube.com/@dbslice)

## License

The **sample files and content in this repository** are  released under the [MIT
License](LICENSE) — copy, adapt and reuse them freely. **dbSlice itself is
proprietary software**, licensed separately; see the EULA at
<https://dbslice.net> or inside the app (**Help → About**).
