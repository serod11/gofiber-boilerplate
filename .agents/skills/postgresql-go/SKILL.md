---
name: postgresql-go
description: Project-specific GORM and PostgreSQL context for this repository. Use alongside `go-database` or `postgres-best-practices` for broader SQL and PostgreSQL expertise.
---

# PostgreSQL with Go

## Establish the environment

1. Identify the actual PostgreSQL major version, provider, schema/migration workflow, and Go driver/ORM from project configuration and code. PostgreSQL `current` docs may describe features unavailable on the deployed version.
2. Reuse the repository's migration and data-access patterns. This repo uses GORM with the PostgreSQL driver; do not assume raw `database/sql`, pgx, or a new migration tool.

## Query and transaction safety

- Bind data values as parameters. Never build SQL by concatenating untrusted values. For dynamic identifiers or sort directions that cannot be bound, use a strict allowlist.
- Put related writes in a transaction when they must commit or roll back together. Keep the transaction short; choose isolation and locking based on the invariant and observed contention, not as a blanket default.
- Prefer database constraints for invariants that must hold under concurrency. Map known constraint errors at the repository/domain boundary without returning raw SQL or driver details to clients.
- With GORM, inspect its documented SQL generation, transaction behavior, and error values for the version in `go.mod`. Do not assume an ORM call avoids N+1 queries or that `AutoMigrate` is a reviewed production migration process.

## Schema and performance changes

1. Before adding an index or changing a query, identify the workload and relevant constraints; validate plans with representative data.
2. Review migration lock duration, table rewrites, deployment ordering, rollback/recovery, and compatibility with the currently deployed application. Keep schema changes additive where that enables safe rollout.
3. `EXPLAIN ANALYZE` executes the statement. Use it only when execution is safe; for mutating statements, do not run it against a real database unless that execution is explicitly intended and authorized.
4. Do not apply migrations or mutate a remote database without explicit authorization for that target.

## Verify

Use the project's migration validation and database tests. For behavior depending on PostgreSQL semantics, test against PostgreSQL rather than relying only on mocks or SQLite. Avoid claiming a query is faster without plan or measurement evidence.

## Primary references

- [PostgreSQL documentation](https://www.postgresql.org/docs/current/) — select the deployed major's docs for version-sensitive behavior.
- [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [GORM documentation](https://gorm.io/docs/)
- [GORM security](https://gorm.io/docs/security.html)
- [GORM migrations](https://gorm.io/docs/migration.html)
