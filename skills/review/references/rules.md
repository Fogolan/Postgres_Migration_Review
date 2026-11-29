# PostgreSQL migration review rules

Use these static checks for changed SQL. Keep findings tied to particular operations and give a concrete verification step. Reserve high priority for plausible data loss, a breaking rollout, or a statement that would fail in the transaction shown.

| Check | When to flag |
| --- | --- |
| Data loss | Flag `DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, and a `DELETE` without a filter. Treat a drop and re-add as potential loss even when the names match. Verify how the data is preserved or retired. |
| Compatibility and type changes | Flag renames that could break running application versions, plus type changes that may reject, alter, or rewrite existing values. Confirm consumers, conversion semantics, and expected table rewrite using the actual types and PostgreSQL version. |
| Required columns and validation | Flag `ADD COLUMN ... NOT NULL` without a default because it can fail on a nonempty table. Flag `SET NOT NULL` when the file does not establish a valid constraint proving there are no nulls. Flag immediate validation of new foreign keys or check constraints, and review `VALIDATE CONSTRAINT` for scan cost. A `NOT VALID` addition defers validation of existing rows. |
| Indexes and constraints | A normal `CREATE INDEX` on an existing table can block writes. Review `ADD UNIQUE` or a primary key that builds an index on a populated table. Account for an existing qualifying index or a table created earlier in the same file. A `CREATE INDEX CONCURRENTLY` or `DROP INDEX CONCURRENTLY` inside an explicit transaction is invalid. If the SQL has no explicit transaction, flag the runner settings as a deployment check when relevant. |
| Backfills | Flag a full-table `UPDATE` on an existing table and large or unbounded backfills for review. Identify the operation and the condition that may make it expensive. Estimate size only when the input supplies data. |
| Migration history | Flag modification, removal, or relocation of a migration already present in the comparison baseline. Ask whether the migration was deployed and whether a forward migration is needed. |

Treat tables created earlier in the same migration as new when creation is unambiguous. An existing table can satisfy `CREATE TABLE IF NOT EXISTS`, so check those tables separately. Apply the rule about transaction blocks regardless of table age. Describe locking and rewrite risks as conditional when context or the server version is unavailable.

[PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · [PostgreSQL DROP INDEX](https://www.postgresql.org/docs/current/sql-dropindex.html) · [Prisma migration history](https://www.prisma.io/docs/orm/v7/prisma-migrate/understanding-prisma-migrate/migration-histories) · [Squawk rule reference](https://squawkhq.com/docs/rules)
