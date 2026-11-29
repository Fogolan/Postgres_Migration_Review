# Postgres Migration Review Privacy Policy

This policy covers the Postgres Migration Review plugin for Claude Code.

## Data the skill reads

When you run a review, the skill uses local Git to read commit references, migration paths, SQL diffs, selected SQL migration files, and the Prisma migration provider lock file where available. SQL can contain sensitive names or values. The report includes paths, line numbers, operation types, and relevant excerpts.

## Processing and retention

Claude Code processes the Git output and displays the report in the active session. The plugin has no backend, telemetry, external connector, or independent data store. Claude Code session storage and model processing follow your settings and provider's data policies. [Claude Code data usage](https://code.claude.com/docs/en/data-usage)

## Contact

For privacy questions, contact the maintainers through [GitHub Issues](https://github.com/Fogolan/Postgres_Migration_Review/issues).
