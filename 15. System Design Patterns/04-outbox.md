# Transactional Outbox Pattern

## 1. What the Outbox Pattern Is

The transactional outbox pattern stores a business change and its outgoing message/event record in the same local database transaction. A separate relay later publishes the outbox record to a broker.

~~~mermaid
flowchart LR
    S["Order service"] --> T["One local transaction"]
    T --> O[("Orders")]
    T --> X[("Outbox")]
    X --> R["Relay / CDC"]
    R --> B["Broker"]
    B --> C["Consumers"]
~~~

It solves the database-plus-broker dual-write problem without requiring one distributed transaction.

## 2. The Dual-Write Problem

The service wants:

1. Commit order.
2. Publish `OrderPlaced`.

These are independent systems.

### Database first

Crash after commit and before publish:

~~~text
order exists; event missing
~~~

### Broker first

Database transaction later fails:

~~~text
event exists; order missing
~~~

Changing order only changes which inconsistency can occur.

### Benefits

- A committed local change cannot silently lose its publication intent.
- Broker downtime does not require the business transaction to remain open.
- Pending records provide a durable source for retry and operational inspection.

### Costs and New Problems

- Publication is delayed and normally at least once, so duplicates remain possible.
- Relay ownership, ordering, poison records, backlog, cleanup, and monitoring are required.
- Large payloads or unbounded retention can damage the operational database.

## 3. Core Invariant

Outbox guarantees:

~~~text
if business transaction commits,
durable publication intent exists in the same database
~~~

It does not guarantee:

- Message already reached broker when API returns.
- Message is published only once.
- Consumers process only once.
- Every subscriber is current.
- Global ordering.

It creates reliable eventual publication with operational conditions.

## 4. Local Transaction Example

~~~sql
BEGIN;

INSERT INTO orders(id, customer_id, status, version)
VALUES (:order_id, :customer_id, 'PLACED', 1);

INSERT INTO outbox_events(
  event_id,
  aggregate_type,
  aggregate_id,
  aggregate_version,
  event_type,
  schema_version,
  payload,
  occurred_at
) VALUES (
  :event_id,
  'Order',
  :order_id,
  1,
  'OrderPlaced',
  1,
  :payload,
  CURRENT_TIMESTAMP
);

COMMIT;
~~~

Both records commit or neither does.

## 5. Outbox Record

Useful fields:

~~~text
event/message ID
event type and schema version
aggregate ID and version
payload and allowed headers
occurred/created time
partition/tenant key
correlation/causation/trace context
available-at
publication status/attempt/lease
~~~

Minimize personal data. The outbox, broker, logs, DLQ, and consumers replicate the payload.

## 6. Relay Options

### Polling publisher

Queries/claims unpublished rows in batches.

**Advantages**

- Database-neutral and explicit
- Application controls filtering/order

**Costs**

- Polling load and latency
- Claim/lease/concurrency logic
- Cleanup/index maintenance

### Change Data Capture

Reads database log/change stream.

**Advantages**

- Low table polling overhead
- Near-real-time ordered database changes

**Costs**

- Engine/connector operations
- Schema/log-retention coupling
- Re-snapshot/checkpoint behavior

CDC should publish explicit outbox rows, not expose arbitrary table changes as domain contracts.

## 7. Polling Relay Flow

~~~mermaid
sequenceDiagram
    participant R as Relay
    participant D as Database
    participant B as Broker
    R->>D: Claim available batch
    D-->>R: Outbox rows
    loop Each row
      R->>B: Publish event ID
      B-->>R: Durable acknowledgement
      R->>D: Mark published / checkpoint
    end
~~~

Multiple relays need safe row claiming, for example database locking/lease or partition ownership. Never hold a database transaction open while waiting a long time for broker I/O unless the impact is deliberately accepted.

## 8. Why Duplicates Still Happen

Failure window:

1. Relay publishes.
2. Broker durably accepts.
3. Relay crashes before marking row published.
4. Relay publishes again after restart.

Therefore outbox is normally **at least once**.

Consumer must create one logical effect under duplicate delivery.

## 9. Idempotent Consumer and Inbox

~~~sql
BEGIN;

WITH accepted AS (
  INSERT INTO consumer_inbox(consumer_name, event_id, processed_at)
  VALUES ('loyalty', :event_id, CURRENT_TIMESTAMP)
  ON CONFLICT DO NOTHING
  RETURNING 1
)
UPDATE loyalty_accounts
SET points = points + :points
WHERE customer_id = :customer_id
  AND EXISTS (SELECT 1 FROM accepted);

COMMIT;
~~~

Dedup record and business effect commit together.

Other strategies:

- Unique business key
- Set state to aggregate version
- Conditional update if version newer
- Provider idempotency key

In-memory/cache-only dedup is unsafe for durable effects.

## 10. Ordering

Common need: order events per aggregate.

~~~text
partition key = orderId
aggregate versions = 1, 2, 3...
~~~

Outbox insertion preserves transaction-local order, but publication can reorder due to:

- Multiple relays
- Retry
- Broker partitions
- Batch concurrency
- Consumer redelivery

Use aggregate version, partition key, and explicit gap/stale policy. Do not depend solely on timestamps.

## 11. Relay Concurrency

Scaling approaches:

- Partition outbox by tenant/hash.
- Claim rows with lease/skip-locked semantics.
- One relay per database shard.
- CDC partitions/checkpoints.

Protect ordering and broker/database capacity.

Metrics by relay partition reveal one hot tenant or poison record blocking progress.

## 12. Publication Status Strategies

### Mark row published

Simple, but table grows and updates create write overhead.

### Delete after publish

Smaller active table, but audit/debug/replay evidence is removed and deletion is another write.

### Append-only plus external checkpoint

Works with CDC/log-like systems; retention/checkpoint recovery must be reliable.

Choose from audit, replay, cost, compliance, and database behavior.

## 13. Cleanup and Retention

Outbox growth can degrade source database:

- Index size
- Vacuum/compaction
- Backup size
- Poll query performance

Use:

- Partial/filtered index for unpublished rows
- Bounded batches
- Partition by time/status where supported
- Archive/delete published rows after recovery window
- Monitor oldest unpublished age

Do not delete before publisher/broker/reconciliation evidence is sufficient.

## 14. Backpressure

If broker is down, outbox accumulates.

Define:

- Maximum tolerated oldest age
- Database storage capacity
- Relay retry/backoff/jitter
- Producer throttling or load shedding
- Priority classes
- Alert and recovery rate

When broker recovers, an uncontrolled relay surge can overload broker and consumers. Drain with bounded rate.

## 15. Poison Records

One malformed/oversized event should not block all later events.

Options:

- Validate/serialize before local commit.
- Retry transient publication.
- Quarantine permanent publication error with owner/alert.
- Continue independent partitions.
- Repair/re-publish with audit.

Do not silently mark a required event as published when it was discarded.

## 16. Outbox and API Completion

API returns after:

~~~text
business + outbox transaction committed
~~~

Downstream effects may still be pending.

If caller needs final cross-service outcome:

- Return `202` plus operation status.
- Use saga state.
- Publish completion event/webhook.
- Provide query/reconciliation.

Outbox provides durable intent, not synchronous business completion.

## 17. Event Contract Evolution

Outbox payload is a contract:

- Stable event type/meaning
- Schema version
- Additive fields/defaults
- Consumer compatibility checks
- Deprecation
- Old retained/replayed event support

Store a self-contained immutable payload when later database rows may change. A relay that re-queries current state can publish meaning different from the original transaction.

## 18. Transaction Boundaries

Outbox only works when business data and outbox record share one atomic local transaction.

If:

~~~text
business data in database A
outbox table in database B
~~~

the dual-write problem remains.

For systems without multi-item transactions, use a data model/change stream that atomically records state and event intent in one item/partition or use engine-specific transactional support.

## 19. Sharded Databases

Each shard should generally own a local outbox:

~~~text
shard 1 state + outbox -> relay 1
shard 2 state + outbox -> relay 2
~~~

Global publication order is unavailable without extra coordination. Use aggregate/shard ordering.

Rebalancing needs:

- No lost outbox partition
- Checkpoint transfer
- Duplicate-safe replay
- Monitoring per shard

## 20. Outbox vs Related Patterns

| Pattern | Difference |
|---|---|
| Event sourcing | Domain events are authoritative state |
| Saga | Coordinates multi-step local transactions |
| Inbox/idempotent consumer | Prevents duplicate consumer effect |
| CDC | Mechanism that can relay outbox records |
| Broker transaction | Atomicity inside broker scope, not arbitrary source DB |
| Dual write with retry | Still has crash/unknown-outcome window |

A saga commonly uses an outbox at every participant transition.

## 21. Observability

Measure:

- Oldest unpublished age
- Unpublished count/bytes
- Commit-to-publish latency
- Relay publish rate/error/retry
- Database poll/lock cost
- Broker acknowledgement latency
- Duplicate publication
- Quarantined rows
- Consumer lag/DLQ
- Business reconciliation mismatch

Alert on age and business impact, not only row count.

## 22. Recovery and Replay

Recovery scenarios:

- Relay loses checkpoint: safely republish from earlier point.
- Broker loses data according to its failure model: replay retained outbox/archive.
- Consumer projection corrupted: replay broker/archive/source events.

Retention determines how far back recovery can go.

Replay must:

- Preserve event IDs.
- Throttle.
- Avoid duplicate external side effects.
- Respect privacy/deletion.
- Separate live and replay metrics.

## 23. Testing

- Business/outbox atomic commit/rollback
- Crash before/after broker acknowledgement
- Duplicate publication and consumer dedup
- Multiple relay claiming
- Aggregate ordering and gaps
- Broker outage/backlog/recovery burst
- Poison/oversized payload
- Cleanup while relay active
- Schema old/new consumers
- Shard/rebalance/checkpoint
- Backup/restore/replay
- Privacy deletion and reconciliation

## 24. E-Commerce Example

Order transaction writes:

~~~text
orders(ord-42, CONFIRMED, version=8)
outbox(event-900, OrderConfirmed, aggregateVersion=8)
~~~

Relay publishes with `orderId` partition key.

Notification, loyalty, fulfillment, and analytics each use an independent subscription/queue. Loyalty records `event-900` in its inbox with the points update.

Order confirmation is authoritative even if notification is delayed.

## 25. AWS Example

Possible mappings:

- Aurora/RDS outbox table plus polling ECS/Lambda worker or CDC tooling
- DynamoDB transaction/item plus DynamoDB Streams
- SQS/SNS/EventBridge/Kinesis/MSK as destination
- DynamoDB/Aurora consumer inbox

Lambda/Event Source Mapping may retry, so handlers remain idempotent. Service choice does not create cross-system exactly-once effects.

## 26. Common Mistakes

- Business data and outbox in different transaction/databases
- Marking published before broker acknowledgement
- Claiming exactly once
- Consumer not idempotent
- No aggregate version/partition strategy
- Relay re-queries mutable current state
- One poison record blocks all
- No oldest-age alert
- Outbox table grows forever
- Cleanup deletes needed recovery history
- Broker recovery floods consumers
- Secrets/personal rows copied wholesale

## 27. Outbox Checklist

- Business state and outbox intent commit atomically.
- Event ID/type/schema/aggregate/version/partition are stable.
- Relay polling or CDC ownership/checkpoint is explicit.
- Broker acknowledgement point is understood.
- Duplicate publication is expected and consumers are durable-idempotent.
- Ordering is scoped per aggregate/partition with gap handling.
- Backlog age/storage/backpressure and recovery rate are bounded.
- Poison records are quarantined without silent loss/global blockage.
- Payload is immutable, minimal, compatible, and privacy-classified.
- Cleanup/retention supports audit/replay/DR requirements.
- Metrics cover commit-to-publish and downstream business lag.
- Crash, duplicate, outage, cleanup, shard, and replay are tested.

## 28. Popular Interview Questions

1. **What problem does the transactional outbox solve?**  
   Expected answer points: atomic business database update plus durable publication intent without database-broker distributed transaction.
2. **How does the outbox work?**  
   Expected answer points: state and outbox row in one local transaction; relay polling/CDC publishes later.
3. **Does outbox guarantee exactly once?**  
   Expected answer points: no; crash after publish before mark/checkpoint duplicates, so at-least-once plus idempotent consumer.
4. **How do consumers deduplicate?**  
   Expected answer points: durable inbox/event/business key committed atomically with effect, version/conditional update, provider key.
5. **Polling publisher versus CDC?**  
   Expected answer points: explicit portable query/claim with poll load versus log/change connector/checkpoint and engine coupling.
6. **How is ordering preserved?**  
   Expected answer points: aggregate version and broker partition key, controlled relay concurrency, explicit gap/stale handling; not global timestamp.
7. **What happens when broker is down?**  
   Expected answer points: outbox grows; backoff, age/storage SLO, producer pressure policy, bounded catch-up rate.
8. **How do you clean the outbox table?**  
   Expected answer points: partial index/partition/batched archive-delete after acknowledgement/recovery window; monitor DB impact.
9. **Outbox versus event sourcing?**  
   Expected answer points: outgoing intent beside current state versus events are source of truth; can use both.
10. **Can an outbox be in another database?**  
    Expected answer points: not safely for this invariant unless one atomic transaction spans both; otherwise dual-write remains.
11. **How does outbox help a saga?**  
    Expected answer points: each local state transition durably records result/next command so crash cannot lose workflow message.
12. **What should be monitored?**  
    Expected answer points: oldest unpublished age, count/bytes, commit-publish latency, relay error/retry/quarantine, consumer/business lag.
