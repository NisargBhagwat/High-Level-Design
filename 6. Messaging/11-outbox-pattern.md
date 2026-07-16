# Transactional Outbox Pattern

## 1. The Dual-Write Problem

A service often needs to make one business action visible in two systems:

1. Update its database.
2. Publish an event to a broker.

Example: order service inserts an order and publishes `OrderPlaced`.

```mermaid
flowchart LR
    S["Order service"] --> D[("Order database")]
    S --> B["Message broker"]
```

These are two independent writes. A crash or timeout can occur between them.

## 2. Why Simple Write-Then-Publish Fails

```text
1. Commit order to database
2. Publish OrderPlaced
```

If the process crashes after step 1 but before step 2:

- Order exists.
- Event does not exist.
- Inventory, billing, and analytics never learn about it.

Retrying the API may not help because the client may believe the order succeeded or an idempotency key may return the existing result.

## 3. Why Publish-Then-Write Fails

```text
1. Publish OrderPlaced
2. Commit order to database
```

If step 2 fails:

- Consumers see an event for an order that does not exist.
- They may charge payment or reserve inventory incorrectly.

Changing the order only changes which inconsistency is possible.

## 4. Why Retry Alone Is Insufficient

If publishing times out, the producer may not know whether the broker accepted the event.

- Retrying can publish a duplicate.
- Not retrying can lose the event.
- Keeping retry state only in process memory loses it on crash.

Reliable broker acknowledgements help determine broker durability, but they cannot make the broker write atomic with a separate database transaction.

## 5. Distributed Transaction Option

A distributed transaction such as two-phase commit could theoretically coordinate capable participants.

In practice it is often avoided across microservice databases and brokers because:

- Not all systems support the same protocol.
- Participants stay coupled during coordination.
- Failure recovery is operationally complex.
- Locks/resources may remain held.
- Availability and latency suffer.

The transactional outbox accepts asynchronous publication and uses a local database transaction instead.

## 6. What the Outbox Pattern Is

The service writes both business state and an outgoing event record to the same database in one local transaction.

```mermaid
flowchart LR
    S["Order service"] --> T["One local transaction"]
    T --> O[("orders table")]
    T --> X[("outbox table")]
    X --> R["Outbox relay"]
    R --> B["Message broker"]
```

Because both rows commit or roll back together, every committed business change has a durable publication intention.

## 7. Core Invariant

The outbox establishes:

> If the business transaction commits, an outbox record representing the event also exists durably.

It does not establish:

> The event has already reached every consumer when the API returns.

Publication is normally eventually consistent.

## 8. Outbox Table Example

```sql
CREATE TABLE outbox_events (
    id              UUID PRIMARY KEY,
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(200) NOT NULL,
    aggregate_version BIGINT NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    schema_version  INTEGER NOT NULL,
    payload         JSONB NOT NULL,
    headers         JSONB,
    occurred_at     TIMESTAMPTZ NOT NULL,
    available_at    TIMESTAMPTZ NOT NULL,
    published_at    TIMESTAMPTZ,
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    last_error      TEXT,
    UNIQUE (aggregate_type, aggregate_id, aggregate_version, event_type)
);

CREATE INDEX outbox_unpublished_idx
ON outbox_events (available_at, occurred_at)
WHERE published_at IS NULL;
```

Exact columns depend on retention, ordering, tenancy, privacy, and relay strategy.

## 9. One Local Transaction

```sql
BEGIN;

INSERT INTO orders (id, customer_id, status, version)
VALUES ('order-42', 'customer-7', 'PLACED', 1);

INSERT INTO outbox_events (
    id, aggregate_type, aggregate_id, aggregate_version,
    event_type, schema_version, payload,
    occurred_at, available_at
) VALUES (
    'event-9001', 'Order', 'order-42', 1,
    'OrderPlaced', 1,
    '{"orderId":"order-42","customerId":"customer-7","total":"1499.00"}',
    CURRENT_TIMESTAMP, CURRENT_TIMESTAMP
);

COMMIT;
```

If either insert fails, neither is committed.

## 10. Event Envelope

A useful outgoing event contains:

- Globally unique event ID
- Event type
- Schema version
- Aggregate/entity ID
- Aggregate version or sequence
- Occurred-at time
- Producer/service identity
- Correlation and causation IDs
- Trace context where appropriate
- Tenant/partition information
- Business payload

Do not put secrets or unnecessary personal data in the event simply because the business table contains them.

## 11. Polling Publisher

A polling relay periodically queries unpublished rows, publishes them, and records success.

```mermaid
sequenceDiagram
    participant R as Relay
    participant D as Database
    participant B as Broker
    R->>D: Claim unpublished rows
    D-->>R: Batch
    R->>B: Publish each event
    B-->>R: Durable acknowledgement
    R->>D: Mark acknowledged rows published
```

Advantages:

- Simple and portable
- Explicit retry/control
- No database-log tooling required

Costs:

- Query/write load on database
- Polling latency
- Claiming and ordering complexity with multiple relay workers

## 12. Claiming Rows Safely

Multiple relays must not continuously publish the same rows.

A relational implementation may:

1. Select a bounded batch ordered by creation/sequence.
2. Lock rows using a database-supported mechanism such as `FOR UPDATE SKIP LOCKED`.
3. Mark them claimed with owner and lease expiry, or hold a short transaction only for claiming.
4. Publish outside a long database transaction.
5. Mark confirmed rows published.

Do not hold database locks while waiting indefinitely for broker network calls.

## 13. Change Data Capture Relay

Change Data Capture (CDC) reads committed database log changes and converts outbox inserts into broker events.

```mermaid
flowchart LR
    A["Application transaction"] --> D[("Database + transaction log")]
    D --> C["CDC connector"]
    C --> B["Event stream"]
```

Advantages:

- Low polling load
- Often low publication latency
- Commit order can be observed from the database log
- Scales well for high event volume

Costs:

- More infrastructure and operational expertise
- Database-specific log permissions/retention
- Connector offsets and schema changes must be managed
- Log outage/retention can threaten recoverability

The outbox is the consistency pattern; polling and CDC are two relay implementations.

## 14. Why Duplicate Publication Is Still Possible

Consider:

```text
1. Relay publishes event successfully.
2. Broker acknowledges it.
3. Relay crashes before marking outbox row published.
```

After restart, the relay republishes the row.

The outbox prevents event loss from the application dual write, but normally provides at-least-once publication. Every event needs a stable ID and consumers need idempotency.

## 15. Idempotent Consumer / Inbox

A consumer can store processed event IDs in the same transaction as its business effect:

```sql
BEGIN;

INSERT INTO consumed_events (consumer_name, event_id, processed_at)
VALUES ('inventory-reserver', 'event-9001', CURRENT_TIMESTAMP)
ON CONFLICT DO NOTHING;

-- Continue only when the insert created a row.
UPDATE inventory
SET reserved = reserved + 1
WHERE sku = 'sku-10';

COMMIT;
```

In production code, check whether the inbox insert actually succeeded before applying the update. A unique key such as `(consumer_name, event_id)` makes replay a no-op for that consumer.

## 16. Natural Idempotency and Conditional Writes

An inbox is not the only method.

Alternatives:

- Unique business key: create shipment once per order.
- Conditional state transition: update only from `PENDING` to `PAID`.
- Aggregate version: apply only if incoming version is newer.
- Set value rather than increment value.
- Provider idempotency key: charge once per payment attempt.

Choose based on the actual side effect. External email/SMS/payment APIs may require their own idempotency contract.

## 17. Ordering Within an Aggregate

Outbox events for one aggregate should carry a monotonic version:

```text
order-42 version 1: OrderPlaced
order-42 version 2: OrderConfirmed
order-42 version 3: OrderCancelled
```

The relay should choose broker partition/routing key `order-42` when per-order order matters.

Consumers should still validate aggregate version because:

- Multiple relay workers can complete publishes differently.
- Retry paths can delay an older event.
- Downstream parallel processing can reorder completion.
- Cross-topic routing has no shared total order.

## 18. Concurrent Transactions on One Aggregate

Two transactions can race to create version 6.

Use optimistic concurrency on the business row:

```sql
UPDATE orders
SET status = 'SHIPPED', version = version + 1
WHERE id = 'order-42' AND version = 5;
```

Only the transaction that updates one row proceeds to insert the version 6 outbox event. The loser reloads/retries according to business rules.

## 19. Global Ordering

Global event ordering is expensive and usually unnecessary.

Database log position or an outbox sequence can provide a source commit order, but:

- Multiple databases have no simple shared sequence.
- Parallel publication improves throughput but changes completion order.
- Broker partitions do not share total order.
- Consumers may process concurrently.

Prefer per-aggregate order plus causal identifiers. Require global order only when the business invariant truly needs it.

## 20. Publication State Model

Possible row states:

```text
PENDING -> CLAIMED -> PUBLISHED
              |
              +-> retry after lease expiry
```

State must recover from relay crashes. A permanent `CLAIMED` flag without lease expiry can strand events.

Some designs do not update publication state when CDC is authoritative; the connector checkpoint and outbox retention process serve different roles.

## 21. Broker Confirmation

Mark an event published only after the broker's durability acknowledgement appropriate to the required guarantee.

- Network write completion alone is not sufficient.
- A broker acknowledgement may still be ambiguous after timeout.
- Retrying ambiguous publication is safer when consumers are idempotent.

Product-specific mechanisms include Kafka producer acknowledgements, RabbitMQ publisher confirms, and AWS API success responses.

## 22. Relay Retry and Poison Events

Relay failures include:

- Broker unavailable/throttled
- Authentication/authorization failure
- Oversized event
- Invalid serialization/schema
- Routing/topic missing
- Permanent policy rejection

Transient failures use bounded exponential backoff with jitter. Permanent row-specific failures should be quarantined/alerted rather than blocking every later event indefinitely. If per-aggregate order is strict, later events for that aggregate may also need to wait.

## 23. Cleanup and Retention

Outbox tables grow continuously.

Cleanup options:

- Delete published rows after a safety window.
- Move them to archive storage.
- Partition table by time and drop old partitions.
- Let CDC confirm a safe high-water mark before deletion.

Never delete merely because the event is old if the relay may not have published it. Cleanup needs publication/checkpoint evidence and incident-recovery margin.

## 24. Indexing and Database Impact

A high-volume outbox can affect the source database through:

- Frequent inserts
- Polling scans
- Update churn when marking rows
- Large payload storage
- Index bloat
- Cleanup locks/WAL growth

Mitigations:

- Partial/indexed pending set
- Bounded batches
- Time partitioning
- Short transactions
- Compact event payloads
- CDC for high volume
- Scheduled cleanup with monitoring

Measure impact on the business transaction because outbox durability shares that database path.

## 25. Large Payloads

Do not place very large files directly into an outbox/broker unless the platform and consumers are designed for it.

Claim-check pattern:

1. Store large payload in durable object storage.
2. Put object reference, checksum, version, and authorization context in the event.
3. Consumer retrieves the object.

Now object lifecycle, access, deletion, and event replay must remain coordinated.

## 26. Event Contract Evolution

Outbox rows can wait during an outage, so the publisher and consumers must handle old schema versions.

Practices:

- Include schema version.
- Prefer backward-compatible additive changes.
- Keep old serializers/readers during migration.
- Validate before/at outbox insert.
- Preserve original event semantics; do not reinterpret old rows using only today's code.

For long outages, deployment must not make pending rows unpublishable.

## 27. Outbox Per Service Ownership

Each service writes an outbox in the same database/transaction boundary as its owned business state.

Avoid one shared enterprise outbox that requires services to write into another service's database. That recreates coupling and weakens ownership.

A service with multiple independent databases cannot atomically write one outbox across all of them; the domain boundary or workflow must address that explicitly.

## 28. Outbox Versus Event Sourcing

| Transactional outbox | Event sourcing |
|---|---|
| Business tables are primary state | Event log is primary source of truth |
| Outbox publishes integration/domain events | Stored events reconstruct aggregate state |
| Usually added to existing CRUD model | Requires event-sourced domain design |
| Published rows can be cleaned after policy window | Source events are normally permanent history |

An event-sourced system may still need reliable integration publication or subscriptions, but the patterns are not identical.

## 29. Outbox Versus Database Trigger

A database trigger can automatically insert an outbox row when tables change.

Benefits:

- Harder for application code to forget the outbox write.
- Atomic in the same transaction.

Costs:

- Domain intent may be unclear from low-level row changes.
- Logic is split between application and database.
- Testing/deployment can be harder.
- One table update does not always map cleanly to one business event.

Application-managed outbox is often clearer for semantic domain events; triggers can suit controlled data-change events.

## 30. Outbox Versus Listening to Every Table Change

Publishing raw CDC from business tables exposes storage details:

- Internal columns become contracts.
- One business action may produce many low-level changes.
- Consumers must infer domain meaning.
- Schema refactoring breaks external users.

An explicit outbox records the event the service intends to publish. Raw CDC remains useful for replication, search indexing, analytics, or controlled integration where change semantics are appropriate.

## 31. Node.js Transaction Example

The following is conceptual `pg`-style code:

```js
import crypto from "node:crypto";

async function placeOrder(pool, input) {
  const client = await pool.connect();
  const eventId = crypto.randomUUID();

  try {
    await client.query("BEGIN");

    const orderResult = await client.query(
      `INSERT INTO orders (id, customer_id, status, version, total)
       VALUES ($1, $2, 'PLACED', 1, $3)
       RETURNING id, customer_id, status, version, total`,
      [input.orderId, input.customerId, input.total]
    );

    const order = orderResult.rows[0];
    const event = {
      eventId,
      eventType: "OrderPlaced",
      schemaVersion: 1,
      aggregateId: order.id,
      aggregateVersion: order.version,
      occurredAt: new Date().toISOString(),
      data: {
        orderId: order.id,
        customerId: order.customer_id,
        total: order.total
      }
    };

    await client.query(
      `INSERT INTO outbox_events
       (id, aggregate_type, aggregate_id, aggregate_version,
        event_type, schema_version, payload, occurred_at, available_at)
       VALUES ($1, 'Order', $2, $3, $4, $5, $6, NOW(), NOW())`,
      [eventId, order.id, order.version, event.eventType,
       event.schemaVersion, event]
    );

    await client.query("COMMIT");
    return order;
  } catch (error) {
    await client.query("ROLLBACK");
    throw error;
  } finally {
    client.release();
  }
}
```

The HTTP response can return after the database commit. Event publication occurs asynchronously and is measured by outbox age.

## 32. Polling Relay Pseudocode

```js
async function publishBatch(db, broker) {
  const rows = await db.claimOutboxBatch({
    limit: 100,
    leaseMs: 30_000
  });

  for (const row of rows) {
    try {
      await broker.publish({
        key: row.aggregate_id,
        value: row.payload,
        headers: { eventId: row.id }
      });

      await db.markPublished(row.id);
    } catch (error) {
      await db.releaseWithBackoff(row.id, error);
    }
  }
}
```

If `markPublished` fails after publish, the same stable event ID is sent again later. That is expected.

## 33. End-to-End Example

Order placement:

```mermaid
sequenceDiagram
    participant U as User
    participant O as Order service
    participant D as Order database
    participant R as Outbox relay
    participant B as Broker
    participant I as Inventory consumer
    U->>O: Place order (idempotency key)
    O->>D: Transaction: order + outbox event
    D-->>O: Commit
    O-->>U: Order accepted
    R->>D: Read/observe outbox row
    R->>B: Publish OrderPlaced(event-9001)
    B-->>R: Confirm
    B->>I: Deliver event
    I->>I: Inbox + reserve inventory transaction
    I-->>B: Acknowledge
```

Correctness exists at each boundary:

- API idempotency prevents duplicate order creation.
- Local transaction prevents missing publication intent.
- Stable event ID tolerates duplicate publish.
- Consumer inbox makes repeated delivery safe.

## 34. Failure Scenarios

### Business transaction rolls back

No order and no outbox event exist.

### Service crashes after commit

Outbox row remains; relay publishes later.

### Relay publishes then crashes

Duplicate publish may occur; consumer idempotency handles it.

### Broker is down for hours

Pending rows grow. Monitor oldest age, storage, retention, and drain capacity.

### One malformed row blocks relay

Classify/quarantine it and decide ordering effect; do not spin forever.

### Cleanup deletes unpublished rows

Events are permanently lost. Cleanup must use safe publication/checkpoint evidence.

### Consumer side effect is external

Use the external provider's idempotency key or maintain durable operation state; an inbox alone cannot undo an already repeated non-idempotent call.

## 35. Observability

Monitor:

- Pending outbox row count and bytes
- Oldest pending age
- Created/published rate
- Publication latency percentiles
- Relay batch size and processing duration
- Publish failures by reason
- Attempt count and quarantined rows
- Broker acknowledgement latency
- CDC connector lag/checkpoint health
- Database query/update/cleanup impact
- Duplicate event and consumer inbox-hit rate
- End-to-end event age at consumers

Alert on age/SLO and sustained growth, not only absolute count.

## 36. Advantages

- Removes unsafe database/broker dual write
- Uses familiar local transactions
- Survives process and broker outages
- Works with polling or CDC
- Provides auditable publication intent
- Supports at-least-once delivery with idempotent consumers

## 37. Limitations and New Problems

- Event publication is asynchronous
- Duplicate publication remains possible
- Outbox storage, indexing, relay, and cleanup are operational work
- Ordering across relay workers requires design
- Database write path carries extra load
- Schema evolution must handle old pending rows
- Consumers still need idempotency
- It does not coordinate an entire multi-service business transaction

For multi-service compensation/workflow, see [Saga Pattern](./12-saga-pattern.md).

## 38. Common Misconceptions

### "Outbox provides exactly-once delivery"

Usually no. It prevents lost publication intent and normally publishes at least once.

### "After database commit, event is already on the broker"

No. The outbox row is durable; relay publication is asynchronous.

### "Marking published before sending prevents duplicates"

It can lose events if sending fails. Mark only after broker acknowledgement and accept replay.

### "CDC means no outbox is needed"

Raw table CDC and an explicit domain-event outbox serve different contracts.

### "Consumers do not need idempotency"

Relay crash and acknowledgement ambiguity can republish the same event.

## 39. Design Checklist

- Which business state and outbox share one transaction?
- What stable event ID is generated, and when?
- Which domain event is emitted, rather than raw row change?
- What schema, aggregate ID/version, and trace metadata exist?
- Polling or CDC relay, and why?
- How are rows claimed without long locks?
- Which broker acknowledgement is required?
- How are ambiguous publishes retried?
- How do consumers deduplicate each side effect?
- What ordering boundary is required?
- How are malformed rows quarantined?
- How are pending age and end-to-end age monitored?
- How is table growth partitioned/cleaned safely?
- Can pending old schema versions still publish after deployment?
- How is an external non-idempotent effect protected?

## 40. Interview Summary

The transactional outbox solves the dual-write problem between a service database and a broker. The service commits business state and an outbox event in one local transaction; a polling or CDC relay publishes it later. If publication succeeds but relay state is not recorded, duplicate publication occurs, so events need stable IDs and consumers need idempotent effects or an inbox. Use aggregate versions and routing keys for ordering, broker confirms before marking success, bounded retries/quarantine, and safe retention/cleanup. The pattern guarantees durable publication intent, not synchronous or exactly-once end-to-end delivery.

## 41. Popular Interview Questions

### 1. What problem does the transactional outbox solve?

Expected answer points:

- Atomicity gap between business database write and broker publish.
- Stores business state and publication intent in one local transaction.

### 2. Why not commit the database and then publish?

Expected answer points:

- Crash between writes leaves committed state without event.
- Timeout can make publication result ambiguous.

### 3. How does the outbox relay work?

Expected answer points:

- Poll pending rows or read them through CDC.
- Publish with confirmation, then record/advance progress.

### 4. Can the outbox publish duplicates?

Expected answer points:

- Yes, if publish succeeds and relay crashes before marking progress.
- Stable event ID and idempotent consumer are required.

### 5. Polling versus CDC relay?

Expected answer points:

- Polling is simple/portable but adds queries and latency.
- CDC is efficient/log-ordered but adds infrastructure and log operations.

### 6. How do you preserve event order?

Expected answer points:

- Aggregate version and stable routing/partition key.
- Consumer validates version; global order is usually avoided.

### 7. How do multiple relay workers avoid conflict?

Expected answer points:

- Bounded row claim with locks/leases or partitioned ownership.
- Recover expired claims and avoid broker calls inside long DB locks.

### 8. How do you clean an outbox table?

Expected answer points:

- Remove/archive only safely published/checkpointed rows after margin.
- Time partitions, indexes, and monitored retention.

### 9. Outbox versus event sourcing?

Expected answer points:

- Outbox publishes changes from primary business state.
- Event sourcing stores events as the primary source of truth.

### 10. Does outbox solve a distributed business transaction?

Expected answer points:

- It reliably emits local transaction events.
- Saga/orchestration handles multi-service workflow and compensation.

