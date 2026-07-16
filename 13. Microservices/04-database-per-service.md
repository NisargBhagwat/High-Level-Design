# Database per Service

## 1. What Database per Service Means

Database per service means each service privately owns the data required for its capability. Other services cannot read or write that storage directly.

~~~mermaid
flowchart LR
    O["Order service"] --> OD[("Order data")]
    I["Inventory service"] --> ID[("Inventory data")]
    P["Payment service"] --> PD[("Payment data")]
    O -->|"API / command"| I
    I -. "Event" .-> O
~~~

It is an ownership rule, not necessarily one physical database server for every service.

## 2. The Problem with a Shared Database

~~~mermaid
flowchart TB
    O["Order service"] --> D[("Shared schema")]
    I["Inventory service"] --> D
    P["Payment service"] --> D
    R["Reporting service"] --> D
~~~

Problems:

- Any service can change another service's state.
- Schema changes require coordinated releases.
- Business rules are bypassed through direct SQL.
- One query/index/lock affects all services.
- Ownership and audit are unclear.
- Services cannot choose storage/scaling independently.
- Database failure remains one large blast radius.

Separate processes over one globally writable schema are usually a distributed monolith.

## 3. Ownership Rules

For each data element define:

- Authoritative service
- Allowed writers
- Public read/query contract
- Published events
- Copies/projections and freshness
- Retention/deletion
- Backup/restore owner

Strong rule:

~~~text
Only the owning service mutates its private data.
~~~

Administrative scripts, analytics, and migrations should not become permanent backdoors around the owner.

## 4. Logical vs Physical Isolation

Possible levels:

### Separate tables/schema

One database cluster, separate credentials and ownership.

**Pros:** low cost, simple operations.  
**Cons:** shared capacity/failure, DBA access, cross-schema temptation.

### Separate database on shared server/cluster

More isolation of schema/credentials, shared infrastructure.

### Separate database cluster

Stronger performance, failure, upgrade, and security isolation.

**Cost:** more infrastructure, connections, backup, monitoring, minimum capacity.

Start with enough isolation to enforce ownership. Physical separation follows security, scale, availability, and operational needs.

## 5. Private Data Does Not Mean Hidden Capability

Other services obtain data through:

### Synchronous API

Use for fresh on-demand decisions.

### Published events

Use to build local projections and react to changes.

### API composition

An aggregator/BFF calls several services and combines results.

### Read model/materialized view

Consumer owns a query-optimized copy.

### Analytics pipeline

Export governed data to warehouse/lake for cross-domain analysis.

Do not solve every cross-service query by granting SQL access.

## 6. No Cross-Service Foreign Keys

A database cannot normally enforce a foreign key across private service stores:

~~~text
order.customer_id -> account service
~~~

Instead:

- Store stable external identifier.
- Validate through service/API when required.
- Use events/projection for local existence/status.
- Handle deletion and stale reference explicitly.
- Reconcile inconsistencies.

Not every reference must be immediately valid. Define the business invariant and failure behavior.

## 7. Cross-Service Joins

Requirement:

~~~text
Show order + customer name + payment status
~~~

Options:

### API composition

Call Orders, Accounts, Payments and merge.

**Pros:** fresh, simple for small fan-out.  
**Cons:** latency, availability, N+1, partial failure.

### Local read model

Consume events into a screen/report projection.

**Pros:** fast one-store query, decoupled reads.  
**Cons:** eventual consistency, duplication, rebuild/versioning.

### Data warehouse/lake

Good for large analytical joins, not low-latency transaction decisions.

Choose by freshness, latency, scale, and correctness.

## 8. CQRS and Read Models

Command side owns authoritative writes/invariants. Query side can maintain denormalized views.

~~~mermaid
flowchart LR
    C["Order command"] --> O["Order service"]
    O --> D[("Order DB")]
    O --> X["Order events"]
    X --> R["Order history projector"]
    R --> V[("Customer order view")]
    Q["Query API"] --> V
~~~

Read model may combine fields from several services.

It is a derived copy:

- Must be rebuildable/reconcilable.
- Has explicit freshness.
- Must handle duplicates/out-of-order events.
- Does not become a hidden write owner.

## 9. Data Duplication Is Intentional

An order may store:

~~~json
{
  "productId": "prod_42",
  "productNameAtPurchase": "Keyboard",
  "unitPriceAtPurchase": 2500
}
~~~

Catalog remains owner of current product definition. Order owns the historical commercial snapshot.

Duplication is correct when meanings differ by context or history.

Risks:

- Staleness
- Storage
- Privacy deletion propagation
- Schema/event evolution
- Reconciliation

## 10. Distributed Transactions

One business action may span services:

~~~text
create order
reserve inventory
authorize payment
~~~

There is no single local ACID transaction across private databases.

Use:

- Local transaction per service
- Saga orchestration or choreography
- Idempotent commands/handlers
- Compensation
- Outbox/inbox
- Timeouts and retry policy
- Reconciliation

Two-phase commit may exist in some systems but adds coordinator/availability/operational coupling and is uncommon across independently owned services.

## 11. Saga Example

~~~mermaid
stateDiagram-v2
    [*] --> OrderPending
    OrderPending --> InventoryReserved
    InventoryReserved --> PaymentAuthorized
    PaymentAuthorized --> OrderConfirmed
    InventoryReserved --> InventoryReleased: payment failed
    OrderPending --> OrderRejected: inventory failed
~~~

Compensation is a new business action:

- Release inventory
- Void/refund payment
- Cancel order

It may fail and require retry/reconciliation. It is not database rollback through time.

## 12. Transactional Outbox

Problem:

~~~text
commit order, then publish event
crash between them -> event lost
~~~

Solution:

~~~text
one local transaction:
  write order
  write outbox event

publisher later sends outbox event
~~~

Publisher can send duplicates, so consumer remains idempotent.

Outbox preserves atomic local state plus publication intent; it does not provide exactly-once end-to-end effects.

## 13. Inbox and Idempotent Consumer

Consumer receives at-least-once messages:

~~~sql
BEGIN;
INSERT INTO processed_messages (consumer, message_id)
VALUES (:consumer, :message_id)
ON CONFLICT DO NOTHING;

-- If inserted, apply local business change.
COMMIT;
~~~

Dedup marker and local effect should commit together.

For permanent business uniqueness, add domain constraints, not only expiring message IDs.

## 14. Polyglot Persistence

Each service can choose storage by access pattern:

- Orders: relational transactions
- Sessions: key-value store
- Search: inverted index
- Metrics: time-series database
- Relationships: graph database
- Media: object storage

Benefits:

- Fit to workload
- Independent scale/upgrade

Costs:

- More expertise, backups, security, drivers, incidents
- Data movement and governance

Use a supported technology portfolio. Do not choose a new database per service merely for novelty.

## 15. Schema Evolution

Service controls its storage schema and public contracts independently.

Safe migration:

~~~text
expand -> deploy compatible code -> backfill
-> switch reads/writes -> verify -> contract/remove
~~~

Events/read models may still contain old schemas. Preserve compatibility through:

- Additive event changes
- Versioned adapters
- Dual read/write temporarily
- Replay/rebuild plan

Internal schema change should not force all consumers to deploy.

## 16. Backup and Restore

Independent databases create consistency questions:

- Orders restored to 10:00
- Payments restored to 10:05
- Inventory restored to 09:55

Service-level backup is not enough for a business workflow.

Plan:

- Per-service RPO/RTO
- Event-log/outbox replay
- Cross-service reconciliation
- Restore ordering/dependencies
- Business audit source
- Multi-Region data strategy

Avoid assuming snapshots across independent stores occur at one global instant.

## 17. Analytics and Reporting

Do not run unrestricted analytical joins on production service databases.

Pipeline:

~~~text
service CDC/events/exports
-> governed ingestion
-> warehouse/lake
-> reports/BI
~~~

Define:

- Data owner and contract
- Freshness
- Privacy/classification
- Retention/deletion
- Quality/reconciliation

Analytics copies must not become an unsupported operational API.

## 18. Privacy and Deletion

Customer deletion may affect copies in:

- Accounts
- Orders (legal retention)
- Search projection
- Analytics
- Cache
- Event archive

Each service owns compliance for its data but the business needs coordinated policy:

- Delete, anonymize, or legally retain
- Propagate deletion event/command
- Track completion
- Reconcile stragglers
- Avoid unnecessary event payload copies

## 19. Shared Reference Data

Examples:

- Currency list
- Country codes
- Tax rules
- Product catalog

Options:

- Synchronous source API
- Cached API response
- Event-carried local copy
- Versioned configuration artifact

Choose by change frequency and correctness. Calling a reference-data service for every line item creates chatty temporal coupling.

## 20. Migration from Shared Database

1. Inventory tables, queries, writers, jobs, and owners.
2. Assign authoritative ownership.
3. Put service API around writes.
4. Stop new direct cross-service writes.
5. Replace reads with API or local projection.
6. Use CDC/events for transition if needed.
7. Move schema/data physically.
8. Compare/reconcile dual paths.
9. revoke old credentials.
10. Remove cross-schema code and views.

Do not begin with physical copy while multiple services still write both locations.

## 21. Operational Ownership

Each team owns:

- Migrations
- Capacity and indexes
- Backups/restores
- Data quality
- On-call alerts
- Security/access
- Cost
- Retention

A central database team can provide platform/guardrails, but service teams cannot claim independent ownership while every schema change waits on opaque manual coordination.

## 22. Real-World Example

Shared database:

~~~text
orders table
inventory column updated by order service
payment status updated by payment worker
reporting joins all tables
~~~

Migration:

1. Inventory service becomes sole stock writer.
2. Orders sends idempotent ReserveInventory command.
3. Payment service owns payment attempts/provider IDs.
4. Order stores product/price snapshot.
5. Outbox publishes order/payment/inventory events.
6. Customer-order view is a derived projection.
7. Analytics consumes governed events/CDC.
8. Reconciliation compares pending workflows.

New problems:

- Eventual consistency
- Saga state
- Projection lag
- Cross-service restore
- More database operations

## 23. AWS Example

A service may own its own RDS/Aurora database/schema, DynamoDB table, ElastiCache data, OpenSearch index, or S3 objects. DMS/CDC, EventBridge, SNS/SQS, or streams can feed projections and analytics.

Using one AWS database account does not prove isolation; credentials, ownership, access, capacity, and change boundaries matter.

## 24. Data-Ownership Checklist

- Every dataset has one authoritative service.
- Only owner writes private tables/store.
- Physical isolation matches security/scale/failure needs.
- Cross-service reads use API, events, projection, or analytics path.
- No hidden cross-service foreign-key assumption.
- Strong invariants are local or explicit saga.
- Outbox closes state-publication gap.
- Consumers are idempotent and order-aware.
- Read models have freshness/rebuild/reconciliation.
- Schema/events evolve compatibly.
- Backup/restore covers cross-service business consistency.
- Privacy, retention, and operational ownership include all copies.

## 25. Popular Interview Questions

1. **What does database per service mean?**  
   Expected answer points: private data ownership/access; not necessarily one physical server; others use contracts.
2. **Why is a shared database an anti-pattern for microservices?**  
   Expected answer points: schema/write/rule/deploy/lock coupling; unclear ownership; independent changes lost.
3. **How do services perform a cross-service join?**  
   Expected answer points: API composition, local materialized view/CQRS, warehouse; freshness/latency trade-offs.
4. **How is referential integrity maintained?**  
   Expected answer points: stable IDs, API/event validation, local projection, business reconciliation; no cross-store FK.
5. **How do you handle a transaction across services?**  
   Expected answer points: local transactions, saga, compensation, idempotency, outbox/inbox, reconciliation.
6. **What problem does transactional outbox solve?**  
   Expected answer points: atomic business state plus publication intent; avoids commit-then-publish loss; duplicates remain.
7. **What is an idempotent consumer?**  
   Expected answer points: stable message ID/domain key; dedupe marker and effect atomically; safe redelivery.
8. **Is data duplication bad?**  
   Expected answer points: often intentional for context/history/read models; manage staleness, privacy, schemas, reconciliation.
9. **What is polyglot persistence?**  
   Expected answer points: service chooses fit-for-access-pattern store; operational/support complexity and governance.
10. **How do backups work with many databases?**  
    Expected answer points: per-service RPO/RTO plus event replay/reconciliation/restore ordering; no global snapshot assumption.
11. **How do you migrate from a shared database?**  
    Expected answer points: ownership inventory, APIs, stop cross writes, projections/CDC, move, reconcile, revoke.
12. **Can services use separate schemas on one cluster?**  
    Expected answer points: yes logical ownership/credentials; still shared capacity/failure; physical split by NFR.

