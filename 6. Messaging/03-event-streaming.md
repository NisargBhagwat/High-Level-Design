# Event Streaming

## 1. What Event Streaming Is

Event streaming stores an append-only sequence of events for a retention period and lets consumers read it independently using positions called offsets, sequence numbers, or cursors.

```mermaid
flowchart LR
    P1["Producer A"] --> T[("Stream/topic partitions")]
    P2["Producer B"] --> T
    T --> C1["Fraud consumer group"]
    T --> C2["Analytics consumer group"]
    T --> C3["Search projection group"]
```

Unlike a traditional work queue, one consumer acknowledging an event does not delete it for other consumers. Retention is independent from one consumer's progress.

## 2. The Problem It Solves

Organizations need to:

- Capture high-volume events continuously.
- Feed many independent systems.
- Replay history after bugs or new use cases.
- Build real-time projections/analytics.
- Preserve per-entity order.
- Decouple producers from consumer processing time.

An event stream becomes a durable, replayable integration history.

## 3. Append-Only Log

Records are appended to an ordered partition:

```text
offset 100: order 42 created
offset 101: order 77 created
offset 102: order 42 confirmed
```

Records are normally immutable after append. Corrections appear as new events.

This simplifies sequential storage and replay but requires consumers to interpret evolving state.

## 4. Partition

A stream/topic is split into partitions for scale.

```mermaid
flowchart TD
    T["orders topic"] --> P0["Partition 0: offsets 0..N"]
    T --> P1["Partition 1: offsets 0..M"]
    T --> P2["Partition 2: offsets 0..K"]
```

Each partition has its own order and throughput. There is normally no cheap total order across all partitions.

## 5. Partition Key

Producer chooses key such as:

```text
orderId, customerId, deviceId, accountId
```

Same key maps to the same partition under stable partitioning, preserving per-key order.

Bad key:

- Constant key -> one hot partition.
- Random key -> events for one entity can reorder across partitions.
- Time bucket -> current bucket hotspot.

Choose based on required ordering and even load.

## 6. Offset / Cursor

Consumer position records what has been read/processed.

```text
partition 0 -> offset 1502
partition 1 -> offset 918
```

Different consumer groups hold independent positions and can process at different speeds.

Offset commit must follow business effect, or work can be skipped.

## 7. Consumer Group

Within one group, partitions are assigned among consumers so each partition is normally processed by one group member at a time.

```mermaid
flowchart LR
    P0["Partition 0"] --> C1["Consumer A"]
    P1["Partition 1"] --> C1
    P2["Partition 2"] --> C2["Consumer B"]
    P3["Partition 3"] --> C3["Consumer C"]
```

Maximum useful parallelism for one group is bounded by active partitions, unless processing within a partition is parallelized while preserving required ordering.

## 8. Multiple Independent Groups

Fraud, analytics, and search use separate group IDs/cursors. Each sees the complete stream relevant to it.

This combines pub/sub fan-out between groups with queue-like competing consumers inside one group.

## 9. Retention

Records remain based on:

- Time
- Total bytes
- Per-partition segment policy
- Compaction
- Combination

Retention must cover:

- Maximum consumer outage
- Bug discovery/replay window
- New projection bootstrap
- Compliance/storage policy

If a consumer falls behind retention, it cannot read deleted history and needs a snapshot/rebuild source.

## 10. Replay

Consumer can reset offset and process events again.

Use cases:

- Rebuild search index
- Fix consumer bug
- Create new analytics projection
- Recover lost downstream database

Requirements:

- Consumer is idempotent/rebuild-safe.
- External side effects are disabled/deduplicated during replay.
- Replay does not starve live processing.
- Schema history remains understandable.

## 11. Log Compaction

Compaction retains at least the latest record per key, subject to system semantics, rather than every historical update forever.

Example:

```text
user-1 name=A
user-2 name=B
user-1 name=C

compacted logical result retains latest user-1=C and user-2=B
```

Useful for rebuilding current state/configuration.

Tombstone records represent deletes and need retention long enough for consumers/compaction.

## 12. Event Stream Versus Queue

| Aspect | Queue | Event stream |
|---|---|---|
| Primary goal | Complete work | Retain/process event history |
| Removal | Often after ack | Retention independent of one consumer |
| Position | Broker-owned pending/in-flight | Consumer-group offset/cursor |
| Replay | Limited/operational | Core capability |
| Fan-out | Separate queues/subscriptions | Independent groups |
| Ordering | FIFO/group-dependent | Per partition |

Products overlap; choose based on semantics rather than label.

## 13. Event Stream Versus Database Change Log

CDC can publish row changes to a stream, but business events and row changes differ.

Row change:

```text
orders.status changed CREATED -> CONFIRMED
```

Business event:

```text
order.confirmed because payment authorized
```

Business event communicates domain meaning; raw CDC communicates storage mutation. Use CDC carefully to avoid leaking schema coupling.

## 14. Event Time Versus Processing Time

- **Event time:** when event happened at source.
- **Ingestion time:** when broker received it.
- **Processing time:** when consumer handled it.

Late/out-of-order events require windowing strategy. Wall clocks can skew; per-key sequence/version often protects state transitions better.

## 15. Stream Processing

Operations include:

- Filter
- Map/transform
- Aggregate
- Join streams/tables
- Window counts/sums
- Detect patterns
- Build materialized views

Stateful processing needs checkpointing, recovery, event-time/watermark handling, and idempotent/transactional sinks.

## 16. Windows

### Tumbling

Non-overlapping fixed windows:

```text
10:00-10:05, 10:05-10:10
```

### Sliding/Hopping

Overlapping windows updated at intervals.

### Session

Groups events separated by inactivity gaps.

Define late-event allowance and when results are considered final.

## 17. Watermarks

A watermark estimates that events earlier than time `T` are unlikely to arrive later.

It enables window completion while tolerating bounded lateness.

Late events can:

- Update previous result
- Go to correction stream
- Be dropped with metric
- Trigger compensation

No watermark can prove no delayed event will ever arrive.

## 18. Delivery and Processing Semantics

### At-Least-Once

Consumer can replay after crash, so duplicates occur.

### At-Most-Once

Advance position before effect; crash may lose work.

### Transactional/Exactly-Once Within Boundary

Some platforms atomically coordinate consumed offsets and produced records/state within supported ecosystem.

External database/API effects still require idempotency, outbox/inbox, or sink integration.

## 19. Offset Commit Race

Bad:

```text
commit offset -> update DB -> crash
```

Event is skipped.

Better:

```text
apply idempotent DB effect -> commit offset
```

Crash after DB commit before offset commit causes duplicate, handled by inbox/version.

## 20. Rebalancing

When consumers join/leave or partitions change, ownership is reassigned.

During rebalance:

- Processing may pause.
- In-flight work may be duplicated.
- Old owner must stop safely.
- New owner resumes from committed offset/checkpoint.

Keep handlers bounded, commit carefully, and monitor rebalance frequency/duration.

## 21. Lag

Consumer lag is distance between latest stream position and consumer processed/committed position.

Measure:

- Records behind
- Bytes behind
- Event-time age behind
- Oldest unprocessed event age

Age is often most meaningful to business SLO.

## 22. Backpressure

If consumer cannot keep up:

- Lag grows.
- Retention headroom shrinks.
- Downstream overload increases retries.

Mitigate:

- Increase partitions and consumers.
- Batch/vectorize processing.
- Limit in-flight work.
- Scale downstream safely.
- Shed non-critical events only by explicit policy.
- Throttle producers when backlog threatens retention/business SLO.

## 23. Hot Partition

A popular key or skewed key distribution overloads one partition.

Adding partitions may not split one key.

Options:

- Better key distribution
- Salt mergeable events and aggregate later
- Allocate dedicated partition/topic
- Batch hot-key events
- Accept serialization for strict ordered entity

Ordering and load balance trade off.

## 24. Schema Evolution

Streams retain old events, so consumers may encounter years of schema versions.

Use:

- Backward/forward-compatible schema rules
- Schema registry/validation
- Event type/version
- Defaults for new fields
- No semantic reuse of fields
- Consumer tests against historical samples

Deleting a field from current code does not remove it from retained history.

## 25. Event Naming and Semantics

Prefer facts in past tense:

```text
order.confirmed
payment.authorized
shipment.dispatched
```

Commands express intent:

```text
generate.invoice
reserve.inventory
```

Mixing command and event semantics makes ownership/retry harder. A fact should not be "rejected" by downstream as if it never occurred.

## 26. Event Sourcing Distinction

Event sourcing stores domain events as the source of truth for entity state. Event streaming transports/retains events for processing.

A system can use Kafka/streaming without event sourcing. Event sourcing requires aggregate reconstruction, versioning, snapshots, invariant handling, and immutable event semantics.

## 27. Example: Clickstream

- Producers send clicks with user/session key.
- Stream partitions by user/session for local order.
- Real-time consumer aggregates active sessions.
- Data-lake sink retains raw history.
- Fraud group detects unusual patterns.
- Replay can rebuild analytics.

Duplicates are deduplicated by event ID where exact counts matter.

## 28. Example: Order Events

- Order service publishes outbox events with `orderId` key and aggregate version.
- Search group builds order view.
- Analytics group tracks conversion.
- Fulfillment may consume command queue derived from confirmed events.
- Each group commits offsets after idempotent local effect.

Per-order version prevents stale event from regressing state.

## 29. Failure Scenarios

### Producer Retries

Duplicate record unless idempotent producer/key handling; consumer remains idempotent.

### Consumer Crashes After Sink Commit

Offset not committed, record repeats. Inbox/version prevents duplicate effect.

### Consumer Falls Behind Retention

Required offsets are gone. Restore from snapshot/source and resume current stream.

### Partition Leader/Shard Changes

Brief unavailability/retry; producer acknowledgement and consumer offsets determine safety.

### Bad Event Schema

Quarantine/dead-letter or park partition with controlled policy; do not loop silently.

## 30. Observability

- Produce rate, errors, acknowledgement latency
- Bytes/records per partition
- Partition skew/hot keys
- Consumer lag in records and time
- Rebalance count/duration
- Processing latency/error/retry
- Offset/checkpoint commit failures
- Retention headroom
- Schema validation failures
- Duplicate/out-of-order event count
- End-to-end event-to-effect latency
- Stream/storage capacity

## 31. Benefits

- High-throughput append and sequential processing
- Durable retention and replay
- Independent consumer groups
- Per-key ordering
- Real-time and batch integration from same history
- Scalable materialized views/analytics
- Decoupled producers and consumers

## 32. Costs and New Problems

- Partition-key and ordering design
- Consumer lag/rebalancing
- Schema history/governance
- Idempotent sinks
- Retention/storage cost
- Hot partitions
- Operational complexity
- Eventual consistency
- Difficult cross-partition/global order
- Replay side-effect risk

## 33. Common Misconceptions

### "A stream is just a faster queue"

Its retained log, replay, offsets, partitions, and multiple groups create different semantics.

### "Kafka/Kinesis gives global order"

Ordering is normally per partition/shard, not entire stream.

### "Committed offset means business effect committed"

Only if the application coordinates them correctly; otherwise skip/duplicate races exist.

### "Replay is always safe"

External side effects can repeat; use rebuild destination/idempotency/replay mode.

### "More consumers than partitions increase throughput"

Extra consumers in one group are normally idle for partition assignment.

### "Retention is backup"

It is operational history under configured policy, not necessarily independent point-in-time disaster backup.

## 34. Design Checklist

- Why is retained replayable history needed?
- What is topic/stream and partition key?
- What ordering scope is required?
- How many partitions for throughput/parallelism?
- What retention and replay window?
- Time retention, compaction, or both?
- What consumer groups/projections exist?
- When are offsets committed?
- Are sink effects idempotent/transactional?
- How are schema versions governed?
- What happens on rebalance?
- How is lag/backpressure controlled?
- What happens if lag exceeds retention?

## 35. AWS Example Without Product Dependence

Amazon Kinesis Data Streams is a managed retained stream organized into shards. Producers provide partition keys; consumers track positions/checkpoints and can process independently. Provisioned or on-demand capacity, retention, and enhanced fan-out affect throughput, but ordering remains shard/partition-key scoped and consumer effects still require idempotency.

## 36. Interview Summary

- Event streaming is a retained append-only partitioned log with independent consumer positions.
- Partitions provide scale and per-partition order, not global order.
- Consumer groups combine one-copy processing inside a group with pub/sub across groups.
- Retention enables replay and new projections.
- Offset must follow idempotent business effect to avoid loss.
- Rebalance changes ownership and can duplicate in-flight work.
- Lag age, partition skew, retention headroom, and end-to-end latency are core metrics.
- Compaction keeps latest keyed state; time retention keeps history.
- Schema evolution must account for old retained events.

## 37. Popular Interview Questions

### 1. What is event streaming?

Expected answer points:

- Append-only retained events split into ordered partitions.
- Consumers track independent offsets and can replay.

### 2. Queue versus event stream?

Expected answer points:

- Queue focuses work completion and removal.
- Stream retains history independent of one consumer and supports groups/replay.

### 3. Why partition a stream?

Expected answer points:

- Scale storage/write/read and consumer parallelism.
- Ordering becomes per partition.

### 4. How do you choose partition key?

Expected answer points:

- Same entity key for required order.
- Balance cardinality/load and avoid hot keys.
- Cannot have both arbitrary parallelism and one global order cheaply.

### 5. What is consumer offset?

Expected answer points:

- Position per partition/group.
- Commit after durable effect.
- Reset enables replay.

### 6. What is consumer lag?

Expected answer points:

- Distance/time between stream head and processed position.
- Age and retention headroom matter.

### 7. What is log compaction?

Expected answer points:

- Retain latest keyed record/state plus tombstone semantics.
- Useful for rebuilding current state, not full event history.

### 8. How do you safely replay?

Expected answer points:

- Idempotent/rebuild-only sink, isolate live traffic, preserve schemas, control external side effects.

### 9. What happens during consumer rebalance?

Expected answer points:

- Partition ownership moves; processing can pause/repeat.
- Commit/checkpoint and stop old work safely.

### 10. Does a stream provide exactly-once business effects?

Expected answer points:

- Platform may coordinate internal offsets/records.
- External DB/API effects need idempotency/inbox/transactional integration.

