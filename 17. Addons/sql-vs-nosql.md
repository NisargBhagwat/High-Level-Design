# SQL vs NoSQL in System Design

This guide starts from the basics and develops an interview-ready understanding of relational and non-relational databases.

## 1. The Basic Difference

The fundamental difference is how data is modeled, stored, queried, and distributed.

```text
SQL    -> relational data, usually organized into tables
NoSQL  -> non-relational models such as document, key-value,
          wide-column, and graph
```

Neither category is universally better. The choice depends on:

- Data relationships
- Read and write access patterns
- Transaction requirements
- Consistency requirements
- Query flexibility
- Expected scale
- Operational complexity

## 2. What Is a SQL Database?

SQL databases are relational databases. They organize data into tables containing rows and columns.

Example `customers` table:

| customer_id | name | email |
|---:|---|---|
| 1 | Nisarg | nisarg@example.com |
| 2 | Rahul | rahul@example.com |

Example `orders` table:

| order_id | customer_id | amount |
|---:|---:|---:|
| 101 | 1 | 500 |
| 102 | 1 | 900 |

The tables are related through `customer_id`:

```text
customers.customer_id
          |
          v
orders.customer_id
```

SQL retrieves and combines related records:

```sql
SELECT customers.name, orders.order_id, orders.amount
FROM customers
JOIN orders
  ON customers.customer_id = orders.customer_id
WHERE customers.customer_id = 1;
```

Common SQL databases include:

- PostgreSQL
- MySQL
- MariaDB
- Microsoft SQL Server
- Oracle Database
- Amazon Aurora

## 3. What Is a NoSQL Database?

NoSQL means "not only SQL." It describes databases that use non-relational data models.

A document database might store a customer and their orders together:

```json
{
  "customerId": 1,
  "name": "Nisarg",
  "email": "nisarg@example.com",
  "orders": [
    {
      "orderId": 101,
      "amount": 500
    },
    {
      "orderId": 102,
      "amount": 900
    }
  ]
}
```

The application may retrieve this document without joining separate customer and order tables.

Common NoSQL products include:

- MongoDB
- Amazon DynamoDB
- Apache Cassandra
- Redis
- Couchbase
- Neo4j

NoSQL is a category, not one specific database design.

## 4. Main NoSQL Data Models

### 4.1 Document databases

Document databases store JSON-like documents:

```json
{
  "productId": "P101",
  "name": "Laptop",
  "price": 75000,
  "specifications": {
    "ram": "16GB",
    "storage": "512GB"
  }
}
```

Examples:

- MongoDB
- Amazon DocumentDB
- Couchbase

Good use cases:

- Product catalogs with variable attributes
- Content-management systems
- User profiles
- Application configuration
- JSON-oriented APIs

### 4.2 Key-value databases

Key-value databases store a value under a unique key:

```text
Key:   session:user-123
Value: { token, expiry, permissions }
```

Operations are commonly:

```text
PUT(key, value)
GET(key)
DELETE(key)
```

Examples:

- Redis
- Amazon DynamoDB
- Amazon ElastiCache

Good use cases:

- Sessions
- Caching
- Shopping carts
- Counters
- Feature flags
- Fast lookup by known key

### 4.3 Wide-column databases

Wide-column databases store distributed rows whose columns can vary. They are designed for large-scale partitioned workloads.

Examples:

- Apache Cassandra
- Apache HBase
- Google Bigtable

Good use cases:

- Telemetry
- Event ingestion
- Time-series-like records
- High write throughput
- Large datasets accessed by known partition keys

### 4.4 Graph databases

Graph databases represent entities as nodes and relationships as edges:

```text
Nisarg -> FOLLOWS -> Rahul
Rahul  -> WORKS_AT -> Company
Company -> LOCATED_IN -> Mumbai
```

Examples:

- Neo4j
- Amazon Neptune

Good use cases:

- Social networks
- Fraud detection
- Recommendation relationships
- Knowledge graphs
- Network and dependency analysis

## 5. Schema

### 5.1 SQL schema

SQL databases normally define their structure before inserting data:

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

Benefits:

- Strong validation at the database boundary
- Predictable structure
- Data types and constraints
- Easier enforcement of relationships
- Consistent interpretation across applications

Changing a SQL schema usually requires a migration:

```sql
ALTER TABLE customers
ADD COLUMN phone_number VARCHAR(20);
```

Schema migrations require planning for compatibility, deployment order, large-table locking, and rollback.

### 5.2 NoSQL flexible schema

Documents in one collection can have different fields:

```json
{
  "productId": "P1",
  "type": "book",
  "author": "Author A"
}
```

```json
{
  "productId": "P2",
  "type": "laptop",
  "ram": "16GB",
  "storage": "512GB"
}
```

This is useful when entities naturally have variable attributes.

However, "schema-less" does not mean "no schema." The application still expects field names, types, versions, and validation rules. Without discipline, flexible data can become difficult to query and evolve.

## 6. Keys and Constraints in SQL

### Primary key

Uniquely identifies a row:

```sql
customer_id BIGINT PRIMARY KEY
```

### Foreign key

Connects related rows and enforces referential integrity:

```sql
FOREIGN KEY (customer_id)
REFERENCES customers(customer_id)
```

### Unique constraint

Prevents duplicate values:

```sql
email VARCHAR(255) UNIQUE
```

### Check constraint

Enforces a business rule:

```sql
CHECK (amount >= 0)
```

SQL databases are valuable when these relationships and invariants must be enforced centrally rather than only in application code.

## 7. Relationships and Joins

Relational databases model relationships naturally:

```text
Customer
   |
   | one-to-many
   v
Orders
   |
   | one-to-many
   v
Order Items
```

SQL can retrieve related data using joins:

```sql
SELECT
    c.name,
    o.order_id,
    p.product_name,
    oi.quantity
FROM customers c
JOIN orders o
  ON o.customer_id = c.customer_id
JOIN order_items oi
  ON oi.order_id = o.order_id
JOIN products p
  ON p.product_id = oi.product_id
WHERE c.customer_id = 1;
```

NoSQL databases commonly handle relationships by:

- Embedding related data
- Storing references/IDs
- Performing multiple application queries
- Maintaining denormalized read models
- Using a graph database when relationships are the primary query

## 8. Embedding vs Referencing in NoSQL

### Embedding

Store related information inside one document:

```json
{
  "orderId": 101,
  "customer": {
    "customerId": 1,
    "name": "Nisarg"
  },
  "items": [
    {
      "productId": "P1",
      "name": "Book",
      "quantity": 2
    }
  ]
}
```

Advantages:

- One read retrieves the complete object.
- Related data can be updated atomically when it fits one document/item.
- No runtime join is required.

Disadvantages:

- Repeated customer/product data can become stale.
- Documents can grow very large.
- Updating shared information may touch many documents.

### Referencing

Store related IDs:

```json
{
  "orderId": 101,
  "customerId": 1,
  "productIds": ["P1", "P2"]
}
```

Advantages:

- Less duplication
- Shared entities are updated once

Disadvantages:

- Requires multiple reads or application-side joining
- More network calls
- Cross-record consistency can be harder

Choose embedding when related data is usually read together and has a bounded size. Choose references when entities have independent lifecycles, large fan-out, or frequent independent updates.

## 9. Normalization and Denormalization

### Normalization

Normalization stores each fact in one appropriate place:

```text
Customer stored once
Orders reference customer_id
Products stored once
Order items reference product_id
```

Benefits:

- Less duplicated data
- Easier updates
- Stronger integrity
- Lower risk of conflicting copies

Cost:

- Reads may require joins.
- Highly distributed joins can be expensive.

SQL databases commonly favor normalization, though deliberate denormalization is also possible.

### Denormalization

Denormalization intentionally duplicates data to make important reads fast and predictable:

```json
{
  "orderId": 101,
  "customerId": 1,
  "customerName": "Nisarg",
  "total": 500
}
```

Benefits:

- Fewer joins
- Fewer network calls
- Read model matches the access pattern

Costs:

- More storage
- More complex update logic
- Temporary inconsistency between copies

NoSQL designs often denormalize because data is modeled around specific access patterns.

## 10. Query Flexibility

SQL supports expressive and ad hoc queries:

```sql
SELECT department, AVG(salary)
FROM employees
WHERE joining_date >= '2025-01-01'
GROUP BY department
HAVING AVG(salary) > 100000
ORDER BY department;
```

This is useful when:

- Reporting requirements evolve.
- Analysts need exploratory queries.
- Multiple entities must be joined.
- Filtering and aggregation combinations are not fully known in advance.

Many NoSQL systems expect access patterns to be known before the data model is designed.

For DynamoDB, ask first:

```text
What is the partition key?
What is the sort key?
Which exact queries must be efficient?
Which secondary indexes are required?
```

A model optimized for:

```text
Get all orders for customerId
```

may not efficiently support:

```text
Get all orders by product name and delivery city
```

without another index or duplicated access-pattern record.

## 11. Indexes

An index creates an additional data structure that helps locate records without scanning the full dataset.

SQL example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Benefits:

- Faster matching, sorting, and joining for indexed fields

Costs:

- Additional storage
- Slower writes because indexes must be updated
- Operational maintenance

NoSQL databases also use indexes, but available index types and query restrictions depend on the product. In systems such as DynamoDB, primary and secondary key design is central to the entire data model.

Do not add indexes to every field. Index the queries the system actually needs.

## 12. Transactions and ACID

ACID stands for:

- **Atomicity:** All operations commit or none do.
- **Consistency:** Transactions preserve database constraints.
- **Isolation:** Concurrent transactions do not corrupt each other's logical results.
- **Durability:** Committed data survives failure according to the durability guarantee.

Example money transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 'A';

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 'B';

COMMIT;
```

Either both balance changes commit or neither does.

Relational databases have mature support for multi-row and multi-table transactions.

Many modern NoSQL databases also support transactions. However, transaction scope, latency, throughput cost, and cross-partition behavior differ by product.

Therefore:

```text
SQL does not exclusively own transactions.
NoSQL does not automatically mean weak consistency.
```

## 13. Isolation Levels

SQL databases may support multiple transaction isolation levels:

- Read uncommitted
- Read committed
- Repeatable read
- Serializable
- Snapshot isolation, depending on the database

Stronger isolation prevents more concurrency anomalies but can reduce throughput or increase contention.

Examples of anomalies include:

- Dirty reads
- Non-repeatable reads
- Phantom reads
- Lost updates
- Write skew

Database choice alone is insufficient. The application must choose an isolation level appropriate for each invariant.

## 14. SQL Scaling

### 14.1 Vertical scaling

Increase the primary database capacity:

```text
4 CPU / 16 GB -> 16 CPU / 64 GB
```

This is simple but has an upper limit.

### 14.2 Read replicas

Scale read traffic using replicas:

```text
Writes -> Primary
Reads  -> Primary or read replicas
```

Asynchronous replicas may have replication lag, so consistency-sensitive reads may need to go to the primary.

### 14.3 Caching

Frequently requested data can be stored in Redis or another cache:

```text
Application -> Cache -> SQL database on cache miss
```

### 14.4 Table partitioning

A large table can be divided internally by range, list, or hash while remaining one logical table from the application's perspective.

### 14.5 Distributed relational systems

Relational databases can distribute data and computation across nodes. The challenge is preserving joins and transactions across network boundaries, which introduces coordination and latency.

SQL can scale horizontally; it is simply more difficult when arbitrary cross-node joins and globally strong transactions are required.

## 15. NoSQL Scaling

Many NoSQL databases are designed around horizontal distribution:

```text
Node A -> one set of keys
Node B -> another set of keys
Node C -> another set of keys
```

Data placement is often determined by a partition key.

Good partition key properties:

- High cardinality
- Even distribution
- Matches the main access pattern
- Avoids concentrating traffic on one value

Potentially useful key:

```text
userId
```

Potentially dangerous key:

```text
country = "India"
```

If a very large percentage of traffic uses one key, one partition can become overloaded. This is called a **hot partition**.

NoSQL can make distribution natural for known access patterns, but it does not make scaling effortless. Poor keys, large items, unbounded collections, and unsupported queries still cause problems.

## 16. SQL, NoSQL, and Consistency

Avoid this incorrect rule:

```text
SQL   = consistent / CP
NoSQL = inconsistent / AP
```

Reality:

- SQL read replicas can return stale data.
- NoSQL databases can offer strong reads.
- Both categories can support transactions.
- Both can reject operations when quorum is unavailable.
- Both can offer different guarantees by operation or configuration.

Examples:

```text
Payment ledger -> strong consistency
Product catalog -> eventual consistency may be acceptable
View counter -> eventual consistency may be acceptable
```

CAP behavior is determined by what the distributed database does during a network partition, not by whether it uses SQL.

## 17. SQL, NoSQL, and Replication

Both SQL and NoSQL databases can use:

- Primary-replica replication
- Synchronous or asynchronous replication
- Quorum acknowledgement
- Multi-region replication
- Automatic failover

The product's replication topology affects:

- Read freshness
- Write latency
- Failover time
- Data-loss risk
- Partition behavior
- Operational complexity

Do not infer replication behavior from the SQL/NoSQL label alone.

## 18. Comparison Table

| Area | SQL | NoSQL |
|---|---|---|
| Primary model | Tables and relationships | Document, key-value, wide-column, graph |
| Schema | Usually predefined | Usually flexible/application-managed |
| Relationships | Foreign keys and joins | Embedding, references, denormalized views |
| Queries | Flexible SQL and ad hoc queries | Often designed around access patterns |
| Transactions | Mature relational transactions | Product-dependent; many support transactions |
| Integrity | Constraints enforced centrally | Often shared between database and application |
| Data duplication | Usually minimized through normalization | Often intentionally denormalized |
| Horizontal distribution | Supported, potentially complex | Often a primary design goal |
| Best fit | Related data and flexible queries | Predictable specialized access patterns |
| Examples | PostgreSQL, MySQL, Aurora | DynamoDB, MongoDB, Cassandra, Redis |

## 19. When to Choose SQL

Choose SQL when:

- Data has important relationships.
- Multi-record transactions are central.
- Constraints and referential integrity matter.
- Query requirements are complex or likely to evolve.
- Reporting and aggregation are important.
- The workload fits relational modeling naturally.
- Developers and operators benefit from mature SQL tooling.

Common use cases:

- Banking ledger
- Orders and payments
- Inventory and reservations
- Accounting
- Employee management
- Billing
- Enterprise applications

Example relationship chain:

```text
Customer -> Orders -> Payments -> Refunds
```

These entities have important relationships and transaction rules.

## 20. When to Choose NoSQL

Choose a specific NoSQL model when:

- Access patterns are known and predictable.
- Very high horizontal throughput is required.
- Data structure varies significantly.
- Related data can be embedded or denormalized.
- A specialized data model solves the problem naturally.
- Key-based access is more important than ad hoc joins.

Common use cases:

- User sessions
- Caching
- Product catalogs with variable attributes
- Social feeds
- Event and telemetry ingestion
- Large counters
- Shopping carts
- Content and profiles
- Graph relationships

Do not choose NoSQL only because a dataset is described as "big." Size, access patterns, relationships, transactions, and operations all matter.

## 21. Worked Example: E-Commerce

### Orders and payments

Requirements:

- Customer, order, payment, and refund relationships
- Atomic updates
- Strong integrity
- Flexible reporting

Likely choice: PostgreSQL, MySQL, or Aurora.

### Product catalog

Requirements:

- Different product types have different attributes
- Main lookup by product ID/category
- High read volume

Possible choice: document database, DynamoDB, or relational JSON columns depending on query needs.

### Shopping cart

Requirements:

- Fast access by user ID
- Short-lived data
- Simple updates

Possible choice: Redis or DynamoDB.

### Search

Requirements:

- Full-text search
- Relevance ranking
- Filters and facets

Possible choice: OpenSearch, fed asynchronously from the authoritative data store.

The resulting architecture may be:

```text
Orders/payments -> Aurora PostgreSQL
Catalog         -> DynamoDB or document database
Cart/session    -> Redis
Search          -> OpenSearch
Images          -> S3
```

This is called **polyglot persistence**: using different storage technologies for different needs.

## 22. Polyglot Persistence Tradeoffs

Using multiple databases can improve fit and scale, but every database adds:

- Deployment and configuration
- Monitoring and alerting
- Backup and restore procedures
- Security and access control
- Data synchronization
- Failure modes
- Developer knowledge requirements
- Cost

Do not introduce five databases into a small system only because large companies use them.

A strong default is:

```text
Start with one database that satisfies the main invariants.
Add specialized stores only when a measured requirement justifies them.
```

## 23. AWS Service Mapping

| Requirement | Common AWS service |
|---|---|
| Managed PostgreSQL/MySQL/SQL Server/Oracle | Amazon RDS |
| Cloud-optimized relational database | Amazon Aurora |
| Key-value/document access at large scale | Amazon DynamoDB |
| MongoDB-compatible document workloads | Amazon DocumentDB |
| Redis-compatible cache/data store | Amazon ElastiCache |
| Graph database | Amazon Neptune |
| Full-text search and log analytics | Amazon OpenSearch Service |
| Data warehouse and analytical SQL | Amazon Redshift |
| Object storage | Amazon S3 |

### AWS example: relational application

```text
Application
   |
Aurora writer -> writes and consistency-sensitive reads
   |
Aurora readers -> read scaling
```

Read replicas may lag depending on architecture and conditions, so read-after-write requirements must be designed deliberately.

### AWS example: DynamoDB access-pattern design

```text
PK = CUSTOMER#123
SK = ORDER#2026-0001
```

This can efficiently retrieve orders for one customer. Additional query patterns may require secondary indexes or additional denormalized items.

## 24. Common Misconceptions

### Misconception 1: "NoSQL is always faster"

Correction: Performance depends on the data model, indexes, keys, queries, item size, and workload. NoSQL is often fast for the access patterns it was designed to serve.

### Misconception 2: "SQL cannot scale"

Correction: SQL systems can scale vertically, use read replicas and caches, partition tables, and operate as distributed relational databases.

### Misconception 3: "NoSQL has no schema"

Correction: The schema often moves partly into application code. Field types, versions, and validation still need governance.

### Misconception 4: "NoSQL does not support transactions"

Correction: Many modern NoSQL databases support transactions, though scope and performance characteristics vary.

### Misconception 5: "SQL is always strongly consistent"

Correction: Read replicas can be stale, and behavior depends on isolation level, replication, and read routing.

### Misconception 6: "NoSQL is AP and SQL is CP"

Correction: CAP behavior depends on partition handling and configuration, not the data-model category.

### Misconception 7: "Large data automatically requires NoSQL"

Correction: Data volume is only one input. Query patterns, relationships, transactions, consistency, team expertise, and operations determine the choice.

### Misconception 8: "Flexible schema means easier evolution forever"

Correction: Without versioning and validation, applications may need to support many incompatible document shapes.

### Misconception 9: "Joins are always bad"

Correction: Joins are a powerful relational operation. They become problematic mainly when poorly indexed, extremely large, or distributed across nodes without an appropriate design.

## 25. Interview Decision Framework

Ask these questions in order:

1. What are the main entities?
2. What relationships exist between them?
3. What are the exact read and write access patterns?
4. Are multi-record transactions required?
5. Which invariants must never be violated?
6. Is the schema stable or naturally variable?
7. Are joins, aggregations, or ad hoc reporting required?
8. What consistency is required for each operation?
9. What are the expected data size, request rate, and growth?
10. Is the workload read-heavy, write-heavy, or both?
11. How will data and traffic be distributed?
12. What operational complexity can the team support?

### Strong interview answer

> I would use PostgreSQL for orders and payments because the data is relational and requires multi-record ACID transactions and constraints. Read replicas and caching can handle read growth. I would use DynamoDB for high-volume user activity because the access pattern is primarily by user ID, horizontal distribution is important, and temporary denormalization is acceptable. The decision is based on access patterns and invariants, not simply data size.

### Weak interview answer

> I chose NoSQL because it is faster and scales better.

The weak answer does not explain the data model, access pattern, consistency, or transaction requirements.

## 26. Quick Revision Sheet

```text
SQL:
Tables + relationships + joins + constraints + mature transactions

NoSQL:
Specialized models + access-pattern-driven design + flexible distribution
```

- SQL is strong for related data, integrity, transactions, and evolving queries.
- NoSQL is a category containing document, key-value, wide-column, and graph databases.
- NoSQL is strong when a specialized model matches predictable access patterns.
- Flexible schema still requires validation and versioning.
- Normalization reduces duplication; denormalization improves selected reads.
- SQL databases can scale horizontally.
- NoSQL databases can support transactions and strong reads.
- SQL does not automatically mean CP.
- NoSQL does not automatically mean AP.
- Read replicas can return stale data in either category.
- Partition-key design is critical for distributed NoSQL systems.
- Use multiple databases only when the benefit justifies operational complexity.

## 27. Practice Questions

1. What is the fundamental difference between relational and non-relational data models?
2. When should related NoSQL data be embedded rather than referenced?
3. What are the tradeoffs between normalization and denormalization?
4. Why do some NoSQL databases require access patterns before schema design?
5. Why does adding an index improve reads but slow writes?
6. What ACID properties are important for a money transfer?
7. Why can a SQL read replica return stale data?
8. Why does NoSQL not automatically mean AP?
9. What makes a good partition key?
10. When is a graph database better than relational joins?
11. What factors justify using multiple storage technologies?
12. Which database would you choose for orders, sessions, search, and recommendations, and why?

