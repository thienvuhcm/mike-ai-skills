# OBEY High-Performance Java Persistence by Vlad Mihalcea

Canonical full source: [full.md](full.md)

## When to use

Use when writing, reviewing, or optimizing JDBC, JPA/Hibernate, or Spring Data persistence code where throughput, transaction length, locking, round trips, or generated SQL matter.

## Primary bias to correct

Persistence is not a neutral black box. The ORM hides SQL, transactions, locks, and round trips that the database still pays for. Framework defaults are not measured optimizations, and generic code is slow and unsafe under concurrency.

## Decision rules

- `M1` Measure transaction response time (from the transaction boundary) and throughput under concurrency; validate relative gains on production-like load, not absolute benchmark numbers.
- `M2` Know the database engine, the JDBC layer, and vendor features before relying on an ORM. Use effective vendor features when they improve efficiency; get portability through layering or per-database specialization, never by avoiding features or restricting code to the lowest common denominator.
- `M3` Keep transactions short and connections held for the minimum time: no application computation or I/O inside an open transaction, no transaction across user think time or unrelated work, split long ETL work into several transactions.
- `M4` Get connections from a mature pooled DataSource, never DriverManager; bound the pool, set its maximum explicitly, queue overflow with a bounded wait, and size it from Little's Law plus spike percentiles, not averages. Monitor acquisition time and lease time.
- `M5` Scale in order: tune the data layer, scale each node, then add replicas. Read-only work goes to replicas and read-write work only to the primary. Shard last, keep each transaction inside one shard, and never join or lock across shards.
- `M6` Batch DML through PreparedStatement with bind parameters, one statement shape per batch. Keep batches bounded and flushed at intervals; choose size by measurement (start at 10 to 30). Verify driver batching support (Oracle ignores Statement batching; MySQL needs rewriteBatchedStatements). Use bulk UPDATE/DELETE only when every row gets the same change; batch when rows differ or versioning is required.
- `M7` IDENTITY keys cost one round trip per insert and break JDBC batching; use sequences with a pooled or pooled-lo optimizer for batched inserts. Use the TABLE generator only when neither sequences nor identity exist, run its allocation outside the business transaction, and never under high contention. Verify driver support before relying on batch-generated keys. Primary keys MUST be unique and not null, and numeric surrogate keys SHOULD be preferred over natural or compound keys.
- `M8` Reuse statement text: PreparedStatement with bind parameters, never concatenated values, which defeat the plan cache and enable injection. Check bind-sensitive plans on skewed data and inspect plans with vendor explain tooling. Enable client-side statement caching for OLTP and size it to distinct statements per connection.
- `M9` Fetch only what the use case needs: projections or DTOs for read-only paths, limits in the SQL itself (LIMIT, FETCH, TOP, ROWNUM), explicit fetch size, pagination for UIs. Never fetch one row per round trip, and never assume MySQL streams by default.
- `M10` Enforce integrity in the database: schema constraints, invariants across concurrent requests, a whole-transaction rollback on any failure, auto-commit off for multi-statement units, and MySQL strict mode. Keep synchronous commit as the default; asynchronous durability only with explicit data-loss tolerance and a measured bottleneck.
- `M11` Choose isolation per transaction type and verify it against the vendor's phenomena table, not the SQL standard table. Read Committed allows lost updates, and Oracle has no Repeatable Read. Oracle and PostgreSQL Serializable can still permit write skew unless explicit locking is used. Never take a business decision from uncommitted data.
- `M12` Read-modify-write flows need a numeric version column with a `WHERE version = ?` update and a zero-row conflict check, or a pessimistic lock. Pessimistic locks are held to transaction end, so take them late, keep them brief, and use timeout or skip-locked. Across user think time use a logical transaction with its own version check. Acquire locks in a consistent order and retry deadlock aborts.
- `M13` Declare transaction boundaries at the service layer and let data access join them. In Spring, use `@Transactional` with REQUIRED by default, `rollbackFor` for checked exceptions, and `readOnly = true` for read services. Use REQUIRES_NEW, NESTED, or MANDATORY only with a matching business intent. Use JTA and two-phase commit only across several resources. Decide read-only routing before acquiring a connection. A read-only flag is not a write guard; use a read-only account where writes must be blocked.
- `M14` The persistence context is one logical transaction's first-level cache: never share it, merge detached changes explicitly, change managed entities through the entity so dirty checking issues the update, and flush before any JPQL or native query that depends on pending changes. Enable second-level cache only after measurement and only with distributed consistency. Schema changes come through versioned migrations in the same change as their mappings.
- `M15` Model associations so the child owns the foreign key through `@ManyToOne`. Bidirectional `@OneToMany` uses `mappedBy` and synchronized helpers; unidirectional `@OneToMany` with `@JoinColumn` beats the junction-table form. Keep collections bounded and never map them just because JPA supports them. Never use CascadeType.ALL or orphan removal on `@ManyToMany`. Use a junction entity for frequently changing, ordered, or extra-column many-to-many links.
- `M16` Use inheritance only to vary behavior. Embeddables carry no identifier of their own. SINGLE_TABLE is the default for few subclasses, JOINED for many subclasses with no polymorphic load, `@MappedSuperclass` when no polymorphism is needed, and never IDENTITY with TABLE_PER_CLASS. Map nullable columns to wrapper types, match boolean and time types to the database, store UUIDs natively or as BINARY(16) with `uuid2`, and map specialized database types with immutable custom types.

## Trigger rules

- `M17` A read-modify-write or hot-row change triggers a version column or an explicit lock review before the change.
- `M18` Any change to an entity mapping, association, collection, or fetch plan triggers review of the generated SQL and the statement count in a test.
- `M19` A schema change triggers a migration, mapping congruence, and a manual review of native SQL that is not regenerated.
- `M20` Batched inserts of IDENTITY-mapped entities trigger a sequence change or an explicit round-trip budget.
- `M21` Pool saturation, acquisition timeouts, or long ETL transactions trigger bounded queuing, a split into smaller transactions, and percentile monitoring.
- `M22` An Oracle, SQL Server, PostgreSQL, or MySQL specific isolation, cache, or limit behavior triggers a check of that vendor's phenomena table or driver version before choosing.
- `M23` Read replicas or a routing change triggers a check of replication lag and of which transactions can run on a replica.

## Final checklist

- Was the change measured in transaction response time and throughput, not guessed?
- Are transactions short, declared at the service layer, and free of think time and unrelated work?
- Do statements reuse text with bind parameters, and are batches, fetch sizes, and row limits deliberate?
- Are integrity rules enforced in the database, with isolation and lost-update handling verified per vendor?
- Do read-modify-write and cross-request flows have a version or lock, and does a native query follow an explicit flush?
- Does each association and inheritance mapping match the access pattern it serves?
