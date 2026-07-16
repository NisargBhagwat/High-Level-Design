# Command Query Responsibility Segregation (CQRS)

## 1. What CQRS Is

CQRS separates operations that change state (**commands**) from operations that return state (**queries**) and allows their models, logic, scaling, and storage to evolve independently.

~~~text
command: PlaceOrder
query:   GetOrderDetails
~~~

A command expresses business intent and can succeed or be rejected. A query returns data and should not create a business side effect.

## 2. The Problem Before CQRS

A traditional CRUD model often uses one entity for:

- API request/response
- Business validation
- Database writes
- Joins and reports
- UI presentation

At small scale this is simple and desirable.

As complexity grows:

- Write invariants make the model difficult to query.
- Read screens need denormalized data from many sources.
- Read and write load scale differently.
- Security permissions differ.
- One schema is optimized for neither path.
- Complex reads hold locks/use resources needed by writes.

CQRS separates these responsibilities when their needs materially diverge.

### Benefits

- Command code focuses on business invariants and intent.
- Query models can match screens and reports without weakening the write model.
- Read and write paths can scale, secure, and evolve independently when required.

### Costs and New Problems

- More models, mappings, and ownership decisions.
- Separate read models introduce lag, duplicates, ordering, replay, and repair work.
- Debugging one user action may cross command processing and several projections.

## 3. Core Architecture

~~~mermaid
flowchart LR
    C["Client"] --> API["API / application"]
    API --> CMD["Command handlers"]
    API --> QRY["Query handlers"]
    CMD --> WM[("Write model")]
    WM --> SYNC["Events / CDC / projection updater"]
    SYNC --> RM[("Read model")]
    QRY --> RM
~~~

The read model can lag behind the accepted command when synchronization is asynchronous.

## 4. Commands

A command:

- Uses imperative business language.
- Has one logical owner.
- Carries enough intent/input to make a decision.
- Is validated and authorized.
- Enforces invariants.
- Changes state at most once logically under retries.
- Returns acceptance/result, not arbitrary query data.

Examples:

~~~text
ReserveInventory
CancelOrder
ChangeDeliveryAddress
~~~

Avoid generic `UpdateOrder` when separate actions have different rules and authorization.

## 5. Queries

A query:

- Does not intentionally change business state.
- Returns a purpose-built DTO/view.
- Can use denormalization or alternate storage.
- Defines freshness and consistency.
- Is bounded by filters, pagination, and cost.

Examples:

~~~text
GetOrderSummary
ListCustomerOrders
SearchAvailableProducts
~~~

Operational telemetry or cache population may occur during a query, but the user-visible domain state should not change.

## 6. CQRS Implementation Levels

### Level 1: Separate interfaces, same model/database

~~~text
CommandService -> same database
QueryService   -> same database
~~~

Benefits: intent and code separation without distributed consistency.  
Cost: both workloads still share schema and database capacity.

### Level 2: Separate models, same database

Write tables enforce invariants; read tables/views serve DTOs.

Benefits: query optimization and clearer models.  
Cost: projection/update logic and duplicated data.

### Level 3: Separate read and write stores

Events/CDC synchronize a separately scalable read store.

Benefits: independent technology, scale, failure and schema.  
Cost: eventual consistency, delivery, replay, operations.

Start at the lowest level that solves the measured problem.

## 7. CQRS Does Not Require Event Sourcing

CQRS write side can store current state normally:

~~~sql
UPDATE orders
SET status = 'CONFIRMED', version = version + 1
WHERE id = :id AND version = :expected_version;
~~~

It can then use an outbox or CDC to update read models.

Event sourcing instead stores the ordered domain events as the source of truth. The patterns combine naturally but are independent decisions.

## 8. Read Model Design

A read model should match a real access pattern:

~~~json
{
  "orderId": "ord-42",
  "status": "CONFIRMED",
  "customerName": "Asha",
  "items": [
    {"name": "Keyboard", "quantity": 1, "price": 4999}
  ],
  "shipmentEta": "2026-07-20"
}
~~~

It may duplicate snapshots from Orders, Catalog, Customer, and Shipping so one screen does not execute a distributed join.

Each field needs:

- Authoritative source
- Update event/refresh process
- Freshness requirement
- Delete/privacy propagation
- Rebuild/reconciliation strategy

## 9. Synchronizing the Read Model

Options:

### Same transaction

Update write and read tables atomically in one database.

**Pros:** immediately consistent.  
**Cons:** write amplification and tighter model coupling.

### Transactional outbox

Write state and projection event in one transaction; relay publishes.

**Pros:** durable publication intent and decoupling.  
**Cons:** asynchronous lag and duplicate delivery.

### Change Data Capture (CDC)

Read committed database changes.

**Pros:** low application publication burden.  
**Cons:** database-level records may lack business meaning and schema coupling.

### Scheduled refresh

Rebuild periodically.

**Pros:** simple for reports.  
**Cons:** bounded staleness and source load.

## 10. Consistency Model

Command completion can mean:

~~~text
write model committed
~~~

not:

~~~text
every read model is updated
~~~

Define:

- Expected propagation time
- Maximum stale age
- Read-after-write behavior
- How the UI represents pending state
- What decisions must use the write authority

For critical confirmation, return accepted command state or read from the authoritative write model until the projection reaches a version.

## 11. Read-After-Write

User places order, then `GetOrderDetails` hits a stale projection.

Solutions:

- Command response includes current authoritative state.
- Query accepts minimum version/position and waits or falls back.
- Session routes recent reads to write side.
- UI shows pending state and reconciles.
- Projection updates synchronously for this local use case.

Do not promise strong read-after-write if the architecture cannot enforce it.

## 12. Optimistic Concurrency

Commands should reject updates based on stale state:

~~~text
current order version = 8
command expected version = 7
-> conflict; reload/re-evaluate
~~~

This protects invariants from lost updates. The read projection version can also tell a client how stale its view is, but command validation always uses authoritative state.

## 13. Idempotent Commands

A timeout can cause command retry.

Use:

- Idempotency key scoped to actor/operation
- Stored request fingerprint and outcome
- Unique business constraint
- Expected aggregate version

Same key with different payload should be rejected. Idempotency retention must cover realistic retries and workflow delay.

## 14. Scaling

Read side can:

- Add replicas
- Cache aggressively
- Partition by query key
- Use search/document/time-series store
- Precompute/materialize views

Write side can:

- Preserve stronger transaction boundaries
- Partition by aggregate/tenant
- Use lower replica count
- Apply strict authorization/concurrency

CQRS does not make writes infinitely scalable. Hot aggregates and global invariants remain.

## 15. Security

Separation can improve least privilege:

- Query identity gets read-only projection access.
- Command handler is the only writer.
- Commands have action-specific authorization.
- Read DTO excludes sensitive fields.
- Projection consumers access only needed event fields.

Duplicating data increases privacy surface. Apply tenant isolation, encryption, retention, and deletion to every read model.

## 16. Failure Modes

| Failure | Effect | Response |
|---|---|---|
| Projection consumer down | Read model stale | Lag SLO/alert, resume/replay |
| Duplicate event | Double update | Idempotent version/event handling |
| Out-of-order event | State moves backward | Aggregate version and gap policy |
| Poison event | Projection stalls | Quarantine, owner, fix/replay |
| Write succeeds, event absent | Permanent divergence | Transactional outbox/CDC |
| Read store down | Queries unavailable | Replica/cache/degradation; writes may continue |
| Rebuild overloads source | Write latency incident | Throttle, snapshot/change stream, new-store build |

## 17. Projection Versioning

Store:

- Last event/commit position
- Aggregate version
- Projection schema version
- Build generation

For a new projection schema:

1. Build v2 alongside v1.
2. Replay/backfill into v2.
3. Consume live changes.
4. Validate counts and business invariants.
5. Switch queries.
6. Retire v1 later.

Avoid mutating a large live view in place without rollback.

## 18. Testing

- Command business rules and authorization
- Optimistic concurrency/idempotency
- Query DTO, filtering, pagination
- Projection duplicate/out-of-order/missing event
- Read-after-write behavior
- Old/new event/schema compatibility
- Projection rebuild and live catch-up
- Write/read store outage
- Lag/load/hot-key behavior
- Privacy deletion across projections
- End-to-end business reconciliation

## 19. When to Use CQRS

Good signals:

- Complex task-based domain with meaningful commands
- Read shape differs substantially from write aggregate
- Read/write scale or storage needs differ
- Expensive distributed joins/fanout dominate reads
- Multiple useful projections are required
- Eventual consistency is acceptable and operable

## 20. When Not to Use CQRS

Avoid full CQRS when:

- Basic CRUD and one database are sufficient.
- Team cannot operate messaging/projections.
- Strong immediate consistency is required for most reads.
- Read/write models are nearly identical.
- Scale/problem is hypothetical.

Separating method names into `CommandService` and `QueryService` without a real benefit adds ceremony, not architecture.

## 21. E-Commerce Example

### Write model

Order aggregate owns:

- Items and prices accepted at checkout
- Status transitions
- Payment/reservation references
- Version/invariants

### Read models

- Customer order-history document
- Support dashboard
- Fulfillment queue view
- Daily sales aggregate

Flow:

~~~text
PlaceOrder command -> Order transaction + outbox
-> OrderPlaced event
-> independent idempotent projection consumers
~~~

Inventory reservation still consults authoritative Inventory service, not a stale catalog projection.

## 22. AWS Example

Possible mapping:

- Write model in Aurora/RDS or DynamoDB
- Outbox/CDC through database tooling or DynamoDB Streams
- SQS/SNS/EventBridge/Kinesis/MSK for delivery
- Read model in DynamoDB, OpenSearch, Aurora, ElastiCache, or S3/Athena depending on query
- Lambda/ECS/EKS consumers update projections

Choose stores from access patterns and guarantees; CQRS does not require a specific AWS service.

## 23. CQRS vs Related Patterns

| Pattern | Difference |
|---|---|
| Read/write separation | May only route reads to replicas; models can remain the same |
| Materialized view | One precomputed read structure; often used inside CQRS |
| Event sourcing | Events are authoritative write state; optional with CQRS |
| Outbox | Reliably records publication intent after a state change |
| Cache | Usually disposable acceleration, not durable query model |

## 24. Common Mistakes

- CQRS and event sourcing treated as identical
- Separate microservice/database created immediately
- Generic CRUD commands with no domain intent
- Command returns stale projection as proof
- No projection lag/freshness contract
- Non-idempotent consumer
- Read model used to enforce critical write invariant
- No version/order/gap handling
- No rebuild/reconciliation
- Sensitive data copied everywhere
- One event per database row instead of business meaning
- Full complexity for simple CRUD

## 25. CQRS Checklist

- Commands and queries have distinct semantics and owners.
- The measured read/write asymmetry justifies the chosen CQRS level.
- Write model owns invariants, concurrency, and authorization.
- Read model maps to explicit bounded access patterns.
- Synchronization uses same transaction, outbox, CDC, or refresh deliberately.
- Completion and freshness/read-after-write semantics are documented.
- Commands and projection handlers are idempotent.
- Events have version/order/gap handling.
- Projection lag, rebuild, reconciliation, and failure are operational.
- Data privacy/deletion applies to every copy.
- Old/new models/contracts coexist during migration.
- Simpler CRUD/read replica was considered first.

## 26. Popular Interview Questions

1. **What is CQRS?**  
   Expected answer points: separate command/write responsibility from query/read responsibility and allow different models/scaling/storage.
2. **Does CQRS require two databases?**  
   Expected answer points: no; separate interfaces/models can share one database, separate stores are an advanced level.
3. **Does CQRS require event sourcing?**  
   Expected answer points: no; write model can store current state and publish via outbox/CDC; event sourcing is separate source-of-truth choice.
4. **What problem does CQRS solve?**  
   Expected answer points: materially different read/write domain models, scale, security, query performance, and independent optimization.
5. **How is the read model updated?**  
   Expected answer points: same transaction, outbox/events, CDC, scheduled refresh; consistency and duplicate/order trade-offs.
6. **How do you provide read-after-write?**  
   Expected answer points: command response/current write read, minimum version wait/fallback, session pin, pending UI, or sync projection.
7. **Can a read model validate a command?**  
   Expected answer points: not for critical current invariant if stale; command checks authoritative write state.
8. **How do you rebuild a projection safely?**  
   Expected answer points: build new version, replay/backfill, catch live changes, validate/reconcile, atomically switch, retire old.
9. **How do commands handle retries?**  
   Expected answer points: idempotency key/fingerprint/outcome, unique business key, optimistic expected version.
10. **What new problems does CQRS create?**  
    Expected answer points: eventual consistency, messaging, duplicated data, projection lag/order/replay, operations and privacy.
11. **CQRS versus read replica?**  
    Expected answer points: distinct task/read models and possibly stores versus same schema copied for eligible stale reads.
12. **When should you avoid CQRS?**  
    Expected answer points: simple CRUD, similar models, strong immediate reads, low scale, or insufficient operational maturity.
