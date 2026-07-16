# Database Partitioning

## 1. What Partitioning Is

**Partitioning** divides one logical dataset into smaller physical or logical pieces called partitions.

The application may still query one logical table:

```text
events
```

while the database stores:

```text
events_2026_01
events_2026_02
events_2026_03
```

Partitioning improves manageability, pruning, retention, and sometimes performance. It does not automatically distribute data across independent database servers; that broader form is commonly called sharding.

## 2. The Problem Before Partitioning

As a table grows to billions of rows:

- Queries scan too much data.
- Indexes become very large.
- Deleting old data creates huge transactions.
- Backup and maintenance take longer.
- Index rebuilds affect the entire table.
- Hot and cold data share resources.
- One corruption or maintenance operation has a large scope.

Partitioning lets the database operate on relevant subsets.

## 3. Horizontal vs Vertical Partitioning

### Horizontal partitioning

Divide rows using a key or predicate.

```text
Orders for January
Orders for February
Orders for March
```

Every partition has broadly the same columns.

### Vertical partitioning

Divide columns or related features.

```text
users_core(id, email, status)
user_profiles(user_id, bio, avatar)
```

Benefits:

- Frequently used narrow data remains compact.
- Large/sensitive/optional columns can have a separate lifecycle.

Costs:

- Reads may need joins.
- Atomic updates across splits need transactions.

This document primarily focuses on horizontal table/data partitioning.

## 4. Partitioning vs Sharding

| Concern | Table partitioning | Sharding |
|---|---|---|
| Scope | Often one logical database/cluster | Multiple independently owning database nodes/clusters |
| Client view | Usually one table and query engine | Router/app may need shard awareness |
| Transactions | Often ordinary local transactions | Cross-shard transactions are harder |
| Main goal | Pruning, lifecycle, maintenance | Capacity beyond one database node |
| Rebalancing | Partition attach/move within system | Move ownership across shard nodes |

Some products call distributed partitions shards. Always define the architecture rather than relying on terminology.

## 5. Range Partitioning

Rows are divided by value ranges.

Example by date:

```text
Partition 1: 2026-01-01 <= created_at < 2026-02-01
Partition 2: 2026-02-01 <= created_at < 2026-03-01
```

Advantages:

- Excellent time-range pruning
- Simple retention by dropping old partitions
- Natural for chronological data

Disadvantages:

- Current partition receives all new writes.
- Uneven range sizes
- Out-of-range records need a default/error policy.
- Range movement can be expensive.

## 6. List Partitioning

Rows are divided by discrete values.

```text
Partition EU: countries DE, FR, ES, ...
Partition IN: country IN
Partition US: country US
```

Advantages:

- Clear business/geographic placement
- Separate retention or access policy

Disadvantages:

- Lists change.
- Distribution can be extremely uneven.
- One country/tenant can dominate.

Useful for governance boundaries, but not automatically balanced.

## 7. Hash Partitioning

Apply a hash and map to buckets:

```text
partition = hash(customer_id) mod N
```

Advantages:

- Usually even distribution for high-cardinality keys
- Avoids one current time-range write hotspot

Disadvantages:

- Range queries scatter across partitions.
- Changing `N` can remap many keys without more advanced schemes.
- Related data with different keys may separate.

Hash distribution optimizes balance, often at the cost of locality.

## 8. Composite or Subpartitioning

Combine strategies:

```text
First partition by month
Then hash by tenant within each month
```

Benefits:

- Time pruning and lifecycle
- Better write distribution

Costs:

- More partitions
- More complex routing and operations
- Queries may touch many subpartitions

Use only when one level cannot satisfy both size and load.

## 9. Partition Key Selection

Evaluate:

- Query predicates
- Data distribution
- Traffic distribution
- Growth rate
- Retention boundaries
- Update behavior
- Uniqueness scope
- Transaction locality

Good partition key:

- Appears in common filters
- Provides pruning
- Keeps partition sizes bounded
- Avoids severe hotspots

No key optimizes every query. Secondary views or indexes may support other access paths.

## 10. Partition Pruning

The optimizer skips partitions that cannot match a predicate.

```sql
SELECT COUNT(*)
FROM events
WHERE occurred_at >= TIMESTAMP '2026-07-01 00:00:00'
  AND occurred_at <  TIMESTAMP '2026-08-01 00:00:00';
```

With monthly range partitions, only July is scanned.

Pruning may fail when:

- Predicate does not include the partition key.
- A function hides the key.
- Types are converted unexpectedly.
- Constraints/metadata are missing.
- Query asks for a broad range.

Verify the execution plan.

## 11. Example SQL Partitioning

Conceptual syntax varies by engine:

```sql
CREATE TABLE events (
    event_id    BIGINT NOT NULL,
    tenant_id   BIGINT NOT NULL,
    occurred_at TIMESTAMP NOT NULL,
    payload     JSON
) PARTITION BY RANGE (occurred_at);

CREATE TABLE events_2026_07
PARTITION OF events
FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');
```

Applications query `events`; the database routes and prunes partitions.

Production creation should automate future partitions before their date arrives.

## 12. Default Partition

A default partition catches rows that do not match known partitions.

Advantages:

- Ingestion continues if partition creation is late.

Disadvantages:

- Errors can accumulate invisibly.
- Moving rows later costs work.
- Default partition may become a hotspot.

Monitor it and treat unexpected rows as an operational alert.

## 13. Partition Count

Too few partitions:

- Large maintenance units
- Limited pruning
- Hot partitions

Too many partitions:

- Planning overhead
- More metadata and files
- Slow schema changes
- Connection/catalog pressure
- Many small index structures

Choose partition size and count from data rate, retention, query windows, and engine limits. Daily partitions are not automatically better than monthly partitions.

## 14. Time-Based Partition Lifecycle

For logs/events:

1. Create future partitions.
2. Route incoming rows.
3. Keep recent hot partitions on fast storage.
4. Compress older partitions if supported.
5. Detach/archive cold partitions.
6. Drop expired partitions.

Dropping a partition is much cheaper than deleting billions of rows one by one and updating every index entry.

This is one of partitioning's strongest operational benefits.

## 15. Hot Partition Problem

Time-range partitioning sends every current write to one partition.

Symptoms:

- Lock/latch contention
- One storage range saturates
- Uneven node load in distributed systems

Mitigations:

- Hash subpartition current time bucket
- Increase write batching
- Use append-optimized storage
- Choose smaller/larger buckets based on overhead
- Shard by tenant/device before time

The read-retention benefit of time ranges must be balanced against write concentration.

## 16. Data Skew

Equal key ranges do not mean equal data or traffic.

Example:

```text
Tenant A: 70% of all events
Other tenants: 30%
```

Partitioning by tenant creates one giant partition.

Mitigations:

- Split heavy tenants into buckets.
- Isolate large tenants.
- Use adaptive partition splitting.
- Combine tenant and time.
- Monitor bytes, rows, QPS, and write rate per partition.

## 17. Local and Global Indexes

### Local index

Each partition has its own index.

Advantages:

- Easy partition maintenance
- Index operations affect one partition
- Natural pruning

Disadvantages:

- Global uniqueness can be difficult.
- Queries across partitions scan several indexes.

### Global index

One index covers all partitions.

Advantages:

- Efficient cross-partition lookup
- Can support global uniqueness

Disadvantages:

- Partition attach/drop/move is more complex.
- Index can become a global write hotspot.
- Larger maintenance scope.

Support varies by database.

## 18. Uniqueness Across Partitions

Many systems can enforce uniqueness easily only when the partition key is included.

```sql
UNIQUE (tenant_id, external_id)
```

Global unique email across every partition may require:

- Global index
- Central uniqueness service/table
- Deterministic ownership partition
- Application workflow with conflict repair

Model uniqueness scope from business requirements. Tenant-scoped uniqueness is often sufficient and more scalable.

## 19. Foreign Keys and Partitions

Within one database, partitioned tables may support foreign keys depending on engine/version.

At distributed partition/shard scale:

- Cross-partition validation requires coordination.
- Cascading delete can fan out.
- Parent/child co-location becomes valuable.

Choose partition keys that co-locate related transactional data when possible.

## 20. Partition-Wise Joins and Aggregation

If two tables share compatible partitioning, the database can join corresponding partitions independently and combine results.

```text
orders partitioned by tenant
order_items partitioned by same tenant
```

Benefits:

- Parallel execution
- Less cross-partition data movement

If keys differ, data may need repartitioning/shuffle, which is expensive in distributed engines.

## 21. Partition Maintenance

Operations can target one partition:

- Rebuild index
- Update statistics
- Vacuum/compact
- Backup
- Move storage tier
- Validate constraint
- Detach/archive

Benefits:

- Smaller failure and lock scope
- Easier rolling lifecycle

But automation is essential. Hundreds of manually managed partitions create operational risk.

## 22. Updating the Partition Key

Changing a partition key often means moving a row between partitions:

```text
Delete from old partition
Insert into new partition
```

This is more expensive and can conflict with references or concurrent reads.

Choose partition keys that are stable. Status is often a poor primary partition key because records move frequently.

## 23. Repartitioning

Growth can make the original strategy insufficient.

Repartitioning requires:

1. Define new partitions/key.
2. Copy historical data.
3. Capture concurrent changes.
4. Validate counts/checksums.
5. Shift reads/writes.
6. Retire old layout.

This resembles a large online migration. Design keys carefully, but still expect future change.

## 24. Partitioning for Multi-Tenancy

Options:

- Partition by tenant
- Hash tenants into buckets
- Dedicated partition/database for large tenants
- Hybrid shared and isolated tiers

Trade-offs:

- Tenant partitioning improves deletion and isolation.
- Small tenants create too many tiny partitions.
- Large tenants create hotspots.
- Hash buckets balance but complicate tenant export/deletion.

Hybrid placement is common when tenant sizes vary greatly.

## 25. Partitioning in NoSQL

Distributed NoSQL systems partition data by a primary/partition key across nodes.

Common behavior:

- Hash key determines token/range.
- Partition replicas live on several nodes.
- Sort/clustering key orders records within a partition.
- Queries without partition key scatter or are rejected.

In this context partitioning may already be distributed and close to sharding. Understand node ownership, replication, and rebalancing semantics.

## 26. Partitioning and Parallelism

Independent partitions can be scanned or processed concurrently.

Benefits:

- Higher analytics throughput
- Parallel maintenance

Costs:

- Too much parallelism saturates disk/network.
- Final aggregation may bottleneck.
- Small partitions create scheduling overhead.

Parallelism improves throughput, not necessarily single-query latency under a saturated system.

## 27. Retention and Archive

Time partitions support data lifecycle:

```text
Hot: last 7 days on fast database storage
Warm: 8-90 days compressed/read-only
Cold: older data in object storage/archive
```

Cross-tier queries require:

- Separate query engine or federation
- Asynchronous restore
- Explicit product latency expectations

Do not promise normal OLTP query latency for archived data.

## 28. Backup and Restore by Partition

Partition-level backup/restore can reduce scope, but consistency across partitions matters for business snapshots.

Use transaction logs or coordinated snapshots to restore a consistent point when cross-partition relationships exist.

A missing partition or local index can make the logical table incomplete even if others restore successfully.

## 29. Monitoring

- Rows and bytes per partition
- Read/write QPS per partition
- Pruning effectiveness
- Queries touching many partitions
- Current/default partition errors
- Partition creation failures
- Index size per partition
- Maintenance duration
- Skew and hot partition metrics
- Archive/drop status
- Planner time and metadata count

Measure traffic as well as storage. A small partition can be the hottest.

## 30. Real-World Example: Audit Events

Requirements:

- 20,000 events per second
- Query by tenant and time range
- Keep 90 days online
- Archive seven years

Possible design:

```text
Partition by month
Subpartition/hash by tenant bucket if current write volume demands it
Index each partition on (tenant_id, occurred_at, event_id)
```

Lifecycle:

- Future partitions created automatically.
- Old online partitions become read-only/compressed.
- Export to object storage with validation.
- Drop online partition after archive confirmation and retention policy.

Amazon RDS partitioned tables plus S3 archive is one implementation example; the model is database and cloud neutral.

## 31. Advantages

- Partition pruning
- Faster time-based retention/deletion
- Smaller maintenance units
- Storage-tier separation
- Parallel operations
- Isolation of hot/cold data
- Potentially smaller per-partition indexes
- Foundation for distributed scale

## 32. Disadvantages and New Problems

- Partition-key and boundary design
- Hot and skewed partitions
- More metadata and automation
- Cross-partition query cost
- Global uniqueness/index difficulty
- Key updates move rows
- Repartitioning is expensive
- Too many partitions hurt planning and maintenance
- Partitioning may not increase one-node capacity

## 33. When to Partition

Use when:

- Tables are very large.
- Queries commonly filter by a partition key such as time.
- Retention/drop is expensive.
- Maintenance needs smaller scopes.
- Hot and cold data need different storage.
- A distributed system requires key ownership.

Avoid premature partitioning when:

- Tables are small.
- Queries rarely include the key.
- Automation is not ready.
- Index/query optimization solves the issue.
- Added metadata exceeds benefit.

## 34. Design Guidelines

- Choose key from access, lifecycle, distribution, and stability.
- Bound partition size and count.
- Automate creation before traffic arrives.
- Monitor and empty the default partition.
- Include partition key in common filters.
- Validate pruning through query plans.
- Decide local vs global index needs.
- Define uniqueness scope.
- Co-locate related transaction data where possible.
- Plan archive and restore, not only deletion.
- Test repartitioning and large-partition maintenance.
- Track QPS skew as well as data skew.

## 35. Common Misconceptions

### "Partitioning and sharding are always identical"

Partitioning can occur inside one database; sharding commonly distributes ownership across independent database nodes.

### "More partitions always improve performance"

Too many increase planning, metadata, and maintenance overhead.

### "Time partitioning balances writes"

It concentrates current writes in the newest partition unless subpartitioned/distributed.

### "Partitioning removes the need for indexes"

Pruning chooses partitions; indexes locate rows within selected partitions.

### "Dropping old rows and dropping a partition are equivalent"

Row deletion logs and updates each row/index; partition drop/detach is a metadata-oriented bulk lifecycle operation.

### "Hash partitioning supports range queries well"

It distributes keys but usually scatters ranges across partitions.

## 36. Interview-Ready Summary

Partitioning divides one logical dataset into smaller pieces by range, list, hash, or a combination. It solves large-table pruning, retention, maintenance, and lifecycle problems and can become the basis for distributed placement. Range partitions preserve locality but can create current-range hotspots; hash partitions distribute load but scatter ranges. Correct design considers partition key stability, size/count, pruning, local/global indexes, uniqueness, skew, automation, and repartitioning. Partitioning inside one database is not automatically sharding across servers.

## 37. Popular Interview Questions

### 1. What is database partitioning?

Expected answer: Dividing one logical dataset into smaller physical/logical pieces selected by a partitioning rule.

### 2. Horizontal vs vertical partitioning?

Expected answer: Horizontal divides rows; vertical divides columns/features, often separating frequently used data from large or optional fields.

### 3. Partitioning vs sharding?

Expected answer: Partitioning may remain inside one database and targets pruning/lifecycle; sharding distributes ownership across database nodes for capacity.

### 4. Range vs hash partitioning?

Expected answer: Range preserves ordered locality and pruning but can hotspot; hash balances keys but scatters range queries and complicates resizing.

### 5. What is partition pruning?

Expected answer: Optimizer excludes partitions whose constraints cannot satisfy the query predicate, reducing scanned data.

### 6. How do you choose a partition key?

Expected answer: From common filters, data/traffic distribution, retention, transaction locality, stability, partition size, and uniqueness.

### 7. What is a hot partition?

Expected answer: One partition receives disproportionate reads/writes, limiting throughput despite idle capacity elsewhere.

### 8. Why is time-based partitioning useful?

Expected answer: Time pruning, bounded indexes, easy drop/archive, compression, and hot/warm/cold lifecycle.

### 9. Why can time partitioning be a write hotspot?

Expected answer: All current inserts target the latest range. Hash subpartitioning or another leading distribution key may be needed.

### 10. Local vs global index?

Expected answer: Local index belongs to each partition and simplifies maintenance; global index spans partitions and supports global lookup/uniqueness but complicates moves/drop and can hotspot.

### 11. How do you enforce uniqueness across partitions?

Expected answer: Include partition key in unique constraint, use a supported global index, or coordinate through a central/deterministic uniqueness owner.

### 12. What is the danger of too many partitions?

Expected answer: Planning/catalog overhead, many small files/indexes, slower schema changes, and complex automation.

### 13. How do you repartition a live table?

Expected answer: Create new layout, bulk copy, capture concurrent changes, validate, dual-read/write or cut over, then retire old partitions.

### 14. Does partitioning replace indexing?

Expected answer: No. Pruning narrows partitions; indexes narrow rows within them.

### 15. How would you partition high-volume logs?

Expected answer: Usually time buckets for pruning/retention, possibly combined with tenant/device hash buckets to control current-write hotspots and partition size.
