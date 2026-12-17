# OBEY High-Performance Java Persistence by Vlad Mihalcea

Canonical full source: [full.md](full.md)

## When to use

Use as always-on guidance for JDBC, JPA/Hibernate, or Spring Data code where round trips, transaction length, locking, or generated SQL matter.

## Primary bias to correct

The ORM is not a black box. Every statement, lock, and round trip still costs the database, and framework defaults are not measured optimizations.

## Decision rules

- `N1` Measure transaction response time from the transaction boundary and throughput under concurrency; validate relative gains on production-like load.
- `N2` Know JDBC, the database engine, and the SQL the ORM generates. Use effective vendor features; get portability through layering.
- `N3` Keep transactions short. Never span user think time or unrelated work, and hold connections for the minimum time.
- `N4` Use a bounded, pooled DataSource sized by measurement and percentiles. Never open a connection per transaction.
- `N5` Batch DML with PreparedStatement and bounded, measured batch sizes. Use sequences, not IDENTITY, for batched inserts.
- `N6` Reuse statement text with bind parameters. Never concatenate values into SQL or JPQL.
- `N7` Fetch only what the use case needs: projections, SQL-level row limits, explicit fetch size.
- `N8` Enforce integrity in the database and roll back the whole unit on failure. Isolation is a per-vendor decision; Read Committed allows lost updates.
- `N9` Read-modify-write and cross-request edits need a numeric version with a zero-row conflict check, or a briefly held pessimistic lock.
- `N10` The child owns the foreign key through `@ManyToOne`. Keep collections bounded, and never use CascadeType.ALL on `@ManyToMany`.

## Trigger rules

- `N11` Read-modify-write, hot rows, or cross-request edits trigger a version or lock review.
- `N12` Mapping, collection, or fetch changes trigger a generated-SQL and statement-count review.
- `N13` Native SQL after entity changes triggers an explicit flush; schema changes trigger migrations and native SQL review.
- `N14` Pool timeouts, saturation, or long ETL transactions trigger bounded queuing and split transactions.

## Final checklist

- Was it measured in response time and throughput?
- Are transactions short and free of think time?
- Is SQL parameterized, batched, and bounded?
- Are lost updates protected by a version or lock?
- Does each native query follow an explicit flush?
