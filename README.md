# Postgres Migration Review

Review changed Prisma PostgreSQL migrations in Claude Code before merging. The skill identifies potential data loss, lock-heavy statements, constraint validation, and changes to migration history. The report points to the relevant SQL file and line.

## Run a review

Open Claude Code in your Git repository and run `/postgres-migration-review:review`. Branch mode compares committed `HEAD` with its merge base against the selected base. The skill defaults to the classic Prisma layout `prisma/migrations/<migration-id>/migration.sql`.

### Example commands

| Task | Command |
| --- | --- |
| Review the committed branch against its default base | `/postgres-migration-review:review` |
| Review staged SQL before committing | `/postgres-migration-review:review --staged` |
| Review a monorepo package against a custom base | `/postgres-migration-review:review --base origin/develop --migrations packages/db/prisma/migrations` |

Staged mode reads the Git index. Stage a new migration before reviewing it in this mode. Use `--migrations` for a different directory with the same `migration.sql` layout.

## Example report

| Priority | File:line | Operation | Why it matters | What to verify |
| --- | --- | --- | --- | --- |
| High | `prisma/migrations/20270312_profile/migration.sql:2` | `DROP COLUMN` | Existing values would be removed | Confirm the data was copied or retired |
| Review | `prisma/migrations/20270312_profile/migration.sql:4` | `CREATE INDEX` | Writes can be blocked while the index builds | Check table size and the deployment plan |

The skill reads local Git references, SQL changes, and migration files to produce a static review. It reports what the chosen Git snapshots show. Verify live database state, table sizes, and deployment history separately. See the [Privacy Policy](PRIVACY.md) for how review data is handled.

## License

MIT. See [LICENSE](LICENSE).
