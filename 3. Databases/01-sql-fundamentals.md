# SQL Fundamentals

## 1. What SQL Databases Are

A **relational database** stores data as relations, commonly represented as tables made of rows and columns. **SQL (Structured Query Language)** is the standard language family used to define, query, modify, and control relational data.

Example table:

| id | customer_id | status | total_amount |
|---:|---:|---|---:|
| 847 | 42 | PAID | 2500.00 |
| 848 | 91 | PENDING | 999.00 |

Relational databases are especially useful when data has clear relationships, correctness constraints, flexible queries, and transactions involving related records.

Examples include PostgreSQL, MySQL, SQL Server, Oracle Database, and managed services built around these engines.

## 2. The Problem SQL Databases Solve

An application can store data in files, but shared mutable data quickly becomes difficult:

- Two processes update the same file concurrently.
- Related records become inconsistent.
- Searching large files becomes slow.
- A crash occurs halfway through an update.
- Duplicate and invalid values appear.
- Every application invents its own query logic.
- Backup and recovery are application responsibilities.

A relational database provides structured schemas, declarative queries, indexes, constraints, concurrency control, transactions, persistence, and recovery.

## 3. Relational Model Mental Model

The application describes **what data it needs**, while the database decides **how to access it** using tables, indexes, statistics, and a query optimizer.

Core ideas:

- A table represents a type of entity or relationship.
- A row represents one record.
- A column represents an attribute with a data type.
- A key identifies or relates records.
- A constraint protects an invariant.
- A query transforms relations into a result.

The physical storage may use pages, trees, logs, caches, and files, but SQL exposes a higher-level relational interface.

## 4. Tables, Rows, and Columns

Example schema:

```sql
CREATE TABLE customers (
    id            BIGINT PRIMARY KEY,
    email         VARCHAR(320) NOT NULL UNIQUE,
    display_name  VARCHAR(100) NOT NULL,
    created_at    TIMESTAMP NOT NULL
);

CREATE TABLE orders (
    id            BIGINT PRIMARY KEY,
    customer_id   BIGINT NOT NULL REFERENCES customers(id),
    status        VARCHAR(30) NOT NULL,
    total_amount  DECIMAL(12, 2) NOT NULL CHECK (total_amount >= 0),
    created_at    TIMESTAMP NOT NULL
);
```

Data types matter because they define:

- Valid values
- Storage representation
- Comparison and sorting behavior
- Arithmetic precision
- Index size and efficiency

For money, use an exact decimal or integer minor-unit representation rather than binary floating point.

## 5. Schema

A schema defines the shape and rules of stored data.

Benefits:

- Invalid structures are rejected centrally.
- Every application shares the same contract.
- Query tools understand types and relationships.
- Migrations are explicit.

Cost:

- Changing schema requires planning.
- Old and new application versions may run simultaneously.
- Large-table migrations can lock, rewrite, or load the database.

A fixed schema does not mean an unchangeable schema. It means changes are controlled and versioned.

## 6. Primary Keys

A **primary key** uniquely identifies each row and cannot be null.

```sql
id BIGINT PRIMARY KEY
```

Good primary keys are:

- Stable
- Unique
- Compact enough for indexes
- Not sensitive business data
- Suitable for distribution requirements

Common choices:

- Auto-incrementing integer
- UUID
- Time-sortable globally unique identifier
- Natural business key when genuinely stable

Trade-off:

- Sequential keys are compact and index-friendly but need coordination for global generation.
- Random identifiers decentralize generation but can fragment ordered indexes and consume more storage.

## 7. Foreign Keys

A **foreign key** requires a referenced row to exist.

```sql
customer_id BIGINT REFERENCES customers(id)
```

It prevents an order from referring to a nonexistent customer.

Benefits:

- Referential integrity enforced centrally
- Fewer orphan records
- Clear relationships

Trade-offs:

- Writes perform additional validation.
- Delete/update behavior must be chosen.
- Cross-shard foreign keys are difficult or unavailable.
- Bulk ingestion may require careful ordering.

Do not remove constraints merely for theoretical speed. Measure first and understand which application process will enforce the invariant instead.

## 8. Other Constraints

### NOT NULL

Requires a value.

### UNIQUE

Prevents duplicate values or combinations.

```sql
UNIQUE (tenant_id, external_reference)
```

### CHECK

Enforces a condition.

```sql
CHECK (quantity > 0)
```

### DEFAULT

Provides a value when omitted. Defaults should be semantically safe, not used to hide missing required input.

Constraints are database-level business safeguards. The application should still validate early for a good user experience.

## 9. CRUD Operations

CRUD means Create, Read, Update, and Delete.

### Create

```sql
INSERT INTO customers (id, email, display_name, created_at)
VALUES (42, 'user@example.com', 'Nisarg', CURRENT_TIMESTAMP);
```

### Read

```sql
SELECT id, display_name
FROM customers
WHERE email = 'user@example.com';
```

### Update

```sql
UPDATE orders
SET status = 'PAID'
WHERE id = 847 AND status = 'PENDING';
```

The status condition makes the transition conditional and can prevent an unexpected overwrite.

### Delete

```sql
DELETE FROM orders
WHERE id = 847;
```

Deletion may be physical, soft, archived, or prohibited according to audit and retention requirements.

## 10. SELECT Query Structure

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
WHERE status = 'PAID'
  AND created_at >= TIMESTAMP '2026-01-01 00:00:00'
GROUP BY customer_id
HAVING COUNT(*) >= 5
ORDER BY order_count DESC
LIMIT 100;
```

Logical responsibilities:

- `FROM`: source relations
- `WHERE`: filter rows
- `GROUP BY`: form groups
- `HAVING`: filter groups
- `SELECT`: choose output expressions
- `ORDER BY`: sort output
- `LIMIT`: bound result count

The optimizer may execute operations in a different physical order while preserving query semantics.

## 11. Relationships

### One-to-one

One user has one profile extension.

Implementation: a foreign key with a unique constraint.

### One-to-many

One customer has many orders.

Implementation: `orders.customer_id` references `customers.id`.

### Many-to-many

Many products belong to many categories.

Implementation: junction table.

```sql
CREATE TABLE product_categories (
    product_id  BIGINT REFERENCES products(id),
    category_id BIGINT REFERENCES categories(id),
    PRIMARY KEY (product_id, category_id)
);
```

## 12. Joins

A join combines related rows.

### INNER JOIN

Returns matching records from both sides.

```sql
SELECT o.id, c.email, o.total_amount
FROM orders o
JOIN customers c ON c.id = o.customer_id;
```

### LEFT JOIN

Returns all rows from the left and matching rows from the right, with nulls when absent.

### RIGHT and FULL OUTER JOIN

Provide other preservation semantics, with support varying by engine.

### CROSS JOIN

Produces combinations of rows. It can become extremely large and should be intentional.

Joins are not inherently slow. Well-modeled joins with appropriate indexes can be efficient. Large unfiltered joins, poor cardinality estimates, missing indexes, or distributed cross-shard joins are difficult.

## 13. Normalization

Normalization separates facts so each is stored in an appropriate place.

Instead of repeating customer email on every order:

```text
customers(id, email)
orders(id, customer_id)
```

Benefits:

- Fewer duplicate facts
- Updates occur in one place
- Stronger consistency
- Less storage duplication

Costs:

- Reads may require joins.
- Some workloads need more queries or complex plans.
- Distributed joins become expensive after sharding.

Normalize for correctness first, then denormalize measured read paths deliberately.

## 14. NULL

`NULL` represents missing or unknown information, not zero or an empty string.

SQL uses three-valued logic. Comparisons such as this are not correct:

```sql
WHERE deleted_at = NULL
```

Use:

```sql
WHERE deleted_at IS NULL
```

Excessive nullable columns may indicate several entity types forced into one table. Use nullability when absence has a clear domain meaning.

## 15. Indexes

Without an index, the database may scan many rows to find a few matches.

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at DESC);
```

This can support:

```sql
SELECT id, status, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

Indexes improve selected reads but cost storage, write work, cache memory, and maintenance. Index design follows query access patterns.

## 16. Transactions

A transaction groups operations into one logical unit.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1 AND balance >= 500;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

Transactions provide controlled atomicity, consistency, isolation, and durability according to engine and configuration.

Applications must keep transactions short. Long transactions hold locks or old versions, increase contention, and complicate recovery.

## 17. Query Processing

At a high level:

1. Parse SQL.
2. Validate names and permissions.
3. Rewrite or simplify expressions.
4. Estimate row counts and costs.
5. Choose access methods and join order.
6. Execute the plan.
7. Return rows.

The query optimizer may choose:

- Table scan
- Index scan or seek
- Nested-loop, hash, or merge join
- Sort or aggregate strategy
- Parallel execution

Use `EXPLAIN` or the engine's plan tool to inspect decisions. Do not guess only from SQL text.

## 18. Database Pages, Buffer Cache, and Disk

Relational databases commonly read and write fixed-size pages rather than individual rows directly.

A buffer cache keeps frequently used pages in memory. Performance depends on:

- Working-set size
- Index size
- Random vs sequential I/O
- Page locality
- Cache hit ratio
- Write-ahead log throughput

A query returning one row can still read many pages if no suitable index exists.

## 19. Write-Ahead Logging

Many SQL databases record changes in a durable log before modified data pages are written to their final locations.

Benefits:

- Crash recovery
- Transaction durability
- Replication stream
- Point-in-time recovery

Acknowledgement semantics matter. A commit acknowledged before the required log is durably persisted can lose data after failure, depending on configuration.

## 20. Concurrency Control

Multiple transactions run simultaneously. Databases coordinate them through mechanisms such as:

- Locks
- Multi-Version Concurrency Control (MVCC)
- Timestamps
- Serialization validation

Goals:

- Protect correctness
- Allow safe concurrency
- Avoid unnecessary blocking

New problems:

- Deadlocks
- Lock waits
- Serialization failures
- Long-running snapshots
- Lost updates under weak application logic

Applications must retry selected transaction failures safely.

## 21. Views

A view is a stored query definition:

```sql
CREATE VIEW active_customers AS
SELECT id, email
FROM customers
WHERE deleted_at IS NULL;
```

Benefits:

- Reusable query abstraction
- Controlled column exposure
- Stable interface over some schema changes

A normal view usually computes from base tables at query time. A materialized view stores the computed result and requires refresh.

## 22. Stored Procedures and Triggers

### Stored procedure/function

Runs logic inside the database.

### Trigger

Automatically runs on data changes.

Potential benefits:

- Enforce logic close to data
- Reduce round trips
- Shared behavior across applications

Risks:

- Hidden side effects
- Harder testing and deployment
- Engine-specific coupling
- Unexpected performance cost

Use them deliberately for strong data-local value, not as an automatic replacement for application services.

## 23. SQL Security Fundamentals

- Use parameterized queries to prevent SQL injection.
- Grant least privilege to application identities.
- Separate administrative and runtime credentials.
- Encrypt transport.
- Encrypt storage and backups according to sensitivity.
- Audit privileged and sensitive operations.
- Avoid returning or logging sensitive columns unnecessarily.
- Rotate secrets and use managed identity where available.

Never construct SQL by concatenating untrusted input.

## 24. Scaling Journey

### Stage 1: One database

Simple, consistent, and easy to operate.

### Stage 2: Optimize

Fix queries, indexes, schema, batching, and connection usage.

### Stage 3: Scale vertically

Add CPU, memory, faster storage, and I/O capacity.

### Stage 4: Cache and read replicas

Offload repeated reads where staleness is acceptable.

### Stage 5: Partition large tables

Improve maintenance, pruning, and data lifecycle.

### Stage 6: Shard when one writer/data node is insufficient

Distribute data across database nodes, accepting routing, cross-shard transaction, rebalancing, and operational complexity.

SQL does not mean "cannot scale." It usually means scaling must preserve relational and transactional semantics deliberately.

## 25. Backup and Recovery

Replication is not backup because accidental deletion or corruption may replicate.

A complete strategy includes:

- Full/base backups
- Incremental or log-based changes
- Point-in-time recovery
- Retention and encryption
- Offsite or independent copies
- Restore testing
- Defined RPO and RTO

An untested backup is only a hope. Recovery exercises verify that data, permissions, dependencies, and procedures work.

## 26. Advantages of SQL Databases

- Strong schemas and constraints
- Flexible declarative queries
- Joins and aggregations
- Mature transactions and concurrency control
- Rich indexing and optimizer capabilities
- Strong ecosystem and tooling
- Good fit for related business data
- Clear integrity enforcement

## 27. Disadvantages and New Problems

- Schema evolution needs coordination.
- Horizontal write scaling is complex.
- Joins over huge or sharded data can be expensive.
- Strong transactions can create contention.
- Poor queries can consume large shared resources.
- One primary can become a write bottleneck.
- Operational tuning requires workload understanding.

These are trade-offs, not reasons to avoid SQL. Choose from requirements and access patterns.

## 28. When to Use SQL

Strong fit:

- Payments and financial ledgers
- Orders and inventory
- User and organization data
- Systems with relationships and constraints
- Reporting over structured operational data
- Workflows requiring multi-row transactions
- Applications with evolving query needs

Consider another model or complementary system when:

- Access is almost entirely key-value at extreme scale.
- Flexible nested documents are the natural aggregate.
- Graph traversal dominates.
- Full-text relevance search dominates.
- Time-series ingestion and retention dominate.

Large systems commonly use SQL as one component alongside caches, search engines, object storage, and specialized databases.

## 29. Real-World Example: Order Placement

Tables:

```text
customers
products
inventory
orders
order_items
payments
```

Order creation may require:

1. Insert order.
2. Insert order items.
3. Conditionally reserve inventory.
4. Record payment intent.
5. Commit related local changes atomically.

External payment execution cannot usually be one database transaction. Use a durable workflow, idempotency, and reconciliation for cross-system work.

Amazon RDS is one managed SQL implementation example; the relational concepts apply regardless of hosting.

## 30. Design Guidelines

- Model business invariants explicitly.
- Use constraints where the database can enforce correctness.
- Select data types carefully.
- Index real query patterns.
- Keep transactions short and bounded.
- Inspect query plans before optimizing.
- Use parameterized SQL.
- Bound result sets and paginate large collections.
- Use connection pools with strict limits.
- Monitor latency, locks, I/O, cache, connections, replication, and storage growth.
- Test schema migrations with production-scale data.
- Maintain and restore backups.
- Scale from measured bottlenecks, not assumptions.

## 31. Common Misconceptions

### "SQL is the database"

SQL is a language and relational databases are systems implementing relational and transactional behavior.

### "Joins are always slow"

Appropriate joins with good indexes and cardinality estimates can be efficient. Data size, selectivity, distribution, and plan matter.

### "NoSQL has no schema"

Every application has a schema, even when it is enforced by code rather than the database.

### "Foreign keys are unnecessary if the application validates"

Concurrent writers, bugs, scripts, and migrations can bypass one code path. Database constraints provide a final shared safeguard where practical.

### "Replication is backup"

Replicas reproduce live changes, including destructive ones. Backups preserve recoverable history.

### "SQL databases cannot scale"

They scale through optimization, vertical capacity, caching, replicas, partitioning, and sharding, with different complexity at each stage.

## 32. Interview-Ready Summary

SQL databases organize typed relational data in tables and use keys, constraints, joins, indexes, transactions, and declarative queries. The optimizer selects physical access plans, while logs and concurrency control provide recovery and transactional behavior. SQL is especially strong for related data, flexible querying, and correctness constraints. Scaling begins with modeling, query/index optimization, and vertical resources, then adds caching, replicas, partitioning, and only later sharding. Its main trade-offs are schema migration, contention, and the complexity of distributed writes and joins.

## 33. Popular Interview Questions

### 1. What is a relational database?

Expected answer: A system organizing data into relations with typed attributes, keys, constraints, and operations that combine relations declaratively.

### 2. What is the difference between a primary key and a unique key?

Expected answer: Both enforce uniqueness; a table has one designated primary key identifying rows, while it can have several unique constraints. Null behavior depends on the engine.

### 3. What is a foreign key?

Expected answer: A constraint requiring referenced values to exist, protecting referential integrity and defining update/delete behavior.

### 4. Explain one-to-one, one-to-many, and many-to-many relationships.

Expected answer: One-to-one uses a unique reference, one-to-many places a foreign key on the many side, and many-to-many uses a junction table.

### 5. What is normalization?

Expected answer: Structuring facts to reduce duplication and update anomalies, usually separating entities and relationships into related tables.

### 6. What is a join?

Expected answer: A relational operation combining rows based on a condition. Explain inner and outer joins and the role of indexes and cardinality.

### 7. Why use indexes?

Expected answer: To avoid scanning all rows for common filters, ordering, and joins, at the cost of storage, write amplification, and maintenance.

### 8. What is a transaction?

Expected answer: A group of operations treated as one logical unit with guarantees defined by atomicity, consistency, isolation, and durability.

### 9. How does a query optimizer work?

Expected answer: It parses the query, estimates cardinality and costs using statistics, compares access/join strategies, and chooses an execution plan.

### 10. What is a write-ahead log?

Expected answer: A durable sequential record of changes written before final data pages, supporting crash recovery, replication, and point-in-time restore.

### 11. Why are long transactions harmful?

Expected answer: They retain locks or old versions, increase contention and storage, delay cleanup, and create larger rollback/recovery work.

### 12. How do you prevent SQL injection?

Expected answer: Parameterized statements, safe query builders, validation, and least-privilege database identities; never concatenate untrusted input.

### 13. How do you scale a SQL database?

Expected answer: Optimize schema/queries/indexes and connections, scale vertically, cache repeated reads, add eligible read replicas, partition, and shard only when justified.

### 14. When would you choose SQL over NoSQL?

Expected answer: When relationships, constraints, flexible queries, joins, and multi-record transactions are important and the relational model fits the domain.

### 15. Is a database replica a backup?

Expected answer: No. Replication improves availability/read capacity but copies deletion and corruption. Backups provide historical recovery.
