# Apache Kafka Basics

## 1. What Kafka Is

Apache Kafka is a distributed event-streaming platform built around durable, partitioned, append-only logs.

It is commonly used for:

- Event streams between services
- Change data capture
- Real-time analytics
- Log/telemetry ingestion
- Materialized views
- Data integration pipelines
- Replayable domain events

Kafka can perform queue-like work distribution through consumer groups, but its retained log and replay model distinguish it from a traditional message queue.

## 2. High-Level Architecture

```mermaid
flowchart LR
    P1["Producer 1"] --> K["Kafka cluster"]
    P2["Producer 2"] --> K
    K --> B1[("Broker 1")]
    K --> B2[("Broker 2")]
    K --> B3[("Broker 3")]
    K --> G1["Consumer group: search"]
    K --> G2["Consumer group: analytics"]
```

- Producers append records to topics.
- Topics are divided into partitions.
- Partitions are replicated across brokers.
- Consumers read partitions and track offsets.
- Consumer groups coordinate work sharing.

## 3. Broker

A broker is a Kafka server that stores partition replicas and serves producer/consumer requests.

A cluster spreads partition leaders and replicas across brokers so:

- Storage and traffic scale horizontally.
- One broker failure does not necessarily lose data.
- Leaders can move after failure/maintenance.

Clients use bootstrap addresses to discover cluster metadata; the bootstrap list is not a permanent proxy for every request.

## 4. Topic

A topic is a named stream category:

```text
orders.events
payments.events
inventory.changes
```

Topic configuration includes:

- Partition count
- Replication factor
- Retention/compaction policy
- Message size limits
- Producer/consumer access control

Topic name should represent stable domain ownership and policy, not a temporary code path.

## 5. Partition

Each topic is divided into ordered partitions.

```mermaid
flowchart TD
    T["orders.events"] --> P0["Partition 0: offsets 0,1,2..."]
    T --> P1["Partition 1: offsets 0,1,2..."]
    T --> P2["Partition 2: offsets 0,1,2..."]
```

Partitions provide:

- Parallel writes/reads
- Independent ordered logs
- Unit of replication and consumer assignment

Kafka does not provide one total order across all partitions.

## 6. Record

A Kafka record includes conceptually:

- Topic
- Partition
- Offset assigned by broker
- Timestamp
- Optional key
- Value/payload
- Headers

Application envelope should also include event ID, event type, schema version, aggregate ID/version, correlation and causation IDs.

## 7. Record Key and Partitioning

With a key, producer partitioner maps records consistently:

```text
key=order-42 -> partition 3
```

All events for `order-42` use the same partition under stable mapping and are read in append order.

Without a key, producer distributes records for throughput/batching according to client behavior.

Choose key based on ordering and load balance.

## 8. Ordering Guarantee

Kafka guarantees order within a topic-partition as records were appended.

Same business key must reach same partition to preserve its order.

Ordering can still be broken at application level by:

- Multiple producers racing without entity version
- Retrying with producer settings that allow reorder in unsafe configurations
- Consumer parallel processing within one partition
- Writing to multiple topics/partitions
- Applying sink updates out of order

Use aggregate sequence/version in addition to broker order.

## 9. Increasing Partition Count

More partitions increase potential parallelism and throughput.

But changing count can:

- Remap keys under common hash modulo partition count.
- Put future events for one key in a different partition than historical events.
- Increase file descriptors, metadata, replication and rebalance cost.

Plan capacity with headroom and use stable/custom partitioning if cross-change key order matters.

## 10. Partition Leader and Followers

Each partition has one leader replica. Producers and consumers normally communicate with that leader; follower replicas copy its log.

```mermaid
flowchart LR
    P["Producer"] --> L[("Partition leader on broker 1")]
    L -. "replication" .-> F1[("Follower on broker 2")]
    L -. "replication" .-> F2[("Follower on broker 3")]
```

After leader failure, an eligible replica can be elected leader according to cluster policy/state.

## 11. Replication Factor

Replication factor is number of replicas per partition.

Example:

```text
replication factor = 3
```

means one leader plus two follower copies, ideally on independent brokers/failure domains.

More replicas:

- Improve failure tolerance
- Consume more storage/network
- Increase replication work

## 12. In-Sync Replicas (ISR)

ISR is the set of replicas sufficiently caught up with the leader under Kafka's rules.

The leader tracks follower progress. A lagging/unavailable follower leaves ISR; a caught-up follower can rejoin.

ISR affects:

- Which replicas are eligible for clean leader election
- `acks=all` acknowledgement behavior
- `min.insync.replicas` write availability/safety

## 13. Producer Acknowledgement (`acks`)

Conceptual choices:

### `acks=0`

Producer does not wait for broker acknowledgement.

- Lowest latency
- Message loss/errors can be invisible

### `acks=1`

Partition leader acknowledges after local append.

- Lower latency
- Leader failure before follower replication may lose acknowledged record

### `acks=all`

Leader waits for all current ISR replicas according to Kafka semantics, subject to minimum ISR configuration.

- Stronger durability
- Higher latency/reduced availability when ISR shrinks below required minimum

## 14. `min.insync.replicas`

This setting requires a minimum ISR size for writes using `acks=all`.

Example:

```text
replication factor = 3
min.insync.replicas = 2
acks = all
```

The partition rejects writes when fewer than two in-sync replicas are available, favoring acknowledged-write durability over availability.

## 15. Producer Retries

Transient failures and leader changes require retries.

Without idempotence, a response can be lost after append and retry can create duplicate records.

Use:

- Bounded retries/delivery timeout
- Backoff with jitter
- Idempotent producer when required
- Stable business event ID anyway
- Correct `acks` and timeout configuration

Consumer remains idempotent because duplicates can arise outside producer transport.

## 16. Idempotent Producer

Kafka's idempotent producer uses producer identity and sequence numbers to prevent duplicate appends from producer retries within supported session/protocol scope.

It does not prevent:

- Application creating same business event twice with different identity
- External side effect duplication
- Duplicate after retention of application dedupe state
- Two independent producers intentionally publishing same event

Use business event ID and transactional outbox for end-to-end workflow.

## 17. Producer Batching

Producers batch records per partition.

Benefits:

- Better network and compression efficiency
- Higher throughput

Trade-offs:

- Small wait to accumulate batch
- Larger in-memory buffers
- One large record/batch affects latency

Tune batch size, linger, compression, and buffer from workload rather than copying defaults blindly.

## 18. Compression

Compressing producer batches can significantly reduce network/storage cost.

Trade-off:

- Producer/consumer/broker CPU
- Compression ratio depends on batching and data
- Large messages still harm latency

Prefer compact schemas and object-storage references for very large payloads.

## 19. Consumer

A consumer fetches records from assigned partitions and processes them in offset order.

It controls:

- Poll/fetch loop
- Batch size
- Processing concurrency
- Offset commit
- Retry/error handling
- Deserialization/schema behavior

Consumer should keep polling/heartbeating within configured timing or group may consider it failed and rebalance.

## 20. Consumer Group

Consumers sharing a group ID divide partitions.

```mermaid
flowchart LR
    P0["P0"] --> C1["Consumer A"]
    P1["P1"] --> C1
    P2["P2"] --> C2["Consumer B"]
    P3["P3"] --> C3["Consumer C"]
```

Within one group, one partition is assigned to one consumer at a time. More consumers than partitions are idle.

Different group IDs each read the topic independently, providing pub/sub fan-out.

## 21. Offset

Offset is partition-local record position.

Consumer group commits processed progress. On restart/reassignment, it resumes from committed offset.

Commit after durable idempotent effect:

```text
process/commit sink -> commit Kafka offset
```

Crash between them duplicates processing, which is safer than skipping and handled by inbox/version.

## 22. Auto-Commit Risk

If offsets auto-commit before business work completes, a crash can skip unprocessed records.

Auto-commit can be acceptable only when processing loop/timing guarantees are well understood and loss is tolerable.

For important effects, manage commit relative to processing completion.

## 23. Rebalancing

Group coordinator reassigns partitions when:

- Consumer joins/leaves/fails
- Subscription/topic partitions change
- Group metadata changes

Effects:

- Processing pause
- Cache/state movement
- Duplicate in-flight work
- Commit race

Cooperative/incremental protocols can reduce disruption, but consumers still need safe revocation/assignment handling.

## 24. Consumer Lag

Lag is difference between partition end offset and group processed/committed position.

Monitor:

- Records behind
- Time age of oldest unprocessed event
- Lag growth rate
- Lag per partition

Time lag maps better to business SLO. One hot partition can hide behind acceptable aggregate lag.

## 25. Retention

Kafka retains records based on configured time/size, independently of consumer acknowledgement.

Consumers can reread while data remains.

Retention should cover:

- Consumer outages
- Replay/rebuild
- Incident discovery
- New consumer bootstrap

Long retention increases storage and recovery/reprocessing scope.

## 26. Log Compaction

Compaction preserves the latest value for each key over time according to Kafka's compaction semantics, while segments are cleaned asynchronously.

Useful for:

- Current configuration/state topics
- Rebuilding key-value projections
- CDC latest state

Tombstone values represent deletion. Compaction is not immediate and should not be treated as strict deletion timing.

## 27. Kafka Transactions

Kafka transactions can atomically publish records to multiple Kafka partitions and coordinate consumed offsets with produced records in supported read-process-write pipelines.

They can support exactly-once processing within Kafka-aware boundaries when producers/consumers use correct configuration.

They do not atomically include an arbitrary external database, payment provider, or email service. Those still need idempotency, outbox/inbox, or connector/sink guarantees.

## 28. KRaft Metadata Quorum

Modern Kafka uses KRaft controllers to manage cluster metadata through a controller quorum instead of relying on ZooKeeper.

Controllers coordinate metadata such as:

- Brokers and topics
- Partition leadership
- Configurations and quotas
- Cluster metadata log

A majority of controller voters is needed for metadata-quorum progress. Broker data-plane partitions and controller metadata quorum are related but distinct roles.

## 29. Failure Scenarios

### Broker/Leader Failure

Client refreshes metadata and retries against new leader. Availability depends on eligible replica and ISR/configuration.

### ISR Shrinks Below Minimum

`acks=all` writes fail until enough replicas return/catch up, preserving configured durability contract.

### Producer Timeout After Append

Retry may duplicate without idempotent producer; business event identity still needed.

### Consumer Crash After DB Commit

Offset not committed, record repeats; inbox/version makes effect idempotent.

### Consumer Lag Exceeds Retention

Old offset no longer available; rebuild from snapshot/source and resume.

## 30. Hot Partitions

Causes:

- Constant/low-cardinality key
- Celebrity/customer/device hotspot
- Uneven record size
- Time-based key

Mitigations:

- Better key distribution
- Salt mergeable operations
- Dedicated topic/partition for exceptional key
- Batch/aggregate
- Accept one ordered bottleneck for strict entity invariant

## 31. Security

- TLS for client/broker/controller communication
- Authentication (mechanism depends on deployment)
- ACL/authorization per topic/group/operation
- Encrypt disks/managed storage
- Avoid sensitive data in keys/headers
- Tenant/topic isolation
- Audit configuration and ACL changes
- Schema/data retention compliance

Kafka retention multiplies duration/locations where event data exists.

## 32. Kafka Versus RabbitMQ

Kafka:

- Retained partitioned log
- Replay and independent offsets
- High-throughput streaming/data pipelines
- Order per partition

RabbitMQ:

- Exchange-to-queue routing
- Work queues, acknowledgements, per-message routing
- Flexible direct/topic/fanout patterns
- Messages normally leave queue after ack

Both overlap. Choose based on replay/history, routing, operational ecosystem, latency, throughput, and work semantics.

## 33. When Kafka Is a Good Fit

- Many independent consumers need same events
- Replay/rebuild matters
- High throughput and batching
- Per-key order
- Stream processing/CDC
- Long-lived event history

## 34. When Kafka May Be Unnecessary

- Simple low-volume task queue
- Complex per-message routing/priority/delay dominates
- Team cannot operate/observe partitioned streaming
- No replay/history requirement
- Synchronous result is actually needed

Use the simplest broker that meets the contract.

## 35. Observability

- Produce/fetch throughput and latency
- Record/batch size and compression
- Partition count/size/skew
- Under-replicated partitions and ISR changes
- Offline partitions/leader elections
- Producer errors/retries
- Consumer lag age per group/partition
- Rebalance count/duration
- Controller quorum health
- Disk/network utilization
- Request queueing
- Retention headroom

## 36. Common Misconceptions

### "Kafka guarantees global order"

Only within one partition.

### "Replication factor 3 means every write is on three replicas before success"

Acknowledgement depends on `acks`, current ISR, and minimum ISR.

### "Exactly-once means external side effect happens once"

Kafka transactions have a defined boundary; external systems need their own idempotency.

### "More consumers always increase throughput"

One group cannot actively assign more consumers than partitions.

### "Offset commit deletes messages"

Retention/compaction deletes records; offset only records group progress.

### "Kafka replaces the application database"

It can be an event source/log, but query models, transactions, retention, governance, and operational requirements must be designed explicitly.

## 37. Design Checklist

- What event history/replay requirement justifies Kafka?
- Topic and partition key?
- Partition count and future growth?
- Replication factor, `acks`, and minimum ISR?
- Event size, batching, compression?
- Idempotent producer/business event ID?
- Consumer groups and maximum parallelism?
- Offset commit relative to effect?
- Retention and compaction?
- Schema compatibility/registry?
- Hot partition and lag response?
- External sink idempotency?
- KRaft/controller and broker failure monitoring?

## 38. Official References

- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Apache Kafka KRaft operations](https://kafka.apache.org/40/operations/kraft/)

Verify exact configuration names/defaults against the deployed Kafka version.

## 39. Interview Summary

- Kafka is a distributed retained partitioned event log.
- Topics split into ordered partitions; key determines partition and ordering scope.
- Partition leaders serve traffic and followers replicate; ISR tracks caught-up replicas.
- `acks` and minimum ISR trade write durability against latency/availability.
- Consumer groups distribute partitions; independent groups each receive the stream.
- Offsets track progress and do not delete records.
- Retention enables replay; compaction preserves latest keyed state.
- Idempotent producers reduce retry duplicates; consumers/sinks still need business idempotency.
- Kafka transactions provide exactly-once semantics only within supported boundaries.
- KRaft controller quorum manages cluster metadata.

## 40. Popular Interview Questions

### 1. Explain Kafka architecture.

Expected answer points:

- Producers, topics, partitions, brokers, leaders/followers, consumers/groups, offsets.
- Partition is ordering/parallelism/replication unit.

### 2. How does Kafka guarantee ordering?

Expected answer points:

- Order within partition.
- Same entity key routed to same partition.
- Consumer processing must preserve it and versions protect sinks.

### 3. What is ISR?

Expected answer points:

- In-sync replicas sufficiently caught up with leader.
- Determines clean leadership eligibility and `acks=all`/minimum ISR behavior.

### 4. Explain `acks=0`, `1`, and `all`.

Expected answer points:

- No wait, leader-only acknowledgement, all current ISR acknowledgement.
- Durability/latency/availability trade-off.

### 5. What is `min.insync.replicas`?

Expected answer points:

- Minimum ISR required for `acks=all` writes.
- Prevents success with too few copies but rejects writes during degraded replication.

### 6. What is a consumer group?

Expected answer points:

- Members divide partitions for one logical application.
- One active owner per partition in group.
- Different group IDs each get full stream.

### 7. What is consumer lag?

Expected answer points:

- Difference between stream head and processed/committed offset.
- Measure time age and per-partition skew.

### 8. Retention versus compaction?

Expected answer points:

- Retention keeps records by time/size.
- Compaction preserves latest keyed state/tombstones asynchronously.

### 9. How does Kafka handle duplicate messages?

Expected answer points:

- Idempotent producer reduces retry duplicates.
- Stable event ID and idempotent consumer/sink remain necessary.

### 10. What happens during rebalance?

Expected answer points:

- Partition ownership moves; processing pauses/duplicates possible.
- Commit offsets and revoke/assign safely.

### 11. Kafka exactly-once limitations?

Expected answer points:

- Kafka transactions coordinate Kafka records/offsets in supported pipeline.
- Arbitrary external DB/API side effects are outside boundary.

### 12. Kafka versus RabbitMQ?

Expected answer points:

- Kafka retained replayable partitioned log.
- RabbitMQ exchange/queue routing and task delivery.
- Choose from history/replay versus routing/work semantics.

