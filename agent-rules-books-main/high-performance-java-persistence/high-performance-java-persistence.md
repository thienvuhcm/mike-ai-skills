# OBEY High-Performance Java Persistence by Vlad Mihalcea

## Purpose

This repository follows **High-Performance Java Persistence**.
All code generation, modification, and review that touches JDBC, JPA, Hibernate, or Spring Data persistence must optimize for:
- measured transaction response time and throughput under concurrent load
- minimal database round trips and minimal lock and connection hold time
- a database-aware design: locking, isolation, indexing, and execution plans are part of the design
- explicit transaction boundaries and consistency rules
- SQL that is reviewed against what the database actually executes
- deliberate use of JDBC, JPA, and vendor features, not accidental use

This file is a binding engineering policy: `MUST` is binding, `SHOULD` is a strong default, and `MUST NOT` is forbidden.

---

## Primary Directive

When uncertain: measure, minimise round trips and lock time, let the database do what it does best, and know your data access framework.

Do not optimize primarily for:
- ORM convenience that hides the SQL executed
- framework defaults that were never measured
- portability at the cost of effective database features
- fewer lines of code when that means more round trips or longer transactions
- scaling out before the data layer has been tuned

---

## What High-Performance Java Persistence Means in This Repository

High-performance persistence here does **not** mean:
- treating the database as a black box that the application does not need to understand
- treating the ORM as a substitute for knowing JDBC and the SQL it generates
- tuning without measurement or copying benchmark numbers as absolute facts
- adding replicas, shards, or caches before the data layer has been tuned
- avoiding native SQL, window functions, or vendor features purely for portability
- loading whole entity graphs for read-only screens
- keeping transactions open across user think time or unrelated work

High-performance persistence here **does** mean:
- measuring transaction response time and throughput, and validating gains against production-like load
- keeping transactions short and connections held for the minimum time
- batching, fetch sizing, row limits, and projections to cut round trips
- choosing isolation, locking, and concurrency control deliberately per use case
- understanding connection pools, statement caching, and identifier generation
- reviewing generated SQL as part of every data access change

---

## Central Thesis

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The application and the database MUST be tuned together; a slow data access layer caps the performance of the whole application.
2. Engineers MUST understand the JDBC layer and the database engine before relying on higher abstractions such as ORM frameworks.
3. Data access code MUST be designed to resonate with the database system (locking, indexing, execution plans), not treated as a neutral black box.
4. Portability MUST NOT be used as a reason to avoid effective vendor-specific database features; a slow data access layer is a more common failure than a forced port.
5. Benchmark results MUST be compared on relative gain and validated against the production system, not treated as absolute numbers.

### Required behavior (MUST)
- Use JDBC as the baseline for every data access framework and understand its optimization points: connection management, statement batching, result set fetching, and transactions.
- Treat database manuals and vendor-specific SQL features as part of the engineering input.

### Anti-patterns (MUST NOT)
- Treating the database as a black box that the application developer does not need to understand.
- Avoiding native SQL, window functions, or other database features purely for portability reasons.

---

## Response Time and Throughput

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Performance MUST be measured as transaction response time, and scalability MUST be measured as throughput under concurrent load.
2. Transaction response time MUST be measured from the transaction manager boundary, including connection acquisition, statement transfer, statement execution, result transfer, and application idle time while holding the connection.
3. Lowering transaction duration MUST be treated as a throughput lever, because shorter transactions let the same resources serve more requests.
4. Single-connection throughput MUST serve as the baseline before concurrency-based tuning.
5. Capacity planning MUST be feedback-driven and supported by continuous application performance metrics.
6. Response time alone MUST NOT be the only target in a highly concurrent system; a fixed upper-bound response time requires capacity to scale with request rate.

### Required behavior (MUST)
- Keep application-level computation out of open transactions, since idle time while holding a connection counts against response time.
- Tune the database resource configuration (CPU, memory, disk, locks) to the current access patterns before adding load.
- Use covering indexes that fit in memory when the query can be answered without touching the table.

### Anti-patterns (MUST NOT)
- Adding concurrent work without measuring where CPU, memory, disk, or lock contention occurs.
- Assuming linear throughput gain when adding database connections.

---

## Scaling Up and Scaling Out

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Scaling decisions MUST weigh hardware and licence cost plus development and operational cost, not hardware price alone.
2. A single dedicated database server MUST NOT be assumed highly available; a replication or failover topology is required when downtime is unacceptable.
3. Read-only transactions SHOULD be routed to replica (slave) nodes to reduce contention on the primary node.
4. Read-write transactions MUST be sent only to the primary (system of record) node in a master-slave topology.
5. A synchronous replica MAY be used when consistency on failover is required, accepting the increase in write response time.
6. Multi-master topologies MUST have a conflict-avoidance or conflict-detection and resolution strategy; manual intervention MUST be planned for unresolvable conflicts.
7. Sharding MUST be a last resort, used only after tuning the data layer, scaling each node cost-effectively, and adding replicas.
8. Each shard MUST be self-contained so that a user transaction uses data from a single shard.
9. Small shared tables MAY be duplicated on every shard, while partitioned tables MUST be partitioned by a key that keeps user-related data together.

### Required behavior (MUST)
- Measure replication synchronization latency and stop adding replicas once it exceeds an acceptable threshold.
- Plan sharding with asynchronous replication for shared reference tables.

### Anti-patterns (MUST NOT)
- Joining or locking across shards in a transaction, because distributed locking and network overhead make response time unacceptable.
- Sending writes to replica nodes that may lag behind the primary.

---

## Database Connection Acquisition and Pooling

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Applications MUST reuse physical database connections through a mature connection pool rather than opening a connection per transaction (the book recommends HikariCP, Vibur DBCP, or Apache DBCP2).
2. Application code MUST obtain connections from a DataSource, not directly from DriverManager, in any multi-request or enterprise environment.
3. Pooled connections MUST be returned to the pool when the logical connection is closed; the physical connection MUST NOT be closed per transaction.
4. The connection pool MUST bound the number of connections the application can use at once, and its maximum size SHOULD be set explicitly rather than left at the default.
5. Type 4 (pure Java) JDBC drivers SHOULD be the default choice.
6. When the pool cannot provide a connection immediately, the request SHOULD be queued with an upper bound on wait time, rather than discarded or queued without limit.
7. Connections SHOULD be released after an idle timeout so the database can serve other clients, when the pool supports it.
8. Long-lived connection leases MUST be avoided, because long transactions hold locks and reduce the connections available to other clients.
9. Long-running transactions SHOULD be split into several database transactions, as in ETL workloads, when the business logic allows it.

### Required behavior (MUST)
- Make the pool a bounded buffer for traffic spikes so the database is not saturated.
- Expose and monitor pool usage (concurrent connection requests, concurrent connections, acquisition time, lease time) to detect traffic changes.
- Apply percentile metrics (for example the 99th percentile) rather than only averages when monitoring pool behavior.

### Anti-patterns (MUST NOT)
- Discarding overflow traffic as the first response to saturation instead of queuing with a bounded wait.
- Leaving the idle connection timeout unset when the pool supports it.
- Opening database connections per user request on engines where short-lived connections fail intermittently (for example Oracle XE).

---

## Connection Pool Sizing

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Pool size MUST be provisioned from application-specific access patterns and connection usage monitoring, not guessed.
2. Expected pool throughput MUST be derived as pool size divided by average connection lease time.
3. Average concurrent demand MUST be estimated as arrival rate multiplied by average transaction time (Little's Law), and the pool MUST be sized to cover it.
4. Traffic spikes MUST be considered separately from long-term averages, because Little's Law uses averages.
5. Pool size SHOULD be limited to the level where the high percentile of concurrent connections is met and acquisition time stays acceptable.
6. For batch processors, dropping a connection request MUST be considered a bigger problem than occasional long response times, so retry attempts SHOULD be high.
7. For web applications, a fast timeout and failover SHOULD be preferred, because users are more sensitive to unavailability and long transactions.
8. The connection acquisition timeout SHOULD be set well below the pool default when the application must react quickly to spikes.
9. Pool growth on timeout (increment with an overflow ceiling) MAY be used as a failover strategy when the pool supports it.

Reference values: Little's Law is L = lambda x W. Pool throughput is pool size divided by lease time, so 5 connections with a 100 ms lease offer 50 connections per second. The book's spike experiment used a one-second acquisition timeout, an overflow of 4, and 30 retry attempts, and observed the 99th percentile at 3 to 5 connections.

### Anti-patterns (MUST NOT)
- Setting the pool size from the average concurrent connection count alone.
- Holding connections for the whole duration of a long-running ETL transaction.

---

## Connection Provider and Release Configuration

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Inside a Java EE container, the application MUST obtain its connections from a container-managed DataSource referenced through JNDI.
2. The persistence unit `transaction-type` MUST match the DataSource capability: JTA pairs with `jta-data-source`, RESOURCE_LOCAL pairs with `non-jta-data-source`.
3. In stand-alone and Spring applications, the application SHOULD configure an external DataSource and let the JPA provider use it, because an external DataSource can be decorated for pooling, monitoring, and logging.
4. The Hibernate built-in DriverManager provider MUST NOT be used in production.
5. When Hibernate must use a non-default provider class, `hibernate.connection.provider_class` MUST be set explicitly.
6. The HikariCP provider MUST be configured with its own `hibernate.hikari.*` properties, because it does not read the JPA `javax.persistence.jdbc.*` or `hibernate.connection.*` properties.
7. When JTA is in use, or when the pool and transaction manager must be fully controlled, the DatasourceConnectionProvider SHOULD be the provider of choice, including when HikariCP is the pool behind it.
8. Hibernate acquires the connection lazily, at the transaction's first SQL statement. Code MUST NOT add work that holds a connection before it is needed.
9. The `hibernate.connection.release_mode` default `auto` MUST be understood: RESOURCE_LOCAL resolves to after_transaction and JTA resolves to after_statement. For RESOURCE_LOCAL transactions, after_transaction SHOULD be chosen.
10. For JTA, after_transaction SHOULD be chosen when the transaction manager does not interfere with releasing connections before the transaction ends (for example Spring with a stand-alone JTA manager). after_statement MUST be used under JTA only when the application server requires it, for example when it flags a connection leak between successive EJB calls.
11. Before selecting after_transaction under JTA, the team MUST verify that connections can be closed outside the component that acquired them.

### Anti-patterns (MUST NOT)
- Relying on the `javax.persistence.jdbc.*` properties alone in an application that needs pooling or monitoring.
- Assuming HikariCP reads the JPA connection properties.
- Leaving the JTA default after_statement in place without checking whether the server needs it, since every statement then pays a reacquire cost.
- Keeping a transaction open across unrelated work, which holds a pooled connection and its locks.

---

## DataSource Proxy and Statement Logging with Bind Values

### Rules (MUST unless marked SHOULD or MUST NOT)
1. When pooling, monitoring, or logging must be added to connection use, the data access layer MUST receive a DataSource proxy that intercepts acquire and release calls.
2. In Java EE, connections MUST always be fetched from a managed DataSource; a monitoring provider SHOULD wrap that DataSource instead of replacing it.
3. Spring applications SHOULD add the proxy in their DataSource bean definition.
4. When logs must include runtime bind values, a JDBC DataSource or driver proxy SHOULD be used, since the proxy intercepts every execution. datasource-proxy SHOULD be chosen when the DataSource is configured programmatically (the usual Spring case); P6Spy SHOULD be chosen when configuration must be declarative, such as in a Java EE container.
5. A JDBC proxy statement listener SHOULD assert the number of generated statements during development, to catch N+1 query problems early.
6. The proxy SHOULD detect long-running statements, using P6Spy outage detection or an equivalent listener.
7. Batched statements SHOULD be logged grouped, so batching behavior is visible in the log.

### Anti-patterns (MUST NOT)
- Bypassing the managed DataSource to open connections directly in Java EE.
- Choosing a DataSource proxy that cannot decorate the container-supplied DataSource in a Java EE deployment.

---

## Statement Logging, Metrics and SQL Review

### Rules (MUST unless marked SHOULD or MUST NOT)
1. SQL statement review MUST be part of the Definition of Done for every business feature that touches the data access layer, starting in early development and not after performance problems appear.
2. Hibernate usage MUST be reviewed against the SQL it generates, because the ORM does not remove the database from the cost model.
3. Generated SQL MUST be logged through a logging framework such as Logback or Log4j, on the `org.hibernate.SQL` logger at debug level.
4. `hibernate.show_sql` MUST NOT be used in any environment, because it prints to the console and console output is not a logging framework.
5. Hibernate logs PreparedStatement text with `?` placeholders only; when bind values are needed in logs, a DataSource proxy SHOULD be used.
6. Hibernate statistics are disabled by default and MUST be enabled explicitly with `hibernate.generate_statistics` when metrics are needed. The logger `org.hibernate.engine.internal.StatisticalLoggingSessionEventListener` MUST be set to info to print the per-session report.
7. A high-throughput system SHOULD record metrics with a sampling-based metrics library rather than storing raw values in memory.
8. When transaction-level metrics are needed (physical transaction time, connections per transaction), a custom StatisticsImplementor SHOULD be registered through a StatisticsFactory in `hibernate.stats.factory`.
9. A custom StatisticsImplementor is a singleton shared by concurrent sessions, so its metrics MUST be correlated per transaction using the current thread identifier.
10. Transaction metrics MUST be reported when the transaction ends, not at session close, because one persistence context can run several transactions.
11. `hibernate.format_sql` MAY be enabled during development only. In production, statements MUST stay single-line, because centralized log parsers depend on that.
12. `hibernate.use_sql_comments` MAY be enabled for debugging and MUST be disabled in production, because comments are sent to the database driver and add network overhead.

### Anti-patterns (MUST NOT)
- Storing every raw metric sample in memory in a high-throughput system.
- Reporting per-transaction metrics only at session close.
- Treating SQL review as a post-launch activity.
- Enabling SQL comments or multi-line formatted statements in a production log pipeline.

---

## Persistence Identity: Entities, Embeddables and Types

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Every entity MUST have an identifier.
2. An embeddable type MUST NOT declare an identifier of its own, because it would create a second identity for the owning entity.
3. An embeddable's state MUST be managed through its owning entity; it is not managed by the Persistence Context separately.
4. Reusable groups of columns SHOULD be modelled as embeddables and included by composition.
5. An entity MAY map only the columns a use case needs. A root entity with several sub-entities is acceptable when each business case fetches only the data it needs.
6. Only non-nullable columns MAY be mapped to Java primitives. Nullable columns MUST be mapped to primitive wrapper types.
7. The Hibernate boolean type MUST be chosen to match the database representation (BIT, BYTE, BOOLEAN, or CHAR).
8. The column length and type SHOULD be chosen from the real maximum size of the value: bounded VARCHAR or NVARCHAR when the size is bounded, LOB types only when content is unbounded.
9. Timestamps SHOULD be stored in UTC, with time zone conversion in the application or data layer. The Hibernate time type MUST match the JDBC column type (DATE, TIME, or TIMESTAMP).
10. Numeric values whose precision exceeds what Long or Double can hold (for example Oracle NUMBER up to 38 digits) MUST be mapped to BigInteger or BigDecimal.
11. Binary columns MUST use the database's native binary type (RAW, VARBINARY, BYTEA, BLOB, or CLOB per vendor), and SHOULD be mapped to byte arrays or JDBC Blob or Clob. A Serializable type is acceptable only when the application already marshals the value.

### Anti-patterns (MUST NOT)
- Mapping a nullable column to a primitive field.

---

## UUID Storage and Generation

### Rules (MUST unless marked SHOULD or MUST NOT)
1. A UUID MUST be stored in the database's native UUID type when one exists. Where no native type exists, BINARY(16) SHOULD be used.
2. CHAR(32) MUST NOT be used for UUIDs when BINARY(16) is available, because the textual form costs more space and index memory.
3. When the application generates the UUID, the entity SHOULD use an assigned identifier of `java.util.UUID` mapped to BINARY(16), which frees the database from generating the key.
4. Generated UUIDs MUST use the RFC 4122 Hibernate generator `uuid2`. The legacy `uuid` hex generator MUST NOT be used, because it is not RFC 4122 compliant.
5. On SQL Server, sequential UUIDs (NEWSEQUENTIALID) SHOULD be used for clustered primary keys to avoid index fragmentation.
6. On MySQL with statement-based replication, a UUID() value SHOULD be passed through a variable rather than generated inline.

### Anti-patterns (MUST NOT)
- Using random UUIDs as clustered primary keys without a sequential strategy on platforms that cluster on the primary key.

---

## Custom Database Types

### Rules (MUST unless marked SHOULD or MUST NOT)
1. When the database offers a more compact or specialized type (for example PostgreSQL inet for IPv4 addresses), a custom Hibernate type SHOULD be implemented instead of a VARCHAR column.
2. A custom value type SHOULD be immutable, with equals and hashCode. Entities MUST replace the value instance to change it, not mutate it.
3. A custom type MUST implement `UserType`, and it SHOULD extend the immutable base type so the type-specific code is limited to get and set.
4. JDBC types the driver does not support MUST be bound through `Types.OTHER` with the vendor's object holder.
5. The custom column MUST declare its database type through `columnDefinition`, and the index that enables the specialized operators (for example a GiST index with inet_ops) MUST be created when those operators are used in queries.
6. Specialized operators SHOULD be used in native queries mapped to the entity when they are needed for filtering.

### Anti-patterns (MUST NOT)
- Storing IP addresses or other network values as VARCHAR when the database has a native type for them.
- Mutating a value object held by a managed entity in place.

---

## Identifier Strategy: Natural and Surrogate Keys

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Every table MUST have a primary key that is both UNIQUE and NOT NULL.
2. Primary keys SHOULD be immutable.
3. Surrogate keys SHOULD be preferred over natural keys, because real-world identifiers may stop being unique across countries or over time.
4. A natural key, when used, MUST be long enough for the identifiers the system will need over its whole lifetime.
5. Compound natural keys SHOULD NOT be used as primary keys, because multi-column joins are slower and multi-column indexes take more memory.
6. Numeric surrogate keys (INTEGER or BIGINT) SHOULD be preferred over fixed-size character keys and UUIDs, because they index and join more cheaply.

### Anti-patterns (MUST NOT)
- Using a CHAR natural key such as a vehicle identification number as a primary key that is joined across many tables.
- Using a compound natural key on a child table that is joined on every query.

---

## Identifier Generation, Sequences and Batching

### Rules (MUST unless marked SHOULD or MUST NOT)
1. With GenerationType.IDENTITY, Hibernate issues the insert during persist(). Entities using IDENTITY therefore MUST NOT be expected to participate in JDBC batch inserts, and code inserting many of them SHOULD budget one round trip per insert.
2. IDENTITY SHOULD be chosen only when the database lacks sequences (for example MySQL with AUTO_INCREMENT) or when the entity's write volume is low.
3. Batched inserts SHOULD use database sequences, so the identifier is known before the insert executes and no generated-key retrieval is needed. The JDBC sequence call is separate from the insert, so batching stays enabled.
4. When the database supports sequences, GenerationType.SEQUENCE SHOULD be the default numeric identifier strategy (Oracle, SQL Server 2012 and later, PostgreSQL). One sequence MAY be shared by several tables when identifiers must be unique across them.
5. The next sequence value SHOULD be fetched through the database-specific sequence syntax. For high-volume batch loads, the sequence SHOULD be incremented in steps of N and the in-between identifiers assigned in the application, since sequence calls are significant overhead for batch processors.
6. Sequence and table generators SHOULD use an optimizer that allocates a range of identifiers per database call (pooled or pooled-lo). The increment size SHOULD be set to the number of rows a typical transaction inserts.
7. The hi/lo optimizer MUST NOT be used when other clients insert rows directly; pooled or pooled-lo MUST be used instead. Legacy sequence and hi/lo generators SHOULD NOT be used in new code. The default optimizer for enhanced generators is pooled; pooled-lo MAY be selected through `hibernate.id.optimizer.pooled.prefer_lo`.
8. The TABLE generator MUST be used only when neither sequences nor identity columns are available (for example MySQL 5.7). Each table allocation MUST run in a separate transaction on a separate connection, the row lock MUST NOT be held by the business transaction, and the pool MUST be sized for the extra connections; a pooled optimizer SHOULD be used.
9. Under concurrent load, identity columns SHOULD be preferred over the TABLE generator, and sequences with an optimizer SHOULD be the default high-concurrency choice, because they combine low contention with batching. TABLE generators MUST NOT be used under high contention.

### Anti-patterns (MUST NOT)
- Assuming IDENTITY-mapped entities batch in a bulk-insert loop, since they do not.
- Using the TABLE generator in a high-concurrency system where identity columns or sequences are available.
- Holding a business transaction open around a TABLE allocation.
- Using hi/lo with an allocation size greater than one when other clients insert rows.

---

## Batch Statements

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Multiple DML statements SHOULD be grouped into a single JDBC batch to reduce database round trips and transaction response time.
2. Any insert, update, or delete statement MAY be batched through Statement, PreparedStatement, or CallableStatement, subject to driver support.
3. Batch update counts MUST be checked from the executeBatch() return value.
4. Batching with a plain Statement MUST NOT be assumed to work on Oracle; the Oracle driver ignores batching for Statement and CallableStatement.
5. For MySQL, the `rewriteBatchedStatements` connection property MUST be enabled when batching is needed, because the default driver sends batched statements separately. Its trade-off MUST be checked first: rewritten PreparedStatement batches cannot use server-side prepared statements.
6. Statement batching SHOULD NOT reorder inserts to improve performance unless the driver is known to benefit (for example MySQL).
7. Batching MUST be verified against each target driver and driver version, and enabled and measured in the target environment.
8. ORM-driven entity inserts, updates, and deletes SHOULD be configured to use JDBC batching through provider configuration, not by rewriting data access code, since each entity maps to one prepared statement.

### Required behavior (MUST)
- Verify batching behavior against each target driver and driver version, because implementations differ.
- Verify that batching is actually enabled once the data access logic is in place; batch tuning is part of performance verification.

### Anti-patterns (MUST NOT)
- Building SQL batches by string concatenation of values.
- Assuming a driver batches when no measured improvement exists.

---

## Batch Size and Batching PreparedStatements

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Dynamic DML MUST use PreparedStatement with bind parameters for batching, not string templates, to prevent SQL injection and to let the driver validate inputs.
2. A batch MUST contain parameter values for a single PreparedStatement: one statement shape per batch.
3. PreparedStatement batching SHOULD be the default for insert, update, and delete batches in enterprise applications.
4. Batch size MUST be chosen by measurement for the target application; no universal formula applies.
5. Batch size SHOULD start between 10 and 30 when no measurement is available.
6. Batch sizes MUST stay bounded, because very large batches increase client memory footprint and can congest the server with a sudden large load.
7. Batch size gains MUST be expected to flatten, so larger batches SHOULD NOT be assumed to yield linear improvement.
8. A batch MUST be flushed and executed at fixed intervals while adding rows, rather than accumulating unbounded batches in one transaction.

### Anti-patterns (MUST NOT)
- Choosing batch size by intuition without measuring response time for several values.
- Assuming batched updates or deletes perform like inserts; different databases are fast for different DML types.

---

## Bulk Operations and Long Batch Transactions

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Bulk UPDATE or DELETE statements SHOULD be used when every affected row receives the same change, since they are much faster than batching.
2. Batch updates MUST be used instead of bulk statements when each row needs different update logic.
3. Batch updates MUST be used when optimistic locking is needed to prevent lost updates.
4. Bulk statements SHOULD use indexed filtering criteria, as select statements do.
5. Processing too much data in a single transaction MUST be avoided, because writes block conflicting writes and lengthen lock waits.

### Required behavior (MUST)
- Measure bulk versus batch timing on the target database before choosing a strategy.

### Anti-patterns (MUST NOT)
- Using one large transaction to update or delete a whole table in a highly concurrent environment.
- Using bulk statements for per-row business logic that needs versioning.

---

## Retrieving Auto-Generated Keys with Batches

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Generated keys MUST be fetched with the RETURN_GENERATED_KEYS flag, a column index, or a column name, and the three options MUST NOT be assumed interchangeable across databases.
2. Oracle MUST be retrieved by column index or column name when using generated keys, because RETURN_GENERATED_KEYS returns a ROWID instead of the generated value.
3. Driver support for batch-generated keys MUST be verified per driver version, because the JDBC specification only mandates it for single-statement updates.
4. For batch inserts that need generated keys on MySQL, the batch MUST contain insert statements only.

Where inserts can use sequences instead, see the identifier generation section above.

### Anti-patterns (MUST NOT)
- Relying on getGeneratedKeys() for batched inserts on SQL Server or Oracle without verifying driver behavior.
- Using a generated-key batch on a driver that cannot return keys for batches.

---

## Server-Side Statement Caching

### Rules (MUST unless marked SHOULD or MUST NOT)
1. SQL statements MUST be written so that the same statement text is reused across executions, because the plan cache is keyed on the statement string.
2. Dynamic JDBC Statement strings MUST NOT be used for statements executed frequently with varying values, because they defeat the server-side plan cache.
3. PreparedStatement MUST be preferred over Statement for repeated queries, because it allows server-side plan reuse and improves the hit rate.
4. Execution plan caching SHOULD be assumed for hot statements, but plan quality MUST be validated, because a bad plan reused repeatedly hurts performance.
5. Forced parameterization MAY be enabled on the database as a fallback for literal-heavy statements, but it does not replace PreparedStatement.
6. Execution plans MUST be inspected with the vendor's explain tooling when validating statement performance.
7. Generic plans SHOULD be preferred over bind-sensitive plans when selectivity is constant across the value domain.
8. Bind-sensitive predicates (skewed data, such as a status column with very few and very many matching rows) MUST be checked before assuming a cached plan is safe.

### Anti-patterns (MUST NOT)
- Concatenating parameter values into SQL text, which defeats plan reuse and exposes the query to SQL injection.
- Assuming a single cached plan performs well for every bind value on skewed data.

---

## Vendor-Specific Plan Caching and Hard Parsing

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Oracle hard parses MUST be minimized in highly concurrent OLTP systems, because hard parsing takes a latch that serializes execution.
2. Oracle statement text MUST be byte-identical to be soft parsed, including case and whitespace.
3. On Oracle, PreparedStatement MUST be preferred over plain Statement, because it improves the plan cache hit rate.
4. SQL Server statements SHOULD be prepared with schema-qualified table names (for example schema.table), so the plan cache can find the relevant statistics.
5. On SQL Server, OPTION (RECOMPILE) SHOULD be used for statements on skewed data where a cached plan performs poorly across bind values.
6. PostgreSQL 9.2 and later defer planning until execution, so the plan is built from actual bind values; statements SHOULD be prepared for repeated execution. PostgreSQL MAY turn a generic plan into a reusable one after several executions when performance is not bind-sensitive.
7. MySQL does not cache execution plans. Server-side prepared statements MUST be enabled explicitly with `useServerPrepStmts` and `cachePrepStmts`, and the Connector/J release notes MUST be checked before enabling.

Reference values: a 100 000 row table with 1 000, 4 000, and 95 000 matching rows gives selectivities of 1%, 4%, and 95%, so the optimizer uses an index scan for the first two and a table scan for the third. PostgreSQL turns a client-side prepared statement into a server-side one after `prepareThreshold` executions (default 5).

### Anti-patterns (MUST NOT)
- Mixing statement text variants for the same logical query, which causes separate hard parses on Oracle.
- Relying on Oracle adaptive cursor sharing as a substitute for stable bind values in a highly concurrent system.
- Assuming MySQL reuses execution plans across executions.

---

## Client-Side Statement Caching

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Client-side statement caching SHOULD be enabled in high-performance OLTP applications, because transactions are short and per-statement overhead affects throughput.
2. Only PreparedStatement and CallableStatement are cached on Oracle, and caching is per database connection.
3. Oracle implicit statement caching MUST be configured at the DataSource level for consistency across connections.
4. Oracle implicit caching SHOULD exclude occasional queries that would evict frequently used statements, using setPoolable(false).
5. Oracle explicit caching MUST be used through the vendor API only when the portability cost is accepted, because it couples data access code to Oracle.
6. Reusing explicit-cache statements MUST NOT mix previous and current execution state, because the explicit cache also stores execution state and data.
7. The statement cache MUST be sized from the number of distinct statements the application executes per connection, using the driver's knob: jTDS `setMaxStatements` (default 500), PostgreSQL `preparedStatementCacheQueries` (default 256) with `preparedStatementCacheSizeMiB` (default 5 MiB), or MySQL `cachePrepStmts` (off by default) with `prepStmtCacheSize` (default 25) and `prepStmtCacheSqlLimit` (default 256 characters). Setting the PostgreSQL queries cache to 0 disables server-side reuse.
8. Each driver's cache behavior MUST be checked for the target version before a cache is assumed (the Microsoft SQL Server JDBC driver 4.2 did not allow enabling a statement cache).

### Anti-patterns (MUST NOT)
- Assuming the Microsoft SQL Server JDBC driver statement cache can be enabled.
- Caching rarely executed statements in a cache sized for hot statements.
- Relying on setPoolable(false) to disable PostgreSQL or MySQL client-side caching for individual statements, since those drivers ignore it or limit it to server-side statements.

---

## ResultSet Scrollability, Changeability, and Holdability

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The default forward-only, read-only ResultSet MUST be used unless the transaction needs scrolling or updating; it is the most efficient option.
2. Scrollable result sets MUST be used only when positioning is required, because insensitive and sensitive cursors cost more.
3. Updatable result sets MUST NOT be held open across web requests, because they keep the connection and locks alive during user think time.
4. Read and write logic SHOULD be split into separate short transactions in web applications.
5. Sensitive scrollable result sets on Oracle MUST be limited to a single table.
6. Result set holdability MUST be checked, because its default is implementation specific.
7. Result sets and their Statement objects MUST be closed at the end of the transaction, since connections are reused and open cursors hold resources.
8. HOLD_CURSORS_OVER_COMMIT MUST NOT be used in a pooled application unless there is a proven need, because the result set remains open after commit.

### Anti-patterns (MUST NOT)
- Holding an open result set across user think time.
- Using updatable result sets by default in read-heavy paths.

---

## ResultSet Fetch Size

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The statement fetch size SHOULD be set explicitly, because the default of 0 leaves the driver to choose and the choice varies per database.
2. Fetch size MUST be measured for the application; the book describes no universal optimal value.
3. For Oracle, fetch size SHOULD NOT exceed 100 records, per the driver specification's recommendation.
4. Oracle drivers allocate buffers from fetch size times column maximum sizes, so wide VARCHAR2 columns with large fetch sizes waste client memory.
5. PostgreSQL fetch size, when positive and with forward-only result sets, MUST be used to fetch on demand through a database cursor instead of loading the whole result set.
6. MySQL streaming MUST use forward-only, read-only result sets with fetch size `Integer.MIN_VALUE`, and no other statement MAY run on the connection until the stream is closed.
7. Streaming MUST be used only for large result sets where many round trips are acceptable.

Reference values: Oracle's default fetch size is 10 records. Fetching 10 000 rows one at a time needs 10 000 round trips; up to about 100 rows per fetch the gain is substantial, and beyond that it flattens.

### Anti-patterns (MUST NOT)
- Fetching one row per round trip for large result sets.
- Assuming MySQL streams results in a general-purpose manner; its default is to fetch the whole result set client-side.

---

## ResultSet Row Limiting

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Result sets MUST be limited to the number of rows the business or UI needs; pagination or scrolling SHOULD be used for user interfaces.
2. Batch processors SHOULD split work into bounded jobs, so each transaction reads a bounded subset.
3. Row restriction MUST be expressed in the SQL statement itself (LIMIT, FETCH, TOP, ROWNUM) when the database supports it, so the optimizer can pick a plan for the restricted size.
4. The JDBC maxRows setting MAY be used for portability across databases, but it SHOULD NOT be the primary limit strategy.
5. JDBC maxRows MUST NOT be relied on to reduce database work on SQL Server (it becomes SET ROWCOUNT) or MySQL (it is not sent to the server).
6. Oracle MUST use the ROWNUM-based subquery form for row limiting on older versions, and SQL Server MUST use TOP or the FETCH directive.
7. Standard SQL OFFSET and FETCH FIRST syntax SHOULD be used where the database supports it (Oracle 12c, SQL Server 2012, PostgreSQL 8.4 and later).

### Required behavior (MUST)
- Use SQL-level limits so the optimizer produces a plan sized to the result, then verify with the explain tooling.

### Anti-patterns (MUST NOT)
- Fetching the entire result set and discarding rows in the application or the driver.
- Limiting rows only in the business layer after the database has already produced them.

---

## ResultSet Projection Size

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Queries MUST select only the columns the business case needs; extra columns cost database CPU, memory, I/O, and network bandwidth.
2. Projections SHOULD be narrowed when a join returns many rows, because each extra column is multiplied across the result.
3. ORM entity loading SHOULD be replaced with a projection (DTO or column subset) for read-only paths that need only some entity properties.

### Anti-patterns (MUST NOT)
- Using SELECT * in data access code when only a subset of the columns is used.
- Loading full entities for large read-only result sets when a few properties are required.

---

## Atomicity, Rollback, and Transaction Boundaries

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Every unit of work that must succeed or fail as a whole MUST run inside one database transaction, and its boundary MUST be the logical unit of work, not each individual statement.
2. If a change touches more than one row or table that must stay in sync, it MUST be wrapped in a single transaction.
3. Code MUST treat each database statement as running inside a transaction context, even when no boundary is declared. Transaction design MUST consider atomicity, consistency, isolation, and durability together; isolation is a trade-off, not a free property.
4. Rollback is owned by the database. The application MUST NOT depend on partial undo, and a failed multi-statement sequence MUST NOT be left partially committed; the failure path MUST roll back the whole unit.
5. Auto-commit MUST be disabled for any unit of work with multiple statements.
6. A transaction MUST be committed only when every statement succeeds and MUST be rolled back on any failure. Transactions MUST NOT be abandoned on failure; rollback MUST always be initiated so locks are released promptly.
7. Long-running transactions MUST be avoided, because they hold undo or version history, delay log truncation or purge, and hold locks.
8. Transaction-handling code SHOULD be extracted into a reusable template so data access methods do not duplicate commit and rollback logic.

### Required behavior (MUST)
- Mark transaction boundaries explicitly around every multi-statement change, even for single-statement reads where practical.
- Keep write transactions short, so rollback cost, lock hold time, and log growth stay bounded.

### Anti-patterns (MUST NOT)
- Issuing dependent statements in auto-commit mode, which turns each statement into its own atomicity boundary.
- Assuming an earlier committed statement can be reverted after a later statement fails.
- Mixing transaction management and data access logic in the same DAO method.
- Swallowing an exception without rolling back.

---

## Consistency and Constraints

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Schema constraints MUST be defined in the database: column types, length, nullability, foreign keys, unique keys, and check constraints.
2. Invariants that must hold across concurrent requests MUST be enforced by the database, not only by application validation, because application checks cannot see other concurrent requests.
3. When a constraint fails, the whole transaction MUST be rolled back.
4. Code using MySQL MUST enable strict SQL mode, so invalid values are rejected instead of silently coerced.
5. In a distributed-system context, consistency in the CAP sense (linearizability) MUST NOT be confused with ACID consistency (constraint obedience).

### Anti-patterns (MUST NOT)
- Relying on application-level uniqueness or existence checks alone for data that concurrent requests can race on.
- Running MySQL without strict mode and assuming constraints are enforced.

---

## Durability

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Committed transaction changes MUST survive a crash; the redo log is the recovery mechanism, and the undo log MUST NOT be relied on for recovery.
2. Synchronous commit flushing MUST be the default for business data.
3. Asynchronous flushing (SQL Server delayed durability, PostgreSQL asynchronous WAL, MySQL flush mode 0 or 2) MUST be used only when business requirements tolerate data loss.
4. Asynchronous flush MAY be used only when the redo flush is a measured performance bottleneck.

### Anti-patterns (MUST NOT)
- Disabling synchronous commit to improve latency without an explicit data-loss tolerance.

---

## Two-Phase Locking and Lock Hierarchy

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Serializable execution MUST be the reference for correctness; any weaker isolation MUST be a conscious, documented choice.
2. Shared locks MUST be used for reads that must block writers, and exclusive locks for writes that must block all access.
3. Lock acquisition order MUST be preserved by the data access layer, because the database cannot prevent deadlocks on its own.
4. Application code MUST accept that the database may abort one transaction of a deadlocked pair, and MUST retry or handle that abort.

### Required behavior (MUST)
- Prefer row-level locks over table-level locks where the engine offers them, since they reduce contention.
- Keep lock-holding phases short, because all locks are held until commit or rollback.

### Anti-patterns (MUST NOT)
- Acquiring locks on shared rows in inconsistent order across code paths.
- Assuming the database scheduler will prevent deadlocks rather than detect and abort them.

---

## Multi-Version Concurrency Control

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Code MUST assume that MVCC databases allow readers to see older committed snapshots, and that conflicts are detected rather than blocked.
2. Long-running transactions MUST be avoided under MVCC, because old versions must be kept and version chains become expensive to traverse.
3. Explicit locking (for example row-level exclusive locks for update) MUST be used when MVCC reads are not sufficient to prevent a specific anomaly.
4. If serializability is required on MVCC with write-skew risk, explicit locking or a stronger isolation level MUST be used, not only the default level.

### Anti-patterns (MUST NOT)
- Holding a transaction open across user think time under MVCC, which accumulates version history.

---

## Isolation Phenomena and Lost Updates

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Dirty writes MUST be prevented by every isolation level, because rollback and atomicity depend on it.
2. Dirty reads MUST NOT be accepted for business decisions. Read Uncommitted MUST be used only for non-strict reporting where dirty reads are acceptable.
3. Read Committed SHOULD be treated as the lowest practical isolation level for transactional code.
4. A business decision based on a row read earlier in the same transaction MUST be protected against non-repeatable reads, by repeatable-read isolation, explicit shared locks, or version verification.
5. A business decision based on a set of rows matching a predicate MUST consider phantom rows. Predicate protection or a serializable check MUST be used when the decision depends on the absence of rows.
6. Changes that must stay in sync across multiple tables MUST be protected against read skew and write skew, using shared locks on all involved records or an isolation level that detects violations.
7. Read-modify-write flows MUST prevent lost updates through a version check (optimistic locking) or pessimistic locking. Read Committed MUST be assumed to allow lost updates unless explicit locking or versioning is applied.

### Required behavior (MUST)
- Verify the current row version before applying an update that was based on an earlier read, and abort or retry when it has changed.

### Anti-patterns (MUST NOT)
- Taking a business decision from a value that has not been committed.
- Using a lock on uncommitted rows as a way to hide them from other readers, since it blocks concurrency.
- Treating Read Committed as safe for read-modify-write logic without a version column or explicit lock.
- Assuming a lost update is impossible because a read happened first.

---

## Isolation Levels and Vendor Behaviour

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The isolation level MUST be a deliberate choice per transaction type; code MUST NOT rely on the default without knowing the database.
2. The effective default isolation level SHOULD be verified at runtime through JDBC metadata, not assumed.
3. The isolation level MAY be overridden through the JDBC connection setting, and the choice MUST be applied before the transaction starts.
4. Serializable is the only level that fully preserves ACID interleaving, and it SHOULD be used only when its throughput cost is acceptable.
5. Code MUST be reviewed against the actual engine's behaviour, because the same level prevents different phenomena across vendors. Choosing an isolation level from the SQL standard table alone is forbidden.
6. Oracle Read Committed MUST be assumed to allow non-repeatable reads, phantoms, read skew, write skew, and lost updates. Oracle MUST NOT be assumed to offer Repeatable Read; requesting it through the driver fails. Oracle Serializable is snapshot isolation and MUST NOT be assumed to prevent write skew.
7. SQL Server Read Uncommitted allows dirty reads and MUST NOT be used for transactional writes or decisions. SQL Server Repeatable Read (locking) SHOULD be used when shared locks are acceptable, but phantoms remain possible. SQL Server Serializable (locking) prevents all listed phenomena and SHOULD be used only when its locking cost is acceptable.
8. Snapshot-based isolation on SQL Server MUST be enabled explicitly: snapshot Read Committed needs row versioning enabled at the database level, and snapshot isolation must also be enabled at the database level and set per connection before the transaction starts.
9. PostgreSQL Read Uncommitted MUST be treated as Read Committed, because the driver silently falls back.
10. PostgreSQL Repeatable Read is snapshot isolation: it prevents phantoms but still allows write skew. PostgreSQL Serializable (SSI) prevents write skew and MUST tolerate spurious aborts.
11. MySQL InnoDB Repeatable Read prevents non-repeatable reads but still allows lost updates and write skew. Read-modify-write on MySQL MUST use explicit locking or versioning.
12. MySQL Serializable adds shared locks on selected rows and prevents write skew, so it SHOULD be used when write skew is a real risk and contention is acceptable.
13. For Oracle or PostgreSQL operations that need serializability, explicit locking or verified behaviour MUST be used, because MVCC default levels may permit write skew. For MySQL writes that need locking-based consistency, Read Committed with explicit row locks is the usual choice.

### Anti-patterns (MUST NOT)
- Choosing an isolation level from the SQL standard table alone without checking the vendor's phenomena table.
- Assuming ACID implies a serializable schedule in production; default levels are usually lower.

---

## Read-Only Transactions and Routing

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Read-only intent SHOULD be declared at the connection or transaction level before the transaction starts, and MUST NOT be changed in the middle of a transaction.
2. Code MUST NOT assume a read-only connection flag prevents writes on every database. Where it is not enforced, a read-only database account MUST be used for hard protection.
3. PostgreSQL and MySQL drivers raise an error on modifying statements within a read-only connection, and code SHOULD rely on that error as a guard.
4. Long-running serializable read-only work on PostgreSQL SHOULD use a deferrable read-only serializable transaction.
5. In a primary-replica topology, read-only transactions SHOULD be routed to replicas and read-write transactions MUST go to the primary.
6. When the driver cannot route, the application MUST route manually using separate data sources. Routing MUST be decided before a connection is acquired, so it MUST NOT depend on the connection's read-only status.
7. If the transaction manager supports declarative read-only transactions, routing SHOULD use that read-only preference. Otherwise each service-layer component MUST choose a read-only data source or read-only persistence context explicitly.

### Anti-patterns (MUST NOT)
- Treating the ApplicationIntent read-only connection property as a write guard; it only routes traffic.
- Relying on the read-only flag on Oracle or SQL Server to block DML.

---

## Transaction Propagation and Declarative Transactions

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Transaction boundaries SHOULD be declared at the service layer, and data access components SHOULD join the enclosing transaction.
2. In Spring, transaction boundaries MUST be declared with `@Transactional` on service methods, and the default propagation REQUIRED SHOULD be kept unless a documented need exists.
3. REQUIRES_NEW MUST be used only when a sub-operation must commit or roll back independently of its caller.
4. NESTED propagation MUST be used only when the database and transaction manager support savepoints for the nested unit.
5. MANDATORY MUST be used only when a caller must already be inside a transaction, and NEVER only when a caller must not be.
6. Spring transactions MUST roll back on runtime exceptions by default. Checked exceptions that must trigger rollback MUST be listed explicitly with `rollbackFor`.
7. `@Transactional(readOnly = true)` SHOULD be used for read-only service methods, so the persistence layer can skip unnecessary flushing.
8. Isolation levels SHOULD be set per transaction only where the transaction manager supports it. JpaTransactionManager supports it; under JTA, isolation MUST be set through the DataSource or an extension point, not assumed to be overridable per method.
9. Work across several resources MUST use JTA with a single transaction manager coordinating the outcome (two-phase commit). Single-resource work SHOULD use local transactions.
10. When a global transaction enlists only one resource, the one-phase commit optimization SHOULD be used by the transaction manager. JTA data-source contention SHOULD be reduced by keeping global transactions short, since 2PC adds a database round trip.

### Anti-patterns (MUST NOT)
- Nesting independent transaction contexts without propagation rules that match the business intent.
- Assuming a checked exception rolls back a Spring transaction without an explicit `rollbackFor`.

---

## Application-Level (Logical) Transactions

### Rules (MUST unless marked SHOULD or MUST NOT)
1. A business workflow spanning several web requests or user think time MUST be treated as a logical transaction that needs its own concurrency control.
2. Database transactions MUST be kept short. A database transaction MUST NOT span web requests, because locks or versions would be held during think time.
3. Application-level repeatable reads MUST NOT be assumed to protect against lost updates without a version or lock check.
4. Multi-request conversations MUST use version-based optimistic locking, because no isolation level prevents lost updates across requests.
5. Extended persistence contexts or detached entities MUST be used to preserve old snapshots across requests. Detached entities SHOULD be preferred for fine-grained control.
6. A preserved persistence context MUST be kept small, because a bloated context costs memory and slows dirty checking.
7. Stateless applications SHOULD keep conversation state in a controlled store, and the state needed to continue a logical transaction MUST be preserved explicitly.

### Anti-patterns (MUST NOT)
- Holding a database transaction open across a user's think time.
- Carrying an entity snapshot across requests without verifying its version before writing.

---

## Pessimistic Locking

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Pessimistic locks SHOULD be used when conflicts are expected and must be prevented, such as hot rows updated by many clients, and especially when lower isolation levels are in effect.
2. Exclusive locks SHOULD be acquired in the last database transaction of a long conversation.
3. Pessimistic locks are released when the transaction ends, so they SHOULD be taken late and held briefly.
4. Pessimistic lock requests SHOULD use a timeout or skip-locked option when waiting is unacceptable.

---

## Optimistic Version-Based Locking

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Every row that is read in a long conversation and later updated MUST carry a numeric version column.
2. Each UPDATE or DELETE MUST filter by the version previously loaded, and MUST increment the version on success.
3. A zero update count MUST be treated as a stale-version conflict, and the transaction MUST be rolled back or the user notified.
4. Version values MUST be numeric and monotonically incremented; timestamps MUST NOT be used to order row updates.
5. Logical clocks SHOULD be preferred over wall-clock timestamps for ordering events in distributed systems.

### Anti-patterns (MUST NOT)
- Using last-modified timestamps as the concurrency version column.
- Ignoring a zero update count and continuing with stale data.
- Calling optimistic concurrency "optimistic locking" in design docs when no version is used.

---

## JPA Specification and Hibernate Features

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Code SHOULD target the JPA API by default. Database-specific and Hibernate-native features SHOULD be used when they improve efficiency, because the fear of portability is overblown: performance problems are far more common than provider or database migrations. The decision to use a vendor feature MUST be recorded, and the coupling it creates accepted.
2. Portability SHOULD be achieved by layering the application so that data access is isolated, which also makes swapping JPA providers easier, or by per-database specialization (as the jOOQ framework does). It SHOULD NOT be achieved by restricting code to the lowest common denominator of SQL or JPA.
3. Hibernate-specific features SHOULD be isolated behind the persistence layer, so they can be replaced if needed.
4. Implementation details of the JPA provider MUST be known, because the same JPA attribute can behave differently across provider and query type.
5. `FetchType.EAGER` MUST NOT be assumed to produce a single join; the fetch mechanism depends on how the entity was retrieved.
6. Batching, read-only flags, and lock timeouts SHOULD be configured through the provider once they are measured as needed.

### Anti-patterns (MUST NOT)
- Choosing a JPA provider or database feature without considering the performance trade-off.

---

## Schema Ownership

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The database schema MUST be owned by the database and migrated incrementally with versioned migration scripts (such as Flyway) tracked in version control.
2. The domain model MUST be kept congruent with the schema; schema changes MUST be reflected in mappings in the same change.
3. The database SHOULD be the integration point between subsystems of reasonable size, because it provides transactional semantics.

### Anti-patterns (MUST NOT)
- Letting the ORM auto-generate schema changes in production instead of migrations.

---

## Generated DML and Native Queries

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Entity-to-table mapping MUST be kept accurate, because generated insert and update statements follow the mapping.
2. Column type changes SHOULD be made in the entity type and mapping, not by hand-written DML.
3. Native SQL queries MUST be reviewed manually whenever the schema changes, because they are not regenerated.
4. Custom CRUD statements that override generated DML MUST be owned and maintained by the developer.

---

## SQL Injection Prevention

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Query parameters MUST be bound with parameterized queries, never concatenated into JPQL, HQL, or native SQL.
2. Concatenated SQL or JPQL fragments MUST be reviewed as a security risk, even when a provider generates the statements.

---

## Persistence Context and Dirty Checking

### Rules (MUST unless marked SHOULD or MUST NOT)
1. New entities MUST be persisted through the entity manager, so inserts are issued at flush time.
2. Changes to managed entities MUST be made through the entity, not through a separate SQL statement, so dirty checking can issue the update.
3. Entities MUST NOT be expected to synchronize after the persistence context is closed; detached changes MUST be merged explicitly.
4. Entity removal MUST be done through the entity manager; the delete is executed at flush.

### Anti-patterns (MUST NOT)
- Mutating a detached entity and expecting the database to change.

---

## Write-Behind and Flush Ordering

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Entity changes MUST be flushed before any JPQL query that depends on them, to preserve read-your-own-writes.
2. Native SQL queries MUST NOT be assumed to trigger a flush. The code MUST flush explicitly, or name the affected tables, before running them, because FlushModeType AUTO does not reliably flush before native SQL.
3. Write-behind SHOULD be used to shorten lock intervals, because it defers DML until the last possible moment.

### Anti-patterns (MUST NOT)
- Running a native query after changing entities without an explicit flush.

---

## Fetching Strategy per Use Case

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Fetch plans MUST be chosen per query, not hard-wired into the entity mapping.
2. Fetching multiple one-to-many or many-to-many collections in one query MUST be avoided, because the join produces a Cartesian product.
3. Eager fetch on an entity mapping MUST NOT be used as the default policy, because it cannot be overridden to lazy loading per use case.
4. Read-only views MUST use projections (selected columns or DTOs) instead of fully loaded entities.
5. Entities SHOULD be fetched only when the logical transaction will modify them, even if the modification occurs in a later request.
6. Result sets with one-to-many joins MUST be de-duplicated explicitly when mapped by hand.
7. Named parameters SHOULD be used when a parameter is referenced more than once.

### Anti-patterns (MUST NOT)
- Fetching whole entity graphs for read-only screens.
- Fetching multiple collection associations in one join query.

---

## Second-Level Cache

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The persistence context MUST be treated as the first-level cache, whose lifetime is one logical transaction, and MUST NOT be shared across transactions.
2. The second-level cache MUST be enabled per entity or query only after measurement, because it is another source of truth.
3. Second-level cache use MUST account for clustering: cache consistency across nodes requires a distributed caching strategy, or stale data can be served.
4. Modifications SHOULD go through one entity manager factory, or a synchronized distributed cache MUST be used.

### Anti-patterns (MUST NOT)
- Assuming a local second-level cache stays consistent in a clustered deployment.

---

## Persistence Summary

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The ORM layer MUST NOT disrupt the relationship between the application and the database engine; every statement still runs in the database engine.

---

## Entities and Relationships: Foundations

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The child side of a table relationship owns the foreign key. Efficient mappings MUST let the child side control the foreign key column.
2. Collection mappings (`@OneToMany`, `@ManyToMany`, `@ElementCollection`) SHOULD be postponed until the expected child count is understood.
3. When a collection may grow large, a data access query with a projection tailored to the use case SHOULD replace the collection mapping.
4. Result sets SHOULD be limited, using pagination, for UI responsiveness and for batch jobs that would otherwise run long transactions.
5. Collections MUST NOT be mapped solely because JPA supports them. Mappings are optional.

### Anti-patterns (MUST NOT)
- Mapping an unbounded child collection on a parent entity used by a high-volume path.
- Loading all child entity columns when only a few are needed.

---

## @ManyToOne

### Rules (MUST unless marked SHOULD or MUST NOT)
1. `@ManyToOne` MUST be the mapping for the child side of a one-to-many table relationship. It is the most efficient association.
2. `@JoinColumn` SHOULD name the foreign key explicitly.
3. A bidirectional association SHOULD let the `@ManyToOne` side control the foreign key, since its generated statements are the most efficient.
4. When a child's parent reference changes, the `@ManyToOne` reference MUST be the source of truth for the foreign key update.

### Anti-patterns (MUST NOT)
- Driving a child's foreign key from a parent collection when the child's `@ManyToOne` can do it.

---

## @OneToMany: Bidirectional, Unidirectional and @JoinColumn

### Rules (MUST unless marked SHOULD or MUST NOT)
1. A bidirectional `@OneToMany` MUST declare `mappedBy` pointing to the child `@ManyToOne` side.
2. Both sides MUST be kept in sync. The parent SHOULD provide add and remove helper methods that set both ends.
3. When the child lifecycle belongs to the parent, cascade and orphan removal MAY be declared on the parent collection.
4. When child entities are removed after being detached in another request, the child equals and hashCode SHOULD be based on a business key or a unique property set, not on object identity.
5. A bidirectional `@OneToMany` SHOULD be preferred when the child count is relatively low.
6. A unidirectional `@OneToMany` without `@JoinColumn` MUST NOT be used on a collection that grows or changes often, because it uses a junction table and rewrites junction rows on removal.
7. When a unidirectional collection is required, `@OneToMany` with `@JoinColumn` SHOULD be used instead of the junction-table form. The extra UPDATE statements that set and clear the child foreign key are expected, and the mapping remains less efficient than `@ManyToOne`.
8. When a bidirectional `@ManyToOne` is added to a `@JoinColumn` mapping, the child mapping MUST set `insertable` and `updatable` to false, so redundant updates are not generated.
9. `@OrderColumn` MAY be added to a unidirectional `@OneToMany` when removals happen mostly at the tail of the collection, since that needs a single junction delete. Removing from the head MUST be expected to cost extra deletes and updates to renumber the remaining entries.
10. `@OrderColumn` persists the element index in a column, while `@OrderBy` sorts at read time. They MUST NOT be confused.

### Anti-patterns (MUST NOT)
- Leaving one side of a bidirectional association out of sync with the other.
- Relying on identity-based equality for child removal when the child may be reattached.
- Using the default unidirectional `@OneToMany` for a stack-like collection that is changed often.

---

## @ElementCollection

### Rules (MUST unless marked SHOULD or MUST NOT)
1. `@ElementCollection` MUST be used only for basic or embeddable value types, not entities.
2. Element collections MUST be small. Removing an element rewrites all rows of the owning entity's collection.
3. When element removals happen near the tail, `@OrderColumn` SHOULD be used to reduce rewrites.

### Anti-patterns (MUST NOT)
- Using `@ElementCollection` for large or frequently changed collections.

---

## @OneToOne

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The child side of a one-to-one association SHOULD own the foreign key, which MUST be unique.
2. The unidirectional `@OneToOne` SHOULD be preferred over the bidirectional form when the parent never needs its child.
3. When the child identifier can be shared with the parent, the child MUST use the JPA derived identifier mapping with `@MapsId`. This is the preferred one-to-one strategy.
4. A shared primary key SHOULD be used, because it removes one indexed column, lets the child be loaded by its known identifier, and allows second-level cache retrieval.
5. A bidirectional `@OneToOne` parent side MUST be declared with `mappedBy`, and both sides MUST be set together through a helper.
6. Lazy fetching does not prevent the secondary select on the parent side of a bidirectional `@OneToOne`. Parent-side loads SHOULD be avoided in read paths that only need the parent.
7. Bytecode enhancement is the only workaround for the secondary select and is not the default. The unidirectional form SHOULD be used instead.

### Anti-patterns (MUST NOT)
- Loading a one-to-one child with a separate JPQL query when its identifier can be derived from the parent.
- Using the bidirectional parent side on a list query that loads many parents but needs none of their children.

---

## @ManyToMany and Junction Entities

### Rules (MUST unless marked SHOULD or MUST NOT)
1. `CascadeType.REMOVE` MUST NOT be used on `@ManyToMany`, because the related entity may be referenced by other parents.
2. Cascade MUST be declared explicitly as PERSIST and MERGE. `CascadeType.ALL` MUST NOT be used on `@ManyToMany`.
3. Orphan removal MUST NOT be used on `@ManyToMany`. Removing an entry should delete only the junction row.
4. A bidirectional `@ManyToMany` MUST name one owning side and one `mappedBy` side. Helper methods SHOULD be placed on the side that business logic manages most often, and they MUST keep both sides in sync.
5. Adding to a `@ManyToMany` collection is efficient (one junction insert). Removing or reordering elements rewrites all junction rows of the owner, so such collections MUST NOT be expected to change often.
6. Equality for `@ManyToMany` entities SHOULD use unique business keys, such as a title or name, so that removals work with detached entities.
7. When the many-to-many collection changes often, is reordered, or needs extra columns (such as created_on and created_by), the junction table SHOULD be mapped as an entity, with a composite `@EmbeddedId` whose parts are `@MapsId` to the two `@ManyToOne` sides.
8. Each parent SHOULD expose a `@OneToMany(mappedBy)` to the junction entity with cascade ALL and orphan removal, so the `@ManyToOne` side controls the foreign keys. Removing one association SHOULD be done by finding the junction entity and removing that single record.
9. Ordering of junction entries MUST be stored with `@OrderColumn`. Sorting the in-memory list alone has no effect on the database.
10. The junction entity's equals and hashCode SHOULD be based on the business keys of its parents.

### Anti-patterns (MUST NOT)
- Relying on `CascadeType.ALL` or orphan removal on a `@ManyToMany` that targets independent entities.
- Expecting an in-memory sort to persist junction order.

---

## Inheritance Strategy Selection

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Inheritance MUST be used to vary behavior, not to share data. Shared structure SHOULD be expressed through composition or embeddables.
2. Domain inheritance SHOULD be used sparingly, and only when its benefits outweigh its trade-offs.
3. The inheritance strategy SHOULD be chosen from the number of subclasses and whether polymorphic queries and associations are needed.
4. Few subclasses, polymorphic queries needed, and performance critical: use SINGLE_TABLE.
5. Many subclasses, with polymorphic queries needed in a bounded way: use JOINED.
6. No polymorphic queries or associations on the base type: use `@MappedSuperclass`.
7. Polymorphic queries needed across many subclasses: avoid TABLE_PER_CLASS.

---

## Single Table Inheritance

### Rules (MUST unless marked SHOULD or MUST NOT)
1. SINGLE_TABLE is the JPA default. It SHOULD be used when read and write performance matter most and the number of subclasses is relatively small.
2. Subclass columns MUST be nullable, because all subclasses share one table. NOT NULL constraints MUST NOT be declared on subclass columns.
3. Where data integrity requires non-nullability for subclass columns, the rule MUST be enforced by a database trigger, by Bean Validation, or by an entity callback or listener.
4. Polymorphic `@ManyToOne` and `@OneToOne` associations to the base class need only a single join.
5. A `@OneToMany` to the base class SHOULD be fetched with a join fetch when the children are always needed together.

### Anti-patterns (MUST NOT)
- Declaring NOT NULL on a subclass column of a single table and expecting the database to enforce it for only that subclass.

---

## Joined Table Inheritance

### Rules (MUST unless marked SHOULD or MUST NOT)
1. JOINED SHOULD be used when the number of subclasses is higher and polymorphic queries are not required. It allows nullable and non-nullable subclass columns.
2. Each subclass insert takes two statements, so write cost MUST be expected to be higher than SINGLE_TABLE.
3. A polymorphic query over n subclasses needs n + 1 joins. The number of subclasses SHOULD be kept small when polymorphic queries are used.
4. Polymorphic result sets SHOULD be restricted with pagination, since pagination does not apply to `@OneToMany` or `@ManyToMany` associations.

### Anti-patterns (MUST NOT)
- Fetching a `@OneToMany` to a base class with many subclass tables in a hot path.

---

## Table-Per-Class Inheritance

### Rules (MUST unless marked SHOULD or MUST NOT)
1. The IDENTITY generator MUST NOT be used with TABLE_PER_CLASS, because rows of different subclasses would share identifier values and conflict in polymorphic associations.
2. Each subclass insert SHOULD be a single statement, since all columns sit in its own table.
3. Polymorphic queries use UNION ALL across every subclass table, so the number of subclass tables MUST be kept low when polymorphic queries are needed.
4. When each subclass has its own table and polymorphism is not required, `@MappedSuperclass` SHOULD be considered instead.

### Anti-patterns (MUST NOT)
- Combining TABLE_PER_CLASS with IDENTITY generation.
- Using TABLE_PER_CLASS for a hierarchy that is queried polymorphically across many subclasses.

---

## @MappedSuperclass

### Rules (MUST unless marked SHOULD or MUST NOT)
1. `@MappedSuperclass` SHOULD be used when the base type does not need to be a standalone entity and no polymorphic queries or associations are needed.
2. Each subclass entity MUST define its own association to related entities, because the base type is not an entity.
3. Polymorphic queries and polymorphic associations to the base type MUST NOT be written.
4. Read and write operations SHOULD be efficient: one insert and one table read per entity.

### Anti-patterns (MUST NOT)
- Declaring a `@OneToMany` or `@ManyToOne` to a `@MappedSuperclass` base type.
- Querying the base type polymorphically when the base is mapped as a superclass.

---

## Testing and Measurement

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Data access changes MUST be validated against a measurement, not against intuition: compare relative gain, and confirm it on production-like data and load.
2. Batch size, fetch size, pool size, and cache size MUST be chosen by measurement for the target application.
3. Bulk versus batch timing MUST be measured on the target database before choosing a strategy.
4. Statement counts SHOULD be asserted in development tests, so N+1 problems are caught early.
5. Execution plans SHOULD be checked with the vendor's explain tooling when a statement's performance is validated.
6. Pool usage (connection requests, connections, acquisition time, lease time) SHOULD be monitored with percentile metrics.

---

## Code Review Checklist

### Rules (MUST unless marked SHOULD or MUST NOT)
1. Every new or changed data access path has its SQL reviewed against the database engine it runs on.
2. Transactions are short, declared at the service layer, and never span web requests or user think time.
3. Connections come from a pooled DataSource, are sized from measurement, and are released at transaction end.
4. Dynamic SQL is parameterized, and statements are reused so plans and caches work.
5. Batching, fetch size, row limits, and projections are set deliberately and measured.
6. Isolation level is an explicit choice per transaction, verified against the vendor's phenomena table, and read-modify-write flows have a version or lock.
7. Associations follow the child-owns-the-foreign-key rule; collections are bounded; cascades and orphan removal are as narrow as the lifecycle allows.
8. Identifier strategy is chosen with batching and concurrency in mind.
9. Native queries run after an explicit flush where pending entity changes matter.
10. Schema changes come with migrations and matching mappings in the same change.
