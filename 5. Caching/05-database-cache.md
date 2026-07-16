# Database Cache

## 1. What Database Caching Means

Databases use several internal caches to reduce disk I/O and repeated planning/computation.

The most important is usually the **buffer pool/page cache**, which stores recently used database pages in memory.

Other database-related caches include:

- Operating-system filesystem/page cache
- Execution-plan cache or prepared-statement plan reuse
- Metadata/catalog cache
- Query/result cache in products that support it
- Index pages in the buffer pool
- Materialized views or summary tables, conceptually precomputed read structures

These mechanisms differ from an application/distributed cache because the database engine owns their correctness and invalidation.

## 2. The Problem Before Memory Caching

Storage access is much slower than RAM. Without a buffer pool, repeated reads would fetch the same table/index pages from disk.

```mermaid
flowchart LR
    Q["SQL query"] --> BP{"Database buffer pool"}
    BP -->|"Page hit"| M["Read page from memory"]
    BP -->|"Page miss"| D[("Storage")]
    D --> BP
```

The buffer pool keeps the active working set in memory and converts many storage reads into memory reads.

## 3. Database Page

Databases organize tables and indexes into fixed-size pages/blocks.

A query may need:

- Index root/intermediate/leaf pages
- Table/heap pages containing rows
- Visibility/transaction metadata pages
- Temporary/sort pages

The cache normally stores pages, not application objects such as `Product` JSON.

## 4. Buffer Pool Hit

On a page hit:

- Database locates page in memory.
- It still evaluates transaction visibility.
- It may still scan rows, compare predicates, join, sort, or aggregate.

A buffer hit avoids storage I/O, but does not make a poor query free.

## 5. Buffer Pool Miss

On a miss:

1. Database chooses a free/victim buffer.
2. Dirty victim may need flushing.
3. Required page is read from storage.
4. Page is placed in buffer pool.
5. Query continues.

Random misses can dominate latency, especially when working set is larger than available memory.

## 6. Clean and Dirty Pages

- **Clean page:** matches durable storage; can be evicted without writing.
- **Dirty page:** modified in memory; changes must eventually be written.

Transactions usually write a durable log before dirty data pages are flushed according to write-ahead logging rules.

Commit durability does not require every modified table page to be written immediately if the log can recover it.

## 7. Buffer Replacement

Databases use approximations/variants of LRU, clock sweep, usage counters, or specialized policies.

Goals:

- Keep frequently reused pages.
- Avoid one large scan evicting the entire hot working set.
- Balance table, index, and temporary activity.
- Write dirty pages smoothly.

The exact policy is database-specific. Application engineers should understand behavior without assuming pure textbook LRU.

## 8. Working Set

The working set is the data and index pages frequently needed during a time window.

If it fits in memory:

- High page-hit rate
- Stable low read I/O
- Better latency

If it does not:

- Constant page churn
- High random I/O
- Unstable tail latency
- Larger instances may help, but query/index/data-lifecycle fixes may be better

Estimate working set, not only total database size. A 5 TB database can perform well with a much smaller hot set.

## 9. Indexes and Cache Efficiency

Indexes reduce pages visited for selective queries.

Example:

```text
without index: scan 1,000,000 row pages
with index: read a few index pages + matching data pages
```

Frequently used upper B-tree levels often remain cached.

However:

- Too many indexes consume buffer memory.
- Writes dirty more index pages.
- Random lookups may touch many table pages.
- Covering indexes can reduce table-page access at storage/write cost.

## 10. OS Page Cache Versus Database Buffer Pool

Some databases manage their own buffer pool while the OS also caches files. Others rely more heavily on OS page cache.

Double caching can hold the same data twice, but OS caching may still assist filesystem behavior.

Use engine-specific guidance for memory allocation. Do not allocate all RAM to database buffer pool without leaving memory for:

- OS/kernel
- Connections and per-query memory
- Sort/hash operations
- Background workers
- Replication and maintenance

## 11. Query Plan Cache

Parsing and optimizing SQL costs CPU. Databases may reuse prepared/compiled plans.

Benefits:

- Lower planning overhead
- Better throughput for repeated statements
- Reduced SQL parsing

New problems:

- One generic plan may be poor for different parameter values.
- Schema/statistics changes require invalidation/replanning.
- Ad hoc literal SQL creates many unique plan entries.
- Plan cache can consume memory.

Parameterize queries appropriately, but monitor parameter-sensitive plan behavior.

## 12. Prepared Statements

Prepared statements separate SQL shape from values:

```sql
SELECT id, name
FROM products
WHERE category_id = ? AND active = ?;
```

They improve safety and can enable plan reuse. They are not an application result cache; the query still executes and reads current data.

Connection pooling/proxies can affect session-scoped prepared statements, so use driver/database-compatible configuration.

## 13. Query Result Cache

A result cache stores the output of a query.

Conceptual key:

```text
normalized SQL + parameters + relevant session/schema context
```

Benefits:

- Avoids executing repeated identical query.

Challenges:

- Any underlying data change may invalidate many results.
- High query variation creates low hit rate.
- Large results consume memory.
- Transaction/session semantics complicate correctness.

Many systems prefer application/distributed caches or materialized views where ownership and invalidation are explicit.

## 14. Materialized Views

A materialized view stores a precomputed query result in the database.

Example:

```text
daily_sales_by_store
```

It is closer to a managed derived table than a transparent cache.

Benefits:

- Complex aggregation reads become cheap.
- Database manages schema/query access.

Costs:

- Refresh latency and write/maintenance cost
- Storage duplication
- Potential staleness

Use when repeated expensive query structure is predictable.

## 15. Database Cache Versus Redis/Application Cache

| Aspect | Database buffer/plan cache | Distributed/application cache |
|---|---|---|
| Cached unit | Internal pages/plans | Business objects/results |
| Ownership | Database engine | Application/platform |
| Correctness invalidation | Engine-managed | Application-designed |
| Network query | Still reaches database | Hit may bypass database |
| SQL execution | Usually still executes | Often avoided |
| Memory location | Database host/service | App or cache cluster |

Database cache makes the database faster; external cache removes some requests from it.

## 16. Why a High Buffer Hit Rate Is Not Enough

A query can hit memory and still be slow because it:

- Scans millions of cached rows
- Sorts a large result
- Performs expensive join/aggregation
- Waits on locks
- Uses CPU-heavy functions
- Returns too much data
- Queues behind concurrency

Combine cache metrics with query latency, rows examined, CPU, locks, and execution plans.

## 17. Cold Start

After database restart or failover, the buffer pool may be cold.

Effects:

- Increased storage reads
- Higher query latency
- More CPU/queueing
- Application retries may amplify load

Mitigations:

- Fast storage
- Preserve/warm selected pages if database supports it
- Gradually restore traffic
- External caches absorb reads
- Read replicas with warm state
- Avoid aggressive full-database warming

Warming the wrong data can evict useful pages and overload storage.

## 18. Large Scans and Cache Pollution

Analytics scan may read far more pages than buffer capacity, evicting OLTP hot pages.

Mitigations:

- Use read replica/analytics store
- Partition pruning
- Proper indexes
- Workload/resource isolation
- Schedule heavy scans
- Database-specific scan-resistant policies
- Archive cold data

One database cache serving conflicting OLTP and analytics working sets can become unstable.

## 19. Connection and Per-Query Memory

Database memory is not only cache.

If every connection can allocate large sort/hash/work memory:

```text
500 active queries x 64 MB = potentially 32 GB
```

Oversized connection count or work memory can force buffer/cache pressure and swapping/OOM.

Tune buffer pool together with connection pooling and query concurrency.

## 20. Writes and Checkpoint Pressure

Dirty pages must eventually flush.

If flushing is delayed too long:

- Checkpoint creates I/O burst.
- Write latency spikes.
- Recovery time grows.

If too aggressive:

- Storage writes increase.
- Useful dirty pages may be written repeatedly.

Monitor dirty-page ratio, checkpoint duration, flush rate, and storage latency.

## 21. Replicas and Independent Caches

Each database replica has its own buffer pool.

Adding a read replica:

- Adds cache and compute capacity.
- Starts cold or warms from workload.
- May have different hot set.
- May be stale due to replication lag.

Routing one query unpredictably across replicas can reduce locality and hit rate, though load distribution may still help.

## 22. Partitioning and Cache Locality

Partitioning can improve cache efficiency when queries prune cold partitions.

Example:

- Current month's orders are hot.
- Old partitions are rarely read.
- Queries include date predicate.

Only hot partition index/data pages need to remain in memory.

Poor partition pruning can scan many partitions and pollute cache.

## 23. Example: Product Lookup

Query:

```sql
SELECT id, name, price
FROM products
WHERE id = ?;
```

With primary-key index:

- B-tree root/upper pages stay hot.
- Leaf/data pages for popular products stay cached.
- Database still handles every request and transaction visibility.

If request volume is extremely high and short staleness is safe, a distributed product cache can remove repeated database requests entirely.

## 24. Example: Analytics Dashboard

Bad approach:

- Recompute one-year sales aggregation on primary for every dashboard refresh.
- Pages may be cached, but CPU aggregation remains expensive.

Better:

- Materialized summary refreshed incrementally/periodically.
- External result cache with TTL where acceptable.
- Separate analytical store for large scans.
- Dashboard shows data freshness timestamp.

Choose a precomputed data structure, not only more buffer memory.

## 25. Tuning Approach

1. Measure query latency and workload.
2. Identify storage reads versus CPU/lock/queue bottleneck.
3. Examine top queries and execution plans.
4. Verify indexes and partition pruning.
5. Estimate active working set.
6. Review buffer hit/miss and physical I/O.
7. Reserve memory for OS, connections, and work operations.
8. Test under cold and warm conditions.
9. Change one major variable at a time.
10. Observe p95/p99, not only averages.

## 26. Metrics

- Buffer/page hit ratio by table/index if available
- Physical and logical reads
- Cache/buffer occupancy
- Dirty pages and flush/checkpoint rate
- Storage IOPS/latency/queue depth
- Top query latency and rows examined
- CPU and lock wait
- Plan cache hit/replan/size
- Temporary spill to disk
- Working-set growth
- Cold-start recovery curve
- Replica-specific cache and lag

Ratios need volume context. A 99.9% hit rate on one billion reads still means one million physical reads.

## 27. Benefits

- Engine-managed correctness and invalidation
- Converts repeated storage reads to memory
- Keeps hot index/table pages near execution
- Reuses parsing/planning work
- Transparent to applications in normal operation
- Improves all workloads using the database when working set fits

## 28. Costs and New Problems

- Consumes database memory
- Does not remove database request/CPU/lock work
- Cold restart/failover latency
- Large scans pollute hot set
- Plan cache can choose poor generic plans
- Memory competition with connections and query work
- Harder to isolate workloads
- Scaling memory vertically has limits/cost

## 29. Common Misconceptions

### "If data is in buffer cache, query is O(1)"

No. Query may still scan, join, sort, and filter many pages.

### "Database cache replaces indexes"

No. Indexes reduce work; cache only makes visited pages faster.

### "99% hit ratio means database is healthy"

Not without workload volume, query latency, CPU, locks, and I/O context.

### "Prepared statement caches query result"

It typically reuses parsing/plan, not result rows.

### "Adding RAM always fixes performance"

It helps I/O-bound working-set misses, not lock contention, bad queries, or CPU-heavy scans.

### "Read replicas share one cache"

Each replica has independent memory/cache state.

## 30. Design Checklist

- Is bottleneck storage I/O, CPU, locks, or connections?
- What is the hot working set?
- Which table/index pages dominate reads?
- Are indexes reducing pages visited?
- Does analytics pollute OLTP cache?
- What happens after restart/failover?
- Is buffer memory leaving enough headroom?
- Are plan cache and parameter-sensitive queries healthy?
- Would a materialized view avoid computation?
- Would an external cache remove meaningful database work?
- Are replicas independently warm and within lag requirements?
- Are hit ratios interpreted with absolute I/O volume?

## 31. AWS Example Without Product Dependence

Amazon RDS and Aurora database engines maintain their own engine-specific buffer and plan caches. Instance memory, failover behavior, storage architecture, and engine metrics affect warming and hit rate. External ElastiCache can remove selected reads, but database query/index design remains necessary.

## 32. Interview Summary

- Database buffer pool caches table/index pages in memory.
- A hit avoids storage I/O but not query execution, CPU, locks, or network.
- Working-set size matters more than total database size.
- Indexes reduce pages visited; cache makes those visits faster.
- Dirty pages rely on WAL and background/checkpoint flushing.
- Plan cache reuses execution planning, not usually result data.
- Restart/failover creates cold-cache effects.
- External caches bypass some database requests; internal caches optimize requests that still arrive.

## 33. Popular Interview Questions

### 1. What is a database buffer pool?

Expected answer points:

- Memory holding table/index pages.
- Hit avoids storage read.
- Engine manages replacement, dirty pages, and correctness.

### 2. What is a buffer cache hit?

Expected answer points:

- Required page already in memory.
- Query still executes predicates/joins/visibility.
- It is not equivalent to application result-cache hit.

### 3. What is the database working set?

Expected answer points:

- Frequently accessed pages during a time window.
- If it fits in memory, page churn/I/O falls.
- Hot set can be much smaller than total database.

### 4. Database cache versus Redis?

Expected answer points:

- DB caches internal pages/plans and still receives query.
- Redis/application cache stores business values and may bypass DB.
- Application owns external invalidation.

### 5. Why can a query be slow with 100% cache hits?

Expected answer points:

- Large scan, CPU, join/sort, locks, queueing, or huge result.
- Memory hit only removes disk read.

### 6. How do indexes affect buffer cache?

Expected answer points:

- Reduce pages visited and improve locality.
- Index pages consume memory and add write cost.
- Covering index may avoid table pages.

### 7. What happens after database restart?

Expected answer points:

- Buffer pool cold; physical reads and latency rise.
- Warm gradually, use external cache/replica, protect from retry surge.

### 8. What is plan cache?

Expected answer points:

- Reuses parsed/optimized execution plan.
- Reduces planning CPU.
- Parameter sensitivity and stale stats/schema changes can create poor plans/replans.

### 9. Why are large scans harmful to cache?

Expected answer points:

- They can evict hot OLTP pages and create churn.
- Isolate analytics, prune partitions, or use separate store/replica.

### 10. Does a high cache-hit ratio guarantee good performance?

Expected answer points:

- No; inspect absolute I/O, query latency, CPU, locks, rows, and tail latency.

