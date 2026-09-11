# Contributing

Pull requests with new, **generic** job samples are welcome — a different job type
combination, a trickier `where`/`query`, a scheduler integration snippet (Windows
Task Scheduler, cron, CI).

Before opening a PR, please make sure your sample:

- Uses only placeholder names (`DEV`/`QAS`/`PRD`, `userapp`, `@example.com`…) — no
  real hostnames, IP addresses, company names, or production table/column names.
- Contains no connection strings, passwords, tokens or other credentials. A
  dbSlice job never needs one — see [Security notes](README.md#security-notes).
- Is valid JSON and follows the [job file format](README.md#job-file-format-summary).

Questions or something doesn't work as documented? Reach out to
**support@dbslice.net** (or **suporte@dbslice.com.br** in Brazil) rather than
filing an issue with account-specific details.
