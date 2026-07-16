# NoSQL Fundamentals

## 1. What NoSQL Means

**NoSQL** is a broad category of databases that do not use the traditional relational table-and-join model as their primary interface.

NoSQL commonly means **Not Only SQL**, because large systems often use NoSQL alongside relational databases rather than replacing them completely.

Major NoSQL models are:

- Key-value
- Document
- Wide-column
- Graph

Other specialized systems include time-series databases, search engines, vector databases, and event stores.

## 2. Why NoSQL Databases Emerged

Relational databases provide powerful transactions and flexible queries, but certain workloads create pressure:

- Extremely high key-based traffic
- Very large data distributed across many machines
- Rapidly changing nested records
- Sparse attributes that differ between records
- Low-latency access by a known partition key
- Geographic distribution and availability needs
- Graph traversal or full-text search
- Write-heavy append workloads

Scaling one relational writer or performing joins across many shards can become complex. NoSQL systems often narrow query and transaction capabilities to make partitioning, replication, and workload-specific performance easier.

## 3. NoSQL Is Not One Database Model

Choosing "NoSQL" is not a complete design decision. A key-value store and graph database solve very different problems.

Ask:

- What are the access patterns?
- What is the natural aggregate or relationship?
- What consistency is required?
- What must be updated atomically?
- How is data partitioned?
- How will hot keys be handled?
- What queries are impossible or expensive?

Choose the data model before choosing a product.

## 4. Key-Value Databases

A key maps to an opaque or semi-structured value:

```text
cart:user-42 -> {items:[...], updatedAt:"..."}
```

Common operations:

- `GET(key)`
- `PUT(key, value)`
- `DELETE(key)`
- Conditional update
- Expiration/TTL

Strengths:

- Very fast direct lookup
- Simple partitioning by key
- Easy horizontal scale
- Good for sessions, caches, carts, configuration, and idempotency records

Weaknesses:

- Limited query by fields inside values
- Relationships and joins handled by application logic
- Key design determines scalability
- Large values create read/write overhead

Redis and DynamoDB key-value access are implementation examples, though their broader features differ.

## 5. Document Databases

A document database stores self-contained structured documents, commonly JSON-like.

```json
{
  "id": "order-847",
  "customerId": "42",
  "status": "PAID",
  "items": [
    {"productId": "100", "quantity": 2, "unitPrice": 1250}
  ],
  "shippingAddress": {
    "city": "Ahmedabad",
    "country": "IN"
  }
}
```

Strengths:

- Natural mapping for application aggregates
- Nested data read together
- Flexible document shape
- Secondary indexes and field queries in many systems
- Atomic update commonly available within a document

Weaknesses:

- Repeated embedded data becomes stale.
- Unbounded arrays create oversized documents.
- Cross-document joins/transactions may be limited or expensive.
- Schema compatibility still requires management.

MongoDB is one implementation example.

## 6. Embedding vs Referencing

### Embed when

- Child data belongs to one parent.
- It is read and updated with the parent.
- It has a bounded size.
- Atomic aggregate updates are useful.

### Reference when

- Data is shared across parents.
- It changes independently.
- It grows without a practical bound.
- It needs separate query and lifecycle.

Example:

- Embed an order's purchased item snapshot because price and name at purchase time are part of the order history.
- Reference the current product catalog because one product is shared by many orders and changes independently.

## 7. Wide-Column Databases

Wide-column stores organize data by partition key and ordered clustering dimensions. Rows can be sparse and distributed by partition.

Conceptual model:

```text
Partition key: customer_id = 42
Clustering key: order_created_at DESC
Columns: order_id, status, total
```

Strengths:

- High write throughput
- Large horizontal scale
- Efficient ordered reads within a partition
- Good for event history, activity feeds, telemetry, and query-specific tables

Weaknesses:

- Query-first modeling is mandatory.
- Ad hoc filters are limited.
- The wrong partition key creates hotspots or huge partitions.
- Data is often duplicated across tables for different queries.

Cassandra and similar systems are common examples.

## 8. Graph Databases

Graph databases store nodes, edges, and properties.

```text
(User 42)-[FOLLOWS]->(User 91)
(User 42)-[WORKS_AT]->(Company 7)
```

Strengths:

- Relationship traversal
- Variable-depth path queries
- Natural representation of networks

Weaknesses:

- Harder horizontal partitioning for highly connected graphs
- Not ideal for simple bulk key-value access
- Different query and operational model

Use cases include social graphs, fraud rings, recommendations, dependency mapping, and knowledge graphs.

## 9. Schema Flexibility Does Not Mean No Schema

A document database may accept different fields, but the application still assumes:

- Required identifiers
- Field types
- Nested structure
- Version meaning
- Indexable attributes

Without schema governance:

- Old and new fields coexist unpredictably.
- Queries miss records.
- Type conflicts break consumers.
- Indexes become inefficient.

Use validation, schema versions, backward-compatible readers, migrations, and observability for malformed or legacy records.

## 10. Aggregate-Oriented Modeling

Many NoSQL systems optimize access to an **aggregate**: a group of data read and changed together.

Examples:

- Shopping cart and items
- User profile and preferences
- Order and purchased-item snapshot
- Device and latest state

Benefits:

- One key lookup
- Atomic update within the aggregate
- Easy partition placement

Problems:

- Data shared by aggregates is duplicated or referenced.
- Cross-aggregate consistency requires workflows.
- Aggregate growth must be bounded.

Choose boundaries from transaction and access patterns, not only object-oriented classes.

## 11. Access-Pattern-First Design

Relational systems often support several new queries through indexes and joins. Many NoSQL systems require tables or collections designed for known queries.

Example requirements:

1. Fetch order by ID.
2. List recent orders by customer.
3. List pending orders by fulfillment center.

One representation may not serve all three efficiently. The system may maintain:

```text
orders_by_id
orders_by_customer
pending_orders_by_center
```

This increases write complexity and duplicated data but makes each read predictable.

## 12. Partition Keys

A partition key decides where data lives.

Good key characteristics:

- High cardinality
- Even traffic and data distribution
- Aligns with common queries
- Keeps related atomic data together
- Avoids unbounded partition growth

Bad examples:

- Current date alone for a high-write global table
- Country when one country dominates traffic
- A single tenant ID for a huge tenant
- Monotonically increasing key when storage partitions by range

Partition-key mistakes are among the most expensive NoSQL design errors.

## 13. Replication

NoSQL databases usually replicate partitions across nodes or zones for durability and availability.

Common models:

- Leader-follower
- Multi-leader
- Leaderless with quorum-like reads/writes

Replication introduces:

- Lag
- Conflict resolution
- Read consistency choices
- Failover behavior
- Repair and reconciliation

Replication does not automatically make every read strongly consistent.

## 14. Consistency Models

Possible guarantees include:

- Strong/linearizable reads
- Eventual consistency
- Read-your-writes
- Monotonic reads
- Bounded staleness
- Session consistency

Consistency may be configurable per operation.

Choose by business invariant:

- Final inventory reservation: strong conditional write.
- Product description display: bounded/eventual staleness may be acceptable.
- Social like count: eventual consistency may be acceptable.

Do not choose one consistency level for an entire product without considering operation type.

## 15. CAP and Network Partitions

During a network partition, a distributed database cannot simultaneously guarantee both:

- Every operation sees one current consistent value
- Every request receives a successful response

Some systems reject or delay operations to preserve consistency. Others accept operations and reconcile later to preserve availability.

CAP applies during partition. Normal-operation latency and consistency trade-offs are also described by PACELC.

Do not label a product permanently "CP" or "AP" without explaining operation, configuration, and failure behavior.

## 16. BASE

BASE is a descriptive style often associated with highly available distributed systems:

- Basically Available
- Soft state
- Eventual consistency

It emphasizes that replicas or derived views may converge over time rather than all operations participating in one strong transaction.

BASE is not "no correctness." The system needs explicit convergence, idempotency, conflict handling, and business invariants.

## 17. Transactions in NoSQL

NoSQL does not mean transactions are impossible.

Depending on the database, atomicity may be available for:

- One key
- One document
- One partition
- A bounded group of records
- Multiple documents or partitions with greater cost

Design so the most important invariant fits the native atomic boundary when possible.

Example: store cart total and items in one cart aggregate if they must change atomically.

Distributed transactions across partitions increase coordination, latency, and failure complexity.

## 18. Secondary Indexes

Secondary indexes allow lookup by non-primary attributes.

Benefits:

- More query flexibility

Costs:

- Extra storage and writes
- Index propagation may be asynchronous
- Queries may scatter across partitions
- Hot indexed values create concentrated load
- Index consistency semantics may differ from base data

At extreme scale, a dedicated query table or search system may be more predictable than many global secondary indexes.

## 19. Denormalization

NoSQL designs commonly duplicate data to answer queries without joins.

Example:

```json
{
  "orderId": "847",
  "customerId": "42",
  "customerDisplayName": "Nisarg"
}
```

Benefits:

- Fast self-contained reads
- Fewer network requests

Problems:

- Updates must reach several copies.
- Temporary inconsistency is common.
- Repair and backfill are required.

Sometimes a duplicated value is an intentional historical snapshot. The customer's name at order time may not need to change when the profile changes.

## 20. Query Limitations

NoSQL systems often optimize predictable access by limiting:

- Arbitrary joins
- Unbounded aggregations
- Cross-partition ordering
- Flexible filters without indexes
- Multi-record transactions

The application may use:

- Precomputed query tables
- Materialized views
- Search indexes
- Analytics warehouses
- Application-side composition

These improve read performance while introducing synchronization and consistency work.

## 21. Scaling Model

Many NoSQL databases are designed to distribute partitions across nodes.

```mermaid
flowchart TB
    C["Client/router"] --> P1["Partition 1 replicas"]
    C --> P2["Partition 2 replicas"]
    C --> P3["Partition 3 replicas"]
```

As nodes are added, partitions are moved or split.

New problems:

- Rebalancing consumes I/O and network.
- Hot partitions remain hot.
- Cross-partition queries become scatter-gather.
- Replication repair is continuous operational work.
- Capacity must include node failure and rebalancing headroom.

## 22. Hot Keys and Hot Partitions

Evenly distributed stored data does not guarantee evenly distributed traffic.

Example:

```text
celebrity:user-1 -> millions of reads per second
```

Mitigations:

- Cache hot reads
- Replicate or fan out reads
- Split one logical key into buckets
- Add write sharding for counters
- Rate-limit abusive clients
- Separate large tenants
- Precompute or asynchronously aggregate

Key splitting complicates reads and consistency, so use it only when measured.

## 23. Failure and Repair

Distributed stores must handle:

- Node failure
- Network partition
- Replica lag
- Missing or divergent replicas
- Partial writes
- Rebalancing interruption
- Corrupted data

Mechanisms include:

- Quorum reads/writes
- Read repair
- Anti-entropy comparison
- Hinted handoff
- Version vectors or timestamps
- Conflict-free data types in selected domains
- Backups and restore

Specific mechanisms depend on the database. Understand operational behavior rather than memorizing product labels.

## 24. NoSQL Security

- Authenticate clients and services.
- Authorize keys, collections, or resources.
- Encrypt transport and stored data.
- Restrict administrative APIs.
- Validate document structure and size.
- Prevent injection in database query languages.
- Avoid predictable keys that expose other users' records.
- Audit sensitive operations.
- Protect backups and change streams.

Flexible documents can accidentally accumulate sensitive fields. Apply data classification and retention intentionally.

## 25. Backup and Restore

Replication provides live redundancy, not historical recovery.

Plan for:

- Full snapshots
- Incremental/change-log capture where available
- Point-in-time restoration
- Consistent backup across partitions
- Encryption and retention
- Schema/index recreation
- Restore testing at realistic scale

Distributed restore can take significant time because partitions must be loaded, indexed, and rebalanced.

## 26. Polyglot Persistence

One system may use:

- SQL for orders and payments
- Key-value cache for sessions
- Document store for flexible catalog attributes
- Search engine for full-text product search
- Time-series database for metrics
- Object storage for images

This is **polyglot persistence**.

Benefit:

- Each workload uses an appropriate model.

Cost:

- More operations, backups, security, skills, and synchronization.

Use another datastore only when it solves a meaningful problem. Every added system has a permanent operational cost.

## 27. Advantages of NoSQL

- Data models tailored to specific workloads
- Horizontal partitioning is often built in
- High throughput for key-based access
- Flexible nested or sparse data
- Availability and consistency can be configurable
- Efficient aggregate or partition-local operations
- Good fit for massive distributed datasets

## 28. Disadvantages and New Problems

- Less ad hoc query flexibility in many systems
- Denormalization and duplicated data
- Cross-record transactions may be limited or costly
- Application handles more relationship logic
- Partition-key design strongly affects success
- Eventual consistency creates stale or conflicting views
- Operational behavior varies widely across products
- Data repair and rebalancing are ongoing concerns

## 29. When to Use NoSQL

Use when requirements align with a particular model:

- Key-value: direct access, session, cache, cart, idempotency
- Document: bounded aggregates and flexible nested attributes
- Wide-column: massive writes and ordered partition-local queries
- Graph: relationship traversal
- Time-series: timestamped append, retention, and aggregation
- Search: full-text retrieval and relevance

Avoid choosing NoSQL only because:

- The data is "big" without measurement.
- Schema changes are inconvenient.
- Horizontal scale may be needed someday.
- Transactions are assumed to be slow.

## 30. Real-World Example: Product Catalog

Product categories can have different attributes:

```json
{
  "id": "laptop-100",
  "category": "laptop",
  "attributes": {
    "ramGb": 16,
    "cpu": "...",
    "screenInches": 14
  }
}
```

A document store can hold flexible product attributes. A search index supports full-text and faceted search. SQL may still own price contracts, inventory, and orders.

The system must define which store is authoritative and how changes reach derived search documents.

Amazon DynamoDB is one managed key-value/wide-table implementation example. The correct architecture depends on access and consistency needs, not cloud brand.

## 31. Design Guidelines

- Choose the data model from access patterns and invariants.
- Define the atomic aggregate boundary.
- Select partition keys using cardinality, traffic, and growth.
- Keep partitions and documents bounded.
- State consistency behavior per operation.
- Make asynchronous updates idempotent.
- Plan duplicate-data repair and backfill.
- Monitor hot keys and partition skew.
- Understand secondary-index consistency and cost.
- Keep backups independent of replicas.
- Test node loss, rebalancing, and restore.
- Minimize the number of datastore technologies.

## 32. Common Misconceptions

### "NoSQL means no schema"

The schema still exists in application assumptions, validation, indexes, and stored versions.

### "NoSQL means no transactions"

Many NoSQL systems provide atomicity for a key, document, partition, or wider scope. The exact boundary and cost vary.

### "NoSQL is always eventually consistent"

Some operations and systems provide strong or configurable consistency.

### "NoSQL automatically scales every workload"

Bad partition keys, hot data, scatter-gather queries, and unbounded documents still fail at scale.

### "Denormalization is free"

It improves reads by adding write, repair, storage, and consistency work.

### "NoSQL replaces SQL"

They solve different workload shapes and commonly coexist.

## 33. Interview-Ready Summary

NoSQL is a family of non-relational or specialized data models, not one technology. Key-value stores optimize direct lookup, document stores optimize bounded aggregates, wide-column stores optimize partition-local high-scale access, and graph databases optimize relationship traversal. NoSQL systems often make partitioning and replication first-class while narrowing joins, transactions, or ad hoc queries. Successful design depends on access patterns, atomic boundaries, partition keys, consistency requirements, hotspot control, and repair. Schema and correctness still exist even when the database does not enforce a rigid table schema.

## 34. Popular Interview Questions

### 1. What is NoSQL?

Expected answer: A broad family of databases using key-value, document, wide-column, graph, or specialized models rather than a relational table-and-join interface as the primary model.

### 2. What are the main NoSQL types?

Expected answer: Key-value, document, wide-column, and graph; explain the access pattern each optimizes.

### 3. SQL vs NoSQL: how do you choose?

Expected answer: Compare relationships, constraints, transactions, query flexibility, aggregate boundaries, partitioning, consistency, scale, and operational cost.

### 4. Does NoSQL have a schema?

Expected answer: Yes. It may be enforced by application validation rather than rigid table DDL, but fields, types, versions, and indexes still form a schema.

### 5. Embedding vs referencing in a document database?

Expected answer: Embed bounded child data read and changed with one parent; reference shared, independently changing, or unbounded entities.

### 6. What is a partition key?

Expected answer: The key used to place data on a partition/node. It must support common queries and distribute data and traffic evenly.

### 7. Why is access-pattern-first modeling important?

Expected answer: Many NoSQL stores cannot efficiently answer arbitrary filters or joins, so tables/documents/indexes are designed for known reads and writes.

### 8. Does NoSQL support transactions?

Expected answer: Often yes within a key, document, partition, or even multiple records, but scope, latency, and coordination cost vary.

### 9. What is eventual consistency?

Expected answer: Replicas or derived views may temporarily differ after a write but converge when updates stop and repair/replication succeeds.

### 10. What is a hot partition?

Expected answer: One partition receives disproportionate traffic or data because of key choice or popularity, limiting system throughput despite spare nodes.

### 11. What are secondary-index trade-offs in NoSQL?

Expected answer: More query flexibility at the cost of write/storage amplification, index lag, global scatter, hot values, and additional consistency semantics.

### 12. Why is denormalization common in NoSQL?

Expected answer: It serves known reads without joins or cross-partition calls, trading simpler reads for duplicate-data maintenance.

### 13. How do distributed NoSQL databases recover divergent replicas?

Expected answer: Depending on design, quorum operations, read repair, anti-entropy, version metadata, conflict resolution, and background reconciliation.

### 14. What is polyglot persistence?

Expected answer: Using several datastore models for different workloads, gaining fit but increasing operational and synchronization complexity.

### 15. When should you avoid NoSQL?

Expected answer: When relational constraints, flexible queries, joins, and multi-record transactions dominate and no measured partition-scale problem justifies a specialized model.
