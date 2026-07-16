# Event Sourcing

## 1. What Event Sourcing Is

Event sourcing stores the ordered sequence of domain events for an aggregate as the authoritative source of truth instead of storing only its latest state.

~~~text
OrderCreated
ItemAdded
DeliveryAddressChanged
PaymentAuthorized
OrderConfirmed
~~~

Current state is reconstructed by replaying these events, often starting from a snapshot.

## 2. The Problem Before Event Sourcing

Current-state storage tells what is true now:

~~~json
{"orderId":"ord-42","status":"CONFIRMED","total":4999}
~~~

It may not tell:

- How state arrived there
- Which business intent caused each change
- What was true yesterday
- How to rebuild a new derived model
- Which correction reversed an earlier action

Audit tables can be added to CRUD, and that is sufficient for many systems. Event sourcing makes history the primary persistence model when that history has first-class domain value.

### Benefits

- Complete domain history can explain how current state was reached.
- State can be reconstructed at a past point or projected into new read models.
- Append-only concurrency can make aggregate changes explicit and auditable.

### Costs and New Problems

- Event schemas become long-lived contracts and cannot be edited casually.
- Replays, snapshots, projections, storage growth, and operational repair need tooling.
- Personal-data deletion and accidental sensitive events are harder to handle.

## 3. Core Architecture

~~~mermaid
flowchart LR
    C["Command"] --> H["Command handler"]
    H -->|"load stream + replay"| ES[("Event store")]
    H -->|"append expected version"| ES
    ES --> P["Projection handlers"]
    P --> RM[("Materialized read models")]
    ES --> PUB["Integration event publisher"]
~~~

The event store owns authoritative aggregate history. Read models are derived and rebuildable.

## 4. Aggregate Stream

Each aggregate has an ordered stream:

~~~text
stream: Order-ord-42
version 1 OrderCreated
version 2 ItemAdded
version 3 PaymentAuthorized
version 4 OrderConfirmed
~~~

Events include:

- Stream/aggregate ID
- Stream version/sequence
- Event ID and type
- Schema version
- Occurred/recorded timestamps
- Correlation/causation IDs
- Actor/tenant where appropriate
- Immutable business payload

Global order is usually unnecessary; per-aggregate order is essential.

## 5. Command Handling

Typical flow:

1. Load events after latest snapshot.
2. Rehydrate aggregate state.
3. Validate command against current state.
4. Produce zero or more new domain events.
5. Append atomically with expected stream version.
6. Publish/update projections asynchronously or transactionally according to store design.

Business logic decides events; clients should not normally append arbitrary events directly.

## 6. Optimistic Concurrency

Two commands load version 7.

~~~text
Command A appends version 8 -> succeeds
Command B expects version 7 -> conflict
~~~

The handler for B reloads and:

- Rejects conflict
- Re-evaluates command
- Merges only if domain semantics permit

Uniqueness on `(stream_id, version)` enforces one ordered history.

## 7. Event Store Requirements

- Append events atomically per stream.
- Enforce expected version.
- Read stream efficiently in order.
- Preserve immutable event bytes/metadata.
- Support idempotent append/event IDs.
- Retain history durably.
- Back up and restore.
- Expose positions/subscriptions for projections.
- Control tenant/aggregate access.

A relational append-only table can work. A purpose-built event store may add stream APIs, subscriptions, and snapshots.

## 8. Event Store vs Message Broker

| Event store | Message broker/stream |
|---|---|
| Authoritative aggregate history | Transport/distribution log |
| Read one entity stream by ID/version | Read partitions/topics by offset |
| Optimistic append concurrency | Producer/broker ordering semantics |
| Long-term domain source of truth | Retention based on transport/processing needs |

Kafka or Kinesis can distribute events, but is not automatically a correct event store. Confirm per-aggregate query, concurrency, retention, backup, privacy, and transaction guarantees.

## 9. Domain Events vs Integration Events

Domain event can be detailed and internal:

~~~text
OrderDiscountPolicyReevaluated
~~~

Integration event is a stable external contract:

~~~text
OrderConfirmed v2
~~~

Do not expose every internal event forever. Translate through an outbox/publisher so external consumers do not freeze internal aggregate evolution.

## 10. Projections

Events update query-optimized views:

- Order details
- Customer order list
- Fulfillment work queue
- Revenue totals
- Search index

Projection handler must support:

- Duplicate delivery
- Ordered sequence/gaps
- Schema versions
- Restart/checkpoint
- Rebuild
- Deletes/privacy

Projection is derived data, not the authority for command invariants.

## 11. Snapshots

Replaying 100,000 events for one aggregate is slow.

Snapshot:

~~~text
aggregate state at version 90,000
+ replay events 90,001..current
~~~

Snapshot properties:

- Optimization, not source of truth
- Contains aggregate and schema version
- Can be discarded/rebuilt
- Written after event append, never replacing history
- Validated against stream position

Snapshot frequency depends on stream length, event cost, latency, storage, and rebuild needs.

## 12. Replay

Replay can:

- Rebuild a corrupted projection
- Create a new query model
- Recalculate corrected logic
- Reconstruct point-in-time state

Replay must not repeat external side effects:

~~~text
replay PaymentAuthorized
!= charge card again
~~~

Separate pure projection logic from integration side effects. Use replay mode, idempotency, new output generation, and explicit checkpoints.

## 13. Event Schema Evolution

Historical events remain.

Strategies:

### Tolerant reader

New code accepts old optional/default fields.

### Upcaster

Transforms old event representation to current in memory while preserving stored bytes.

### New event version/type

Use when meaning changes incompatibly.

### In-place rewrite

Breaks immutability/audit and requires enormous care; usually last resort for legal/security remediation.

Preserve semantic meaning, units, and event type ownership.

## 14. Correcting History

Do not update `OrderConfirmed` to pretend it never happened.

Append a compensating/correction event:

~~~text
OrderConfirmationReversed
PricingCorrectionApplied
~~~

This preserves actual history and explains current state.

Legal privacy requirements may still require redaction, encryption-key destruction, tombstoning, or segregated personal data. Immutability is not above law.

## 15. Time

Distinguish:

- Event occurred time
- Event recorded/committed time
- Effective business time
- Projection processing time

Do not use timestamps as the sole ordering mechanism. Stream version provides aggregate order.

Retroactive events may require recalculating downstream temporal models deliberately.

## 16. Eventual Consistency

Event append may commit before projections update.

Define:

- Command completion semantics
- Projection lag SLO
- Read-after-write behavior
- Whether user sees command result directly
- Minimum version/read fallback
- Reconciliation

If every read must synchronously reflect every write, event-sourced CQRS with async projections may be a poor fit.

## 17. Event Sourcing and CQRS

Common combination:

- Command side loads/appends aggregate event stream.
- Query side reads materialized projections.

But:

- CQRS can use current-state writes.
- Event sourcing can expose simple queries without full separate service/store.

Adopt each pattern for its own benefit.

## 18. Event Sourcing vs Audit Log

### Audit log

Current-state database remains authoritative; audit records support review.

### Event sourcing

Events are required to reconstruct authoritative state and execute commands.

If the only requirement is "show who changed this row," add a reliable audit log instead of changing the entire persistence model.

## 19. Event Sourcing vs Outbox

### Outbox

Stores pending outgoing messages atomically with current-state change.

### Event sourcing

Stores domain events as state itself.

An event-sourced service may still need an outbox/checkpoint to publish stable integration events reliably.

## 20. Deletion, Privacy, and Encryption

Avoid putting unnecessary personal/secret data directly in immutable events.

Options:

- Store reference to separately erasable personal record.
- Encrypt sensitive field with per-subject key that can be destroyed.
- Append deletion/tombstone and remove projections.
- Apply legally controlled rewrite/redaction when required.
- Restrict event-store and replay access.

Every replay destination must reapply deletion/privacy rules.

## 21. Backup and Disaster Recovery

The event store is production data:

- Continuous backup and point-in-time recovery
- Cross-zone/region replication according to RPO
- Integrity checks
- Restore stream versions and subscription checkpoints
- Rebuild projections after restore
- Prevent duplicate integration effects during recovery

"We can replay events" is not a backup strategy if the event store itself is lost.

## 22. Observability

Measure:

- Append rate/latency/conflict
- Stream length and rehydration time
- Snapshot hit/age
- Subscription/projection lag
- Duplicate/gap/upcast failures
- Replay progress and resource use
- Projection reconciliation drift
- Event types/schema versions in use
- Business commands accepted/rejected

Trace command -> append -> projection, but use durable event/aggregate IDs for long workflows.

## 23. Testing

- Given event history, when command, then events
- Invalid state transition and authorization
- Optimistic concurrency
- Event serialization compatibility/upcasting
- Snapshot plus later events equals full replay
- Projection duplicate/order/gap
- Point-in-time reconstruction
- Replay suppresses external effects
- Projection rebuild/live catch-up
- Backup/restore and checkpoint recovery
- Privacy deletion/redaction
- Large-stream performance

"Given-when-then" tests are natural because events form aggregate input/output.

## 24. When to Use Event Sourcing

Strong signals:

- History and intent are core domain value.
- Point-in-time reconstruction is required.
- Complex aggregate behavior maps naturally to events.
- Multiple derived views/replay are valuable.
- Append/concurrency model fits workload.
- Team can operate schema evolution and projections.

Examples may include ledgers, trading/order lifecycle, reservations, workflow/audit-heavy domains.

## 25. When Not to Use It

Avoid when:

- Simple CRUD/reference data
- History is not valuable
- Immediate query consistency dominates
- Team lacks event modeling/operations
- Privacy deletion conflicts cannot be resolved
- Domain events are poorly understood
- Short-lived MVP

Apply selectively to bounded contexts, not automatically to an entire company.

## 26. E-Commerce Example

Order stream:

~~~text
1 OrderCreated(items, customerSnapshot)
2 InventoryReservationAccepted(reservationId)
3 PaymentAuthorized(paymentId)
4 OrderConfirmed
5 ShipmentDispatched(trackingId)
~~~

Command `CancelOrder` rehydrates the stream and rejects cancellation after dispatch.

Projections:

- Customer order page
- Support timeline
- Fulfillment dashboard

Integration publisher emits a stable `OrderConfirmed` contract, not every internal order event.

## 27. AWS Example

Possible implementations:

- DynamoDB table partitioned by aggregate ID with sort key version and conditional writes
- Aurora/RDS append-only event table with unique `(stream_id, version)`
- DynamoDB Streams/CDC or outbox for projection/integration delivery
- SQS/Kinesis/MSK/EventBridge for downstream transport
- DynamoDB/OpenSearch/Aurora/S3 read projections

Do not select a broker as the authoritative store without verifying the event-store requirements.

## 28. Common Mistakes

- Broker called event store without concurrency/query/retention analysis
- CRUD changes plus events both treated as authority
- Client writes arbitrary events
- No expected stream version
- Timestamps used for ordering
- Internal events exposed as permanent integration contracts
- Replay repeats payments/emails
- Snapshot treated as authority
- Historical schema cannot be read
- Personal secrets embedded forever
- No projection rebuild/reconciliation
- Event sourcing adopted for simple audit

## 29. Event Sourcing Checklist

- Domain history/intent justifies source-of-truth complexity.
- Aggregate and per-stream ordering boundary are clear.
- Event store atomically appends with expected version/idempotency.
- Events are immutable, semantic, versioned, and privacy-minimized.
- Domain and integration events are separated.
- Snapshots are disposable optimizations.
- Projections handle duplicate/order/gap and expose freshness.
- Replay cannot repeat external side effects.
- Schema evolution/upcasting supports all retained history.
- Backup/restore and projection rebuild are tested.
- Corrections/deletion/legal behavior is explicit.
- Traditional current-state plus audit/outbox was considered.

## 30. Popular Interview Questions

1. **What is event sourcing?**  
   Expected answer points: ordered immutable domain events per aggregate are source of truth; current state derives by replay/snapshot.
2. **Event sourcing versus event streaming?**  
   Expected answer points: persistence model/aggregate authority and concurrency versus transport/retained partition log for consumers.
3. **How do you handle concurrent commands?**  
   Expected answer points: expected stream version and atomic append; conflict reload/reject/re-evaluate by domain.
4. **Why use snapshots?**  
   Expected answer points: reduce rehydration cost for long streams; optimization tied to version, discard/rebuild, not authority.
5. **How do you query an event-sourced system?**  
   Expected answer points: materialized projections/read models; event streams are optimized for aggregate history, often eventual.
6. **How do you evolve event schemas?**  
   Expected answer points: tolerant reader, upcaster, new version/type, preserve meaning; rewriting history last resort.
7. **How do you undo a mistake?**  
   Expected answer points: append compensating/correction event; preserve actual history, recalculate projections.
8. **How do you replay safely?**  
   Expected answer points: pure projection handlers/replay mode, checkpoints, throttle, no external side effects, validate/switch.
9. **Event sourcing versus audit log?**  
   Expected answer points: events reconstruct authoritative state versus current-state DB remains authority and audit is supplemental.
10. **Event sourcing versus outbox?**  
    Expected answer points: state as events versus durable outgoing publication intent beside current state; can use both.
11. **What are the main disadvantages?**  
    Expected answer points: modeling, eventual projections, schema/replay/snapshots, privacy, debugging/operations, difficult migration.
12. **When is event sourcing justified?**  
    Expected answer points: history/intent/temporal reconstruction and complex event-native domain are core value; selective bounded context.
