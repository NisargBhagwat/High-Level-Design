# Event-Driven Communication Between Microservices

## 1. What Event-Driven Communication Is

An event-driven system publishes durable facts about completed state changes so other services can react without the producer calling each consumer directly.

~~~text
Order service publishes: OrderConfirmed
Notification reacts: send confirmation
Loyalty reacts: add points
Analytics reacts: update funnel
~~~

The Order service owns the fact. It does not need to know every future consumer.

## 2. The Problem Before Events

A synchronous design may grow like this:

~~~mermaid
flowchart LR
    O["Order service"] --> N["Notification"]
    O --> L["Loyalty"]
    O --> A["Analytics"]
    O --> S["Search"]
    O --> F["Fraud reporting"]
~~~

Problems:

- Order availability now depends on optional consumers.
- Each new reaction requires producer code/configuration.
- Fan-out increases latency and retry complexity.
- Traffic spikes immediately hit every dependency.
- A slow consumer backpressures the user request.
- Producer and consumers must often deploy together.

Publishing one durable event allows independent subscriptions and buffering.

## 3. Event, Command, and Query

### Event

A past-tense fact:

~~~text
OrderConfirmed
PaymentAuthorized
CustomerAddressChanged
~~~

- Producer owns the fact.
- Zero or many consumers may react.
- It does not command a specific receiver.

### Command

A request for one owner to act:

~~~text
ReserveInventory
SendPasswordResetEmail
~~~

- Imperative intent.
- One logical handler.
- Can succeed, reject, expire, or fail.

### Query

A request for current information:

~~~text
GetInventoryAvailability
~~~

Calling every message an event hides ownership and delivery semantics.

## 4. Main Topologies

| Topology | Delivery model | Best fit |
|---|---|---|
| Work queue | One logical consumer handles each message | Background jobs/commands |
| Pub/Sub | Each subscription receives a copy | Independent reactions |
| Event bus | Routes events by attributes/rules | Business integration |
| Event stream | Retained ordered partitions with offsets | Replay, projections, high-volume processing |

One event may be fanned into separate consumer queues so one slow consumer does not block others.

## 5. Event Notification vs Event-Carried State

### Notification

~~~json
{
  "eventType": "ProductPriceChanged",
  "productId": "p-123",
  "version": 81
}
~~~

Consumer calls Product service for details.

**Pros:** small event, producer exposes less data.  
**Cons:** creates callback traffic, current state may differ, and producer availability is required.

### Event-carried state transfer

~~~json
{
  "eventType": "ProductPriceChanged",
  "productId": "p-123",
  "price": {"amount": 4999, "currency": "INR"},
  "version": 81
}
~~~

Consumer can update a local projection.

**Pros:** fewer callbacks and temporal decoupling.  
**Cons:** larger events, duplicated data, privacy/schema governance, eventual consistency.

Include enough state for the consumer's stable use case, not the producer's entire database row.

## 6. Event Envelope

A useful envelope separates delivery metadata from business data:

~~~json
{
  "eventId": "01J...",
  "eventType": "OrderConfirmed",
  "schemaVersion": 3,
  "occurredAt": "2026-07-16T08:30:00Z",
  "producer": "order-service",
  "aggregateType": "Order",
  "aggregateId": "ord-8472",
  "aggregateVersion": 12,
  "correlationId": "checkout-532",
  "causationId": "cmd-991",
  "traceContext": "...",
  "data": {}
}
~~~

Important distinctions:

- `eventId` identifies this event for deduplication.
- `aggregateId` identifies the business entity and often the partition key.
- `aggregateVersion` detects stale/out-of-order changes.
- `correlationId` groups one business workflow.
- `causationId` identifies the input that caused this event.
- Trace context supports observability, not business correctness.

## 7. Atomic Publication and the Dual-Write Problem

Unsafe flow:

~~~text
1. Commit order in database.
2. Publish OrderConfirmed.
~~~

If the process crashes between steps, the order exists but the event is missing. Publishing first creates the inverse risk.

### Transactional outbox

~~~mermaid
flowchart LR
    A["Order transaction"] --> D[("Orders + outbox in one database commit")]
    D --> P["Outbox relay / CDC"]
    P --> B["Broker"]
    B --> C["Consumers"]
~~~

The service commits domain data and an outbox record atomically. A relay repeatedly publishes unpublished records. Publication can be duplicated, so consumers remain idempotent.

Broker transactions can help inside supported boundaries, but they do not make an arbitrary database and every downstream side effect one atomic transaction.

## 8. Delivery Guarantees

### At-most-once

Message may be lost but is not intentionally redelivered.

### At-least-once

Message is retried until acknowledged or exhausted. It can be delivered more than once.

### Effectively-once outcome

Infrastructure may redeliver, but idempotent consumer logic and durable deduplication create one business effect.

"Exactly once" must name its boundary. A stream processor may atomically update its own state and offsets, while an external email, payment, or HTTP effect can still repeat.

## 9. Idempotent Consumers and Inbox

Simple durable pattern:

~~~sql
BEGIN;

WITH newly_processed AS (
  INSERT INTO processed_messages(consumer_name, event_id)
  VALUES ('loyalty-projection', :event_id)
  ON CONFLICT DO NOTHING
  RETURNING 1
)
UPDATE loyalty_accounts
SET points = points + :points
WHERE customer_id = :customer_id
  AND EXISTS (SELECT 1 FROM newly_processed);

COMMIT;
~~~

The deduplication record and business update must commit together. Checking an in-memory set or cache before a separate database update has a crash window.

Other idempotency strategies:

- Set state to a version rather than increment blindly.
- Unique business constraint, such as one refund per refund ID.
- Compare aggregate version and ignore older state.
- Use provider idempotency key for external calls.

Deduplication state needs retention at least as long as a message can be redelivered or replayed.

## 10. Ordering

Global ordering is expensive and rarely required. Most business rules need order per entity:

~~~text
partition key = orderId
~~~

Events for one order go to the same ordered partition, while different orders process in parallel.

Ordering can still be affected by:

- Producer retries
- Multiple producers for one entity
- Consumer retry while later messages are available
- Repartitioning
- Replay and backfill

Use a sequence/aggregate version and define consumer behavior:

- Reject or park a gap.
- Wait briefly for missing version.
- Fetch/rebuild current state.
- Apply state snapshots only if version is newer.

Do not assume timestamps provide reliable distributed ordering.

## 11. Schema Evolution

Events are long-lived contracts and may outlive the producer version that created them.

Prefer:

- Add optional fields with safe defaults.
- Preserve existing field meaning and units.
- Do not reuse removed field names/numbers.
- Define compatibility policy and schema owner.
- Validate producer and consumer compatibility in CI.
- Keep consumers tolerant of unknown fields.
- Version a genuinely incompatible event or publish a new event type.
- Support replay of old retained versions.

Changing `amount` from rupees to paise without changing the contract is a breaking semantic change even if the JSON type stays numeric.

## 12. Choreography vs Orchestration

### Choreography

Services react to events and publish more events.

~~~text
OrderCreated -> InventoryReserved -> PaymentAuthorized -> OrderConfirmed
~~~

**Pros:** decentralized and easy to add independent reactions.  
**Cons:** workflow becomes implicit, cycles and event storms emerge, status/compensation is hard to understand.

### Orchestration

A workflow owner sends commands and records progress.

~~~text
Checkout saga -> ReserveInventory
Checkout saga -> AuthorizePayment
Checkout saga -> ConfirmOrder
~~~

**Pros:** explicit state, timeout, compensation, and support visibility.  
**Cons:** orchestrator complexity and risk of centralizing too much domain knowledge.

Use choreography for independent reactions. Use orchestration when a business workflow has required steps, deadlines, compensations, and a clear owner.

## 13. Saga and Compensation

Cross-service transactions normally cannot roll back as one local ACID transaction.

Example:

1. Reserve inventory.
2. Authorize payment.
3. Confirm order.

If payment fails:

- Release inventory through an idempotent compensating command.
- Mark order rejected.
- Preserve audit history.

Compensation is a new business action, not time travel. A shipped item, sent message, or exchange-rate change may not be perfectly reversible.

Each saga step needs:

- Durable state
- Idempotent command
- Timeout
- Retry policy
- Compensation or manual resolution
- Reconciliation

## 14. Backpressure and Consumer Lag

Queues absorb bursts but do not remove capacity limits.

Measure:

- Incoming messages per second
- Processing rate
- Queue depth
- Age of oldest message
- Consumer lag/offset delay
- Processing latency and error rate
- Retry and DLQ rate

Responses:

- Scale consumers when work is parallelizable.
- Partition by a key that distributes load.
- Bound concurrency to protect databases and APIs.
- Pause or reduce producers when possible.
- Shed low-priority work.
- Batch efficient operations.
- Apply retention/storage limits.

Queue depth can be acceptable while message age violates the business SLO.

## 15. Retry, Delay, and Dead-Letter Handling

Classify failures:

- **Transient:** timeout, temporary unavailability; retry with exponential backoff and jitter.
- **Rate/overload:** honor delay, reduce concurrency.
- **Permanent data error:** invalid schema or state; do not retry forever.
- **Code defect:** quarantine while alerting and deploying a fix.

A dead-letter queue is a quarantine, not an automatic solution. It needs:

- Owner and alert
- Failure reason and original metadata
- Restricted data access
- Retention policy
- Safe inspect/fix/replay tooling
- Idempotent replay
- Reconciliation with source truth

Large retry storms can keep a failing dependency down. Cap attempts and retry rate.

## 16. Replay and Reprocessing

Retained events can rebuild a projection, apply corrected logic, or backfill a new consumer.

Replay risks:

- Repeating external side effects
- Mixing replay with live traffic
- Old schema incompatibility
- Overloading downstream stores
- Violating current privacy/deletion policy
- Producing misleading alerts or metrics

Design consumers with a replay mode:

- Build into a new table/index.
- Throttle processing.
- Suppress external effects.
- Track replay progress.
- Validate counts/checksums.
- Atomically switch the read path.

Replayability is not the same as using event sourcing for the system of record.

## 17. Data Privacy and Retention

Events may be copied into brokers, archives, logs, and many consumer stores.

- Minimize personal and secret data.
- Classify fields and document allowed consumers.
- Encrypt in transit and at rest.
- Control subscription and replay access.
- Define retention per event category.
- Support deletion or cryptographic erasure where legally required.
- Avoid placing access tokens or credentials in events.
- Make downstream data ownership and deletion responsibility explicit.

An immutable log does not override privacy obligations.

## 18. Event Catalog and Governance

An event catalog should record:

- Event and schema name/version
- Owning team
- Business meaning and trigger
- Source of truth
- Example payload
- Partition/ordering key
- Delivery and retention
- Privacy classification
- Known consumers
- Compatibility/deprecation policy
- SLO and support contact

Governance should enable independent change, not require one committee to approve every additive field.

## 19. Observability

Track three levels:

### Transport

Publish errors, broker latency, queue depth, lag, redelivery, DLQ.

### Processing

Handler duration, result, retry count, dependency failures, partition skew.

### Business outcome

Orders waiting for payment, confirmations delayed, projections behind, saga compensation/manual cases.

Propagate trace context where useful, and always use durable business identifiers such as order ID and correlation ID. A trace may be sampled or expire before a workflow finishes.

## 20. Testing

- Producer schema and compatibility tests
- Consumer contract tests
- Duplicate and idempotency tests
- Out-of-order and missing-version tests
- Delayed delivery and timeout tests
- Broker unavailable during database commit
- Consumer crash before and after transaction/acknowledgement
- Poison message, retry, DLQ, and replay tests
- Load, lag, partition skew, and backpressure tests
- Old event replay against new consumer
- Privacy/redaction and authorization tests
- End-to-end business reconciliation tests

An in-memory broker mock cannot reproduce every delivery and failure behavior.

## 21. Common Mistakes

- Publishing after database commit without an outbox
- Assuming exactly-once external side effects
- Non-idempotent consumers
- Using an event as a disguised command to one consumer
- Requiring global ordering
- Partitioning on a low-cardinality or hot key
- No schema compatibility policy
- Infinite retry with no DLQ or owner
- Treating queue acceptance as business completion
- Putting entire database rows and secrets in events
- Event chains with no workflow owner or status
- No replay, deletion, or reconciliation design

## 22. Real-World Order Example

~~~mermaid
flowchart LR
    API["Order API"] --> TX[("Order + outbox transaction")]
    TX --> RELAY["Outbox relay"]
    RELAY --> BUS["Event broker"]
    BUS --> NQ["Notification subscription"]
    BUS --> LQ["Loyalty subscription"]
    BUS --> AQ["Analytics subscription"]
    NQ --> N["Notification worker"]
    LQ --> L["Loyalty projection"]
    AQ --> A["Analytics pipeline"]
~~~

Design:

1. Order service commits `CONFIRMED` plus `OrderConfirmed` outbox record.
2. Relay publishes with stable event ID and order partition key.
3. Each consumer has independent lag/retry/DLQ.
4. Loyalty records processed event ID with points update.
5. Notification uses event ID as provider idempotency key where supported.
6. Operations reconcile confirmed orders against expected downstream outcomes.

Optional reactions do not hold the checkout request open.

## 23. AWS Example

Possible mappings:

- SQS for one-consumer-group work queues and buffering.
- SNS for fan-out to independent subscriptions.
- EventBridge for rule-based event routing/integration.
- Kinesis or Amazon MSK for retained partitioned streams and replay-oriented processing.
- DynamoDB Streams or database CDC plus a relay for some change-publication patterns.

The product does not decide the semantics. Define event ownership, durability, ordering scope, retries, idempotency, retention, privacy, and replay first.

## 24. Design Checklist

- Message is correctly classified as event, command, or query.
- Producer commits business state and publication intent atomically.
- Event envelope has stable ID, type, version, time, aggregate, and correlation.
- Delivery guarantee and acknowledgement point are explicit.
- Consumers create one logical effect under duplicate delivery.
- Ordering requirement is scoped to the smallest useful key.
- Schema compatibility and ownership are enforced.
- Required workflows have durable saga state, timeout, and compensation.
- Retry, DLQ ownership, replay, and reconciliation are operational.
- Backlog age, lag, retry, and business delay have SLOs/alerts.
- Sensitive data, retention, deletion, and subscription access are governed.
- Replay is tested without repeating irreversible side effects.

## 25. Popular Interview Questions

1. **What is event-driven communication?**  
   Expected answer points: producer publishes completed facts; independent consumers react asynchronously through durable messaging.
2. **Event versus command?**  
   Expected answer points: past-tense fact with zero/many consumers versus imperative request to one logical owner.
3. **What is the dual-write problem?**  
   Expected answer points: database update and broker publish cannot both be assumed atomic; crash can leave state/event inconsistent.
4. **How does the transactional outbox solve it?**  
   Expected answer points: domain change and outbox record in one local transaction; relay publishes later; duplicates still possible.
5. **How do you make a consumer idempotent?**  
   Expected answer points: durable event/business key, dedupe plus update atomically, state/version or uniqueness, external idempotency key.
6. **Can messaging guarantee exactly-once processing?**  
   Expected answer points: only within stated boundaries; external effects require idempotency/reconciliation despite possible redelivery.
7. **How do you preserve event order?**  
   Expected answer points: partition by aggregate/entity, one ordered partition, sequence/version, explicit gap/stale handling.
8. **Choreography versus orchestration?**  
   Expected answer points: decentralized event reactions versus explicit workflow owner; autonomy versus workflow visibility/control.
9. **What belongs in a dead-letter queue design?**  
   Expected answer points: classification, capped retries, owner/alert, metadata, retention, safe fix/replay, idempotency, reconciliation.
10. **What is consumer lag and why is message age important?**  
    Expected answer points: unprocessed distance/backlog; age directly reflects business delay even when queue depth looks normal.
11. **How do you evolve event schemas?**  
    Expected answer points: additive compatibility, tolerant readers, validation, preserve meaning, new type/version for breaking, old replay.
12. **What are the main risks of event-driven architecture?**  
    Expected answer points: eventual consistency, duplicates/order, hidden coupling, workflow visibility, backlog, replay/privacy, operations.
