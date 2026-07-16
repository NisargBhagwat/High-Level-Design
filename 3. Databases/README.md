# Databases

Databases are not only places where an application stores data. Their design determines which queries are efficient, which consistency guarantees are possible, how failures are handled, and how far the system can scale.

This section starts with the basic relational and non-relational models, builds the correctness concepts needed for concurrent systems, and then follows the usual scaling path from a single database to replication, partitioning, and sharding. It finishes with specialized storage systems for time-series, graph, and search workloads.

The documents are cloud-neutral. AWS services appear only as familiar implementation examples, not as substitutes for the underlying system design concepts.

## Learning Path

### 1. Foundations and Query Efficiency

1. [SQL Fundamentals](./01-sql-fundamentals.md)
2. [NoSQL Fundamentals](./02-nosql-fundamentals.md)
3. [Indexing](./03-indexing.md)
4. [Data Modeling](./14-data-modeling.md)

Start here to understand tables, documents, keys, relationships, access patterns, and how a database finds records efficiently.

### 2. Correctness and Concurrency

1. [Transactions](./04-transactions.md)
2. [ACID](./05-acid.md)
3. [BASE](./06-base.md)
4. [Isolation Levels](./07-isolation-levels.md)

These concepts explain what happens when multiple requests update related data at the same time, and which guarantees may be relaxed in distributed systems.

### 3. Scaling the Database

1. [Database Connection Pooling](./13-database-connection-pooling.md)
2. [Replication](./08-replication.md)
3. [Read Replicas](./09-read-replicas.md)
4. [Partitioning](./10-partitioning.md)
5. [Sharding](./11-sharding.md)
6. [Consistent Hashing](./12-consistent-hashing.md)

This sequence follows the common evolution from protecting one database server, to scaling reads, to distributing data across multiple machines.

### 4. Read-Optimized Data Models

1. [Denormalization](./15-denormalization.md)
2. [Materialized Views](./16-materialized-views.md)

These techniques spend additional storage and write complexity to make important reads faster and simpler.

### 5. Specialized Databases and Indexes

1. [Time-Series Databases](./17-time-series-databases.md)
2. [Graph Databases](./18-graph-databases.md)
3. [Search Indexes](./19-search-indexes.md)

These systems exist because some access patterns are inefficient or unnatural in a general-purpose relational or document database.

## How Database Architecture Usually Evolves

```mermaid
flowchart TD
    A["Single database"] --> B["Improve schema and queries"]
    B --> C["Add appropriate indexes"]
    C --> D["Control connections with pooling"]
    D --> E{"What is the bottleneck?"}
    E -->|"Read traffic"| F["Replication and read replicas"]
    E -->|"Large tables"| G["Partitioning inside the database"]
    E -->|"Write or storage limit"| H["Shard across databases"]
    F --> I["Handle replica lag and consistency"]
    G --> J["Choose a partition key and lifecycle"]
    H --> K["Route requests and rebalance shards"]
    K --> L["Consistent hashing when appropriate"]
    B --> M["Denormalized read models"]
    M --> N["Materialized views or derived stores"]
    N --> O["Time-series, graph, or search systems"]
```

This is a decision path, not a mandatory checklist. A well-designed system should use the simplest database architecture that satisfies its current correctness, availability, latency, throughput, and growth requirements.

## The Central Trade-offs

| Decision | Benefit | Cost or new problem |
|---|---|---|
| Add an index | Faster matching, sorting, and joins | More storage and slower writes |
| Use transactions | Atomic and consistent multi-step updates | Locking, contention, and coordination cost |
| Add replicas | More read capacity and failure tolerance | Replication lag and failover complexity |
| Partition a table | Better pruning and data lifecycle management | Partition-key constraints and skew |
| Shard the database | More aggregate write and storage capacity | Cross-shard queries, transactions, and rebalancing |
| Denormalize data | Faster and simpler reads | Duplicate data and synchronization work |
| Add a specialized store | Efficient domain-specific queries | Additional infrastructure and another source of derived data |

## A Practical Database Design Method

For an interview or a real design, avoid selecting a database only from labels such as SQL or NoSQL. Work through the problem in this order:

1. Identify entities, relationships, and ownership boundaries.
2. List the important read and write access patterns.
3. State correctness requirements for each operation.
4. Estimate data volume, request rate, record size, and growth.
5. Choose a primary data model that naturally supports the critical operations.
6. Define keys, constraints, transactions, and indexes.
7. Find likely bottlenecks and hotspots instead of scaling everything immediately.
8. Add pooling, caching, replicas, partitioning, or sharding only for a demonstrated requirement.
9. Explain consistency behavior during replication lag, retries, and failures.
10. Define backup, restore, observability, capacity, and migration procedures.

## How to Study This Section

For each topic, be able to answer four questions without memorized definitions:

1. What specific problem does this technique solve?
2. Why is the previous or simpler architecture insufficient?
3. What new failure modes or operational costs does it introduce?
4. When should the technique not be used?

Interviewers usually value explicit trade-offs more than a design containing the largest number of technologies. Use concrete examples, state assumptions, and connect every architectural component to a requirement.

