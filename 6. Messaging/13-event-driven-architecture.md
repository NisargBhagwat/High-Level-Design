# Event-Driven Architecture

## 1. What Event-Driven Architecture Is

Event-Driven Architecture (EDA) is an architecture style in which components communicate and react through events representing facts that have occurred.

Example facts:

```text
OrderPlaced
PaymentAuthorized
InventoryReservationExpired
CustomerEmailChanged
```

An event producer publishes a fact without controlling every consumer that may react to it.

## 2. The Problem Before EDA

Consider an order service that synchronously calls inventory, payment, notification, analytics, loyalty, and search services.

```mermaid
flowchart LR
    U["User"] --> O["Order service"]
    O --> I["Inventory"]
    O --> P["Payment"]
    O --> N["Notification"]
    O --> A["Analytics"]
    O --> L["Loyalty"]
    O --> S["Search"]
```

Problems:

- User latency includes many dependencies.
- One optional service can fail the whole request.
- Order service knows every downstream integration.
- Adding a consumer requires changing/deploying the producer.
- Traffic bursts immediately hit all dependencies.
- A long call chain is difficult to recover after partial failure.

## 3. The Event-Driven Change

The order service commits its local state and publishes `OrderPlaced`. Independent consumers react.

```mermaid
flowchart LR
    U["User"] --> O["Order service"]
    O --> B["Event broker/stream"]
    B --> I["Inventory consumer"]
    B --> N["Notification consumer"]
    B --> A["Analytics consumer"]
    B --> L["Loyalty consumer"]
    B --> S["Search consumer"]
```

Optional consumers can be asynchronous. Required cross-service steps still need explicit workflow semantics, often a saga.

## 4. What EDA Solves

EDA can provide:

- Runtime decoupling between producer and consumers
- Independent consumer scaling and deployment
- Burst buffering
- Multiple independent reactions to one fact
- Replay and new projections with retained streams
- Resilience to temporary consumer downtime
- Natural audit/integration points
- Real-time data pipelines

These benefits depend on durable publication, stable contracts, idempotency, and operations. A broker alone does not create a good architecture.

## 5. New Problems EDA Creates

- Eventual consistency
- Duplicate and out-of-order delivery
- Harder end-to-end debugging
- Hidden consumer dependencies
- Schema evolution
- Retry/DLQ and poison-event operations
- Backlog and backpressure management
- Cross-service workflow complexity
- Data privacy and retention across copies
- Testing asynchronous outcomes

EDA trades direct temporal coupling for distributed-state and operational complexity.

## 6. Core Components

```mermaid
flowchart LR
    P["Event producer"] --> B["Broker / event stream"]
    B --> C1["Consumer A"]
    B --> C2["Consumer B"]
    B --> C3["Consumer C"]
    C1 --> D1[("Read model")]
    C2 --> D2[("Service database")]
    C3 --> X["External system"]
```

- **Producer:** service/component that owns and emits the fact.
- **Broker/stream:** routes, buffers, retains, and delivers messages.
- **Consumer:** component that reacts or builds state.
- **Event contract:** stable meaning and schema.
- **Registry/catalog:** discoverable ownership and versions.
- **Operational plane:** monitoring, replay, DLQ, security, and governance.

## 7. Event, Command, and Query

### Event

Past-tense fact with zero or many interested consumers:

```text
PaymentAuthorized
```

### Command

Request for one logical owner to perform an action:

```text
AuthorizePayment
```

### Query

Request for information, normally expecting a response:

```text
GetPaymentStatus
```

Using these terms correctly clarifies ownership and failure semantics.

## 8. Event Notification

An event notification contains minimal information and tells consumers that something changed:

```json
{
  "eventType": "CustomerAddressChanged",
  "customerId": "customer-7",
  "version": 12
}
```

Consumer calls producer/API to fetch current details.

Advantages:

- Small payload
- Producer retains control of authoritative data
- Less duplicated sensitive data

Costs:

- Runtime coupling returns through callback/read API
- Consumer may fetch a newer state than the event represented
- Read storms can hit producer
- Replay depends on current source availability/state

## 9. Event-Carried State Transfer

The event includes enough state for consumers to update without callback:

```json
{
  "eventType": "CustomerAddressChanged",
  "customerId": "customer-7",
  "version": 12,
  "address": {
    "city": "Pune",
    "country": "IN"
  }
}
```

Advantages:

- Consumers are runtime-independent
- Efficient projection updates and replay
- Producer avoids read fan-out

Costs:

- Larger messages and duplicated data
- Privacy/retention/deletion become harder
- More schema coupling
- Stale state copies require version handling

Publish the minimum stable data needed by legitimate consumers.

## 10. Domain Events Versus Integration Events

- **Domain event:** meaningful fact inside a bounded context, potentially rich/internal.
- **Integration event:** stable external contract published for other services.

A service may transform internal domain events into safer, versioned integration events through an outbox.

Do not expose internal entities, ORM models, or every field change as an organization-wide contract.

## 11. Event Streaming Versus Pub/Sub

Pub/sub emphasizes live fan-out to subscribers. Event streaming emphasizes durable ordered logs, offsets, retention, and replay.

| Need | Common fit |
|---|---|
| Push notification to active subscribers | Pub/sub |
| Durable work for one consumer path | Queue |
| Rebuild projections or reprocess history | Event stream |
| Complex content routing | Broker/event bus |

See [Pub/Sub](./02-pub-sub.md) and [Event Streaming](./03-event-streaming.md).

## 12. Event Notification Versus Event Sourcing

Event sourcing stores domain events as the primary source of truth for aggregate state.

EDA does not imply event sourcing:

- A CRUD service can publish integration events through an outbox.
- A service can consume events to maintain a read model.
- The source database may still store current rows as authoritative state.

Event sourcing is a specific persistence model with additional modeling, replay, snapshot, and evolution requirements.

## 13. Eventual Consistency

In EDA, producer state and consumer projections usually become consistent after delivery and processing delay.

Example:

```text
10:00:00.000 order committed
10:00:00.020 event published
10:00:00.080 search projection updated
```

For 80 ms, search does not show the new order.

Product/API design must communicate states such as `PENDING`, provide read-your-write routing when necessary, or query the authoritative service for critical decisions.

## 14. Source of Truth

For every field/invariant, identify the owning service and authoritative store.

Examples:

- Inventory service owns available quantity.
- Payment service owns authorization status.
- Search index is a derived projection.
- Analytics lake is not the transactional truth.

Consumers must not make critical decisions from stale projections when the invariant requires authoritative validation.

## 15. Reliable Event Publication

Database update plus broker publish is a dual write.

Use the [Transactional Outbox Pattern](./11-outbox-pattern.md):

```mermaid
flowchart LR
    A["Service"] --> T["Local transaction"]
    T --> D[("Business state")]
    T --> O[("Outbox")]
    O --> R["Relay/CDC"]
    R --> B["Broker"]
```

Publishing directly after database commit without durable recovery can lose events.

## 16. Event Envelope

A consistent envelope should normally include:

```json
{
  "eventId": "evt-9001",
  "eventType": "OrderPlaced",
  "schemaVersion": 2,
  "source": "order-service",
  "occurredAt": "2026-07-14T10:00:00Z",
  "aggregateType": "Order",
  "aggregateId": "order-42",
  "aggregateVersion": 5,
  "correlationId": "corr-71",
  "causationId": "cmd-33",
  "data": {}
}
```

Keep transport metadata separate where the broker already supplies it, but make business identity/version portable.

## 17. Event Identity

`eventId` identifies one immutable fact.

Rules:

- Generate once when the fact is durably created.
- Preserve across retries and broker redelivery.
- Do not generate a new ID each retry.
- A transformed/new semantic event receives a new ID and points to causation ID.

Stable identity enables deduplication and audit.

## 18. Idempotent Consumers

Assume at-least-once delivery unless a verified end-to-end design proves something stronger.

Use:

- Inbox table with unique event ID per consumer
- Unique business constraints
- Conditional state transition
- Aggregate version check
- Provider idempotency key
- Idempotent set/upsert rather than blind increment

Broker-level exactly-once features rarely include every external database/API side effect automatically.

## 19. Ordering

Define the required boundary:

- No ordering
- Per entity/aggregate
- Per tenant/account
- Per partition
- Global

Prefer per-aggregate ordering:

- Route by aggregate ID.
- Include aggregate version.
- Process serially per key or use versioned conditional writes.
- Define gap/late-event behavior.

Timestamps are not reliable sequence numbers because clocks skew and concurrent producers race. See [Ordering](./08-ordering.md).

## 20. Delivery Semantics

### At-most-once

May lose work but avoids broker-driven redelivery.

### At-least-once

Retries until acknowledgement; duplicates are possible.

### Exactly-once

Must define the boundary. Exactly-once broker processing does not automatically make payment, email, database, and external APIs exactly once.

In interviews, describe delivery plus business-effect idempotency rather than claiming magical end-to-end exactly once.

## 21. Retry and Dead-Letter Handling

Classify failures:

- Transient dependency/network failure: retry with exponential backoff and jitter.
- Rate limit: honor delay and reduce concurrency.
- Invalid schema/data: quarantine/DLQ.
- Business rejection: model an outcome, usually not an infrastructure retry.
- Unknown side-effect result: reconcile by operation ID.

DLQ needs ownership, alerting, retention, diagnosis, repair, and safe redrive. It is not an automatic fix. See [Retry and DLQ](./07-retry-and-dlq.md).

## 22. Backpressure

Every consumer path has finite capacity.

Use:

- Durable bounded buffering
- Bounded prefetch and in-flight work
- Consumer pause/pull control
- Autoscaling by age/lag
- Downstream quotas/concurrency limits
- Retry budgets/circuit breakers
- Priority and fair scheduling
- Explicit load shedding for disposable work

A queue absorbs bursts, not permanent arrival above completion. See [Backpressure](./10-backpressure.md).

## 23. Consumer Groups

Consumer groups share partitions/work among instances of one logical application. Different groups independently process the same stream.

Implications:

- Partition count bounds one group's stream parallelism.
- Rebalances pause/move work.
- Offset commit after effect causes possible replay.
- Hot partitions need key strategy, not only more workers.

See [Consumer Groups](./09-consumer-groups.md).

## 24. Choreography

Services react to facts and emit new facts:

```text
OrderPlaced -> InventoryReserved -> PaymentAuthorized -> ShipmentCreated
```

Good for short, loosely coupled reactions. Risky when it hides a critical multi-step workflow, timeout policy, or compensation ownership.

## 25. Orchestration

A durable coordinator sends commands and records outcomes/state.

Use it when:

- Workflow has branching/timeouts
- Steps require compensation
- End-to-end status/audit matters
- Human steps or long waits exist

See [Saga Pattern](./12-saga-pattern.md). An architecture can use event-driven communication and orchestration together.

## 26. Event Schema Ownership

The producing domain owns event meaning and publishes a supported contract.

Ownership responsibilities:

- Clear semantic definition
- Schema and compatibility policy
- Data classification
- Deprecation/version timeline
- Availability/volume expectations
- Support contact and runbook

Consumers own their local processing and must not rely on undocumented producer internals.

## 27. Schema Evolution

Preferred changes are backward-compatible:

- Add optional field with sensible absence behavior.
- Add new event type for new semantic fact.
- Keep existing field meaning stable.
- Preserve enum unknown-value handling.

Risky changes:

- Rename/remove required field
- Change type/unit/meaning
- Reuse old field for new semantics
- Change identifier format without migration

Retained streams and DLQs mean old messages may reappear long after deployment.

## 28. Schema Registry and Validation

A registry can store schemas and enforce compatibility for formats such as Avro, Protobuf, or JSON Schema.

It helps with structural compatibility, but does not prove semantic compatibility. Changing `amount` from rupees to paise while retaining the same numeric type passes many structural checks and still breaks consumers.

Validate contracts in CI and at controlled publication/consumption boundaries.

## 29. Event Catalog

An organization-level catalog should answer:

- What events exist?
- Who owns each event?
- What does it mean?
- Where is its schema?
- Which topic/bus carries it?
- What data classification applies?
- What ordering/retention/delivery behavior exists?
- Who consumes it?
- How is it deprecated?

Without discoverability, teams create duplicate events or depend on undocumented streams.

## 30. Topic and Channel Design

Choose boundaries based on:

- Domain ownership
- Retention and compaction policy
- Ordering key
- Security/access control
- Throughput and partitioning
- Consumer population
- Schema lifecycle

Avoid both extremes:

- One topic per tiny event creates operational sprawl.
- One global topic mixes ownership, permissions, retention, and scaling.

Stable domain streams such as `orders.events` can carry clearly typed, versioned events when policies align.

## 31. Routing and Filtering

Filtering can occur at:

- Producer/topic choice
- Broker subscription rule
- Consumer application

Broker filtering reduces unnecessary delivery but introduces filter-rule management and product-specific constraints. Consumer filtering preserves simple topology but wastes delivery/processing and may expose data unnecessarily.

Do not use brittle filters on deeply unstable payload fields as a substitute for clear event contracts.

## 32. Replay

Retained streams allow:

- Rebuild a projection
- Recover from consumer bug
- Backfill new consumer
- Reprocess with corrected logic

Replay is production traffic:

- It can overload databases/APIs.
- Old events may conflict with current state.
- External side effects must not repeat.
- Schemas/code must read old versions.
- Live and replay traffic need isolation or prioritization.

Prefer replay into a new projection, validate it, then switch reads when rebuilding state.

## 33. Materialized Views and CQRS

Consumers can build query-specific read models:

```mermaid
flowchart LR
    E["Domain event stream"] --> S["Search projector"]
    E --> A["Account dashboard projector"]
    E --> R["Reporting projector"]
    S --> SI[("Search index")]
    A --> AD[("Dashboard DB")]
    R --> RW[("Warehouse")]
```

Benefits:

- Read model optimized for query
- Independent scale
- No cross-service runtime joins

Costs:

- Eventual consistency
- Rebuild/versioning complexity
- More copies and storage
- Projection correctness/lag monitoring

CQRS is useful when read and write needs differ significantly; it is not required for every event-driven service.

## 34. Avoid Cross-Service Joins at Request Time

An event-driven read model can denormalize needed fields locally instead of querying five services per page request.

Trade-off:

- Faster/resilient reads
- Stale replicated data
- More event contracts and update handling

For critical decisions, validate against the owning service. For display/search, a versioned eventually consistent projection is often appropriate.

## 35. Observability

Traditional request tracing is insufficient because work crosses asynchronous boundaries and may wait for hours.

Capture:

- Event/message ID
- Correlation and causation IDs
- Trace context with correct async span links/parent policy
- Producer, topic/queue, partition/shard, offset where useful
- Consumer group/handler
- Event age and processing duration
- Attempt/result/DLQ reason
- Aggregate ID/version

Do not put sensitive payloads into every log merely for debugging.

## 36. Business Observability

Infrastructure metrics can be green while business flow is wrong.

Monitor invariants and outcomes:

- Orders pending beyond deadline
- Paid orders without inventory reservation
- Inventory held after cancelled order
- Events produced versus expected business transitions
- Projection version behind source
- Refunds requiring review

Reconciliation jobs compare authoritative state and derived outcomes to detect silent gaps.

## 37. Security

Apply:

- Producer and consumer authentication
- Least-privilege publish/subscribe permissions
- Encryption in transit and at rest
- Network isolation where appropriate
- Secret rotation
- Schema/payload validation
- Audit of access and administrative replay/redrive
- Tenant isolation
- Message size/rate quotas

Treat broker messages as untrusted input at service boundaries even when produced internally.

## 38. Privacy and Data Lifecycle

Events create durable copies across brokers, DLQs, logs, data lakes, caches, and consumer databases.

Design:

- Data minimization
- Field classification
- Retention by channel and DLQ
- Encryption/key policy
- Access control
- Deletion/anonymization strategy
- Legal hold/audit needs
- Backup and replay impact

Avoid personal data in keys, topic names, metrics labels, and logs because those are harder to erase and often widely visible.

## 39. Multi-Region Considerations

Geo-distributed EDA must define:

- Regional ownership of writes
- Event replication direction
- Duplicate/conflict handling
- Per-region ordering limitations
- Failover and replay checkpoints
- Data-residency restrictions
- RPO/RTO for broker and consumers
- What happens when regions reconnect

Active-active producers for the same entity need conflict/version rules; replication does not create a universal global order.

## 40. Testing Strategy

### Unit tests

- Handler behavior by event/version
- Idempotency and legal state transitions
- Error classification

### Contract tests

- Producer schema compatibility
- Consumer fixtures for old/current versions
- Semantic examples and enum evolution

### Integration tests

- Real broker/database behavior
- Ack/offset timing
- Outbox relay and inbox

### Failure tests

- Duplicate delivery
- Out-of-order and missing events
- Consumer crash before/after effect
- Broker/dependency outage
- Retry/DLQ/redrive
- Rebalance and backlog recovery

### Replay tests

- Rebuild isolated projection from representative history
- Verify performance and no external side-effect repetition

## 41. Event-Driven Anti-Patterns

### Event spaghetti

No clear workflow owner; an event triggers chains nobody can explain.

### Event as remote procedure call

A message named like a fact is actually a private request expecting one reply immediately.

### Shared database plus events

Services both modify shared tables and publish events, making ownership/invariants unclear.

### Generic change events everywhere

`EntityUpdated` forces consumers to inspect diffs and infer business meaning.

### Too many tiny services/topics

Operational and contract overhead exceeds independence gained.

### Broker as source of truth by accident

Retention/replay assumptions are not designed, yet consumers depend on full history.

### Silent DLQ

Failed business work accumulates without owner, alert, or redrive process.

### Dual write

Database commit and event publish are performed independently with no outbox/recovery.

## 42. Coupling Has Multiple Dimensions

EDA reduces temporal/runtime coupling, but other coupling remains:

- **Schema coupling:** consumer understands producer contract.
- **Semantic coupling:** consumer depends on event meaning.
- **Ordering coupling:** consumer expects sequence.
- **Volume coupling:** producer traffic determines consumer load.
- **Workflow coupling:** one outcome is required before another.

Good design makes coupling explicit and stable; it does not claim to eliminate it.

## 43. When EDA Is a Good Fit

- Multiple independent consumers react to facts.
- Consumers can be eventually consistent.
- Burst buffering and independent availability matter.
- Replay/projection/stream processing is useful.
- Long-running workflow needs durable asynchronous progress.
- Producer should not know every observer.

## 44. When EDA Is Not the Best Fit

- Caller needs an immediate authoritative answer.
- One simple local transaction solves the requirement.
- Strict cross-component synchronous consistency is mandatory.
- Traffic/organization is too small to justify broker operations.
- Event semantics and ownership cannot be clearly defined.
- The message is really a straightforward query.

Most real systems are hybrid: synchronous APIs for immediate commands/queries and events for asynchronous facts and derived work.

## 45. Migration From a Synchronous System

Incremental approach:

1. Identify authoritative service and optional downstream side effects.
2. Define one stable integration event and owner.
3. Add outbox without changing business transaction semantics.
4. Move one optional consumer, such as analytics/email, behind messaging.
5. Add idempotency, retries, DLQ, observability, and reconciliation.
6. Measure event age and failure recovery.
7. Move more consumers only when the benefit is clear.
8. Introduce saga/orchestration for genuinely distributed workflows.

Avoid a big-bang rewrite that changes service boundaries, storage, and communication simultaneously.

## 46. End-to-End E-Commerce Example

```mermaid
flowchart TB
    U["Client"] --> API["Order API"]
    API --> ODB[("Orders + outbox")]
    ODB --> RELAY["Outbox relay"]
    RELAY --> BUS["Domain event stream/bus"]
    BUS --> PROJ["Order read-model consumer"]
    BUS --> ANA["Analytics consumer"]
    BUS --> NOTIFY["Notification consumer"]
    API --> SAGA["Checkout saga"]
    SAGA -->|"commands"| IQ["Inventory queue"]
    SAGA -->|"commands"| PQ["Payment queue"]
    IQ --> INV["Inventory service"]
    PQ --> PAY["Payment service"]
    INV -->|"outcome events"| SAGA
    PAY -->|"outcome events"| SAGA
    PROJ --> RDB[("Order read model")]
```

Design decisions:

- Order API returns accepted/pending state after local commit.
- Outbox prevents missing `OrderPlaced`.
- Analytics, notifications, and read model consume independently.
- Required inventory/payment sequence is an explicit saga, not accidental event chain.
- Commands/outcomes use stable operation IDs and inbox/outbox.
- Order ID is ordering/correlation key.
- Consumer groups scale each path separately.
- Backpressure protects payment/inventory databases.
- Retry/DLQ and manual reconciliation handle exhausted failures.

## 47. Failure Analysis Method

For every producer-to-consumer edge, ask:

1. What if producer database commit succeeds but publish does not?
2. What if broker accepts the event but acknowledgement is lost?
3. What if event is delivered twice?
4. What if events arrive out of order?
5. What if consumer side effect succeeds but acknowledgement/offset commit fails?
6. What if dependency is down for hours?
7. What if backlog exceeds retention or business value window?
8. What if schema changes while old events remain?
9. How is a bad event repaired/redriven?
10. How does an operator prove final business state is correct?

This method exposes most messaging correctness gaps during interviews.

## 48. Architecture Decision Checklist

- Is this a command, event, or query?
- Who owns the fact and source of truth?
- Why is asynchronous communication useful here?
- Queue, pub/sub, event bus, or retained stream?
- What delivery and durability guarantee is required?
- How is database-to-broker publication made reliable?
- What is event identity, schema version, and ownership?
- What data is necessary and allowed in the event?
- What ordering boundary and partition/routing key apply?
- How is every consumer effect idempotent?
- When and how is acknowledgement/progress committed?
- What transient/permanent/unknown failures exist?
- What retry, DLQ, redrive, and manual ownership exists?
- How are lag, age, throughput, and business outcomes monitored?
- How is backpressure propagated and downstream capacity protected?
- Is this independent reaction or a saga/workflow?
- How are replay and schema evolution tested?
- What privacy, retention, security, and regional rules apply?
- How will the architecture be simplified or retired if needs change?

## 49. Advantages

- Independent producers and consumers at runtime
- Natural fan-out and extensibility
- Burst buffering and isolated scaling
- Better tolerance of temporary consumer outage
- Replayable streams and derived projections
- Durable long-running workflows
- Real-time integration and analytics

## 50. Limitations

- Eventual consistency
- More infrastructure and operational load
- Duplicate/order/failure handling in applications
- Harder tracing and testing
- Contract and data-governance burden
- Hidden coupling/event-chain risk
- Replay and backlog can overload dependencies
- Correctness often requires outbox, inbox, reconciliation, and saga patterns

## 51. Common Misconceptions

### "EDA means everything must be asynchronous"

No. Hybrid systems use synchronous commands/queries and asynchronous events where each fits.

### "Events eliminate coupling"

They reduce temporal and direct dependency coupling, while schema, semantic, volume, and workflow coupling remain.

### "The broker guarantees exactly once"

End-to-end business effects across databases/external APIs still need idempotency and atomicity design.

### "Every database change should be an event"

Publish meaningful domain/integration facts, not arbitrary persistence details.

### "A DLQ makes failures safe"

Only with alerting, ownership, diagnosis, retention, and controlled repair/redrive.

### "An event chain is automatically a saga"

A reliable saga explicitly models state, outcomes, timeout, compensation, and recovery.

## 52. Interview Summary

Event-driven architecture communicates through immutable facts so producers and independent consumers can scale, deploy, and recover separately. It improves fan-out, buffering, replay, and long-running integration, but introduces eventual consistency, duplicate/out-of-order delivery, schema governance, hidden workflow coupling, and difficult operations. Use stable event envelopes and ownership, outbox for reliable publication, idempotent consumers/inbox, explicit ordering keys and versions, bounded retries/DLQ, backpressure, end-to-end observability, and reconciliation. Distinguish commands, queries, and events; distinguish independent reactions from sagas; and keep critical invariants in the owning service's local transaction.

## 53. Popular Interview Questions

### 1. What is event-driven architecture?

Expected answer points:

- Components publish/consume facts asynchronously through broker/stream.
- Reduces temporal coupling and supports independent reactions/scaling.

### 2. What problems does EDA introduce?

Expected answer points:

- Eventual consistency, duplicates/order, schema evolution, tracing, retries/DLQ, backpressure.
- Hidden workflow/data-governance complexity.

### 3. Event versus command?

Expected answer points:

- Event is past-tense fact with zero/many consumers.
- Command asks one logical owner to act and can be accepted/rejected.

### 4. Event notification versus event-carried state transfer?

Expected answer points:

- Notification is small but causes source callback/runtime coupling.
- State transfer enables autonomous consumers but duplicates data and increases schema/privacy cost.

### 5. How do you publish events reliably after a database change?

Expected answer points:

- Transactional outbox in same local transaction.
- Poll/CDC relay, stable ID, idempotent consumers.

### 6. How do you handle duplicate events?

Expected answer points:

- Assume at-least-once; inbox/unique key/conditional transition/version/provider idempotency key.
- Commit acknowledgement only after durable effect.

### 7. How do you preserve ordering?

Expected answer points:

- Define boundary, route by entity key, include aggregate version.
- Serial/key-aware processing or conditional state; handle gaps/late events.

### 8. Choreography versus orchestration?

Expected answer points:

- Choreography suits independent/simple event reactions but can hide flow.
- Orchestration makes complex workflow, timeout, and compensation explicit.

### 9. How do you replay safely?

Expected answer points:

- Idempotent/state-building consumers, schema compatibility, isolate/throttle replay.
- Prevent repeated external side effects and validate a new projection before cutover.

### 10. How do you monitor an event-driven system?

Expected answer points:

- Event age/lag, rates, retries/DLQ, duplicates, end-to-end correlation/causation.
- Business invariants, stuck workflows, projection version, reconciliation.

### 11. When should you avoid EDA?

Expected answer points:

- Immediate authoritative response or one local transaction suffices.
- Strong synchronous consistency/no meaningful async boundary; overhead exceeds benefit.

### 12. How would you design EDA for order processing?

Expected answer points:

- Local order transaction + outbox; independent consumers/groups.
- Explicit saga for inventory/payment, idempotency/order/retry/backpressure/observability/reconciliation.

