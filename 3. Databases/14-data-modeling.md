# Data Modeling

## 1. What Data Modeling Is

**Data modeling** is the process of translating business concepts, rules, relationships, and access patterns into structures a datastore can preserve and query.

It answers:

- What facts exist?
- Which facts have identity?
- How are they related?
- What must be unique or valid?
- What changes together atomically?
- Which queries and writes must be fast?
- How does data grow and expire?
- Which system is authoritative?

A good data model protects correctness and supports the workload without unnecessary complexity.

## 2. Why Data Modeling Matters

A database product cannot rescue a poor model.

Bad modeling causes:

- Duplicate or conflicting facts
- Expensive queries
- Hot partitions
- Unbounded records
- Difficult schema changes
- Incorrect transaction boundaries
- Data leakage between tenants
- Inability to answer business questions
- Complex synchronization across stores

Modeling should happen before index and database selection, then be refined using physical constraints.

## 3. Start with Requirements, Not Tables

Example product: food delivery.

Business questions:

- Who is the customer?
- Which restaurant owns each menu item?
- What price did the customer agree to?
- What is the current order status?
- Can one payment apply to several attempts?
- How is driver assignment represented?
- Which history must be retained?

Access patterns:

- Fetch order by ID.
- List recent orders for a customer.
- List active orders for a restaurant.
- Find available drivers near a location.
- Reconcile payment status.

The model must support both facts and usage.

## 4. Conceptual, Logical, and Physical Models

### Conceptual model

High-level business entities and relationships.

```text
Customer places Order
Order contains Items
Restaurant fulfills Order
Driver delivers Order
```

### Logical model

Attributes, identifiers, cardinality, constraints, and aggregate boundaries independent of one storage engine.

### Physical model

Actual tables, documents, partition keys, indexes, types, and storage decisions for a selected database.

Keeping these levels separate prevents infrastructure details from distorting domain understanding too early.

## 5. Entities, Value Objects, and Events

### Entity

Has stable identity over time.

Examples: customer, order, product.

### Value object

Defined by its values and often embedded.

Examples: money amount and currency, shipping address snapshot.

### Event

Represents something that happened.

Examples: order placed, payment authorized, package delivered.

Do not force every concept into one mutable entity table. Historical events and immutable snapshots often have different lifecycle and query needs.

## 6. Identity and Keys

Keys can be:

- Surrogate: generated ID with no business meaning
- Natural: business value such as country code
- Composite: combination such as `(tenant_id, external_id)`

Good identifiers are stable and safe to expose only when intended.

Questions:

- Must IDs be generated offline?
- Must they sort by creation time?
- Can clients guess them?
- Are they globally or tenant unique?
- Will they be used as partition keys?
- How large will indexes become?

Do not use sensitive values such as email as the primary identity merely for convenience.

## 7. Relationships and Cardinality

Define:

- One-to-one
- One-to-many
- Many-to-many
- Optional vs required
- Bounded vs unbounded

Example:

```text
Customer 1 -> many Orders
Order 1 -> many OrderItems
Product many <-> many Categories
```

Cardinality affects storage:

- A bounded list can be embedded.
- An unbounded relationship should usually be a separate collection/table.
- A many-to-many relationship may need an explicit edge/junction model.

## 8. Invariants

An invariant must always hold according to the business contract.

Examples:

- Email is unique within a tenant.
- Inventory cannot be reserved below zero.
- Order total equals accepted item-price snapshots plus charges.
- A payment idempotency key cannot create two charges.
- An order cannot move from `CANCELLED` back to `PAID`.

For each invariant, decide:

- Where is it enforced?
- What must be atomic?
- What happens under concurrent requests?
- Can it be repaired later, or must it never be violated?

Strong invariants should fit within a database constraint, conditional write, or transaction when possible.

## 9. Access Patterns

List operations with:

- Filter keys
- Sort order
- Expected result size
- Read/write frequency
- Latency target
- Consistency requirement
- Growth rate

Example:

| Operation | Key/filter | Order | Expected size |
|---|---|---|---:|
| Get order | order ID | none | 1 |
| Customer history | customer ID | newest first | 20/page |
| Pending center orders | center + status | oldest first | 100/page |
| Daily sales | date + store | aggregate | one row/store |

Access patterns drive indexes, partition keys, denormalization, and specialized views.

## 10. Read and Write Paths

For every important operation, trace:

```text
Request -> validation -> authoritative write -> indexes/derived views -> response
```

Ask:

- How many records change?
- Is the change synchronous?
- What is acknowledged to the caller?
- Which derived copies can lag?
- How are retries deduplicated?
- How is partial failure repaired?

A model is incomplete if it only describes stored shape but not update semantics.

## 11. Relational Modeling

Relational models usually begin normalized:

```text
customers(id, ...)
orders(id, customer_id, ...)
order_items(order_id, product_id, quantity, unit_price)
products(id, ...)
```

Use:

- Primary keys for identity
- Foreign keys for relationships
- Unique constraints for business uniqueness
- Check constraints for local invariants
- Transactions for related changes
- Indexes for access patterns

Advantages:

- Flexible joins and queries
- Central constraints
- Lower duplication

Trade-offs:

- Join and transaction cost
- Schema migration
- Distributed sharding complexity

## 12. Document Modeling

A document groups a bounded aggregate:

```json
{
  "orderId": "847",
  "customerId": "42",
  "status": "PAID",
  "items": [
    {"productId": "100", "quantity": 2, "unitPrice": 1250}
  ]
}
```

Embed values read and changed together. Reference shared or unbounded entities.

Avoid:

- Unbounded arrays of comments, events, or followers
- Copying rapidly changing shared facts into millions of documents without a repair strategy
- One giant user document containing unrelated domains

Document boundaries should match atomicity and access, not simply API response shape.

## 13. Key-Value Modeling

The key is part of the model:

```text
cart:{userId}
idempotency:{tenantId}:{key}
rate:{userId}:{minuteBucket}
```

Design:

- Namespace and ownership
- Value size
- TTL
- Atomic operations
- Hot-key risk
- Scan/list requirements
- Version format

Do not rely on full key scans as a primary production query unless the datastore explicitly supports the scale.

## 14. Wide-Column Modeling

Model one table per important query when needed.

Example:

```text
orders_by_customer
partition key: customer_id
clustering: created_at DESC, order_id
```

Another query may need:

```text
pending_orders_by_center
partition key: center_id + day_bucket
clustering: created_at ASC, order_id
```

Data is duplicated to avoid cross-partition scans. Writes must update each view idempotently and repair failures.

## 15. Partition-Key Design

A partition key must balance:

- Query locality
- Traffic distribution
- Data distribution
- Atomic boundary
- Partition size

Example bad key:

```text
partition = country
```

if most users are in one country.

Potential improvement:

```text
partition = hash(user_id)
```

But hashing may make country-wide queries scatter across every partition. There is no perfect key; choose according to dominant access and add derived views for other queries.

## 16. Time Bucketing

Time-series or event data can create unbounded partitions.

Instead of:

```text
partition = device_id
```

use:

```text
partition = device_id + month
```

Benefits:

- Bounded partition size
- Efficient time-range pruning
- Easier retention deletion

Trade-offs:

- Queries spanning buckets contact several partitions.
- Bucket size must fit traffic distribution.
- Current bucket can still become hot.

## 17. Historical Snapshot vs Current Reference

Suppose a product name changes after purchase.

An order usually needs the purchased snapshot:

```text
product_id: 100
product_name_at_purchase: "Mechanical Keyboard"
unit_price_at_purchase: 2500
```

The current catalog remains a separate authoritative record.

This is intentional duplication, not accidental inconsistency. Define whether each field is:

- Current reference
- Historical snapshot
- Derived display value
- Authoritative fact

## 18. Money Modeling

Represent money with:

- Currency
- Exact decimal or integer minor units
- Rounding policy
- Tax/fee components
- Exchange-rate source and time when conversion occurs

Example:

```json
{"currency":"INR","amountMinor":250000}
```

Do not store monetary values in binary floating point. Do not add amounts in different currencies without explicit conversion.

## 19. Time Modeling

Distinguish:

- Event time: when the business event occurred
- Processing time: when the system processed it
- Created/updated timestamps
- Effective-from/effective-to business validity
- Time zone for human schedules

Store instants in a consistent absolute representation, commonly UTC, while retaining the relevant named time zone for recurring local schedules.

Clock timestamps alone do not guarantee distributed event order. Use versions or sequence numbers where order matters.

## 20. State Machines

Model lifecycle transitions explicitly:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PAID
    PENDING --> CANCELLED
    PAID --> FULFILLING
    FULFILLING --> SHIPPED
    SHIPPED --> DELIVERED
```

Enforce allowed transitions using conditional updates or transactions:

```sql
UPDATE orders
SET status = 'PAID'
WHERE id = ? AND status = 'PENDING';
```

A generic free-form status string without transition rules invites invalid states.

## 21. Mutable State vs Event History

### Current-state model

One row/document contains the latest state.

Advantages:

- Simple reads
- Compact

### Event-history model

Append state transitions as events.

Advantages:

- Audit and reconstruction
- Temporal analysis

Costs:

- Rebuilding current state
- Event versioning
- Storage growth
- Correction semantics

Many systems use both: current table for fast access and immutable audit/event history for traceability.

## 22. Soft Delete, Hard Delete, and Archive

### Hard delete

Remove data physically.

### Soft delete

Mark with `deleted_at` or status.

Benefits:

- Recovery and audit

Costs:

- Every query must exclude deleted data.
- Unique constraints become complex.
- Storage keeps growing.
- Privacy deletion may require physical removal.

### Archive

Move old data to a cheaper or separate store while preserving defined access.

Choose from legal, product, operational, and performance requirements. Soft delete is not a substitute for a retention policy.

## 23. Multi-Tenant Modeling

Common models:

- Shared tables with `tenant_id`
- Separate schema per tenant
- Separate database per tenant
- Hybrid tiers for large or regulated tenants

Shared-table requirements:

- Include tenant identity in unique constraints and indexes.
- Enforce tenant filters centrally.
- Prevent cross-tenant cache keys.
- Consider row-level security where appropriate.
- Handle noisy-neighbor tenants.

Example:

```sql
UNIQUE (tenant_id, external_order_id)
```

Never trust a tenant ID from the client without authorization.

## 24. Data Ownership

In a service-oriented architecture, one service should be authoritative for a domain's data.

Example:

- Customer service owns customer profile.
- Order service owns order lifecycle.
- Inventory service owns reservations and available quantity.

Other services consume APIs or events and may hold derived copies.

Directly writing another service's tables creates hidden coupling and bypasses invariants.

Ownership does not require a separate physical database on day one. Logical boundaries can precede physical separation.

## 25. Derived Data

Examples:

- Search index
- Materialized view
- Cache
- Analytics table
- Recommendation features

For each derived store define:

- Authoritative source
- Update mechanism
- Expected lag
- Idempotency
- Replay/backfill
- Deletion propagation
- Reconciliation
- Behavior when stale or unavailable

Derived data should be rebuildable from a source of truth when feasible.

## 26. Schema Evolution

A safe additive evolution:

1. Add an optional field/column.
2. Deploy readers that tolerate old and new records.
3. Deploy writers for the new value.
4. Backfill old data in bounded batches.
5. Verify completeness.
6. Make stricter constraints only after all data is ready.
7. Remove old fields in a later compatibility window.

This **expand-and-contract** approach allows mixed application versions.

Avoid rename/drop/type-change operations that break old code immediately.

## 27. Data Validation Layers

- Client validation: user experience
- API validation: request contract
- Domain validation: business rules
- Database constraints: shared invariants
- Reconciliation: detect drift after asynchronous or external work

No single layer replaces all others. Database constraints protect against concurrent and alternate writers, while domain logic expresses context-rich rules.

## 28. Data Size and Growth Estimation

Estimate:

```text
rows/day = writes/second x 86,400
annual raw bytes = rows/day x bytes/row x 365
```

Then include:

- Indexes
- Replication copies
- Logs
- Temporary compaction/build space
- Backups
- Growth and retention

Example:

```text
10,000 events/sec x 86,400 = 864 million events/day
```

This scale may require partitioning, aggregation, compression, and retention from the beginning.

## 29. Query Result Boundaries

Every collection query needs a bound:

- Page size
- Cursor
- Time range
- Tenant scope
- Maximum aggregation window
- Timeout or cost budget

"Get all events for device" becomes unsafe after years of data. Model explicit time windows and pagination.

## 30. Security and Privacy Modeling

Classify fields:

- Public
- Internal
- Personal data
- Secret credentials
- Financial/regulated data

Design:

- Least-privilege access
- Field/token encryption where required
- Hashing for passwords and verifiable secrets
- Retention and deletion
- Audit access
- Data residency
- Safe test data
- Redacted logs and derived views

Do not place secrets in generic JSON blobs that bypass field-level governance.

## 31. Real-World Example: Social Comments

Requirements:

- Add a comment to a post.
- List comments by post in chronological order.
- Moderate or delete a comment.
- Show author display information.
- Support millions of comments on popular posts.

Possible model:

```text
comments(
  comment_id,
  post_id,
  author_id,
  body,
  created_at,
  moderation_status
)
```

Access index/partition order:

```text
(post_id, created_at, comment_id)
```

Do not embed an unbounded comments array inside the post document. Cache or copy display names only with clear staleness behavior. Store text normally with transport/storage encryption; use field-level encryption only when confidentiality requirements justify the loss of search and moderation capability.

## 32. Modeling Review Checklist

- Entities and identities are clear.
- Relationships and cardinalities are known.
- Invariants have enforcement locations.
- Atomic boundaries match transactions.
- Access patterns have indexes/keys.
- Results and aggregates are bounded.
- Partition keys distribute data and traffic.
- Historical snapshots are distinguished from current references.
- Schema evolution supports mixed versions.
- Tenant isolation is enforced.
- Derived stores have rebuild and reconciliation paths.
- Retention, deletion, backup, and restore are defined.
- Sensitive fields are classified.
- Growth estimates include indexes, replicas, and logs.

## 33. Advantages of Good Data Modeling

- Correctness rules are explicit
- Predictable query performance
- Easier schema evolution
- Lower duplicate-data confusion
- Clear ownership and source of truth
- Better partition and index choices
- Safer security and retention
- Easier recovery and reconciliation

## 34. Trade-Offs

No model optimizes every property:

- Normalization reduces duplication but adds joins.
- Denormalization speeds reads but adds write consistency work.
- Large aggregates simplify atomicity but create hot/unbounded records.
- Fine-grained entities improve independent updates but add round trips.
- Hash partitioning distributes writes but makes range queries scatter.
- Time buckets bound data but require multi-bucket reads.

State the chosen optimization and accepted cost.

## 35. Design Guidelines

- Begin with business invariants and access patterns.
- Keep conceptual, logical, and physical decisions distinct.
- Use stable identifiers.
- Bound every collection and aggregate.
- Fit critical invariants inside native transaction boundaries.
- Normalize authoritative facts; denormalize measured reads deliberately.
- Choose partition keys using traffic, not only data count.
- Separate current state, historical snapshots, and events.
- Make ownership and source of truth explicit.
- Plan schema evolution before the first breaking change.
- Design retention, backup, restore, and privacy deletion together.
- Review the model using realistic growth estimates.

## 36. Common Misconceptions

### "Data modeling means drawing an ER diagram"

An ER diagram helps, but complete modeling includes invariants, access patterns, atomicity, partitioning, lifecycle, security, and evolution.

### "One model should support every query efficiently"

Different queries may need indexes, derived views, search systems, or duplicated read models.

### "A flexible document removes migration work"

Readers and indexes still depend on field versions and types. Evolution is moved into application logic, not eliminated.

### "Denormalization is bad modeling"

Accidental duplication is bad. Intentional, owned, repairable denormalization can be the correct read optimization.

### "A UUID is automatically a good partition key"

It may distribute well but can destroy query locality. Key selection must serve both distribution and access patterns.

### "Soft delete solves compliance"

It retains data and may conflict with required deletion. Retention and erasure policies must be explicit.

## 37. Interview-Ready Summary

Data modeling transforms business entities, invariants, relationships, access patterns, transaction boundaries, growth, and lifecycle into a physical storage design. Relational models use keys, constraints, normalization, joins, and indexes; NoSQL models often organize bounded aggregates and query-specific partitions. Strong models identify authoritative facts, historical snapshots, derived copies, tenant boundaries, and schema evolution. Every optimization has a trade-off: normalization versus read joins, denormalization versus repair, locality versus distribution, and atomic aggregates versus unbounded growth.

## 38. Popular Interview Questions

### 1. How do you start data modeling in a system design interview?

Expected answer: Identify entities, relationships, invariants, access patterns, read/write frequency, atomic operations, growth, retention, and consistency before choosing tables or products.

### 2. What is the difference between conceptual, logical, and physical models?

Expected answer: Conceptual describes business concepts, logical adds attributes/relationships/invariants, and physical selects tables/documents/keys/indexes for a database.

### 3. How do you choose a primary key?

Expected answer: Consider stability, uniqueness scope, generation, size, ordering, exposure, and whether it also serves partitioning and query locality.

### 4. How do access patterns affect data modeling?

Expected answer: Filters, sort, cardinality, latency, and consistency determine indexes, partition keys, embedded boundaries, and derived query models.

### 5. How do you model many-to-many relationships?

Expected answer: A junction/edge relation with both identities, attributes, constraints, and indexes in each required traversal direction.

### 6. When do you embed or reference data?

Expected answer: Embed bounded data owned/read/changed with one aggregate; reference shared, independently changing, or unbounded data.

### 7. How do you choose a partition key?

Expected answer: Balance query locality, high cardinality, traffic distribution, partition size, atomicity, and future rebalancing; test skew with realistic data.

### 8. How do you model historical values such as product price in an order?

Expected answer: Store an immutable snapshot at purchase plus the product reference; do not depend on the mutable current catalog for historical truth.

### 9. How do you model status transitions safely?

Expected answer: Define a state machine and use conditional updates or transactions that allow only valid previous-to-next transitions.

### 10. How do you model multi-tenant data?

Expected answer: Choose shared/schema/database isolation, include tenant in keys and constraints, enforce authorization, prevent cross-tenant caches, and isolate noisy tenants.

### 11. What is the source of truth?

Expected answer: The authoritative system for a fact. Caches, search indexes, materialized views, and analytics are derived copies with defined lag and rebuild.

### 12. How do you evolve a schema without downtime?

Expected answer: Expand with compatible fields, deploy tolerant readers and new writers, backfill in batches, validate, then contract old fields later.

### 13. How do you model an unbounded list such as comments?

Expected answer: Separate records partitioned/indexed by parent and stable ordering, with cursor pagination; do not place an unlimited array in one document.

### 14. Current-state table or event history?

Expected answer: Current state optimizes reads; event history provides audit/reconstruction. Many systems keep both with a defined update relationship.

### 15. What should a data-model review include?

Expected answer: Invariants, keys, cardinality, access, atomicity, indexes, partitions, hotspots, growth, schema evolution, ownership, derived repair, retention, security, backup, and restore.
