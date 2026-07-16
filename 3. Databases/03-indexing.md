# Database Indexing

## 1. What an Index Is

A database index is an auxiliary data structure that helps locate rows or documents without scanning the complete dataset.

Book analogy:

- Without an index: inspect every page for a topic.
- With an index: find the topic in an ordered list, then jump to matching pages.

An index stores indexed values plus a way to locate the base record or enough data to answer the query directly.

## 2. The Problem Before Indexing

Suppose an `orders` table contains 100 million rows:

```sql
SELECT *
FROM orders
WHERE customer_id = 42;
```

Without a useful index, the database may inspect all 100 million rows. This causes:

- High latency
- Large disk and memory reads
- CPU consumption
- Cache eviction of useful pages
- Poor concurrency
- Cost that grows with table size

An index on `customer_id` lets the engine navigate to matching entries.

## 3. Index Lookup Flow

```mermaid
flowchart LR
    Q["Query customer_id = 42"] --> I["Index lookup"]
    I --> P1["Matching row pointer/page"]
    I --> P2["Matching row pointer/page"]
    P1 --> T[("Base table")]
    P2 --> T
```

An index can reduce examined records dramatically, but retrieving many scattered base rows may still be expensive.

## 4. B-Tree Index

B-tree family indexes are the common general-purpose ordered indexes in relational databases.

Properties:

- Values maintained in sorted order
- Tree height kept small and balanced
- Efficient equality lookup
- Efficient range lookup
- Supports ordered traversal
- Useful for prefix portions of composite keys

Conceptual structure:

```mermaid
flowchart TD
    R["Root: key ranges"] --> B1["Branch: low range"]
    R --> B2["Branch: high range"]
    B1 --> L1["Leaf entries"]
    B1 --> L2["Leaf entries"]
    B2 --> L3["Leaf entries"]
    B2 --> L4["Leaf entries"]
```

The database follows a small number of pages from root to leaf, often with upper levels cached in memory.

## 5. Hash Index

A hash index maps a hash of a key to entries.

Strength:

- Equality lookup

Weaknesses:

- Does not naturally support ranges
- Does not provide ordered traversal
- Engine support and durability behavior vary

Good conceptual use:

```sql
WHERE session_id = ?
```

Poor fit:

```sql
WHERE created_at BETWEEN ? AND ?
ORDER BY created_at
```

Many database hash-partitioning systems are not the same thing as a local hash index.

## 6. Primary and Secondary Indexes

### Primary index

Supports the primary identifier and commonly enforces uniqueness.

### Secondary index

Indexes a non-primary access path.

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

One table can have many secondary indexes, but every additional index adds write and storage cost.

In distributed NoSQL systems, a global secondary index may be separately partitioned and replicated, making its consistency and capacity behavior significant.

## 7. Clustered vs Nonclustered Index

Terminology varies by database engine.

### Clustered organization

Base rows are physically or logically organized according to the index key. A table can have only one primary physical ordering at a time.

Benefits:

- Range reads fetch nearby rows efficiently.
- Primary-key lookup reaches the row directly.

Costs:

- Random key insertion can cause page splits or fragmentation.
- Secondary indexes may need to store the clustering key.

### Nonclustered/secondary index

Stores keys separately with row locators or primary keys. Lookup may require an additional base-table access.

Do not assume identical behavior across PostgreSQL, MySQL/InnoDB, and SQL Server; inspect engine-specific physical design.

## 8. Composite Indexes

A composite index contains several columns in order:

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (customer_id, status, created_at DESC);
```

It can efficiently support queries beginning with the leading columns:

```sql
WHERE customer_id = ?
```

```sql
WHERE customer_id = ? AND status = ?
ORDER BY created_at DESC
```

It is generally less useful for:

```sql
WHERE status = ?
```

because `customer_id` is the leading ordering dimension.

This is the **leftmost-prefix principle**, with exact optimizer capabilities varying by engine.

## 9. Column Order in Composite Indexes

Choose order based on:

- Equality predicates
- Range predicates
- Sorting/grouping needs
- Selectivity
- Query frequency
- Covering requirements

A common heuristic is equality columns before range/sort columns:

```text
(tenant_id, status, created_at)
```

But there is no universal "most selective first" rule. The best order depends on complete query shapes and engine behavior.

## 10. Covering Index

An index covers a query when it contains all columns needed for filtering and output, allowing the engine to avoid or reduce base-row lookups.

```sql
CREATE INDEX idx_orders_customer_created_cover
ON orders (customer_id, created_at DESC)
INCLUDE (status, total_amount);
```

Syntax varies by engine.

Benefits:

- Fewer random base-table reads
- Lower latency for frequent queries

Costs:

- Larger index
- More write work
- More memory/cache pressure

Do not turn every index into a copy of the table.

## 11. Unique Index

A unique index enforces uniqueness:

```sql
CREATE UNIQUE INDEX uq_users_tenant_email
ON users (tenant_id, normalized_email);
```

It provides both:

- Fast lookup
- Concurrency-safe uniqueness enforcement

An application-only "check then insert" is race-prone. Two requests can both observe absence and insert. The unique constraint/index must decide the winner.

## 12. Partial or Filtered Index

Index only rows matching a condition:

```sql
CREATE INDEX idx_pending_orders_created
ON orders (created_at)
WHERE status = 'PENDING';
```

Benefits:

- Smaller index
- Lower write cost for excluded rows
- Efficient access to a common subset

Requirements:

- The query predicate must align with the index condition.
- Data distribution and condition stability must justify it.

## 13. Functional or Expression Index

Index a computed expression:

```sql
CREATE INDEX idx_users_lower_email
ON users (LOWER(email));
```

Supports:

```sql
WHERE LOWER(email) = LOWER(?)
```

Benefits:

- Fast normalized or computed lookup
- Can enforce normalized uniqueness

Costs:

- Expression is maintained on writes.
- Query must match compatible expression semantics.

## 14. Full-Text/Inverted Index

B-tree indexes are poor for finding documents containing arbitrary words.

An inverted index maps terms to documents:

```text
"database" -> documents 2, 7, 11
"index"    -> documents 1, 2, 9
```

It supports tokenization, relevance, phrase search, stemming, and filters. Full-text search may be built into a database or maintained in a dedicated search engine.

This is covered in [Search Indexes](./19-search-indexes.md).

## 15. Bitmap Index

A bitmap index represents values with bitmaps and can be efficient for analytical combinations of low-cardinality dimensions.

Examples:

- Country
- Subscription tier
- Boolean flags

They are often better suited to read-heavy analytical workloads than high-concurrency transactional updates. Product implementation varies significantly.

## 16. LSM-Tree-Oriented Indexing

Log-Structured Merge (LSM) designs optimize writes by appending to memory and sequential files, then compacting sorted structures in the background.

Conceptual flow:

```text
Write -> memory table + log
Memory flush -> sorted immutable file
Background compaction -> merged sorted files
```

Advantages:

- High sequential write throughput
- Effective for write-heavy distributed stores

Trade-offs:

- Read amplification across levels/tables
- Write amplification during compaction
- Temporary extra disk usage
- Compaction can consume I/O and cause latency spikes

B-tree and LSM designs represent different read/write trade-offs, not simple better/worse choices.

## 17. Selectivity and Cardinality

**Cardinality** is the number of distinct values. **Selectivity** describes how narrowly a predicate filters rows.

Example:

- `user_id` is often highly selective.
- `is_active` may match most rows and be poorly selective.

An index on a low-selectivity column may not help if the database must fetch most table pages anyway. A partial index or composite key can make it useful.

The optimizer may choose a table scan even when an index exists because scanning is cheaper for a large result.

## 18. Index Scan vs Table Scan

### Index access is good when

- Few rows match.
- Required rows are clustered or covered.
- Ordering avoids a separate sort.

### Table scan is good when

- A large fraction of rows is needed.
- The table is small.
- Sequential I/O is cheaper than many random lookups.
- Statistics predict low index benefit.

"The query did not use my index" is not automatically a bug. Inspect row estimates, actual rows, I/O, and timing.

## 19. Query Plan and Statistics

The optimizer estimates:

- Rows matching predicates
- Value distributions
- Join sizes
- I/O and CPU cost

Bad or stale statistics can cause:

- Wrong join order
- Wrong join algorithm
- Table scan instead of index access
- Insufficient or excessive memory allocation

Use plan tools such as `EXPLAIN`, including actual execution data where safe. Compare estimated and actual row counts.

## 20. Why an Index May Not Be Used

- Query returns too many rows.
- Leading composite column is absent.
- A function or implicit type conversion prevents compatible lookup.
- Statistics are stale.
- Table is small.
- Index is not covering and base lookups are expensive.
- Predicate uses an unsupported pattern such as leading wildcard.
- Collation or data type differs.
- Optimizer cost assumptions favor another path.

Do not force an index before understanding the plan; a forced plan can become worse as data changes.

## 21. Index Write Cost

For each indexed insert/update/delete, the database may need to:

- Locate index pages
- Insert or remove entries
- Split pages
- Write log records
- Maintain uniqueness
- Update several secondary structures

Too many indexes cause:

- Slow writes
- Larger transaction logs
- More replication traffic
- Longer backups
- More cache pressure
- Longer migrations and maintenance

Index only valuable access paths.

## 22. Page Splits and Fragmentation

Inserting into a full ordered page can split it. Random insertion keys can scatter writes and reduce locality.

Consequences:

- More I/O
- Extra free space
- Larger index
- Reduced scan locality

Mitigations vary:

- Suitable key design
- Fill-factor tuning
- Rebuild/reorganize when measured
- Engine maintenance

Do not schedule expensive index rebuilds blindly. Many engines manage indexes well, and maintenance itself consumes I/O and locks.

## 23. Indexes and Sorting

An ordered index can satisfy `ORDER BY` without a separate sort when filter and order align.

```sql
CREATE INDEX idx_events_tenant_time
ON events (tenant_id, occurred_at DESC);
```

Supports:

```sql
SELECT *
FROM events
WHERE tenant_id = ?
ORDER BY occurred_at DESC
LIMIT 100;
```

This is especially valuable for cursor pagination and latest-item queries.

## 24. Indexes and Pagination

Large offset pagination still scans/skips many index entries:

```sql
LIMIT 20 OFFSET 1000000
```

Keyset/cursor pagination uses the indexed ordering:

```sql
WHERE (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Use a stable unique tie-breaker so rows with the same timestamp do not move ambiguously between pages.

## 25. Indexes and Joins

For a join:

```sql
SELECT *
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.created_at >= ?;
```

Useful indexes may include:

- `customers(id)` as primary key
- `orders(created_at, customer_id)` or a workload-specific variant
- `orders(customer_id)` for reverse relationship access

Index foreign-key columns when parent updates/deletes or child lookups require it, according to engine and workload.

## 26. Indexes in NoSQL Databases

NoSQL primary indexes often align with partition and sort keys.

A secondary index may be:

- Local to a partition
- Global and separately partitioned
- Synchronously updated
- Asynchronously propagated

Questions to ask:

- Is index read strongly consistent?
- How is index capacity provisioned?
- Can one indexed value become hot?
- What happens when indexing fails?
- Can the index be rebuilt online?
- Does each write fan out to many partitions?

NoSQL secondary indexes are not free query flexibility.

## 27. Online Index Creation

Creating an index on a large live table can:

- Scan the complete table
- Consume I/O and CPU
- Generate logs
- Block or slow writes depending on engine/mode
- Increase replica lag
- Require temporary disk space

Use online/concurrent build features when supported, test at realistic scale, monitor replicas and storage, and have cancellation/retry procedures.

## 28. Duplicate and Redundant Indexes

Examples:

```text
Index A: (customer_id)
Index B: (customer_id, created_at)
```

Index B may cover some uses of A, but not always with the same size or efficiency. Before removing A:

- Review real query usage.
- Check uniqueness and constraints.
- Consider write/read trade-offs.
- Test representative plans.
- Monitor after controlled removal.

## 29. Index Monitoring

Measure:

- Query latency and frequency
- Rows examined vs returned
- Index scans/seeks
- Table scans
- Index size and growth
- Write latency
- Cache hit behavior
- Page splits or compaction
- Build/rebuild duration
- Lock and I/O impact
- Unused-index evidence over a representative period

An index unused this week may support a monthly critical job. Combine telemetry with ownership knowledge.

## 30. Real-World Example: Customer Order History

Requirement:

```text
Show the latest 20 orders for a customer, then paginate backward.
```

Index:

```sql
CREATE INDEX idx_orders_customer_time_id
ON orders (customer_id, created_at DESC, id DESC)
INCLUDE (status, total_amount);
```

Query:

```sql
SELECT id, created_at, status, total_amount
FROM orders
WHERE customer_id = ?
  AND (created_at, id) < (?, ?)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The index aligns with filter, order, cursor, and output. Its cost is extra storage and maintenance on every order write.

## 31. Advantages

- Faster selective lookup
- Efficient range scans
- Supports ordering and grouping
- Enforces uniqueness
- Can avoid base-table access
- Improves join and pagination paths
- Reduces CPU and I/O for common queries

## 32. Disadvantages and New Problems

- Slower writes
- More storage and memory
- Maintenance and build cost
- Fragmentation or compaction work
- Wrong indexes waste resources
- Optimizer statistics can become stale
- Distributed secondary indexes add consistency and hotspot issues
- More indexes increase replication and recovery time

## 33. Design Guidelines

- Start with real high-value query patterns.
- Index filter, join, ordering, and cursor columns in a deliberate sequence.
- Use composite indexes instead of many isolated indexes when query shape supports it.
- Cover only frequent latency-sensitive reads.
- Use unique indexes for concurrency-safe uniqueness.
- Use partial indexes for stable, valuable subsets.
- Inspect actual query plans and row estimates.
- Remove redundant indexes only after representative monitoring.
- Test index creation on production-scale data.
- Include write, storage, cache, and replication cost in the decision.
- Revisit indexes as data distribution changes.

## 34. Common Misconceptions

### "Index every column used in WHERE"

Indexes must match complete query shapes. Too many single-column indexes can still produce poor plans and slow writes.

### "More indexes always improve reads"

They consume cache and can confuse or add little value. Each must justify its total cost.

### "An index guarantees the query will use it"

The optimizer may correctly choose another access path.

### "Composite index column order does not matter"

It determines searchable prefixes, ordering, ranges, and usefulness.

### "Low-cardinality columns should never be indexed"

They can be useful in a partial/composite index or analytical bitmap design. Workload and selectivity matter.

### "Indexes make writes eventually consistent"

Not inherently. Consistency depends on database implementation; many relational indexes update transactionally with base rows.

## 35. Interview-Ready Summary

An index is an auxiliary access structure that trades storage and write work for faster reads. B-tree indexes support equality, ranges, and ordering; hash indexes focus on equality; inverted indexes support text; LSM structures optimize write-heavy workloads through sequential files and compaction. Composite index order, selectivity, covering, uniqueness, partial predicates, and real query plans determine usefulness. Indexing is not free: every index increases write, log, cache, replication, backup, and maintenance cost.

## 36. Popular Interview Questions

### 1. What is a database index?

Expected answer: An auxiliary data structure mapping indexed values to records or containing enough data to answer a query, reducing full scans.

### 2. How does a B-tree index work?

Expected answer: A balanced ordered tree narrows key ranges from root to leaf, supporting logarithmic navigation, equality, ranges, and ordered scans.

### 3. B-tree vs hash index?

Expected answer: B-tree supports equality, range, and ordering; hash focuses on equality and does not naturally support ordered range traversal.

### 4. What is a composite index?

Expected answer: One ordered index over several columns. Its leading-column order determines filters and sorting it can support efficiently.

### 5. Explain the leftmost-prefix rule.

Expected answer: A composite B-tree is naturally ordered first by its leading column, so queries using a contiguous prefix are typically best supported; engine exceptions should not replace sound design.

### 6. What is a covering index?

Expected answer: An index containing every column required by a query, allowing an index-only or reduced base-row lookup plan.

### 7. What is a clustered index?

Expected answer: An organization where base rows follow the index key order or the primary index is the row storage. Exact semantics vary by engine.

### 8. Why do indexes slow writes?

Expected answer: Each mutation must update, log, split/compact, and replicate every affected index in addition to base data.

### 9. Why might the optimizer ignore an index?

Expected answer: Low selectivity, large result, missing leading key, expression/type mismatch, stale statistics, small table, or expensive base lookups.

### 10. What is a partial index?

Expected answer: An index containing only rows satisfying a predicate, reducing size and write cost for valuable subsets.

### 11. How do indexes support ORDER BY?

Expected answer: If filter and ordering match index key order, the engine can traverse entries directly and avoid a separate sort.

### 12. How do you design an index for cursor pagination?

Expected answer: Align filter and sort columns and include a unique tie-breaker, then compare against the last seen ordered tuple.

### 13. What is an LSM tree?

Expected answer: A write-oriented structure buffering changes and flushing immutable sorted files, then compacting them; trades high write throughput for read/write amplification and compaction.

### 14. What is a global secondary index in a distributed database?

Expected answer: A separately partitioned access path by non-primary attributes, with its own capacity, consistency, hotspot, and write-amplification behavior.

### 15. How do you find missing or unused indexes?

Expected answer: Analyze frequent slow queries and actual plans for missing access paths; combine long-window usage telemetry with ownership before removing indexes.
