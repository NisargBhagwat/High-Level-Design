# Scaling in SQL and NoSQL

This document explains how databases scale from a single-server design to read replicas, indexing, partitioning, sharding, and distributed NoSQL architectures.

The main goal is not only to know each technique. The goal is to understand **why each next concept exists**:

```text
Current architecture -> bottleneck appears -> new technique solves it -> new trade-off appears -> next technique
```

Use this document for high level design interviews and real architecture discussions.

---

## Table of Contents

1. [The Core Problem](#1-the-core-problem-why-databases-need-scaling)
2. [Scaling Journey Overview](#2-scaling-journey-overview)
3. [SQL Scaling](#part-1-sql-scaling)
4. [Single SQL Database](#3-level-1-single-sql-database)
5. [Query Optimization and Indexing](#4-level-2-query-optimization-and-indexing)
6. [Vertical Scaling](#5-level-3-vertical-scaling)
7. [Connection Pooling](#6-level-4-connection-pooling)
8. [Caching](#7-level-5-caching)
9. [SQL Read Replicas](#8-level-6-sql-read-replicas)
10. [SQL Partitioning](#9-level-7-sql-partitioning)
11. [Archiving and Data Lifecycle](#10-level-8-archiving-and-data-lifecycle)
12. [SQL Sharding](#11-level-9-sql-sharding)
13. [NoSQL Scaling](#part-2-nosql-scaling)
14. [NoSQL Data Modeling](#14-nosql-data-modeling-comes-before-scaling)
15. [NoSQL Replication](#15-nosql-replication)
16. [NoSQL Partitioning and Sharding](#16-nosql-partitioning-and-sharding)
17. [NoSQL Indexing and Query Tables](#17-nosql-indexing-and-query-tables)
18. [NoSQL Consistency](#18-nosql-consistency-management)
19. [SQL vs NoSQL Scaling Comparison](#part-3-sql-vs-nosql-scaling-comparison)
20. [Optimization Techniques Checklist](#part-4-optimization-techniques-checklist)
21. [Decision Framework](#part-5-decision-framework)
22. [End-to-End Scaling Example](#part-6-end-to-end-scaling-example)
23. [Interview Explanation Template](#part-7-interview-explanation-template)
24. [Final Mental Model](#final-mental-model)

---

## 1. The Core Problem: Why Databases Need Scaling

Every application starts simple:

```mermaid
flowchart LR
    Client["Client"] --> App["Application Server"]
    App --> DB["Single Database Server"]
```

At small scale, one database server is enough. It stores data, serves reads, accepts writes, maintains indexes, runs transactions, and keeps durability guarantees.

This design is simple and correct, but it has natural limits:

- CPU limit: query execution, sorting, joins, aggregation, compression, encryption.
- Memory limit: working set, buffer pool, cache pages, active connections.
- Disk I/O limit: random reads, writes, fsync, compaction, checkpointing.
- Network limit: request and response traffic.
- Connection limit: too many clients opening database connections.
- Storage limit: dataset grows beyond one machine.
- Availability risk: one database machine is a single point of failure.

Scaling starts when one of these resources becomes the bottleneck.

---

## 2. Scaling Journey Overview

The usual evolution looks like this:

```text
1. Single database server
2. Query optimization and indexing
3. Vertical scaling
4. Connection pooling
5. Caching
6. Read replicas
7. Table partitioning
8. Archiving and data lifecycle management
9. Sharding
10. Distributed SQL or NoSQL
11. Multi-region replication
```

Important:

- Do not jump directly to sharding.
- Most systems first need correct indexes, good queries, caching, and read replicas.
- Sharding solves specific problems, but it creates serious operational and application complexity.

---

# Part 1: SQL Scaling

SQL databases include PostgreSQL, MySQL, MariaDB, SQL Server, and Oracle.

SQL is usually chosen for:

- Transactions.
- Strong consistency.
- Relational data.
- Joins.
- Constraints.
- Mature query language.
- Financial correctness.
- Inventory correctness.

SQL scaling is not impossible. It is just more sensitive to data relationships, transactions, joins, and consistency requirements.

---

## 3. Level 1: Single SQL Database

### Architecture

```mermaid
flowchart LR
    Client["Client"] --> App["Application"]
    App --> SQL["Single SQL Database"]
```

### What Works Well

- Simple architecture.
- Strong consistency.
- Easy transactions.
- Joins are easy.
- Backup and restore are straightforward.
- Application logic is simpler.
- Debugging is easier.

### Example Data Model

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    status TEXT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT now()
);
```

### The First Problems

As traffic grows, common issues appear:

1. Slow queries.
2. Full table scans.
3. Too many rows scanned for each request.
4. Too many database connections.
5. Expensive joins.
6. Lock contention.
7. High CPU.
8. High disk I/O.
9. Large tables becoming harder to maintain.

The first solution is usually not replicas or sharding. The first solution is **query optimization and indexing**.

---

## 4. Level 2: Query Optimization and Indexing

### Problem in Previous Level

The single SQL database is slow because queries scan too much data.

Example bad query:

```sql
SELECT *
FROM orders
WHERE user_id = 123
ORDER BY created_at DESC
LIMIT 20;
```

If `orders` has millions of rows and no useful index, the database may scan many rows, sort them, and then return 20.

### Solution: Add Indexes

```sql
CREATE INDEX idx_orders_user_created_at
ON orders(user_id, created_at DESC);
```

Now the database can directly find recent orders for a user.

### What an Index Really Does

An index is a separate data structure that helps the database find rows faster without scanning the full table.

Most SQL databases use B-tree indexes for common queries.

```text
Without index:
Scan all rows -> filter -> sort -> return result

With index:
Navigate index -> find matching row pointers -> fetch rows
```

### Index Types

| Index Type | Use Case |
|---|---|
| Primary key index | Fast lookup by primary key |
| Unique index | Enforce uniqueness and speed lookup |
| Composite index | Queries filtering by multiple columns |
| Covering index | Query can be answered from index itself |
| Partial index | Index only subset of rows |
| Expression index | Index computed expression |
| Full-text index | Text search |
| Geospatial index | Location queries |

### Composite Index Rules

For this index:

```sql
CREATE INDEX idx_orders_user_status_created
ON orders(user_id, status, created_at DESC);
```

Good queries:

```sql
WHERE user_id = ?
WHERE user_id = ? AND status = ?
WHERE user_id = ? AND status = ? ORDER BY created_at DESC
```

Less useful query:

```sql
WHERE status = ?
```

Reason: composite indexes are usually most effective from the leftmost prefix.

### Covering Index

If a query needs only columns present in the index, the database may avoid reading the table.

Example:

```sql
CREATE INDEX idx_orders_user_created_status_total
ON orders(user_id, created_at DESC)
INCLUDE (status, total_amount);
```

Query:

```sql
SELECT status, total_amount, created_at
FROM orders
WHERE user_id = 123
ORDER BY created_at DESC
LIMIT 20;
```

This can be much faster because the index contains everything required.

### Partial Index

If most queries only read active records:

```sql
CREATE INDEX idx_orders_active_user
ON orders(user_id, created_at DESC)
WHERE status IN ('PENDING', 'PROCESSING');
```

This index is smaller and faster than indexing all orders.

### Index Trade-offs

Indexes are not free.

| Benefit | Cost |
|---|---|
| Faster reads | Slower writes |
| Faster filtering | More storage |
| Faster sorting | More memory pressure |
| Enforce uniqueness | More maintenance work |

Every insert, update, or delete must also update indexes.

### When Indexing Is Not Enough

Indexing helps when the database scans too much data. It does not fully solve:

- Too many concurrent connections.
- Write throughput limit.
- Dataset larger than one server can handle.
- Hot rows or lock contention.
- Read volume beyond one primary database.
- Expensive business logic repeatedly reading same data.

The next common solution is **vertical scaling and connection management**.

---

## 5. Level 3: Vertical Scaling

### Problem in Previous Level

Queries are optimized, but the database machine itself is running out of CPU, memory, disk I/O, or network capacity.

### Solution: Use a Bigger Machine

Vertical scaling means increasing resources on the same database server:

- More CPU cores.
- More RAM.
- Faster SSD/NVMe storage.
- Higher network bandwidth.
- Better disk IOPS.

```mermaid
flowchart LR
    App["Application"] --> DB["Larger SQL Server<br/>More CPU + RAM + IOPS"]
```

### Why Vertical Scaling Works

Databases benefit heavily from:

- More RAM for buffer pool/cache.
- Faster disk for random I/O.
- More CPU for query execution.
- More connections if configured carefully.

### Limitations

Vertical scaling has hard limits:

- Hardware has an upper bound.
- Large machines are expensive.
- Scaling up may require downtime.
- One server is still a single point of failure.
- More resources do not fix bad queries.
- More resources do not fix unbounded growth.

### When Vertical Scaling Is Not Enough

If the application creates too many direct database connections, the database can be overloaded even if queries are efficient.

The next solution is **connection pooling**.

---

## 6. Level 4: Connection Pooling

### Problem in Previous Level

Application servers create too many database connections.

Each DB connection consumes memory and process/thread resources. Too many connections can slow the database even when QPS is not very high.

Bad architecture:

```mermaid
flowchart LR
    A1["App Server 1<br/>500 connections"] --> DB["Database"]
    A2["App Server 2<br/>500 connections"] --> DB
    A3["App Server 3<br/>500 connections"] --> DB
```

### Solution: Connection Pool

Each application server maintains a small pool of reusable connections.

```mermaid
flowchart LR
    Client["Requests"] --> App["Application"]
    App --> Pool["Connection Pool<br/>20-50 connections"]
    Pool --> DB["Database"]
```

For PostgreSQL, tools like PgBouncer are commonly used.

```mermaid
flowchart LR
    A1["App Server 1"] --> PGB["PgBouncer"]
    A2["App Server 2"] --> PGB
    A3["App Server 3"] --> PGB
    PGB --> DB["PostgreSQL"]
```

### Benefits

- Reuses existing connections.
- Reduces connection creation overhead.
- Protects the database from connection explosion.
- Improves latency under load.

### New Problem

Even with optimized queries and connection pooling, the application may repeatedly request the same data:

- User profile.
- Product detail.
- Configuration.
- Home page data.
- Session state.

If the same data is read thousands of times, repeatedly hitting the database is wasteful.

The next solution is **caching**.

---

## 7. Level 5: Caching

### Problem in Previous Level

The database is doing repeated work for hot reads.

Example:

```text
Product ID 100 is viewed 50,000 times per minute.
The product changes only a few times per day.
```

Reading this from SQL every time is unnecessary.

### Solution: Add Cache

```mermaid
flowchart LR
    Client["Client"] --> App["Application"]
    App --> Cache["Redis / Memcached"]
    App --> DB["SQL Database"]
```

### Cache-Aside Pattern

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB

    App->>Cache: Get product:100
    alt Cache hit
        Cache-->>App: Product data
    else Cache miss
        App->>DB: SELECT product
        DB-->>App: Product data
        App->>Cache: SET product:100 with TTL
    end
```

### What Cache Solves

- Reduces database read load.
- Improves latency.
- Protects database from hot keys.
- Helps absorb traffic spikes.

### Cacheable Data

Good candidates:

- Product details.
- User profiles.
- Feature flags.
- Access tokens or sessions.
- Computed feed pages.
- Static configuration.
- Aggregated counts where slight staleness is acceptable.

Bad candidates:

- Frequently changing financial balances.
- Inventory requiring strict correctness.
- Data with complex invalidation and strict freshness needs.

### Cache Invalidation Strategies

| Strategy | Meaning |
|---|---|
| TTL | Expire after fixed time |
| Explicit invalidation | Delete/update cache when DB changes |
| Versioned keys | New version creates new cache key |
| Write-through | Write cache and DB together |
| Write-behind | Write cache first, DB later |

### Cache Problems

| Problem | Meaning | Solution |
|---|---|---|
| Stale data | Cache returns old value | TTL, invalidation, versioning |
| Cache stampede | Many requests rebuild same key | Locking, request coalescing, TTL jitter |
| Cache penetration | Missing keys hit DB repeatedly | Cache nulls, Bloom filter |
| Cache avalanche | Many keys expire together | Randomize TTL |
| Hot key | One key receives massive traffic | Replicate key, local cache, split data |

### New Problem

Caching reduces repeated reads, but it does not solve all read scaling.

Some reads must still go to the database:

- Cache misses.
- Fresh data.
- User-specific queries.
- Reports.
- Paginated lists.
- Internal admin queries.

The primary SQL database still handles both reads and writes.

The next solution is **read replicas**.

---

## 8. Level 6: SQL Read Replicas

### Problem in Previous Level

The primary database handles:

- Writes.
- Transactions.
- Reads.
- Index maintenance.
- Replication logs.
- Backups.

Even with caching, read traffic can overload the primary.

### Solution: Read Replicas

Writes go to the primary. Reads can go to replicas.

```mermaid
flowchart LR
    App["Application"] --> Primary["Primary SQL DB<br/>Writes"]
    Primary --> R1["Read Replica 1"]
    Primary --> R2["Read Replica 2"]
    Primary --> R3["Read Replica 3"]
    App --> R1
    App --> R2
    App --> R3
```

### Read/Write Splitting

```text
INSERT / UPDATE / DELETE -> primary
SELECT -> replica, when stale reads are acceptable
```

Example routing:

```mermaid
flowchart LR
    App["Application"] --> Router["DB Router"]
    Router -->|Writes| Primary["Primary"]
    Router -->|Reads| Replica["Read Replica"]
```

### What Read Replicas Solve

- Scale read-heavy workloads.
- Reduce load on primary.
- Allow reporting queries on separate nodes.
- Improve regional read latency if replicas exist closer to users.

### Replication Types

| Type | Meaning | Trade-off |
|---|---|---|
| Synchronous replication | Primary waits for replica acknowledgment | Stronger durability, higher write latency |
| Asynchronous replication | Primary commits before replica catches up | Lower latency, possible replica lag |
| Semi-synchronous | Primary waits for at least one replica | Middle ground |

### Replica Lag

Replica lag means the replica is behind the primary.

Example:

```text
T1: User updates profile name to "Nisarg"
T2: App reads from replica
T3: Replica has not received update yet
Result: User still sees old name
```

### Handling Replica Lag

Techniques:

- Read-your-writes from primary for a short time after user mutation.
- Route critical reads to primary.
- Track replication lag and avoid stale replicas.
- Use session stickiness.
- Show eventual consistency only where acceptable.

### Architecture With Read-After-Write Safety

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Primary
    participant Replica

    User->>App: Update profile
    App->>Primary: Write profile
    Primary-->>App: Success
    User->>App: Read profile immediately
    App->>Primary: Read from primary because recent write
    Primary-->>App: Fresh profile
    App-->>User: Fresh profile
```

### New Problems

Read replicas do not solve:

- Write throughput limit.
- Primary storage limit.
- Hot rows.
- Large table maintenance.
- Cross-region write latency.
- Queries that scan huge tables.

If the table itself becomes too large, the next solution is often **partitioning**.

---

## 8.1 Read Replica Architecture Patterns

Read replicas sound simple, but the architecture matters.

### Pattern 1: Application-Level Read/Write Split

The application decides where to send queries.

```mermaid
flowchart LR
    App["Application Code"] -->|Writes and critical reads| Primary["Primary DB"]
    App -->|Stale-tolerant reads| Replica["Read Replica"]
```

Benefits:

- Clear control.
- Easy to route critical reads to primary.
- Good for systems where engineers know consistency requirements per query.

Costs:

- Application code becomes aware of database topology.
- Mistakes can send stale reads to users.

### Pattern 2: Proxy-Based Routing

A database proxy routes queries.

```mermaid
flowchart LR
    App["Application"] --> Proxy["DB Proxy"]
    Proxy -->|Writes| Primary["Primary"]
    Proxy -->|Reads| Replica1["Replica 1"]
    Proxy -->|Reads| Replica2["Replica 2"]
```

Benefits:

- Centralized routing.
- Easier connection management.
- Application code is simpler.

Costs:

- Proxy must correctly identify read vs write queries.
- Transaction handling is tricky.
- Read-after-write rules may still need application context.

### Pattern 3: Separate Reporting Replica

Heavy analytical queries go to a dedicated replica.

```mermaid
flowchart LR
    App["User App"] --> Primary["Primary"]
    App --> R1["User-Facing Replica"]
    BI["Reporting Jobs"] --> R2["Reporting Replica"]
    Primary --> R1
    Primary --> R2
```

Benefits:

- Reporting does not slow user traffic.
- Long-running queries are isolated.

Costs:

- Reporting replica may lag.
- Still not suitable for very large analytics; a warehouse may be better.

### Replica Failure Handling

If a replica fails:

- Remove it from read rotation.
- Route reads to healthy replicas.
- Route critical reads to primary.
- Avoid sending all reads suddenly to primary if it would overload.

If primary fails:

- Promote a replica.
- Reconfigure applications or proxy.
- Ensure no split-brain writes.
- Check data loss risk if replication was asynchronous.

---

## 9. Level 7: SQL Partitioning

### Problem in Previous Level

The database has very large tables.

Problems caused by large tables:

- Indexes become large.
- Queries scan too much data.
- Vacuum/cleanup becomes expensive.
- Backups take longer.
- Deletes are expensive.
- Maintenance operations lock or slow the table.
- Historical data slows current-data queries.

### Solution: Partitioning

Partitioning splits one logical table into smaller physical pieces.

The application can still query the logical table, while the database routes to relevant partitions.

```mermaid
flowchart TD
    Orders["orders table"] --> P2024["orders_2024"]
    Orders --> P2025["orders_2025"]
    Orders --> P2026["orders_2026"]
```

### Range Partitioning

Useful for time-series or historical data.

```sql
CREATE TABLE orders (
    id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    created_at DATE NOT NULL
) PARTITION BY RANGE (created_at);
```

Example partitions:

```text
orders_2026_01
orders_2026_02
orders_2026_03
```

Query:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-07-01'
  AND created_at < '2026-08-01';
```

The database can scan only the July 2026 partition.

### Hash Partitioning

Useful when data should be spread evenly.

```text
Partition = hash(user_id) % 16
```

This helps distribute data across partitions.

### List Partitioning

Useful when partition values are known categories:

```text
orders_india
orders_us
orders_europe
```

### What Partitioning Solves

- Faster queries when partition pruning works.
- Smaller indexes per partition.
- Easier deletion of old data by dropping partitions.
- Better maintenance.
- Better locality for time-based access.

### Partition Pruning

Partitioning helps only when the query includes the partition key.

Good:

```sql
SELECT *
FROM events
WHERE event_date = '2026-07-12';
```

Bad:

```sql
SELECT *
FROM events
WHERE user_id = 123;
```

If the table is partitioned by `event_date`, the second query may still scan many partitions.

### Partitioning Trade-offs

| Benefit | Cost |
|---|---|
| Smaller physical chunks | More schema complexity |
| Faster time-range queries | Query must include partition key |
| Easier retention | Too many partitions can hurt planning |
| Smaller indexes | Unique constraints become harder |

### New Problem

Partitioning is still usually inside one database server.

It helps manage large tables, but it does not fully solve:

- One primary write bottleneck.
- Total storage beyond one machine.
- Need to distribute writes across multiple machines.
- Regional write scaling.

Before sharding, one more important technique is **data lifecycle management**.

---

## 10. Level 8: Archiving and Data Lifecycle

### Problem in Previous Level

The database stores old data that is rarely used but still increases:

- Storage size.
- Index size.
- Backup time.
- Query planning cost.
- Maintenance cost.

### Solution: Separate Hot, Warm, and Cold Data

```text
Hot data: frequently used, needs low latency
Warm data: occasionally used, can tolerate slower queries
Cold data: rarely used, mostly for compliance/audit
```

### Architecture

```mermaid
flowchart LR
    App["Application"] --> Hot["Hot SQL DB"]
    Hot --> ArchiveJob["Archive Job"]
    ArchiveJob --> Cold["Cold Storage / Data Warehouse"]
```

### Examples

Orders:

```text
Last 6 months -> primary SQL database
6 months to 3 years -> archive database
Older than 3 years -> object storage / warehouse
```

Logs:

```text
Last 7 days -> searchable hot store
Last 90 days -> compressed object storage
Older -> deleted or archived
```

### What This Solves

- Keeps primary database smaller.
- Makes indexes smaller.
- Improves backup and restore time.
- Reduces cost.
- Improves query performance for active data.

### New Problem

Even after archiving, a high-scale application may still exceed one database's write capacity or storage capacity.

Now the next solution is **sharding**.

---

## 11. Level 9: SQL Sharding

### Problem in Previous Level

A single SQL primary cannot handle:

- Write QPS.
- Dataset size.
- Storage growth.
- Hot tenant or user group.
- Geographic latency.

Read replicas scale reads, but writes still go to one primary.

Partitioning helps inside one database, but the server is still one machine or one database cluster.

### Solution: Sharding

Sharding splits data across multiple independent databases.

```mermaid
flowchart LR
    App["Application"] --> Router["Shard Router"]
    Router --> S1["Shard 1<br/>users 0-999"]
    Router --> S2["Shard 2<br/>users 1000-1999"]
    Router --> S3["Shard 3<br/>users 2000-2999"]
```

Each shard owns a subset of data.

### Shard Key

The shard key determines where data lives.

Example:

```text
shard_id = hash(user_id) % number_of_shards
```

Good shard keys:

- High cardinality.
- Evenly distributed.
- Present in most queries.
- Stable and rarely changes.
- Aligns with transaction boundaries.

Common shard keys:

- `user_id`
- `tenant_id`
- `customer_id`
- `account_id`
- `organization_id`
- `region + user_id`

Bad shard keys:

- `status`, because values are low-cardinality.
- `country`, if one country dominates.
- `created_at`, if all new writes hit the newest range.
- Mutable fields like email.

### Sharding by User ID

```mermaid
flowchart TD
    Req["Request for user_id=12345"] --> Hash["hash(12345) % 4"]
    Hash --> Shard2["Shard 2"]
    Shard2 --> Data["User, orders, profile, preferences"]
```

### What Sharding Solves

- Distributes write load.
- Distributes storage.
- Reduces index size per shard.
- Allows parallel operations.
- Can isolate large tenants.

### New Problems Created by Sharding

Sharding is powerful, but it creates major complexity:

1. Cross-shard joins are hard.
2. Cross-shard transactions are hard.
3. Global uniqueness is harder.
4. Rebalancing shards is operationally difficult.
5. Hot shards can still happen.
6. Query routing becomes application responsibility.
7. Reporting across all shards is harder.
8. Schema migrations must run across all shards.
9. Backup and restore become more complex.

### Cross-Shard Join Problem

Before sharding:

```sql
SELECT users.name, orders.total_amount
FROM users
JOIN orders ON orders.user_id = users.id
WHERE users.id = 123;
```

After sharding:

- `users` may be on shard 1.
- `orders` may be on shard 3.
- Database cannot easily join across independent shards.

### Solution: Co-Locate Related Data

Store related entities using the same shard key.

```text
User 123 -> Shard 2
Orders for User 123 -> Shard 2
Cart for User 123 -> Shard 2
Addresses for User 123 -> Shard 2
```

This allows most user-scoped transactions and joins to remain within one shard.

### Global Query Problem

Query:

```sql
SELECT *
FROM orders
WHERE status = 'FAILED'
ORDER BY created_at DESC
LIMIT 100;
```

If orders are sharded by `user_id`, this query must check every shard.

### Solutions

1. Fan-out query to all shards and merge results.
2. Maintain a separate global index table.
3. Send events to a search index or analytics store.
4. Restrict operational APIs to shard-key queries.

```mermaid
flowchart LR
    Query["Global Query"] --> Fanout["Fan-out Query Service"]
    Fanout --> S1["Shard 1"]
    Fanout --> S2["Shard 2"]
    Fanout --> S3["Shard 3"]
    S1 --> Merge["Merge + Sort"]
    S2 --> Merge
    S3 --> Merge
```

### Global ID Problem

Auto-increment IDs can collide across shards.

Bad:

```text
Shard 1 creates order id 100
Shard 2 also creates order id 100
```

Solutions:

- UUID/ULID.
- Snowflake-style IDs.
- Database sequences with shard prefix.
- ID generation service.

Example Snowflake-style ID:

```text
timestamp + machine_id + sequence
```

### Rebalancing Problem

If `hash(user_id) % 4` is used, moving from 4 shards to 8 shards changes many mappings.

This causes massive data movement.

### Solution: Consistent Hashing or Virtual Shards

Instead of mapping directly to physical shards, map to many virtual shards.

```text
user_id -> virtual shard -> physical shard
```

Architecture:

```mermaid
flowchart LR
    User["user_id"] --> V["Virtual Shard<br/>0..1023"]
    V --> Map["Shard Map"]
    Map --> P["Physical SQL Shard"]
```

Benefits:

- Easier rebalancing.
- Move virtual shards gradually.
- Avoid reshuffling all data.

### Hot Shard Problem

Even with hashing, one shard may become hot.

Causes:

- A very active tenant.
- A celebrity user.
- A viral object.
- Bad shard key.
- Time-based writes concentrated in one range.

Solutions:

- Split hot tenant into dedicated shard.
- Add secondary salt to shard key.
- Use virtual shards.
- Cache hot reads.
- Separate read/write paths.
- Move hot workload to specialized store.

### Sharding Optimization Techniques

| Technique | Purpose |
|---|---|
| Choose correct shard key | Avoid skew and cross-shard operations |
| Co-locate related data | Keep transactions local |
| Virtual shards | Easier rebalancing |
| Consistent hashing | Reduce key movement |
| Directory-based routing | Flexible shard mapping |
| Hot shard detection | Identify uneven load |
| Tenant isolation | Move large tenants separately |
| Scatter-gather limits | Prevent expensive global queries |
| Global secondary index | Support non-shard-key lookups |
| Async analytics pipeline | Avoid global operational queries |

### Directory-Based Sharding

A shard map stores where each tenant or user lives.

```mermaid
flowchart LR
    App["Application"] --> Map["Shard Map DB<br/>tenant_id -> shard_id"]
    App --> S1["Shard A"]
    App --> S2["Shard B"]
    App --> S3["Shard C"]
```

Benefits:

- Flexible placement.
- Easy to move one tenant.
- Good for B2B SaaS.

Cost:

- Shard map must be highly available.
- Extra lookup may be needed.
- Routing logic is more complex.

### When SQL Sharding Is Worth It

Use SQL sharding when:

- You need SQL semantics within each shard.
- Most transactions are scoped by a shard key.
- Write load exceeds one primary.
- Data size exceeds one database.
- Strong consistency is needed inside a tenant/user/account boundary.

Avoid SQL sharding when:

- Dataset is still manageable.
- Queries are not optimized.
- Read replicas would solve the issue.
- Cache would solve hot reads.
- Access patterns require many global joins.

---

## 11.1 SQL Sharding Architecture Patterns

### Pattern 1: Hash-Based Sharding

```text
shard_id = hash(user_id) % shard_count
```

Architecture:

```mermaid
flowchart LR
    App["Application"] --> Hash["Hash Function"]
    Hash --> S1["Shard 1"]
    Hash --> S2["Shard 2"]
    Hash --> S3["Shard 3"]
```

Benefits:

- Simple.
- Even distribution if the key is good.

Costs:

- Hard to rebalance when shard count changes.
- Cannot place specific tenants manually.

### Pattern 2: Range-Based Sharding

```text
user_id 1-1,000,000 -> shard 1
user_id 1,000,001-2,000,000 -> shard 2
```

Benefits:

- Easy to understand.
- Range scans can be efficient.

Costs:

- Hot ranges can happen.
- New users may all go to the newest shard if IDs are increasing.
- Rebalancing ranges can be difficult.

### Pattern 3: Directory-Based Sharding

```text
tenant_id -> shard_id
```

Benefits:

- Best control.
- Good for SaaS.
- Large tenants can be moved to dedicated shards.

Costs:

- Requires highly available shard map.
- Adds routing dependency.

### Pattern 4: Virtual Shards

```text
user_id -> virtual_shard_id -> physical_shard_id
```

Benefits:

- Easier rebalancing.
- Can move small units of data.
- Physical shards can be added gradually.

Costs:

- More metadata.
- More operational complexity.

### Sharding Decision Table

| Requirement | Better Pattern |
|---|---|
| Simple even distribution | Hash-based |
| Tenant control | Directory-based |
| Easy rebalancing | Virtual shards |
| Time-range query locality | Range-based with care |
| SaaS large customer isolation | Directory-based plus dedicated shards |

---

## 11.2 Sharded SQL Failure Modes

### Shard Outage

If one shard is down, only users on that shard are affected.

This is both good and bad:

- Good: failure is isolated.
- Bad: affected users may be completely blocked.

Mitigation:

- Replicate each shard.
- Use automated failover per shard.
- Keep backups per shard.
- Use runbooks for shard restore.

### Shard Map Outage

If the shard map is unavailable, the application cannot route requests.

Mitigation:

- Cache shard map in application memory.
- Replicate shard map strongly.
- Keep shard map small and highly available.
- Avoid frequent shard map changes.

### Resharding Failure

Moving data between shards is risky.

Safe resharding approach:

```text
1. Mark virtual shard as moving.
2. Dual-write or pause writes for that virtual shard.
3. Copy data to target shard.
4. Verify checksums/counts.
5. Switch shard map.
6. Monitor errors.
7. Remove old copy after safety window.
```

### Distributed Transaction Failure

A transaction touching two shards can partially succeed.

Avoid this by:

- Designing shard key so transaction stays on one shard.
- Using saga pattern for multi-shard workflows.
- Using idempotent compensating actions.
- Avoiding cross-shard transactions in hot paths.

---

## 12. SQL Scaling Summary

```text
Single SQL DB
  -> Problem: slow queries
  -> Solution: indexing and query optimization

Indexed SQL DB
  -> Problem: machine resources exhausted
  -> Solution: vertical scaling

Larger SQL DB
  -> Problem: too many connections
  -> Solution: connection pooling

Pooled SQL DB
  -> Problem: repeated hot reads
  -> Solution: cache

Cached SQL DB
  -> Problem: primary overloaded by reads
  -> Solution: read replicas

Primary + replicas
  -> Problem: very large tables
  -> Solution: partitioning

Partitioned SQL DB
  -> Problem: old/cold data slows active workload
  -> Solution: archiving and lifecycle management

Managed SQL growth
  -> Problem: primary write/storage limit
  -> Solution: sharding

Sharded SQL
  -> Problem: cross-shard complexity
  -> Solution: careful shard key, co-location, virtual shards, async indexes
```

---

# Part 2: NoSQL Scaling

NoSQL databases include DynamoDB, Cassandra, MongoDB, Redis, HBase, Bigtable, Couchbase, and many others.

NoSQL is usually chosen for:

- High horizontal scalability.
- Flexible schema.
- High write throughput.
- Low-latency key-value access.
- Large distributed datasets.
- Access patterns known in advance.

NoSQL is not one thing. There are different families:

| Type | Examples | Best For |
|---|---|---|
| Key-value | Redis, DynamoDB | Fast lookup by key |
| Document | MongoDB, Couchbase | JSON-like documents |
| Wide-column | Cassandra, HBase, Bigtable | Massive write scale and time-series |
| Graph | Neo4j, JanusGraph | Relationship traversal |
| Search | Elasticsearch, OpenSearch | Full-text search |

This document focuses on scaling NoSQL operational databases, especially key-value, document, and wide-column stores.

---

## 13. Level 1: Single NoSQL Node

### Architecture

```mermaid
flowchart LR
    App["Application"] --> NoSQL["Single NoSQL Node"]
```

### What Works Well

- Simple deployment.
- Flexible schema.
- Fast key-based access.
- Easy early development.

### First Problems

As data and traffic grow:

- One node has limited CPU, memory, disk, and network.
- One node is a single point of failure.
- Large dataset cannot fit on one machine.
- Write throughput is limited.

The first optimization is still **data modeling and indexing**, but in NoSQL it works differently from SQL.

---

## 14. NoSQL Data Modeling Comes Before Scaling

### Problem in Previous Level

The NoSQL database is being queried like a relational database.

Bad NoSQL usage:

- Store normalized data but need joins.
- Query by fields that are not indexed.
- Scan collections or tables.
- Use flexible schema without access-pattern discipline.

### Solution: Model Around Access Patterns

In NoSQL, you often design tables/collections around queries, not around normalized entities.

Ask:

- What are the exact read queries?
- What are the exact write queries?
- What is the primary key?
- What fields need secondary indexes?
- Do we need sorted access?
- What is the expected cardinality?
- Can one partition become hot?

### Example: E-Commerce Orders

Access patterns:

```text
1. Get order by order_id
2. List recent orders for user_id
3. List orders by status for admin
```

Possible NoSQL model:

```text
Table: orders_by_id
PK: order_id

Table: orders_by_user
PK: user_id
SK: created_at#order_id

Table: orders_by_status
PK: status
SK: created_at#order_id
```

This is denormalization. The same order may be written to multiple tables or indexes.

### Trade-off

NoSQL often makes reads fast by duplicating data.

| Benefit | Cost |
|---|---|
| Fast query-specific reads | More writes |
| Easy horizontal distribution | Data duplication |
| No joins needed | Consistency management |
| Flexible schema | Application must enforce rules |

### New Problem

Even with good modeling, one node cannot handle high traffic or large data.

The next solution is **replication**.

---

## 15. NoSQL Replication

### Problem in Previous Level

One NoSQL node is a single point of failure and cannot serve enough reads.

### Solution: Replicate Data

```mermaid
flowchart LR
    App["Application"] --> N1["Node 1"]
    N1 --> N2["Node 2"]
    N1 --> N3["Node 3"]
```

Replication factor means how many copies exist.

Example:

```text
Replication factor = 3
Each item is stored on 3 nodes
```

### Leader-Based Replication

Writes go to leader. Followers replicate.

```mermaid
flowchart LR
    App["Application"] --> Leader["Leader Node"]
    Leader --> F1["Follower 1"]
    Leader --> F2["Follower 2"]
```

Pros:

- Simpler conflict handling.
- Stronger ordering through leader.

Cons:

- Leader can bottleneck writes.
- Failover required.

### Leaderless Replication

Clients or coordinators write to multiple replicas.

```mermaid
flowchart LR
    App["Application"] --> Coord["Coordinator Node"]
    Coord --> R1["Replica 1"]
    Coord --> R2["Replica 2"]
    Coord --> R3["Replica 3"]
```

Used by systems inspired by Dynamo/Cassandra.

### Quorum

With replication factor `N`, write quorum `W`, and read quorum `R`:

```text
If R + W > N, reads are more likely to see latest write.
```

Example:

```text
N = 3
W = 2
R = 2
R + W = 4 > 3
```

This means a write must reach 2 replicas, and a read checks 2 replicas.

### New Problem

Replication improves availability and read capacity, but every node may still store all data.

If the dataset is too large for one node, replication alone does not solve storage scaling.

The next solution is **partitioning/sharding**, usually built into NoSQL.

---

## 16. NoSQL Partitioning and Sharding

### Problem in Previous Level

Each node cannot store all data or handle all writes.

### Solution: Partition Data Across Nodes

NoSQL systems commonly distribute data by partition key.

```mermaid
flowchart LR
    App["Application"] --> Router["Coordinator / Router"]
    Router --> P1["Partition A<br/>Nodes 1,2,3"]
    Router --> P2["Partition B<br/>Nodes 4,5,6"]
    Router --> P3["Partition C<br/>Nodes 7,8,9"]
```

### Partition Key

The partition key determines data distribution.

Example:

```text
partition = hash(user_id)
```

### Good Partition Key

A good partition key:

- Has high cardinality.
- Distributes reads and writes evenly.
- Is used in most queries.
- Does not create hot partitions.
- Keeps related access patterns efficient.

### Bad Partition Key Example

For an events table:

```text
PK = event_date
```

If all writes are for today, one partition becomes hot.

Better:

```text
PK = hash(user_id) or tenant_id#bucket
SK = event_timestamp
```

### Hot Partition

A hot partition receives too much traffic compared to others.

Causes:

- Low-cardinality partition key.
- One celebrity user.
- One huge tenant.
- Time-based partition key.
- Trending item.

Solutions:

- Add write sharding/salting.
- Use higher-cardinality key.
- Split large tenant.
- Cache hot reads.
- Use adaptive capacity if database supports it.
- Move hot entity to dedicated partition/table.

### Write Sharding / Salting

If all writes go to:

```text
PK = product_id
```

For a viral product, one partition gets overloaded.

Salted key:

```text
PK = product_id#salt
salt = random number from 0 to 9
```

Writes spread across 10 partitions:

```text
product_123#0
product_123#1
product_123#2
...
product_123#9
```

Read must query all salts and merge results.

Trade-off:

- Better write distribution.
- More expensive reads.

### New Problem

Partitioning distributes load, but querying by non-partition fields becomes difficult.

The next solution is **secondary indexes or duplicated query tables**.

---

## 17. NoSQL Indexing and Query Tables

### Problem in Previous Level

NoSQL queries are fast when using the partition key, but weak when querying other fields.

Example:

```text
Main table key: user_id
Query needed: find all orders with status = FAILED
```

This query may require scanning all partitions.

### Solution 1: Secondary Indexes

Secondary indexes allow lookup by non-primary-key attributes.

Example:

```text
Index: status + created_at
Query: status = FAILED ordered by created_at
```

### Secondary Index Trade-offs

| Benefit | Cost |
|---|---|
| More query flexibility | Extra write cost |
| Avoid full scan | More storage |
| Better developer experience | May become eventually consistent |
| Supports alternate access patterns | Can create hot index partitions |

### Global Secondary Index Problem

If many records have:

```text
status = PENDING
```

Then the index partition for `PENDING` may become hot.

### Solution 2: Query-Specific Tables

Instead of relying only on indexes, create tables for access patterns.

```text
orders_by_user
PK = user_id
SK = created_at

orders_by_status_day
PK = status#date
SK = created_at#order_id
```

This avoids one giant hot `status = PENDING` partition by adding date bucketing.

### Denormalization

NoSQL commonly duplicates data.

```text
Order is written to:
1. orders_by_id
2. orders_by_user
3. orders_by_status_day
4. order_events_by_order
```

### New Problem

Duplicated data creates consistency problems.

If one write succeeds and another fails, query tables disagree.

The next solution is **event-driven updates and eventual consistency control**.

---

## 18. NoSQL Consistency Management

### Problem in Previous Level

The same logical entity is stored in multiple places.

Example:

```text
orders_by_id updated successfully
orders_by_user update failed
orders_by_status_day update delayed
```

Now different queries return inconsistent results.

### Solution: Event-Driven Data Propagation

```mermaid
flowchart LR
    App["Application"] --> Main["Primary Write Table"]
    App --> Outbox["Outbox / Event Log"]
    Outbox --> Stream["Stream"]
    Stream --> Projector1["Update orders_by_user"]
    Stream --> Projector2["Update orders_by_status_day"]
    Stream --> Search["Update Search Index"]
```

### Patterns

| Pattern | Purpose |
|---|---|
| Outbox pattern | Persist state change and event atomically |
| Change data capture | Stream DB changes to consumers |
| Materialized views | Precomputed read models |
| Idempotent consumers | Handle duplicate events safely |
| Dead letter queue | Store failed events for inspection |
| Reconciliation job | Repair inconsistencies later |

### Idempotent Update Example

Each event has a unique ID:

```text
event_id = order_123_status_changed_to_shipped_v3
```

Consumer stores processed event IDs. If the same event is delivered again, it is ignored.

### New Problem

Eventual consistency is acceptable for many features, but not all.

For payments, inventory, and booking, inconsistent duplicated writes may be unacceptable.

The next decision is choosing the right consistency model.

---

## 19. NoSQL Consistency Choices

### Problem in Previous Level

Distributed NoSQL systems offer scale, but strong consistency may be limited or expensive.

### Consistency Models

| Model | Meaning | Use Case |
|---|---|---|
| Strong consistency | Read sees latest committed write | Balance, inventory |
| Eventual consistency | Replicas converge later | Feed, likes, analytics |
| Read-your-writes | User sees own update | Profile update |
| Monotonic reads | User does not go backward in time | Timeline pages |
| Causal consistency | Related events appear in order | Comments after posts |

### Choosing Consistency

Use strong consistency for:

- Payments.
- Seat booking.
- Inventory reservation.
- Account balance.
- Security permissions.

Use eventual consistency for:

- View counts.
- Like counts.
- Feeds.
- Search indexes.
- Recommendations.
- Analytics.

### NoSQL Transaction Support

Some NoSQL systems support limited transactions:

- Single-document transactions.
- Single-partition transactions.
- Multi-document transactions with limits.
- Conditional writes.

Example conditional write:

```text
Update inventory
Only if available_quantity >= requested_quantity
```

This is useful because it avoids distributed locks in many cases.

### New Problem

Even with partitioning and replication, global queries and analytics remain expensive.

The next solution is to separate operational storage from analytical storage.

---

## 20. NoSQL Plus Search and Analytics Stores

### Problem in Previous Level

The operational NoSQL database is optimized for key-based reads and writes, not:

- Full-text search.
- Global filtering.
- Large aggregations.
- Business intelligence.
- Historical analytics.

### Solution: Use Specialized Read Stores

```mermaid
flowchart LR
    App["Application"] --> NoSQL["Operational NoSQL DB"]
    NoSQL --> CDC["CDC / Streams"]
    CDC --> Search["Search Index"]
    CDC --> OLAP["Analytics Warehouse"]
    CDC --> Cache["Materialized Cache"]
```

### Examples

| Need | Specialized Store |
|---|---|
| Full-text search | Elasticsearch / OpenSearch |
| Metrics | Time-series database |
| Analytics | BigQuery / Snowflake / ClickHouse |
| Recommendations | Feature store / vector database |
| Reporting | Data warehouse |

### Trade-off

Specialized stores improve performance, but they are usually eventually consistent with the source database.

### New Problem

If the application becomes global, latency and availability across regions become important.

The next solution is **multi-region replication**.

---

## 21. NoSQL Multi-Region Scaling

### Problem in Previous Level

Users are global.

Single-region database causes:

- High latency for distant users.
- Regional outage risk.
- Compliance and data residency problems.

### Solution: Multi-Region Replication

```mermaid
flowchart LR
    U1["Users India"] --> R1["India Region"]
    U2["Users US"] --> R2["US Region"]
    U3["Users EU"] --> R3["EU Region"]
    R1 <--> R2
    R2 <--> R3
    R1 <--> R3
```

### Active-Passive

One region handles writes. Another is standby.

Pros:

- Simpler conflict handling.
- Easier consistency.

Cons:

- Higher latency for far users.
- Failover required.

### Active-Active

Multiple regions accept writes.

Pros:

- Lower latency.
- Better availability.

Cons:

- Conflict resolution is hard.
- Global ordering is hard.
- Strong consistency is expensive.

### Conflict Resolution

Options:

- Last-write-wins.
- Version vectors.
- Application-level merge.
- Region ownership by user/tenant.
- CRDTs for specific data types.

### Best Practice: Region Ownership

Assign each user or tenant a home region.

```text
User 123 home region = India
Writes for User 123 go to India
Other regions may serve cached/read-only copies
```

This reduces conflicts and improves compliance.

---

## 22. NoSQL Scaling Summary

```text
Single NoSQL node
  -> Problem: one node limit
  -> Solution: data modeling and indexing

Modeled NoSQL data
  -> Problem: single point of failure and read limit
  -> Solution: replication

Replicated NoSQL
  -> Problem: dataset and writes exceed one node
  -> Solution: partitioning/sharding

Partitioned NoSQL
  -> Problem: non-partition-key queries are hard
  -> Solution: secondary indexes and query-specific tables

Indexed/query-table NoSQL
  -> Problem: duplicated data consistency
  -> Solution: streams, outbox, idempotent consumers, reconciliation

Distributed NoSQL
  -> Problem: not all data can be eventually consistent
  -> Solution: choose consistency model per feature

Operational NoSQL
  -> Problem: search and analytics are inefficient
  -> Solution: specialized read stores

Global NoSQL
  -> Problem: cross-region latency and outages
  -> Solution: multi-region design with conflict strategy
```

---

# Part 3: SQL vs NoSQL Scaling Comparison

## 23. Scaling Philosophy

| Area | SQL | NoSQL |
|---|---|---|
| Default model | Relational, normalized | Aggregate/query-oriented |
| Query power | Strong joins and SQL | Access-pattern specific |
| Transactions | Strong and mature | Limited or scoped |
| Scaling reads | Replicas, cache | Replicas, partition-aware reads |
| Scaling writes | Harder, often sharding | Usually built for horizontal writes |
| Schema | Strict | Flexible |
| Consistency | Strong by default | Often tunable/eventual |
| Best for | Correctness and relationships | Massive scale and predictable access |

## 24. Indexing: SQL vs NoSQL

### SQL Indexing

SQL indexes optimize flexible queries.

Typical SQL query:

```sql
SELECT *
FROM orders
WHERE user_id = ?
  AND status = ?
ORDER BY created_at DESC;
```

Index:

```sql
CREATE INDEX idx_orders_user_status_created
ON orders(user_id, status, created_at DESC);
```

SQL can still support many query shapes, but each index has write and storage cost.

### NoSQL Indexing

NoSQL indexes are usually tied more directly to access patterns.

Example:

```text
Primary table:
PK = order_id

Secondary access:
GSI PK = user_id
GSI SK = created_at
```

NoSQL indexing at scale must consider partition hot spots.

### Key Difference

```text
SQL: indexes help the optimizer choose efficient plans.
NoSQL: indexes often define which queries are possible at scale.
```

---

## 25. Partitioning: SQL vs NoSQL

### SQL Partitioning

Often used to manage large tables inside a database.

Example:

```text
orders_2026_01
orders_2026_02
orders_2026_03
```

Useful for:

- Time-range queries.
- Retention.
- Smaller indexes.
- Maintenance.

### NoSQL Partitioning

Usually fundamental to the database architecture.

Example:

```text
partition = hash(partition_key)
```

Useful for:

- Horizontal write scaling.
- Distributed storage.
- High availability.

### Key Difference

```text
SQL partitioning often improves manageability within a database.
NoSQL partitioning is often the core mechanism for distributing data across nodes.
```

---

## 26. Replication: SQL vs NoSQL

### SQL Replication

Common pattern:

```text
Primary accepts writes.
Replicas serve reads.
```

Main concern:

- Replica lag.
- Failover.
- Read-after-write consistency.

### NoSQL Replication

Common pattern:

```text
Data is replicated across multiple nodes and possibly regions.
Reads/writes may use quorum.
```

Main concern:

- Consistency level.
- Conflict resolution.
- Replica repair.
- Partition tolerance.

---

## 27. Sharding: SQL vs NoSQL

### SQL Sharding

Usually added manually or through middleware.

Application must handle:

- Shard routing.
- Cross-shard queries.
- Global IDs.
- Rebalancing.
- Distributed transactions.

### NoSQL Sharding

Usually built into the database.

Database handles:

- Partition placement.
- Replication.
- Node membership.
- Some rebalancing.

Application still must handle:

- Good partition key choice.
- Hot partitions.
- Query model limitations.
- Consistency trade-offs.

---

# Part 4: Optimization Techniques Checklist

## 28. SQL Optimization Techniques

### Query Optimization

- Use `EXPLAIN` or query plan analysis.
- Avoid full table scans on large tables.
- Avoid `SELECT *` for large rows.
- Add proper indexes.
- Use composite indexes based on actual query patterns.
- Use covering indexes for hot queries.
- Use partial indexes for filtered workloads.
- Avoid functions on indexed columns in filters when they prevent index usage.
- Avoid leading wildcard text search with normal B-tree indexes.
- Use pagination carefully.
- Avoid deep offset pagination.
- Use cursor pagination for large lists.

### Schema Optimization

- Normalize for correctness.
- Denormalize selectively for read performance.
- Use appropriate data types.
- Avoid very wide rows for hot tables.
- Split large rarely-used columns into separate tables.
- Use constraints for correctness.

### Transaction Optimization

- Keep transactions short.
- Avoid user/network calls inside transactions.
- Lock rows in consistent order.
- Use optimistic concurrency when suitable.
- Use conditional updates for inventory-like operations.

### Storage Optimization

- Partition large tables.
- Archive cold data.
- Compress where suitable.
- Use proper retention.
- Monitor table and index bloat.
- Reindex or vacuum when needed depending on DB engine.

### Scaling Optimization

- Add connection pooling.
- Add cache for hot reads.
- Add read replicas.
- Route stale-tolerant reads to replicas.
- Use primary reads for read-after-write paths.
- Shard only when write/storage limits require it.

---

## 29. NoSQL Optimization Techniques

### Data Modeling

- Start from access patterns.
- Choose high-cardinality partition keys.
- Keep hot queries partition-local.
- Denormalize deliberately.
- Avoid unbounded item/document growth.
- Store large blobs in object storage, not NoSQL records.

### Partition Optimization

- Avoid low-cardinality partition keys.
- Avoid pure timestamp partition keys for high write workloads.
- Use bucketing for time-series data.
- Use salting/write sharding for hot keys.
- Monitor partition skew.
- Split large tenants or hot users.

### Index Optimization

- Create secondary indexes only for real access patterns.
- Avoid hot index keys.
- Use compound keys like `status#date`.
- Prefer query tables when index hot spots are likely.
- Understand index consistency guarantees.

### Write Optimization

- Batch writes where safe.
- Use idempotency keys.
- Use conditional writes for correctness.
- Use streams for async materialized views.
- Design consumers to handle duplicate events.

### Read Optimization

- Use cache for hot keys.
- Use materialized views.
- Avoid scans.
- Use pagination with continuation tokens.
- Use specialized stores for search and analytics.

---

# Part 5: Decision Framework

## 30. How to Diagnose the Real Bottleneck

Before applying a scaling technique, identify the bottleneck. Wrong diagnosis leads to unnecessary complexity.

### Symptom to Solution Map

| Symptom | Likely Cause | First Things to Check | Likely Solution |
|---|---|---|---|
| One query is slow | Missing index or bad query plan | `EXPLAIN`, rows scanned, sort method | Query rewrite, index |
| Most queries are slow | DB CPU or I/O saturated | CPU, disk IOPS, buffer hit ratio | Vertical scale, reduce load, cache |
| App waits for DB connections | Connection exhaustion | Active connections, pool metrics | Connection pooling |
| Same data read repeatedly | Hot read workload | Top keys, cache hit ratio | Cache |
| Primary CPU high due to reads | Read-heavy workload | Read/write QPS split | Read replicas |
| Writes are slow | Locking, index overhead, disk fsync | Lock waits, write latency, index count | Short transactions, fewer indexes, faster disk |
| Table maintenance is slow | Table too large | Table size, index size, vacuum/cleanup time | Partitioning, archiving |
| Old data affects current queries | Hot and cold data mixed | Query time ranges, retention | Archive cold data |
| One tenant is overloading system | Tenant skew | Per-tenant QPS/storage | Tenant isolation, dedicated shard |
| One partition is overloaded | Bad partition key or hot key | Per-partition traffic | Salting, better partition key |
| Primary cannot handle writes | Single-writer bottleneck | Write QPS, commit latency | Sharding or distributed database |
| Global reports are slow | Operational DB used for analytics | Query scans, lock impact | Warehouse/search/read model |

### Metrics to Collect

For SQL:

- Query latency by query type.
- Slow query logs.
- Query plans.
- CPU utilization.
- Memory and buffer cache hit ratio.
- Disk IOPS and disk latency.
- Lock wait time.
- Active connections.
- Replication lag.
- Table and index size.
- Transaction duration.

For NoSQL:

- Read/write capacity usage.
- Per-partition traffic.
- Hot key metrics.
- Throttled requests.
- P99 latency.
- Replication lag.
- Compaction pressure.
- Storage per node.
- Request distribution by partition key.
- Secondary index usage.

### Scaling Rule

```text
If queries are inefficient, fix queries before scaling infrastructure.
If reads are repeated, cache before adding database complexity.
If reads overload primary, add replicas before sharding.
If table size hurts maintenance, partition before sharding.
If writes or storage exceed one primary, then consider sharding.
```

---

## 31. When to Use SQL

Choose SQL when:

- Relationships matter.
- Transactions are important.
- You need strong consistency.
- Query flexibility matters.
- Data model is well structured.
- Correctness is more important than extreme write scale.

Examples:

- Payments.
- Orders.
- Inventory.
- Banking.
- Booking.
- Admin systems.
- B2B SaaS core data.

## 32. When to Use NoSQL

Choose NoSQL when:

- Access patterns are known.
- Data scale is huge.
- Write throughput is very high.
- Flexible schema is useful.
- Horizontal scaling is a primary requirement.
- Eventual consistency is acceptable for the feature.

Examples:

- User sessions.
- Product catalog at huge scale.
- IoT events.
- Chat messages.
- Time-series events.
- Activity feeds.
- User preferences.

## 33. When to Add Indexes

Add indexes when:

- Query filters on large table/collection.
- Query sorts large result set.
- Query needs uniqueness.
- Query is frequent enough to justify write overhead.

Do not add indexes blindly. Each index costs write performance and storage.

## 34. When to Add Read Replicas

Add read replicas when:

- Database is read-heavy.
- Primary CPU is high due to reads.
- Cache cannot cover all read traffic.
- Some reads can tolerate slight staleness.
- Reporting queries should not affect primary.

Do not use replicas for reads that require immediate consistency unless your database supports synchronous replication or you route those reads to primary.

## 35. When to Partition

Partition when:

- Tables are very large.
- Queries commonly filter by date, tenant, region, or another partition key.
- Retention requires dropping old data efficiently.
- Indexes are too large.
- Maintenance is slow.

Partitioning is not a magic fix. Queries must include partition keys to benefit.

## 36. When to Shard

Shard when:

- One primary cannot handle writes.
- One database cannot store the dataset.
- Vertical scaling is no longer practical.
- Read replicas and caching are insufficient.
- Workload can be divided by a stable key.

Do not shard when:

- Bad queries are the real problem.
- Missing indexes are the real problem.
- Cache would solve hot reads.
- Read replicas would solve read load.
- Most queries need global joins.

---

# Part 6: End-to-End Scaling Example

## 37. Example: Scaling an E-Commerce Order System

### Stage 1: Single SQL Database

```mermaid
flowchart LR
    App["App"] --> DB["PostgreSQL"]
```

Works for:

- Small traffic.
- Simple order creation.
- Simple admin queries.

Problem:

- Recent orders page becomes slow.

### Stage 2: Add Indexes

```sql
CREATE INDEX idx_orders_user_created
ON orders(user_id, created_at DESC);

CREATE INDEX idx_orders_status_created
ON orders(status, created_at DESC);
```

Solves:

- User order history.
- Admin status views.

New problem:

- Product pages and order summaries are read repeatedly.

### Stage 3: Add Cache

```mermaid
flowchart LR
    App["App"] --> Cache["Redis"]
    App --> DB["PostgreSQL"]
```

Solves:

- Hot product reads.
- Repeated profile/session reads.

New problem:

- Read traffic still overloads primary during sale events.

### Stage 4: Add Read Replicas

```mermaid
flowchart LR
    App["App"] --> Primary["Primary PostgreSQL"]
    Primary --> R1["Replica 1"]
    Primary --> R2["Replica 2"]
    App --> R1
    App --> R2
```

Solves:

- Read scaling for order history, product reads, admin dashboards.

New problem:

- Orders table becomes huge over years.

### Stage 5: Partition Orders by Time

```text
orders_2026_01
orders_2026_02
orders_2026_03
```

Solves:

- Smaller indexes.
- Faster recent queries.
- Easier archival.

New problem:

- One primary still handles all checkout writes.

### Stage 6: Shard by User or Account

```mermaid
flowchart LR
    App["App"] --> Router["Shard Router"]
    Router --> S1["Shard 1"]
    Router --> S2["Shard 2"]
    Router --> S3["Shard 3"]
```

Solves:

- Write scaling.
- Storage scaling.

New problem:

- Global admin queries are hard.

### Stage 7: Add Search/Analytics Pipeline

```mermaid
flowchart LR
    Shards["Order Shards"] --> CDC["CDC Stream"]
    CDC --> Search["Search Index"]
    CDC --> Warehouse["Analytics Warehouse"]
```

Solves:

- Global order search.
- Reporting.
- Analytics.

Final architecture has multiple purpose-built stores:

- SQL shards for transactional order writes.
- Redis for hot reads.
- Replicas for read scale.
- Search index for global search.
- Warehouse for analytics.

---

# Part 7: Interview Explanation Template

Use this when explaining scaling in interviews:

```text
I will start with a single database because it is simplest and gives strong correctness.

The first bottleneck is usually query performance, so I would inspect query plans and add indexes based on access patterns.

If the machine is resource-bound, I would vertically scale and add connection pooling to protect the DB from too many connections.

If repeated reads are causing load, I would add cache for hot and stale-tolerant data.

If read traffic still overloads the primary, I would add read replicas and split reads from writes, while handling replica lag for read-after-write flows.

If tables become too large, I would partition them, usually by time, tenant, or another query-aligned key.

If old data slows the active workload, I would archive cold data.

If one primary can no longer handle writes or storage, I would shard by a stable high-cardinality key.

After sharding, I would avoid cross-shard joins by co-locating related data, use global IDs, virtual shards for rebalancing, and send global search/analytics to specialized stores.
```

---

# Final Mental Model

Scaling is not one action. It is a sequence of pressure points.

```text
Slow query?
  -> Optimize query and indexes.

Machine saturated?
  -> Vertical scale and tune resources.

Too many connections?
  -> Connection pooling.

Repeated hot reads?
  -> Cache.

Primary overloaded by reads?
  -> Read replicas.

Tables too large?
  -> Partition.

Old data too expensive?
  -> Archive.

Primary write/storage limit?
  -> Shard.

Global queries after sharding?
  -> Search index, analytics store, query fan-out, or materialized views.

Global users?
  -> Multi-region replication with clear consistency and conflict strategy.
```

The best engineers do not apply every technique immediately. They identify the current bottleneck, choose the smallest effective solution, and understand the new trade-off introduced by that solution.
