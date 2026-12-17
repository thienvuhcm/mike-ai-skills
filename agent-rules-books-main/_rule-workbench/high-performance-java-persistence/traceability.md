# OBEY High-Performance Java Persistence by Vlad Mihalcea

Canonical full source: [full.md](full.md)

## Compression decisions

- Source: `full.md` is a copy of the canonical `high-performance-java-persistence/high-performance-java-persistence.md`, not a symlink. Symlinks are unreliable on Windows checkouts (the existing `full.md` files in this workbench are 50-byte symlink stubs). Keep the two files identical; if the canonical file changes, re-copy it and re-check the line ranges below.
- Source material: the three reviewed fragments in the scratchpad (`frag-a.md` Ch1-6, `frag-b.md` Ch7-8, `frag-c.md` Ch9-12), checked against `full_text.txt` by grep. Each full-file section keeps its chapter reference in the source list below (`ChN lines X-Y` refers to the book text line numbers used by the fragments).
- Supervisor corrections applied:
  1. `JPA Specification and Hibernate Features` rules 1-2 were rewritten. Database-specific and Hibernate-native features SHOULD be used when they improve efficiency; the fear of portability is overblown because performance problems are far more common than provider or database migrations. Layering and per-database specialization are the SHOULD-level portability strategies, not restriction to the lowest common denominator (book text lines 4322-4340). The MUST on Hibernate isolation became SHOULD.
  2. `Pessimistic Locking` rule 3 was softened to: locks are released when the transaction ends, so they SHOULD be taken late and held briefly. Rule 2 (exclusive locks in the last transaction) is kept.
  3. Duplicates merged, both sources cited: IDENTITY vs batching (Ch4 generated keys and Ch10 identity); flush before native query (Ch8 JPA spec and Ch8 write-behind); batching (Ch4 batch statements and Ch8 transparent batching); connection pooling (Ch3 and Ch9 provider rules); logical-transaction concurrency (Ch7 and Ch8 application-level concurrency); routing (Ch2 scaling and Ch7 read-only routing); row limits (Ch6 and Ch11 collection limits); inheritance decision bullets (Ch12 rules merged into the selection section).
  4. Trivia dropped: formatting-only rules (Ch9 statement formatting: apply formatting in the APM tool, and formatting does not change the driver input); Dropwizard product name (the sampling-metrics rule is kept generically); holdability default values (prose-only, not a rule); figure and timing values from Ch12. Vendor rules that change a decision were kept (Oracle, SQL Server, PostgreSQL, MySQL).
- Other decisions:
  - Fragment "Decision rules" and "Thresholds and defaults" sub-headings were folded into the three DDD-style H3 sections. Threshold values are kept as a prose reference paragraph under Rules, so they are not counted as rules.
  - Two synthesized sections were added to the canonical file, because the fragments support them: `Testing and Measurement` (6 rules, each restating a fragment rule) and `Code Review Checklist` (10 items, restating the rules above). They introduce no new obligations and are traced below.
  - `Purpose` binding sentence is kept in the full file; compressed files are attachments and do not carry the policy sentence (same choice as the DDD workbench).
- Rule counting: `full.md` numbered rules are 370, which includes the 16 synthesized Testing and Code Review rules. The fragments contain 403 numbered rules (A 115, B 134, C 154). Of those, about 31 were merged into an existing full rule (duplicates across chapters) and 2 were dropped as formatting trivia, which leaves 370 numbered rules. The DDD-format metric (all list items, per `RELEASE.md`) counts 517 list items in `full.md`, including bullets under Purpose, Primary Directive, and the "does mean" and "does not mean" lists.
- Process: no process bug was found. The `PROCESS.md` rules (section coverage review, trace every retained rule, mini larger than nano, nano stricter) were applied directly; nothing was written back to `PROCESS.md`.

## Mini mapping

Decision rules:

- `M1` Measure transaction response time from the transaction boundary and throughput under concurrency; validate relative gains on production-like load. Source: `Central Thesis` (52-70) rules 1, 5; `Response Time and Throughput` (71-91) rules 1-2, 4-5; `Primary Directive` (18-30); `Testing and Measurement` (995-1006) rules 1-2.
- `M2` Know JDBC, the database engine, and vendor features before relying on an ORM; use effective vendor features when they improve efficiency; get portability through layering or per-database specialization. Source: `Central Thesis` (52-70) rules 2-4; `JPA Specification and Hibernate Features` (722-736) rules 1-2 (corrected per supervisor review); `What High-Performance Java Persistence Means in This Repository` (31-51).
- `M3` Keep transactions short and connections held for the minimum time: no application computation or I/O in an open transaction, no transaction across think time or unrelated work, split long ETL work. Source: `Response Time and Throughput` (71-91) rules 3 and required behavior; `Database Connection Acquisition and Pooling` (115-139) rules 8-9; `Connection Provider and Release Configuration` (161-183) rule 8; `Atomicity, Rollback, and Transaction Boundaries` (514-537) rule 7; `Application-Level (Logical) Transactions` (679-695) rule 2.
- `M4` Get connections from a mature pooled DataSource (never DriverManager); bound the pool; set its maximum explicitly; queue overflow with a bounded wait; size from Little's Law plus spike percentiles, not averages; monitor acquisition and lease time. Source: `Database Connection Acquisition and Pooling` (115-139) rules 1-7, required behavior; `Connection Pool Sizing` (140-160) rules 1-9; `Connection Provider and Release Configuration` (161-183) rules 1-7 (pool configuration, DriverManager ban); `Pooling` anti-patterns.
- `M5` Scale in order: tune the data layer, scale nodes, add replicas; read-only work to replicas, read-write only to the primary; shard last, one shard per transaction, no cross-shard joins or locks. Source: `Scaling Up and Scaling Out` (92-114) rules 1-9 and anti-patterns.
- `M6` Batch DML through PreparedStatement with bind parameters, one statement shape per batch; bounded batches flushed at intervals; size by measurement (start 10 to 30); verify driver batching (Oracle ignores Statement batching; MySQL needs rewriteBatchedStatements, with its prepared-statement trade-off); bulk UPDATE/DELETE only when every row gets the same change, batches when rows differ or versioning is needed. Source: `Batch Statements` (313-334) rules 1-8 (ChN Ch4 lines 1203-1280; Ch8 transparent batching lines 4509-4516 merged into rule 8); `Batch Size and Batching PreparedStatements` (335-352) rules 1-8 (Ch4 lines 1281-1361); `Bulk Operations and Long Batch Transactions` (353-370) rules 1-5 (Ch4 lines 1362-1401).
- `M7` Avoid IDENTITY for batched inserts (one round trip per insert); use sequences with a pooled or pooled-lo optimizer; TABLE generator only when neither sequences nor identity exist, outside the business transaction and never under high contention; verify driver support for batch-generated keys; primary keys are unique and not null, and numeric surrogate keys SHOULD be preferred over natural or compound keys. Source: `Identifier Strategy: Natural and Surrogate Keys` (276-291) rules 1-6 (Ch10 lines 5840-5896); `Identifier Generation, Sequences and Batching` (292-312) rules 1-9 (Ch10 lines 6048-6578; merged with Ch4 generated-key rule 5, lines 1402-1527, and sequence rules); `Retrieving Auto-Generated Keys with Batches` (371-386) rules 1-4 (Ch4 lines 1402-1527).
- `M8` Reuse statement text with PreparedStatement and bind parameters; never concatenate values (plan cache and SQL injection); check bind-sensitive plans on skewed data; inspect plans with vendor explain tooling; enable client-side statement caching for OLTP and size it to distinct statements per connection. Source: `Server-Side Statement Caching` (387-404) rules 1-8 (Ch5 lines 1615-1870); `Vendor-Specific Plan Caching and Hard Parsing` (405-424) rules 1-7 (Ch5 lines 1873-2050); `Client-Side Statement Caching` (425-443) rules 1, 7, 8 (Ch5 lines 2051-2204); `SQL Injection Prevention` (759-766) rules 1-2 (Ch8 lines 4451-4460).
- `M9` Fetch only what the use case needs: projections or DTOs for read-only paths; SQL-level row limits (LIMIT, FETCH, TOP, ROWNUM); explicit fetch size; pagination for UIs; never one row per round trip; never assume MySQL streams by default. Source: `ResultSet Fetch Size` (462-480) rules 1-7 (Ch6 lines 2390-2470); `ResultSet Row Limiting` (481-500) rules 1-3, 7 (Ch6 lines 2470-2633); `ResultSet Projection Size` (501-513) rules 1-3 (Ch6 lines 2634-2678); `Fetching Strategy per Use Case` (792-808) rules 1-5, 7 (Ch8 lines 4545-4666); JPA spec rule 5 (EAGER join) is covered here.
- `M10` Enforce integrity in the database: schema constraints, database-enforced invariants across concurrent requests, whole-transaction rollback on any constraint failure, MySQL strict mode; synchronous commit by default and asynchronous durability only with explicit data-loss tolerance and a measured bottleneck. Source: `Atomicity, Rollback, and Transaction Boundaries` (514-537) rules 1-6 (Ch7 lines 2679-2803, 3774-3872); `Consistency and Constraints` (538-552) rules 1-5 (Ch7 lines 2804-2865); `Durability` (553-565) rules 1-4 (Ch7 lines 3585-3661).
- `M11` Choose isolation per transaction type and verify it against the vendor phenomena table, not the SQL standard table. Read Committed allows lost updates. Oracle has no Repeatable Read; Oracle and PostgreSQL Serializable can permit write skew without explicit locking; never decide from uncommitted data. Serializable is the reference for correctness. Source: `Isolation Phenomena and Lost Updates` (597-618) rules 1-7 (Ch7 lines 3124-3326); `Isolation Levels and Vendor Behaviour` (619-641) rules 1-13 (Ch7 lines 3329-3583); `Two-Phase Locking and Lock Hierarchy` (566-583) rule 1 (Ch7 lines 2884-2999); `Multi-Version Concurrency Control` (584-596) rules 1, 3-4 (Ch7 lines 3002-3123).
- `M12` Read-modify-write needs a numeric version column with a version-filtered UPDATE and a zero-row conflict check, or a pessimistic lock; pessimistic locks are taken late and held briefly, with timeout or skip-locked; acquire locks in a consistent order and retry deadlock aborts; across user think time use a logical transaction with its own version check. Source: `Optimistic Version-Based Locking` (706-721) rules 1-5 (Ch7 lines 4134-4193); `Pessimistic Locking` (696-705) rules 1-4 (Ch7 lines 4114-4132; rule 3 softened per supervisor correction 2; Ch8 lines 4518-4542 rules 4-5 merged); `Application-Level (Logical) Transactions` (679-695) rules 1-4 (Ch7 lines 4068-4112; Ch8 lines 4518-4542 rules 1, 4); `Two-Phase Locking and Lock Hierarchy` (566-583) rules 3-4 (Ch7 lines 2884-2999; lock order and deadlock retry).
- `M13` Declare transaction boundaries at the service layer and let data access join them; in Spring, `@Transactional` with REQUIRED by default, `rollbackFor` for checked exceptions, `readOnly = true` for read services; REQUIRES_NEW, NESTED, MANDATORY only with a matching business intent; JTA and two-phase commit only across several resources; decide read-only routing before acquiring a connection; a read-only flag is not a write guard. Source: `Transaction Propagation and Declarative Transactions` (659-678) rules 1-10 (Ch7 lines 3905-4019, 3915-3960); `Read-Only Transactions and Routing` (642-658) rules 1-7 (Ch7 lines 3662-3773; Ch2 rules 3-4 in `Scaling Up and Scaling Out` merged here for routing).
- `M14` The persistence context is one logical transaction's first-level cache: never share it; merge detached changes explicitly; change managed entities through the entity so dirty checking issues the update; flush before any JPQL or native query that depends on pending changes; second-level cache only after measurement and only with distributed consistency; schema changes come through versioned migrations in the same change as their mappings. Source: `Persistence Context and Dirty Checking` (767-779) rules 1-4 (Ch8 lines 4413-4449); `Write-Behind and Flush Ordering` (780-791) rules 1-3 (Ch8 lines 4490-4507; flush rule merged with JPA spec rule 4, Ch8 lines 4269-4320); `Second-Level Cache` (809-821) rules 1-4 (Ch8 lines 4668-4689); `Schema Ownership` (737-748) rules 1-3 (Ch8 lines 4346-4411).
- `M15` Associations: the child owns the foreign key through `@ManyToOne`; bidirectional `@OneToMany` uses `mappedBy` and synchronized helpers; unidirectional `@OneToMany` with `@JoinColumn` over the junction-table form; keep collections bounded and never map them only because JPA supports them; no CascadeType.ALL or orphan removal on `@ManyToMany`; junction entity for frequently changing, ordered, or extra-column many-to-many. Source: `Entities and Relationships: Foundations` (829-843) rules 1-5 (Ch11 lines 6579-6687); `@ManyToOne` (844-856) rules 1-4 (Ch11 lines 6690-6746); `@OneToMany: Bidirectional, Unidirectional and @JoinColumn` (857-877) rules 1-10 (Ch11 lines 6755-6944, 6945-7008); `@ManyToMany and Junction Entities` (907-926) rules 1-10 (Ch11 lines 7304-7616).
- `M16` Inheritance only to vary behavior; SINGLE_TABLE for few subclasses; JOINED for many subclasses without polymorphic loads; `@MappedSuperclass` when no polymorphism; never IDENTITY with TABLE_PER_CLASS. Types: embeddables carry no identifier; primitives only for non-null columns; wrappers for nullable; UUIDs native or BINARY(16) with `uuid2`; specialized database types through immutable custom types. Source: `Inheritance Strategy Selection` (927-939) rules 1-7 (Ch12 lines 7617-7633, 8354-8376); `Single Table Inheritance` (940-953) rules 1-5 (Ch12 lines 7757-7911); `Joined Table Inheritance` (954-966) rules 1-4 (Ch12 lines 7912-8052); `Table-Per-Class Inheritance` (967-980) rules 1-4 (Ch12 lines 8055-8216); `@MappedSuperclass` (981-994) rules 1-4 (Ch12 lines 8218-8352); `Persistence Identity: Entities, Embeddables and Types` (225-244) rules 2, 6-7 (Ch10 lines 5391-5575); `Basic`/`Numeric`/UUID (245-259) rule 4 (Ch10 lines 5560-5575, 5897-6030); `Custom Database Types` (260-275) rules 2-3 (Ch10 lines 5592-5790).

Trigger rules:

- `M17` A read-modify-write or hot-row change triggers a version-column or explicit-lock review before the change. Source: `Isolation Phenomena and Lost Updates` (597-618) rules 4, 7; `Optimistic Version-Based Locking` (706-721); `Pessimistic Locking` (696-705); Concurrency rules in `Application-Level (Logical) Transactions` (679-695).
- `M18` Any change to an entity mapping, association, collection, or fetch plan triggers review of the generated SQL and a statement-count assertion in a test. Source: `Statement Logging, Metrics and SQL Review` (201-224) rules 1-2, 5 (Ch9 lines 5179-5226, 5284-5390); `Fetching Strategy per Use Case` (792-808) rules 1-2; `Persistence Summary` (822-828) rule 1 (Ch8 lines 4691-4706); `Testing and Measurement` (995-1006) rule 4.
- `M19` A schema change triggers a versioned migration, mapping congruence, and manual review of native SQL that is not regenerated. Source: `Schema Ownership` (737-748) rules 1-2; `Generated DML and Native Queries` (749-758) rules 1-4 (Ch8 lines 4462-4487).
- `M20` Batched inserts of IDENTITY-mapped entities trigger a sequence change or an explicit round-trip budget. Source: `Identifier Generation, Sequences and Batching` (292-312) rules 1-3 (Ch10 lines 6048-6107, Ch4 lines 1402-1527 rule 5).
- `M21` Pool saturation, acquisition timeouts, or long ETL transactions trigger bounded queuing, a split into smaller transactions, and percentile monitoring. Source: `Database Connection Acquisition and Pooling` (115-139) rules 6, 9; `Connection Pool Sizing` (140-160) rules 4-8.
- `M22` A vendor-specific isolation, plan-cache, statement-cache, or generated-key behavior triggers a check of that vendor's table and the driver version before choosing. Source: `Isolation Levels and Vendor Behaviour` (619-641) rules 6-13 (Ch7 lines 3371-3583); `Vendor-Specific Plan Caching and Hard Parsing` (405-424) rules 1-7; `Client-Side Statement Caching` (425-443) rule 8; `Retrieving Auto-Generated Keys with Batches` (371-386) rules 1-3.
- `M23` Read replicas or a routing change triggers a check of replication lag and which transactions may run on a replica. Source: `Scaling Up and Scaling Out` (92-114) rules 3-5; `Read-Only Transactions and Routing` (642-658) rules 5-7.

Final checklist:

- The checklist restates `M1`, `M3`, `M8`, `M10`, `M11`, `M12`, `M14`, and `M15` as a final scan rather than introducing new rules. Source: `Code Review Checklist` (1007-1019).

## Nano mapping

Decision rules:

- `N1` Measure transaction response time from the transaction boundary and throughput under concurrency; validate relative gains on production-like load. Source: `Response Time and Throughput` (71-91) rules 1-2; `Testing and Measurement` (995-1006) rule 1.
- `N2` Know JDBC, the database engine, and the SQL the ORM generates; use effective vendor features; get portability through layering. Source: `Central Thesis` (52-70) rules 2-4; `JPA Specification and Hibernate Features` (722-736) rules 1-2 (corrected).
- `N3` Keep transactions short; never span user think time or unrelated work; hold connections for the minimum time. Source: `Response Time and Throughput` (71-91) required behavior; `Application-Level (Logical) Transactions` (679-695) rule 2; `Atomicity, Rollback, and Transaction Boundaries` (514-537) rule 7; `Connection Provider and Release Configuration` (161-183) rule 8.
- `N4` Use a bounded, pooled DataSource sized by measurement and percentiles; never open a connection per transaction. Source: `Database Connection Acquisition and Pooling` (115-139) rules 1, 3, 4; `Connection Pool Sizing` (140-160) rules 1, 3, 5.
- `N5` Batch DML with PreparedStatement and bounded, measured batch sizes; use sequences, not IDENTITY, for batched inserts. Source: `Batch Statements` (313-334) rules 1, 8; `Batch Size and Batching PreparedStatements` (335-352) rules 4-6; `Identifier Generation, Sequences and Batching` (292-312) rules 1, 3.
- `N6` Reuse statement text with bind parameters; never concatenate values into SQL or JPQL. Source: `Server-Side Statement Caching` (387-404) rules 1-3; `SQL Injection Prevention` (759-766) rules 1-2; `Batch Size and Batching PreparedStatements` (335-352) rule 1.
- `N7` Fetch only what the use case needs: projections, SQL-level row limits, explicit fetch size. Source: `ResultSet Projection Size` (501-513) rule 1; `ResultSet Row Limiting` (481-500) rules 3, 7; `ResultSet Fetch Size` (462-480) rule 1; `Fetching Strategy per Use Case` (792-808) rule 4.
- `N8` Enforce integrity in the database and roll back the whole unit on failure; isolation is a per-vendor decision; Read Committed allows lost updates. Source: `Atomicity, Rollback, and Transaction Boundaries` (514-537) rules 1, 4, 6; `Consistency and Constraints` (538-552) rules 2-3; `Isolation Phenomena and Lost Updates` (597-618) rule 7; `Isolation Levels and Vendor Behaviour` (619-641) rules 5-6.
- `N9` Read-modify-write and cross-request edits need a numeric version with a zero-row conflict check, or a briefly held pessimistic lock. Source: `Optimistic Version-Based Locking` (706-721) rules 1-3; `Pessimistic Locking` (696-705) rules 1, 3; `Application-Level (Logical) Transactions` (679-695) rules 1, 4.
- `N10` The child owns the foreign key through `@ManyToOne`; keep collections bounded; no CascadeType.ALL on `@ManyToMany`. Source: `@ManyToOne` (844-856) rules 1-3; `@ManyToMany and Junction Entities` (907-926) rules 1-2; `Entities and Relationships: Foundations` (829-843) rules 1, 5; `@OneToMany` (857-877) rule 6.

Trigger rules:

- `N11` Read-modify-write, hot rows, or cross-request edits trigger a version or lock review. Source: `Isolation Phenomena and Lost Updates` (597-618) rule 7; `Optimistic Version-Based Locking` (706-721); `Pessimistic Locking` (696-705).
- `N12` A mapping, collection, or fetch change triggers a generated-SQL and statement-count review. Source: `Statement Logging, Metrics and SQL Review` (201-224) rules 1, 5 (Ch9 lines 5179-5226, 5284-5390); `Fetching Strategy per Use Case` (792-808) rules 1-2; `@OneToMany` (857-877) rules 2, 6.
- `N13` Native SQL after entity changes triggers an explicit flush; schema changes trigger migration and native SQL review. Source: `Write-Behind and Flush Ordering` (780-791) rule 2; `Generated DML and Native Queries` (749-758) rule 3; `Schema Ownership` (737-748) rule 1.
- `N14` Pool timeouts, saturation, or long ETL transactions trigger bounded queuing and split transactions. Source: `Database Connection Acquisition and Pooling` (115-139) rules 6, 9; `Connection Pool Sizing` (140-160) rules 4-5.

Final checklist:

- The checklist restates `N1`, `N2`, `N3`, `N5`, `N8`, and `N9` as a final scan rather than introducing new rules. Source: `Code Review Checklist` (1007-1019).

## Section coverage review

Every `##` section of `full.md` is assigned below. "Intentionally lost" means the operational effect is not in mini or nano and remains only in `full.md`.

- `Purpose` (3-17): covered by `M1`, `M2`, `N1`; the binding-policy sentence is intentionally lost from compressed files because they are attachments, not the canonical policy.
- `Primary Directive` (18-30): covered by `M1`, `M2`, `M3`, `N1`, `N3`; the list of discouraged optimizations is merged into the trigger and decision rules.
- `What High-Performance Java Persistence Means in This Repository` (31-51): covered by `M3`, `M5`, `M9`, `N3`; the "does mean" list is restated, not added to.
- `Central Thesis` (52-70): covered by `M1`, `M2`, `N2`; benchmark rule 5 is covered by `M1`; portability rule 4 is covered by `M2`.
- `Response Time and Throughput` (71-91): covered by `M1`, `M3`, `N1`, `N3`; single-connection baseline (rule 4) is intentionally lost (capacity-planning detail); covering-index advice (required behavior) is intentionally lost (database tuning beyond persistence code decisions).
- `Scaling Up and Scaling Out` (92-114): covered by `M5`, `M23`; the licence cost rule (1) and synchronous replica rule (5) are intentionally lost (infrastructure decisions outside code review); multi-master rule (6) is intentionally lost (infrastructure).
- `Database Connection Acquisition and Pooling` (115-139): covered by `M4`, `M21`, `N4`, `N14`.
- `Connection Pool Sizing` (140-160): covered by `M4`, `M21`, `N4`, `N14`; the worked example values are kept in full only.
- `Connection Provider and Release Configuration` (161-183): covered by `M3`, `M4`; release-mode rules 9-11 are intentionally lost (JTA-specific; preserved in `full.md`).
- `DataSource Proxy and Statement Logging with Bind Values` (184-200): covered by `M18` (statement-count assertion); proxy selection (datasource-proxy versus P6Spy) is intentionally lost (tooling choice).
- `Statement Logging, Metrics and SQL Review` (201-224): covered by `M14` (review against generated SQL), `M18`, `N12`; metrics rules 6-10 and production SQL-comment rule 12 are intentionally lost (observability detail, preserved in `full.md`).
- `Persistence Identity: Entities, Embeddables and Types` (225-244): covered by `M16`; rules 4-5 (embeddable reuse, only needed columns) are covered by `M9` and `M15`; the nullability and boolean detail is covered by `M16`.
- `UUID Storage and Generation` (245-259): covered by `M16`; sequential UUID and MySQL variable rules are intentionally lost (vendor detail).
- `Custom Database Types` (260-275): covered by `M16`; columnDefinition and operator index rules are intentionally lost (preserved in `full.md`).
- `Identifier Strategy: Natural and Surrogate Keys` (276-291): covered by `M7`.
- `Identifier Generation, Sequences and Batching` (292-312): covered by `M7`, `M20`, `N5`; the optimizer-selection rules are covered by `M7` (pooled and pooled-lo), the hi/lo ban is covered by `M7`.
- `Batch Statements` (313-334): covered by `M6`, `N5`; the MySQL rewrite trade-off is covered by `M6`.
- `Batch Size and Batching PreparedStatements` (335-352): covered by `M6`, `N5`, `N6`.
- `Bulk Operations and Long Batch Transactions` (353-370): covered by `M6` (bulk versus batch); bulk-with-indexed-filter rule (4) is intentionally lost (preserved in `full.md`).
- `Retrieving Auto-Generated Keys with Batches` (371-386): covered by `M7`, `M22`.
- `Server-Side Statement Caching` (387-404): covered by `M8`, `N6`.
- `Vendor-Specific Plan Caching and Hard Parsing` (405-424): covered by `M8`, `M22`.
- `Client-Side Statement Caching` (425-443): covered by `M8`, `M22`; per-driver cache-size numbers are intentionally lost from mini (kept as reference in `full.md`).
- `ResultSet Scrollability, Changeability, and Holdability` (444-461): covered by `M12` (updatable result sets and think time); holdability rules 6-8 are intentionally lost (preserved in `full.md`).
- `ResultSet Fetch Size` (462-480): covered by `M9`, `N7`.
- `ResultSet Row Limiting` (481-500): covered by `M9`, `N7`.
- `ResultSet Projection Size` (501-513): covered by `M9`, `N7`.
- `Atomicity, Rollback, and Transaction Boundaries` (514-537): covered by `M10`, `M3`, `N3`, `N8`.
- `Consistency and Constraints` (538-552): covered by `M10`, `N8`.
- `Durability` (553-565): covered by `M10`.
- `Two-Phase Locking and Lock Hierarchy` (566-583): covered by `M11`, `M12` (lock order and deadlock retry).
- `Multi-Version Concurrency Control` (584-596): covered by `M11`, `M3` (long transactions under MVCC).
- `Isolation Phenomena and Lost Updates` (597-618): covered by `M11`, `M12`, `M17`, `N8`, `N11`.
- `Isolation Levels and Vendor Behaviour` (619-641): covered by `M11`, `M22`, `N8`.
- `Read-Only Transactions and Routing` (642-658): covered by `M13` (read-only routing and write-guard note), `M23`.
- `Transaction Propagation and Declarative Transactions` (659-678): covered by `M13`; distributed-transaction rules are covered by `M13` (JTA only across several resources).
- `Application-Level (Logical) Transactions` (679-695): covered by `M3`, `M12`, `M17`, `N3`, `N9`.
- `Pessimistic Locking` (696-705): covered by `M12`, `N9`, `N11`.
- `Optimistic Version-Based Locking` (706-721): covered by `M12`, `N9`, `N11`.
- `JPA Specification and Hibernate Features` (722-736): covered by `M2` (corrected portability), `M14` (flush before native query), `M9` (EAGER join rule 5), `M6` (provider batching configuration rule 6). Rule 3 (Hibernate-specific features isolated behind the persistence layer) is intentionally lost from mini (covered by `M2` layering).
- `Schema Ownership` (737-748): covered by `M19`, `M14`, `N13`.
- `Generated DML and Native Queries` (749-758): covered by `M19`, `N13`.
- `SQL Injection Prevention` (759-766): covered by `M8`, `N6`.
- `Persistence Context and Dirty Checking` (767-779): covered by `M14`.
- `Write-Behind and Flush Ordering` (780-791): covered by `M14`, `N13`.
- `Fetching Strategy per Use Case` (792-808): covered by `M9`, `M18`, `N7`, `N12`.
- `Second-Level Cache` (809-821): covered by `M14`; the consistency rule is preserved in `M14`.
- `Persistence Summary` (822-828): covered by `M18`.
- `Entities and Relationships: Foundations` (829-843): covered by `M15`, `N10`; the collection-postponement rule is intentionally lost (preserved in `full.md`).
- `@ManyToOne` (844-856): covered by `M15`, `N10`.
- `@OneToMany: Bidirectional, Unidirectional and @JoinColumn` (857-877): covered by `M15`, `N10`, `N12`; the insertable and updatable rule (8) is intentionally lost (mapping detail, preserved in `full.md`).
- `@ElementCollection` (878-889): covered by `M15` (keep collections bounded); element-type restriction and tail-removal rule are intentionally lost (preserved in `full.md`).
- `@OneToOne` (890-906): covered by `M15` (child owns the foreign key); `@MapsId` and secondary-select rules are intentionally lost from mini and nano (situational one-to-one detail, preserved in `full.md`).
- `@ManyToMany and Junction Entities` (907-926): covered by `M15`, `N10`.
- `Inheritance Strategy Selection` (927-939): covered by `M16`.
- `Single Table Inheritance` (940-953): covered by `M16`; nullable subclass-column rule and enforcement options are intentionally lost (preserved in `full.md`).
- `Joined Table Inheritance` (954-966): covered by `M16`; per-insert cost rule is intentionally lost (preserved in `full.md`).
- `Table-Per-Class Inheritance` (967-980): covered by `M16`.
- `@MappedSuperclass` (981-994): covered by `M16`.
- `Testing and Measurement` (995-1006): covered by `M1`, `M18`, `N1`; rules 2-3 are covered by `M4` and `M6`; rule 5 by `M8`; rule 6 by `M4`.
- `Code Review Checklist` (1007-1019): covered by the final checklists of mini and nano.
