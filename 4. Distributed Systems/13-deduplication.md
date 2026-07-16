# Deduplication

## 1. What Deduplication Is

Deduplication identifies repeated representations of the same logical request, event, file, or record and ensures they are stored, processed, or applied according to a defined duplicate policy.

Examples:

- Suppress a redelivered payment event.
- Avoid creating the same order twice.
- Store one copy of identical file chunks.
- Merge duplicate customer records.
- Ignore a stale repeated projection update.

The important phrase is **same logical item**. The system needs an identity rule; byte equality alone is not always enough.

## 2. Why Duplicates Are Normal

Distributed systems create duplicates through:

- Client retries after timeout
- Message redelivery after lost acknowledgement
- Producer retry after broker response loss
- Consumer crash after committing state but before acknowledging
- Leader failover and replay
- Batch/job restart
- Data import overlap
- At-least-once CDC delivery
- Multi-region reconciliation

Designing as though each message appears exactly once makes normal failures become data corruption.

## 3. Duplicate Delivery Timeline

```mermaid
sequenceDiagram
    participant B as Broker
    participant C as Consumer
    participant D as Database

    B->>C: Event E42
    C->>D: Apply business update
    D-->>C: Commit
    C--xB: Acknowledgement lost
    Note over B: Visibility timeout/retry
    B->>C: Event E42 again
```

The second delivery is correct behavior for an at-least-once broker. The consumer must recognize `E42` or make its state transition naturally idempotent.

## 4. Deduplication Versus Idempotency

- **Deduplication:** remembers or derives whether identity `X` was seen and suppresses/reuses duplicates.
- **Idempotency:** repeated execution has one intended business effect.

Examples:

- A `SET status='PAID'` operation may be naturally idempotent without a dedupe table.
- An increment is not naturally idempotent, so event-ID dedupe can prevent double increment.
- Dedupe retention expiry can allow old duplicate again; a domain unique constraint may provide stronger permanent idempotency.

Prefer naturally idempotent state transitions, and use dedupe where identity tracking is needed.

## 5. Define Duplicate Identity

Possible identity keys:

- Client-generated request ID
- Producer ID plus sequence number
- Event UUID
- Business natural key such as `(account_id, billing_period)`
- File/chunk content hash
- Source record ID plus version
- Canonical payload hash

Choose based on semantics.

Two identical payloads may be separate valid events, such as two purchases of the same product. Hashing payload alone would incorrectly drop one.

## 6. Source-Generated Stable IDs

Best practice is to assign identity at the source before first transmission.

```text
producer creates event_id=E42
all retries carry event_id=E42
```

If an intermediary generates a fresh ID on every retry, downstream consumers cannot know that attempts represent the same logical event.

For a transaction outbox, the outbox row ID is a stable event ID across publication retries.

## 7. Inbox Table Pattern

Each consumer records processed event identities.

```sql
CREATE TABLE consumer_inbox (
    consumer_name VARCHAR(100) NOT NULL,
    event_id      VARCHAR(200) NOT NULL,
    processed_at  TIMESTAMP NOT NULL,
    PRIMARY KEY (consumer_name, event_id)
);
```

The consumer name is part of the key because different consumers should each process the event once for their own effect.

## 8. Atomic Check and Effect

Unsafe:

```text
if event_id not in inbox:
    apply effect
    insert event_id
```

Two duplicate consumers can race, or a crash can occur between effect and insert.

Safe when business state shares the database:

```text
BEGIN
  INSERT inbox(consumer, event_id) ON CONFLICT DO NOTHING
  if insert did not win: COMMIT and acknowledge duplicate
  apply business update
COMMIT
acknowledge broker
```

Inbox reservation and state effect must be one transaction.

## 9. Why "Check Cache Then Process" Is Weak

Using a distributed cache:

```text
SET event_id seen NX TTL
```

can reduce duplicate load, but for critical effects:

- Cache can evict the key.
- Cache failover can lose it.
- Key can expire before late redelivery.
- Marking seen before effect can lose work if process crashes.
- Marking seen after effect can duplicate work if process crashes.

Use durable transactional dedupe for financial or irreversible operations. Cache can be a front-line optimization.

## 10. Dedupe Window and Retention

Deduplication is usually bounded by time or sequence history.

Retention must exceed:

- Broker message retention/redelivery delay
- Maximum producer retry period
- Consumer outage duration
- Replay/reprocessing window
- Offline client duration

If keys are retained seven days, an eight-day-old duplicate may be processed again.

State the guarantee:

```text
Duplicate event IDs are suppressed for 30 days per consumer.
```

Permanent business uniqueness belongs in a durable domain constraint.

## 11. Cleanup Strategies

- Time-partition inbox table and drop old partitions.
- Delete rows in bounded batches.
- Store day/bucket with identity.
- Compact by producer high-water mark.
- Retain only latest version per entity when older events are permanently stale.

Cleanup should avoid large deletes that overload the database or block foreground processing.

## 12. Sequence-Based Deduplication

A producer assigns increasing sequence numbers:

```text
producer P: 101, 102, 103, ...
```

Consumer stores highest contiguous/processed sequence.

Benefits:

- Compact state compared with every event ID.
- Detects duplicates and gaps.

Complications:

- Out-of-order delivery requires a gap set/buffer.
- Producer restart must preserve identity/sequence epoch.
- Multiple independent producer streams need separate high-water marks.
- Skipping failed events may block contiguous advancement.

## 13. Version-Based State Application

For state-update events, store entity version:

```text
current projection version = 12
event version = 11 -> ignore as stale/duplicate
event version = 13 -> apply
event version = 15 -> gap; delay or rebuild depending contract
```

This handles duplicates and reordering while protecting against state regression.

It works when source produces a reliable per-entity version sequence.

## 14. Natural-Key Deduplication

A database unique constraint can encode business identity:

```sql
UNIQUE(account_id, billing_period)
```

Advantages:

- Permanent guarantee
- Atomic under concurrency
- No separate dedupe cleanup

Use for:

- One invoice per period
- One enrollment per user/course
- One payment record per provider reference
- One reaction per user/post, if toggling semantics are defined

Natural-key uniqueness is often stronger than temporary request-ID dedupe.

## 15. Hash-Based Deduplication

Compute a content hash and use it as identity.

Good for:

- File/chunk storage
- Immutable artifact upload
- Exact byte-level data duplicate detection

Risks:

- Cryptographic collision probability, though small with appropriate hash
- Canonicalization of logically equivalent but byte-different content
- Two identical payloads may be separate valid business events
- Hashing large content costs CPU/I/O

Always verify the domain treats identical content as the same logical item.

## 16. Bloom Filters for Approximate Deduplication

A Bloom filter is a space-efficient probabilistic set.

Properties:

- No false negatives for inserted items under correct operation.
- Possible false positives: says "seen" when item was not inserted.
- Cannot normally delete without a counting/stable variant.

Use cases:

- Avoid expensive database lookup when filter says definitely unseen.
- Approximate analytics where dropping rare new items is acceptable.
- Front filter before authoritative dedupe table.

Do not use a false-positive structure as the only gate for money, orders, or required messages.

## 17. Broker-Side Deduplication

A broker may suppress messages with repeated producer/message IDs within a configured window or producer session.

Benefits:

- Reduces duplicate delivery volume.
- Simplifies normal producer retry.

Limits:

- Window may expire.
- Producer identity/session may reset.
- Consumer can still crash after side effect before acknowledgement.
- External database effect is outside broker transaction.

Consumer-side idempotency remains the safe default.

## 18. Producer Idempotence

An idempotent producer can use producer ID and sequence to prevent retry from appending duplicate records to a broker partition.

This improves log semantics, but it does not ensure:

- Consumer side effect happens once
- Cross-partition transaction is atomic unless separately supported
- External API call happens once
- Business event isn't produced twice by application logic under different IDs

Trace the identity through the full workflow.

## 19. External Side Effects

An inbox transaction cannot atomically include an email provider or payment API.

Pattern:

1. Inbox and local state commit.
2. Same transaction writes an outbox command with deterministic child operation ID.
3. Dispatcher calls external service using that ID as idempotency key/reference.
4. Result is recorded and reconciled.

This composes dedupe across boundaries rather than hoping one local table controls the world.

## 20. Deduplicating Notifications

Business rule matters:

- Do not send the same order-shipped email twice for one shipment version.
- It is valid to send reminders on different dates.

Identity might be:

```text
(notification_type, order_id, shipment_version)
```

It should not be only `(user, template)`, which could suppress valid future notifications.

## 21. Data Record Deduplication

Entity matching is different from retry dedupe.

Duplicate customer records may have:

- Different spellings
- Different emails/phones
- Partial fields
- Conflicting addresses

Techniques:

- Deterministic normalization and exact keys
- Probabilistic/fuzzy matching
- Master-data survivorship rules
- Manual review
- Merge history and reversible mapping

False merge can be worse than duplicate records, so thresholds and auditability matter.

## 22. Storage-Level Deduplication

Content-addressed storage uses a hash as object/chunk key:

```text
hash(chunk bytes) -> stored chunk
files reference chunk hashes
```

Benefits:

- Saves space for repeated content
- Supports integrity verification

Costs/new problems:

- Reference counting/garbage collection
- Privacy leakage if hash existence is exposed
- Encryption can prevent cross-object equality unless carefully designed
- Small-chunk metadata overhead
- Hash calculation and index lookup cost

This is separate from API/message dedupe but follows the same identity principle.

## 23. Ordering and Deduplication

Deduplication alone does not enforce ordering.

Events:

```text
v2 arrives, then v1
```

Both IDs are unique, so a pure seen-ID table processes both. If `v1` overwrites `v2`, state regresses.

Combine:

- Event ID dedupe
- Per-entity version check
- Ordered queue partition
- Valid state transition check

Each solves a different problem.

## 24. Partitioning the Dedupe Store

At scale, partition by a stable scope:

```text
hash(consumer_name + event_id)
```

But if business effect is partitioned by entity, keeping dedupe and state in the same transactional partition can be more valuable than even key distribution.

Consider:

- Hot producers/events
- Cross-partition atomicity
- Retention/partition drops
- Reprocessing by consumer version
- Regional duplicate handling

## 25. Consumer Versioning and Replay

A replay may intentionally reprocess every event for a new projection version.

Scope inbox identity by processing purpose/version:

```text
(consumer_name, consumer_version, event_id)
```

Otherwise old dedupe records may suppress a required rebuild.

Do not casually change consumer identity in production; it can also cause every historical event to apply again to non-rebuild-safe state.

## 26. Failure Scenarios

### Crash After Effect Before Seen Record

Duplicate effect on retry.

Mitigation: effect and inbox insertion in same transaction.

### Seen Record Before Effect

Crash loses work permanently.

Mitigation: same transaction/state machine, not separate writes.

### Dedupe TTL Expires Too Soon

Late redelivery applies again.

Mitigation: align retention with maximum replay window or enforce permanent business key.

### Same Key, Different Payload

Wrong request suppressed.

Mitigation: bind identity to payload hash and reject conflict.

### False Positive in Approximate Filter

New event dropped.

Mitigation: use filter only as optimization before authoritative lookup for critical data.

## 27. Observability

Track:

- Duplicate rate by producer and consumer
- Dedupe lookup latency
- Unique constraint conflicts
- Inbox growth and cleanup lag
- Oldest redelivered duplicate
- Payload mismatch for same ID
- Sequence gaps and out-of-order events
- Approximate-filter false-positive estimate
- Duplicate business effects found by reconciliation
- Replays suppressed unexpectedly

A sudden duplicate-rate increase may indicate producer timeout, broker acknowledgement, or consumer stability problems.

## 28. Common Misconceptions

### "Duplicate payload means duplicate event"

Not always; identical purchases or clicks can be separate valid events.

### "The broker removes all duplicates"

Broker and consumer/database transactions are different boundaries.

### "A Redis key is enough for payment dedupe"

Eviction, failover, TTL, and non-atomic effects make it unsafe as the only boundary.

### "Dedupe solves ordering"

No. Use sequence/version/partition ordering separately.

### "Keep every event ID forever"

Sometimes necessary, usually expensive. Define a window and use permanent domain keys for lasting uniqueness.

### "At-most-once delivery is better"

It avoids duplicates by allowing loss. Critical work often prefers at-least-once plus idempotent effects.

## 29. Design Checklist

- What makes two items the same logical item?
- Where is stable identity generated?
- Is identity preserved across every retry/hop?
- Is dedupe scoped per tenant/operation/consumer?
- Is check plus effect atomic?
- Is ordering/version validation also needed?
- How long is dedupe state retained?
- Can a natural unique key provide permanent protection?
- How are external effects deduplicated?
- Can approximate filters safely drop a new item?
- How do replay and consumer versioning interact?
- What metrics reveal duplicates and false suppression?

## 30. AWS Example Without Product Dependence

A queue consumer can store `(consumer, message_id)` in an inbox table within the same transaction as its database update. A time-partitioned inbox supports cleanup. A managed queue's dedupe feature may reduce repeats, but consumer idempotency remains necessary because acknowledgement and business commit are separate.

## 31. Interview Summary

- Duplicates are expected under retries, redelivery, replay, and failover.
- Deduplication requires a stable semantic identity.
- Generate identity at the source and preserve it across attempts.
- Insert inbox identity and apply state in one transaction.
- Natural unique constraints provide durable business dedupe.
- Dedupe windows must cover retry/redelivery duration.
- Broker-side or cache dedupe does not replace consumer correctness.
- Dedupe does not solve ordering; use versions/sequences too.
- External effects need propagated deterministic identities and reconciliation.

## 32. Popular Interview Questions

### 1. Why do duplicate messages occur?

Expected answer points:

- Lost acknowledgements, retries, consumer crash, failover, replay, and at-least-once delivery.
- Duplicates are normal failure behavior.

### 2. How do you deduplicate queue messages?

Expected answer points:

- Stable event ID generated by producer.
- Consumer inbox unique key.
- Inbox insertion and business update in one transaction.

### 3. Why must dedupe and effect be atomic?

Expected answer points:

- Seen-before-effect can lose work.
- Effect-before-seen can duplicate work.
- One transaction resolves local database boundary.

### 4. How is deduplication different from idempotency?

Expected answer points:

- Dedupe recognizes repeated identity.
- Idempotency is one-effect behavior.
- Natural idempotence can avoid explicit seen-ID storage.

### 5. How long should dedupe keys be stored?

Expected answer points:

- At least maximum retry/redelivery/replay window.
- State the bounded guarantee.
- Use permanent business constraint for lifelong uniqueness.

### 6. Can a Bloom filter be used for deduplication?

Expected answer points:

- It is approximate with false positives.
- Use as optimization or when dropping rare new items is acceptable.
- Not sole authority for critical work.

### 7. How do you handle duplicate and out-of-order events?

Expected answer points:

- Event-ID dedupe plus per-entity sequence/version check.
- Ordered partition or gap handling where required.

### 8. Is broker-side dedupe enough?

Expected answer points:

- No; consumer can commit effect and fail before ack.
- Dedupe window/session may be limited.
- External effects are outside broker boundary.

### 9. How do you deduplicate external API calls?

Expected answer points:

- Propagate stable child idempotency key/reference.
- Record operation status and reconcile unknown outcomes.

### 10. When is a content hash a good dedupe key?

Expected answer points:

- Immutable file/chunk identity where equal bytes mean same object.
- Not when identical payloads can be separate valid business actions.

### 11. How do replays interact with dedupe?

Expected answer points:

- New projection may need consumer-version scope or a fresh destination.
- Reusing old inbox may suppress intended replay.

### 12. What should be monitored?

Expected answer points:

- Duplicate rates, inbox conflicts/growth, sequence gaps, payload mismatch, late duplicates, and reconciliation findings.

