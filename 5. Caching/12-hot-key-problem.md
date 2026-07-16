# Hot Key Problem

## 1. What a Hot Key Is

A hot key is one cache key that receives a disproportionately large amount of traffic or work compared with other keys.

Example:

```text
total cluster traffic: 1,000,000 requests/s
product:42 alone:       300,000 requests/s
```

Even if the cluster has many shards, one key normally belongs to one shard. That node, network path, and single-key execution path can saturate while the rest of the cluster is underused.

## 2. Does Hot Key Require Sharding?

No. A key can be hot on a single cache server too.

Sharding makes the imbalance more visible:

```mermaid
flowchart LR
    A["Applications"] --> S1[("Shard 1: 90% load, hot K")]
    A --> S2[("Shard 2: 5% load")]
    A --> S3[("Shard 3: 5% load")]
```

Adding shards distributes different keys but does not split one indivisible key automatically.

## 3. Hot Key Versus Hot Partition

- **Hot key:** one key dominates.
- **Hot partition:** many keys mapping to one shard/partition dominate, often due to poor partition key or skew.
- **Hot tenant:** one customer owns many high-traffic keys.
- **Large key:** one value is expensive to transfer/process even at moderate QPS.

Diagnosis and mitigation differ, so identify the actual shape.

## 4. Read Hot Key

Examples:

- Celebrity profile/post
- Viral product page
- Global configuration key
- Homepage feed
- Current sports score
- Popular access token/public key set

Symptoms:

- One shard network/CPU high
- Very high GET rate for one key
- Cache latency rises despite high hit ratio
- Replica/source sees spikes after expiry

## 5. Write Hot Key

Examples:

- Global page-view counter
- One event's like count
- Global rate-limit bucket
- One inventory SKU
- Leaderboard top set

Write hot keys are harder because writes need ordering/atomicity/replication. Read replication alone does not remove the write bottleneck.

## 6. Large Hot Value

A 5 MB value at 10,000 reads/s transfers about 50 GB/s before protocol overhead.

Problems:

- Network saturation
- Serialization CPU
- Client memory/GC pressure
- One response blocks other commands
- Replication traffic

Mitigations:

- Split independently accessed fields/chunks
- Compress when CPU trade-off helps
- Store large immutable object in CDN/object storage
- Cache compact summary
- Enforce maximum value size

## 7. Why Adding Shards Does Not Solve One Key

Hashing is deterministic:

```text
hash(product:42) -> shard 7
```

Adding 100 shards still maps the key to one owner unless the architecture deliberately replicates or splits it.

More shards solve aggregate capacity and many-key distribution, not an indivisible hotspot.

## 8. Detection

Use:

- Per-key sampled command/QPS statistics
- Per-shard CPU, network, commands, latency
- Client-side key-prefix metrics
- Slow logs/latency diagnostics
- Request traces
- Top-N key sampling
- Load distribution histogram
- Value-size distribution
- Replication bandwidth

Avoid logging every raw key if it contains PII or high cardinality. Hash/redact and aggregate by key class.

## 9. Hit Ratio Can Hide Hot-Key Failure

A 99.9% hit rate looks excellent, but one shard may be saturated serving the hits.

Measure:

- Hit latency
- Operations per shard
- Bytes per key/shard
- Event-loop/CPU utilization
- Connection queueing
- Top key concentration

Caching removes database work but does not make cache capacity infinite.

## 10. Solution 1: L1 Application Cache

Each application instance keeps the hot value briefly.

```mermaid
flowchart LR
    R["Requests"] --> A1["App 1 L1"]
    R --> A2["App 2 L1"]
    R --> A3["App 3 L1"]
    A1 -. "occasional miss" .-> D[("Distributed cache")]
    A2 -. "occasional miss" .-> D
    A3 -. "occasional miss" .-> D
```

If 1,000 app instances cache for one second, each may make roughly one L2 read/second instead of forwarding all requests.

Trade-offs:

- Per-instance staleness
- Memory duplication
- Invalidation challenge
- Simultaneous expiry across instances

Use short jittered TTL and version/event invalidation.

## 11. Solution 2: CDN or Browser Cache

For public HTTP content, move load farther outward:

```text
browser -> CDN edge -> application L1 -> distributed cache
```

A viral public product image/page should not make every request reach Redis.

Use versioned URLs, safe cache-control, and authoritative validation for price/inventory actions.

## 12. Solution 3: Read Replicas

If cache technology/topology permits safe replica reads, distribute hot-key GETs across replicas.

Benefits:

- More aggregate read/network capacity.

Costs:

- Replicas may lag.
- Failover and read routing complexity.
- Every write still reaches primary and replicates to all readers.
- More copies consume memory/network.

Good for read-mostly keys with tolerable staleness.

## 13. Solution 4: Explicit Key Replication/Salting

Store several copies:

```text
product:42:replica:0
product:42:replica:1
product:42:replica:2
product:42:replica:3
```

Readers choose a suffix by random/consistent client choice.

Benefits:

- Copies can hash to different shards.
- Read load spreads.

New problems:

- Writes/invalidation update all copies.
- Partial update creates inconsistent replicas.
- Memory multiplies.
- Number of replicas must adapt to traffic.
- Client must handle misses/stale versions.

Store source version and accept only expected/newest values.

## 14. Example Replicated Read Keys

```js
function replicatedCacheKey(productId, replicaCount) {
  const replica = Math.floor(Math.random() * replicaCount);
  return `product:${productId}:r${replica}:v1`;
}
```

On miss, application may try one alternate replica before source, with a bounded attempt policy. Update should publish versioned invalidation/population to all replica keys.

Random reads can return different versions unless writes are coordinated, so do not use this pattern for strict decisions.

## 15. Solution 5: Request Coalescing

For one process, combine concurrent reads into one L2 request. This reduces connection/command load even when value is cached.

At CDN/proxy, coalesce identical requests. At L1, one promise/result can serve many local requests.

## 16. Solution 6: Split a Large Composite Key

Instead of:

```text
homepage -> one huge object
```

split:

```text
homepage:hero
homepage:trending
homepage:recommendations:segment-X
```

Only if components are independently accessed/updated. Too much splitting increases fan-out, round trips, and partial-version inconsistency.

## 17. Solution 7: Read a Local Snapshot

For tiny global configuration:

- Distribute versioned snapshot to every app.
- Keep in local memory.
- Refresh through pub/sub/polling.
- Fall back to L2/source.

This turns millions of remote reads into occasional refreshes.

Security-sensitive changes need version/epoch checks and bounded stale policy.

## 18. Write Hot Counter: Sharded Counters

Split counter:

```text
views:post42:0
views:post42:1
...
views:post42:99
```

Writers choose shard; readers sum shards or read periodically aggregated total.

Benefits:

- Write throughput spreads.

Costs:

- Reads become fan-out/aggregate.
- Exact latest total is expensive.
- Resharding counter partitions needs care.
- Duplicate increments still matter.

Good for approximate/analytics counters, not strict account balances.

## 19. Local Aggregation and Batching

Applications aggregate increments locally:

```text
1,000 local views -> one INCRBY 1000
```

Benefits:

- Fewer remote writes.

Costs:

- Process crash may lose unflushed increments.
- Display lags.
- Retry can duplicate batch unless identified.

Use durable events if counts matter for billing.

## 20. Queue/Stream Serialization

Write events enter partitioned log and one consumer updates hot state in batches.

Advantages:

- Absorbs bursts
- Ordered per key
- Durable replay if configured

Costs:

- State is asynchronously updated
- Backlog/lag
- One key still has one serial consumer if strict ordering required

Some strict single-key operations have a fundamental serialization limit.

## 21. Inventory Hot Key

A viral product with one stock counter cannot be safely handled by arbitrary salted counters if overselling is forbidden.

Options:

- Authoritative atomic reservation on one partition
- Allocate bounded regional/worker quotas (escrow) and reconcile
- Queue purchases
- Admission/waiting room
- Rate limit
- Separate display cache from reservation source

The invariant determines whether writes can be split.

## 22. Write Replication Cost

Replicating a hot key to many read copies shifts cost:

```text
one write -> N cache replica updates
```

For rapidly changing values, replication may cost more than reads saved and produce inconsistency.

Use L1 with short TTL or event stream when update frequency is high.

## 23. Hot-Key Failover

If hot key's shard fails:

- Traffic immediately targets promoted replica/new node.
- New node may be cold or behind.
- Reconnect/retry storm occurs.
- Source may receive misses.

Mitigations:

- Capacity headroom on replicas
- Client retry jitter/budget
- L1/stale copies
- Gradual rerouting
- Source concurrency limits
- Proactive identification of critical hot keys

## 24. Hot-Key Eviction

LRU/LFU usually tries to retain frequently used keys, but a hot large value can still disappear due to:

- TTL expiry
- Manual invalidation
- Failover
- Memory policy/approximation
- Namespace change

Its next miss can stampede. Refresh-ahead and single-flight are still necessary.

## 25. Dynamic Hot-Key Replication

A controller may:

1. Detect key exceeds QPS threshold.
2. Increase explicit replica count.
3. Populate copies with same source version.
4. Publish routing metadata.
5. Decrease replicas after cooldown.

Challenges:

- Oscillation
- Routing propagation
- Cleanup
- Partial population
- Version coherence
- Controller complexity

Use only at very large scale where fixed/simple mitigations are insufficient.

## 26. Example: Celebrity Profile

Architecture:

- Browser/CDN caches public profile response briefly.
- Application L1 caches profile for 2-5 seconds with jitter.
- Distributed cache uses several read replicas/copies if needed.
- Profile update carries version and invalidates edge/L1/L2.
- Followers may briefly see stale profile.
- Security/privacy changes use stricter authoritative policy path.

The load is absorbed at multiple outer layers.

## 27. Example: Live Score

Live score changes frequently and is read massively.

- Authoritative ingestion orders score events.
- Latest version is published to regional caches.
- WebSocket/SSE pushes updates to clients.
- HTTP CDN can cache snapshot for seconds.
- Clients display sequence/version and ignore older update.

Repeated polling against one cache key is not the only architecture.

## 28. Observability

- Top keys by QPS and bytes
- Key concentration percentage
- Per-shard CPU/network/latency
- Read versus write hotness
- Value size and serialization time
- Replication lag/bandwidth
- L1 hit rate for hot keys
- Explicit replica utilization/version divergence
- Hot-key expiry/fill events
- Source traffic after hot-key miss
- Counter aggregation lag

## 29. Common Misconceptions

### "Hot keys occur only after sharding"

No. Sharding exposes imbalance; one server can also be dominated by one key.

### "Add more shards"

One key still maps to one shard unless replicated/split.

### "Salt every hot key"

Salting reads creates write/invalidation consistency and memory cost.

### "Read replicas solve write hot keys"

Writes still go to one primary/order path and replicate outward.

### "Split any counter"

Approximate counters split well; strict balances/inventory may require one invariant authority or escrow.

### "High hit ratio means cache is healthy"

A hot key can saturate cache while every request is a hit.

## 30. Design Checklist

- Is hotspot one key, partition, tenant, or large value?
- Is traffic read-heavy or write-heavy?
- What per-key QPS/bytes concentration exists?
- Can public traffic be cached at browser/CDN?
- Can L1 absorb reads within stale tolerance?
- Are replica reads safe?
- Can explicit copies be versioned/invalidated?
- Can the value be split without fan-out inconsistency?
- Can writes be batched/sharded/merged?
- Does a hard invariant force serialization?
- What happens on expiry/failover?
- Is source protected from hot-key miss?

## 31. AWS Example Without Product Dependence

A viral public item may be cached by CloudFront, then in application memory, then in ElastiCache. A read replica or explicit versioned cache copies can spread remaining reads. Inventory reservation still uses an authoritative database operation. AWS services implement tiers; the hot-key solution comes from distributing read demand and preserving write invariants.

## 32. Interview Summary

- A hot key receives disproportionate operations/bytes and can saturate one shard.
- It can exist without sharding; adding shards does not split one key.
- Separate read, write, partition, and large-value hotspots.
- Read mitigation: browser/CDN, L1, replicas, explicit key copies, coalescing.
- Write mitigation: sharded counters, batching, event log, quotas, or unavoidable serialization.
- Key salting multiplies memory and invalidation/write cost.
- Versions prevent stale replicated copies from regressing.
- Measure per-key/per-shard QPS, bytes, latency, and source impact, not only hit ratio.

## 33. Popular Interview Questions

### 1. What is a hot key?

Expected answer points:

- One key has disproportionate QPS/bytes/work.
- Usually maps to one shard and creates imbalance.

### 2. Does hot key happen only in sharded Redis?

Expected answer points:

- No; one key can dominate a single server.
- Sharding means extra nodes cannot help that key automatically.

### 3. How do you detect hot keys?

Expected answer points:

- Per-key sampling/QPS/bytes, per-shard skew, latency, CPU/network, client metrics.
- Protect key privacy/cardinality.

### 4. How do you solve a read hot key?

Expected answer points:

- CDN/browser, application L1, read replicas, explicit versioned copies, coalescing.
- State staleness/invalidation trade-offs.

### 5. Why does adding shards not solve it?

Expected answer points:

- Deterministic hash maps one key to one owner.
- Need replication or split/redesign.

### 6. How does key salting work?

Expected answer points:

- Store N copies with suffixes; readers select one.
- Spreads reads but multiplies write/invalidation/memory and may return different versions.

### 7. How do you solve a hot counter?

Expected answer points:

- Shard counters, local aggregate/batch, stream and periodic total.
- Exact latest read becomes more expensive.

### 8. Can inventory count be sharded like views?

Expected answer points:

- Not arbitrarily if no oversell invariant.
- Use atomic authority or bounded escrow quotas/queue.

### 9. Hot key versus cache stampede?

Expected answer points:

- Hot key is sustained concentrated traffic.
- Stampede is concurrent source recomputation on miss.
- Hot key creates severe stampede at expiry.

### 10. What happens on hot-key shard failover?

Expected answer points:

- Promoted node receives immediate huge load, may be stale/cold.
- Need headroom, L1/stale, jittered retries, gradual routing, source limits.

