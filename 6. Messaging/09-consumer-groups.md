# Consumer Groups

## 1. What a Consumer Group Is

A consumer group is a logical set of consumer instances that cooperate to process a stream or queue.

Within one group, work is divided so that one message is normally handled by only one group member. Different groups can independently process the same retained event.

```mermaid
flowchart LR
    T["Topic with four partitions"] --> G1["Billing group: C1 + C2"]
    T --> G2["Analytics group: C3 + C4"]
    G1 --> B["One billing processing path"]
    G2 --> A["One analytics processing path"]
```

This combines two models:

- Members of the same group behave like competing workers.
- Different groups behave like independent subscribers.

## 2. Problem Before Consumer Groups

Suppose a single consumer processes 20,000 events per second but incoming traffic grows to 60,000 events per second.

Without group coordination, the team must manually decide:

- Which worker owns each partition or shard
- How ownership changes when a worker fails
- Where each worker resumes
- How to prevent two workers from unintentionally owning the same work
- How to add or remove capacity

A consumer group automates assignment, membership, failure detection, and progress tracking.

## 3. What It Solves

Consumer groups provide:

- Horizontal consumer scaling
- Automatic work distribution
- Failure recovery
- Progress tracking
- Queue-like processing over a retained log
- Independent application views of one stream

They do not automatically make handlers idempotent, transactions atomic, partitions balanced, or processing exactly once.

## 4. Core Terms

| Term | Meaning |
|---|---|
| Group ID | Stable name of a logical consuming application |
| Member | One running consumer instance in the group |
| Coordinator | Broker/service component coordinating membership |
| Assignment | Partitions or shards currently owned by a member |
| Offset/checkpoint | Position from which the group resumes |
| Heartbeat/lease renewal | Signal that a member is still alive |
| Rebalance | Redistribution after membership or topology changes |
| Lag | Distance between produced and consumed progress |

## 5. Kafka Consumer-Group Model

For a Kafka topic, a partition is assigned to at most one active consumer in a group at a time.

```mermaid
flowchart TB
    P0["Partition 0"] --> C1["Consumer A"]
    P1["Partition 1"] --> C1
    P2["Partition 2"] --> C2["Consumer B"]
    P3["Partition 3"] --> C2
```

Another group receives its own assignments and maintains independent offsets.

The practical maximum useful parallelism for one topic and group is bounded by its partitions.

## 6. Same Group Versus Different Groups

Assume `orders.events` has an event `OrderPlaced`.

| Consumers | Result |
|---|---|
| Three instances with group ID `billing` | One instance handles the event for billing |
| `billing`, `analytics`, and `fraud` groups | Each application receives the event independently |
| Three consumers with three accidental group IDs | All three process every event, often causing duplicates |

Group ID is therefore part of application behavior, not merely deployment configuration.

## 7. Partition Count Limits Parallelism

If a topic has four partitions:

- One consumer owns four partitions.
- Two consumers may own two each.
- Four consumers may own one each.
- Six consumers leave approximately two idle for that topic.

Adding instances beyond partition count can still help readiness or multi-topic assignment, but it does not increase that topic's active partition parallelism.

Increasing partitions later has ordering and key-remapping implications. See [Ordering](./08-ordering.md).

## 8. Assignment Strategy

An assignment strategy decides which member receives which partitions.

Common goals include:

- Balance partition count
- Keep topic assignments even
- Minimize movement from previous ownership
- Preserve locality for stateful processing

Perfectly equal partition count does not guarantee equal load. One hot partition may contain most traffic.

## 9. Membership and Heartbeats

The group must distinguish a failed member from a slow member.

Consumers therefore send heartbeats or renew leases. If the member fails to respond within configured limits, its work is reassigned.

Trade-off:

- Short timeout: faster recovery, more false failure detection during pauses.
- Long timeout: fewer false positives, slower failover.

Long garbage-collection pauses, blocked event loops, network loss, and slow processing can all appear as failure.

## 10. Rebalance

A rebalance redistributes assignments when:

- A consumer joins
- A consumer leaves or crashes
- A timeout expires
- Subscriptions change
- Partition count changes
- Coordinator leadership changes

```mermaid
sequenceDiagram
    participant C1 as Consumer A
    participant C2 as Consumer B
    participant G as Group coordinator
    C2->>G: Join group
    G-->>C1: Revoke affected partitions
    C1->>G: Commit safe progress
    G-->>C1: New assignment
    G-->>C2: New assignment
    C1->>C1: Resume assigned partitions
    C2->>C2: Start assigned partitions
```

During movement, processing may pause and caches/state may need warming.

## 11. Eager Versus Cooperative Rebalancing

Conceptually:

- Eager rebalance revokes broad ownership and then redistributes it. It is simple but may stop more work.
- Cooperative/incremental rebalance moves only required partitions over multiple coordination rounds. It can reduce disruption.

The exact behavior depends on broker and client support. Application shutdown and revocation handlers must still correctly stop work and commit only completed progress.

## 12. Static Membership

Static membership associates a stable identity with a consumer instance so a short restart does not always look like a completely new member.

It can reduce unnecessary rebalances during deployments, but creates obligations:

- Instance IDs must be unique.
- An old instance must not run concurrently under the same identity.
- Timeouts still govern genuine failure.

It improves stability; it is not a substitute for correct rebalance handling.

## 13. Offset and Checkpoint

An offset or checkpoint records progress in a partition/shard.

Two positions are useful:

- Current/fetched position: what the client has read.
- Committed position: what the group promises it has safely processed.

Committing fetched rather than completed work can lose effects after a crash.

## 14. Commit Before Processing

```text
read -> commit offset -> process -> crash
```

After restart, the group resumes after the committed event although its effect may not exist.

This gives at-most-once-like behavior: duplicates are reduced, but message loss is possible.

## 15. Commit After Processing

```text
read -> process -> commit offset
```

If the process crashes after the database commit but before offset commit, the event is delivered again.

This gives at-least-once behavior. Use an idempotent effect or transactional inbox.

## 16. The Database-Offset Atomicity Gap

The business database and broker offset are usually two independent systems:

```mermaid
flowchart LR
    C["Consumer"] --> D["Write business database"]
    C --> O["Commit broker offset"]
```

No ordering of these two writes gives both zero loss and zero duplication after every crash.

Typical solution:

1. Start database transaction.
2. Insert event ID into an inbox table with a unique constraint.
3. Apply business change.
4. Commit database transaction.
5. Commit broker offset.

A crash before step 5 causes redelivery, but the inbox makes the database effect a no-op.

## 17. Batch Processing and Offset Gaps

Suppose offsets `100`, `101`, and `102` are processed concurrently. If `102` finishes first, committing `103` would incorrectly claim `100` and `101` are complete.

Safe options:

- Process a partition sequentially.
- Track completed offsets and commit only the highest contiguous prefix.
- Use key-aware lanes while maintaining a partition completion barrier.
- Keep batches bounded and replay-safe.

## 18. Partition Revocation Safety

When ownership is revoked:

1. Stop fetching new work for the partition.
2. Cancel or drain in-flight work according to a bounded timeout.
3. Commit only completed contiguous progress.
4. Release partition-local resources.
5. Prevent late tasks from writing as the old owner where fencing is required.

Blindly committing all fetched records during revocation can lose unfinished work.

## 19. Fencing Stale Owners

Failure detection is imperfect. An old worker can pause, lose its lease, and later resume while a new worker owns the work.

For effects that require exclusive ownership, include a monotonically increasing generation, lease token, or entity version in conditional writes. The destination rejects writes from stale owners.

This is called fencing. A distributed lock without fencing can allow a delayed former owner to corrupt state.

## 20. Graceful Shutdown

A consumer should normally:

1. Mark itself unready so traffic/deployment control stops depending on it.
2. Stop polling/fetching new work.
3. Drain in-flight handlers within a deadline.
4. Commit safe progress.
5. Close the client so the group learns promptly.

Abrupt termination is survivable with at-least-once handling, but causes extra rebalances and duplicate work.

## 21. Scaling Up and Down

Scale consumers using signals such as:

- Oldest-message age
- Consumer lag and lag growth rate
- Incoming versus completed rate
- Processing latency
- CPU/memory
- Downstream capacity

Scaling from one to twenty workers is harmful if all workers overload the same database. Consumer capacity must respect the slowest dependency.

## 22. Lag Is Not One Number

Useful lag views include:

- Records behind per partition
- Bytes behind
- Time lag/event age
- Lag growth rate
- Processing completion lag, not only fetch lag

Ten million tiny telemetry records may be less urgent than one ten-minute-old payment event. Alert on business delay as well as record count.

## 23. Hot Partitions

A hot partition receives disproportionate work because of:

- Skewed partition keys
- A celebrity/tenant/account producing huge traffic
- One expensive message type
- Poor hash distribution

Adding consumers cannot split one partition among multiple active consumers in a Kafka group.

Possible responses:

- Choose a higher-cardinality key when ordering permits.
- Salt a hot key and aggregate later.
- Isolate large tenants or workloads.
- Increase partitions with a migration plan.
- Optimize or batch the handler.
- Apply producer-side limits.

## 24. Stateful Consumers

Stream processors may maintain local state such as windows, aggregates, or indexes.

On reassignment, a new member may need to restore state from:

- A replicated changelog
- A database
- A snapshot plus log replay

Frequent rebalances then become expensive. Use stable membership, cooperative movement, local state checkpoints, and adequate restoration capacity.

## 25. Slow or Poison Messages

One slow message can block later records in an ordered partition.

Choices depend on semantics:

- Retry in place to preserve strict order.
- Move to a retry/DLQ path and accept possible reorder.
- Block only that business key using key-aware scheduling.
- Record failure and continue when events are independent.

There is no universal answer. Define whether ordering is global, per partition, or per entity.

## 26. Kafka, Kinesis, SQS, and RabbitMQ Comparison

| System | Work-sharing concept | Progress/ownership |
|---|---|---|
| Kafka | Consumers with same group ID share partitions | Group offsets and coordinated assignments |
| Kinesis + KCL | Workers cooperate on shards | Lease/checkpoint records, commonly in DynamoDB |
| SQS | Competing consumers receive visible messages | Message invisibility plus delete/visibility timeout |
| RabbitMQ | Consumers compete on a queue | Delivery acknowledgement and prefetch |

SQS and RabbitMQ distribute individual deliveries; Kafka/Kinesis primarily assign ordered partitions or shards.

## 27. Kinesis Consumer Coordination

Kinesis Data Streams uses shards rather than Kafka partitions. With the Kinesis Client Library, workers coordinate shard leases and checkpoints.

Important consequences:

- A shard is an ordering and scaling unit.
- Resharding changes topology.
- Lease renewal failure transfers ownership.
- Checkpoint timing determines replay/duplication behavior.
- Enhanced fan-out and shared throughput affect read capacity, not business idempotency.

## 28. RabbitMQ Competing Consumers

Multiple consumers can subscribe to one RabbitMQ queue. Deliveries are distributed among them, subject to acknowledgements and prefetch.

Unlike a Kafka partition group, the broker can distribute different messages from one queue to different consumers. This improves parallelism but can make completion order differ from queue order.

For strict ordering, applications often reduce concurrency or use partitioned queues/single-active-consumer features with throughput trade-offs.

## 29. SQS Competing Consumers

Multiple workers long-poll one SQS queue. A received message becomes temporarily invisible. The worker deletes it only after successful processing.

If processing exceeds visibility timeout, another worker may receive the same message while the first still runs. Extend visibility when justified, bound processing time, and retain idempotency.

FIFO message-group IDs provide ordered lanes, but one blocked group should not block unrelated groups.

## 30. Example: Scaling Order Projection

Requirement:

- Build a searchable order projection from `orders.events`.
- Preserve order per `orderId`.
- Scale across many orders.

Design:

```mermaid
flowchart LR
    O["Order service"] -->|"key = orderId"| T["orders.events: 24 partitions"]
    T --> G["search-projector group"]
    G --> C1["Consumer 1"]
    G --> C2["Consumer 2"]
    G --> C3["Consumer 3"]
    C1 --> S[("Search projection")]
    C2 --> S
    C3 --> S
```

- All events for an order share a partition.
- Consumers process each assigned partition sequentially.
- Projection writes require a greater aggregate version.
- Event ID inbox handles redelivery.
- Autoscaling watches oldest lag and database saturation.

## 31. Failure Scenarios

### Consumer crashes before effect

Offset is not committed; event is replayed.

### Consumer crashes after effect but before commit

Event is replayed; idempotency suppresses duplicate effect.

### Long processing triggers reassignment

Old and new owners may overlap. Tune poll/lease behavior, bound work, and fence sensitive writes.

### Deployment causes rebalance storm

Use gradual rollout, graceful shutdown, stable/cooperative membership where supported, and sensible timeouts.

### Group lag rises only on one partition

Investigate hot key, poison record, slow destination, and partition-specific errors before adding consumers.

## 32. Metrics and Alerts

Monitor:

- Members active and expected
- Partition/shard assignment balance
- Rebalance count and duration
- Heartbeat/lease failures
- Lag per partition and total
- Oldest unprocessed event age
- Fetch rate versus completion rate
- Handler latency/error/retry rate
- Offset commit failures and latency
- Duplicate/idempotency hits
- Idle members
- Downstream saturation

Per-partition visibility is essential because totals hide hot partitions.

## 33. Advantages

- Horizontal processing scale
- Automatic failure recovery
- Independent application subscriptions
- Retained progress and replay in stream systems
- Operationally simpler than manual ownership

## 34. Limitations and New Problems

- Rebalance pauses and duplicate work
- Partition-limited parallelism
- Hot-partition skew
- Offset/effect atomicity gap
- Stateful restore cost
- Complex shutdown and in-flight handling
- Configuration-sensitive false failure detection

Consumer groups move coordination into the platform, but application correctness remains the team's responsibility.

## 35. Common Misconceptions

### "More consumers always increase throughput"

No. Partitions and downstream capacity set limits.

### "Committed means processed"

Only if the application commits after durable completion.

### "One consumer per partition prevents duplicates"

Crashes around acknowledgements/offset commits can still cause redelivery.

### "Lag zero means the system is healthy"

A consumer can acknowledge too early, silently drop work, or produce wrong results.

### "Rebalance means messages are lost"

Correct offset and idempotency handling makes movement recoverable; it may cause pause or replay.

## 36. Design Checklist

- What is the stable group/application identity?
- How many partitions/shards exist, and why?
- What is the ordering key?
- Is processing sequential or concurrent within a partition?
- Exactly when is progress committed?
- How are duplicate effects prevented?
- What happens to in-flight work during revocation?
- Does a stale owner require fencing?
- What timeout is safe relative to processing time?
- How will graceful shutdown work?
- What causes rebalances, and how are they monitored?
- How is hot-partition skew handled?
- What downstream capacity limits autoscaling?
- How is state restored after reassignment?
- Which lag/age SLO triggers action?

## 37. Interview Summary

A consumer group is a coordinated set of workers sharing a logical subscription. In partitioned logs, each partition is actively owned by at most one member of a group, while different groups independently receive the stream. Partitions cap parallelism and define ordering lanes. Rebalances recover failed or changing membership but can pause work and replay messages. Commit progress only after durable effects, use idempotency for the database-offset gap, drain safely during revocation, and monitor lag by age and partition. Scaling consumers must account for hot partitions and downstream capacity.

## 38. Popular Interview Questions

### 1. What is a consumer group?

Expected answer points:

- Logical consumers cooperate on one subscription.
- Same group shares work; different groups independently see events.

### 2. Can two consumers in one Kafka group read the same partition simultaneously?

Expected answer points:

- Normally one active owner per partition in a group.
- Redelivery or stale in-flight tasks can still produce duplicate effects.

### 3. Why does adding consumers stop improving throughput?

Expected answer points:

- Active parallelism is bounded by partitions/shards.
- Downstream services may be saturated.

### 4. What is a rebalance?

Expected answer points:

- Assignment redistribution after membership/topology changes.
- Requires safe revocation, commit, reassignment, and possible state restore.

### 5. Commit before or after processing?

Expected answer points:

- Before risks loss.
- After gives replay possibility; combine with idempotency.

### 6. How do you atomically update a database and commit an offset?

Expected answer points:

- Usually cannot across independent systems directly.
- Transactional inbox/idempotent write, then offset commit.

### 7. What happens when a consumer takes too long?

Expected answer points:

- It may miss heartbeat/poll/lease requirements and lose ownership.
- Bound work, tune timeouts, pause safely, and fence stale writes.

### 8. How do you handle a hot partition?

Expected answer points:

- Better/salted key if ordering permits, isolate tenant, optimize/batch, repartition with planning.
- More consumers alone cannot split a single partition.

### 9. How should consumer autoscaling work?

Expected answer points:

- Use age/lag growth and processing rates, bounded by partitions.
- Protect downstream capacity and avoid rebalance thrashing.

### 10. How do Kafka groups differ from SQS competing consumers?

Expected answer points:

- Kafka assigns retained ordered partitions and tracks offsets.
- SQS distributes individual visible messages and uses visibility/delete semantics.

