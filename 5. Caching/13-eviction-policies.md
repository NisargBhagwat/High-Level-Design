# Eviction Policies: LRU, LFU, and TTL

## 1. What Eviction Is

Eviction removes cache entries to stay within a memory/capacity limit and admit new data.

It answers:

> When memory is full, which existing item should be removed?

Eviction is different from expiration:

- **Eviction:** capacity pressure chooses a victim.
- **Expiration:** TTL/freshness deadline makes a key invalid.
- **Invalidation:** source change explicitly marks/removes a key.

## 2. The Problem Before Eviction

Without a bound, cache grows until:

- Process/host runs out of memory.
- Cache rejects writes.
- Operating system swaps.
- Latency spikes.
- Container/process is killed.

With a hard memory limit but no eviction, new cache writes fail once full.

An eviction policy decides which data is most valuable to retain.

## 3. Ideal Goal

If future requests were known, evict the item whose next use is farthest in the future. Real systems cannot know that.

LRU and LFU are practical predictors:

- LRU assumes recently used items are likely to be used again.
- LFU assumes frequently used items are likely to remain useful.
- TTL-priority assumes items expiring soon have less remaining value.

```mermaid
flowchart TD
    A["Cache reaches memory limit"] --> B{"Selected policy"}
    B -->|"LRU"| C["Evict least recently accessed candidate"]
    B -->|"LFU"| D["Evict least frequently accessed candidate"]
    B -->|"TTL priority"| E["Evict eligible key nearest expiry"]
    B -->|"No eviction"| F["Reject memory-growing write"]
    C --> G["Admit new value"]
    D --> G
    E --> G
```

## 4. LRU: Least Recently Used

LRU evicts the entry that has gone the longest without access.

Example cache capacity 3:

```text
Access A -> [A]
Access B -> [A, B]
Access C -> [A, B, C]
Access A -> [B, C, A]   (A becomes most recent)
Insert D -> evict B -> [C, A, D]
```

`B` was least recently used.

## 5. LRU Strengths

- Adapts quickly to changing access patterns.
- Good when recent use predicts near-future use.
- Conceptually simple.
- Effective for temporal locality, sessions, active products, and page caches.

## 6. LRU Weaknesses

### Scan Pollution

One sequential scan of many unique keys can evict a smaller hot working set.

### One-Time Bursts

A newly accessed cold item looks more valuable than an older frequently useful item.

### Metadata Cost

Exact recency ordering needs updates on every access and linked structures/locks.

### Large Values

Entry-count LRU may evict one small item to admit one huge item, then continue evicting many more. Size-aware policies may be better.

## 7. Approximate LRU

Distributed caches often approximate LRU rather than maintaining one exact global list.

A server may sample several candidate keys and evict the stalest among them.

Benefits:

- Lower CPU and metadata overhead
- Better concurrency

Cost:

- It may not remove the mathematically oldest key.

Operationally, hit ratio and latency matter more than textbook exactness.

## 8. LRU Real-World Example

Product catalog cache:

- Recently viewed products are likely to be viewed again.
- Old seasonal products gradually leave cache.
- New campaign traffic adapts quickly.

Use TTL too, so outdated products do not remain merely because they are frequently read.

## 9. LFU: Least Frequently Used

LFU evicts the entry with the lowest access frequency.

Example:

```text
A accessed 100 times
B accessed 20 times
C accessed 2 times
insert D when full -> evict C
```

LFU protects consistently popular keys even if they were not the most recently touched at one instant.

## 10. LFU Strengths

- Retains long-term popular items.
- Resists one-time scans better than basic LRU.
- Useful for stable skewed popularity.
- Can improve hit ratio when a small set is repeatedly accessed over long periods.

## 11. LFU Weaknesses

### Historical Popularity

An item popular last month may remain protected after demand disappears.

### New Entry Disadvantage

New content starts with low frequency and may be evicted before gaining traffic.

### Counter Overhead

Exact counters and ordering consume memory/CPU.

### Tie Handling

Many keys can have same count; recency or randomness must break ties.

## 12. LFU Decay

Practical LFU decays old frequency so access history loses weight over time.

Conceptually:

```text
effective_frequency decreases during inactivity
```

This allows old popular keys to leave and new trends to enter.

Decay speed trade-off:

- Too slow: stale popularity dominates.
- Too fast: behaves more like recency and loses long-term signal.

## 13. Approximate LFU

Production systems may use compact probabilistic counters rather than exact unbounded counts.

Benefits:

- Small per-key metadata
- Lower update cost

Costs:

- Frequency is approximate.
- Tuning/decay affects outcomes.

Use measured hit ratio for the actual workload.

## 14. LFU Real-World Example

Reference-data cache:

- Country/currency/top product records are read constantly.
- Large one-time data exports scan many rare keys.
- LFU protects always-popular reference keys better than simple recency.

## 15. TTL: Time to Live

TTL defines when a key expires:

```text
SET K value TTL 300 seconds
```

At/after expiry, the cache treats the key as absent and eventually removes it.

TTL primarily controls freshness/lifetime, not popularity.

## 16. TTL-Based Eviction

Under memory pressure, a TTL-priority policy may evict among expiring keys, choosing the key with the shortest remaining TTL.

Example:

```text
A expires in 10 seconds
B expires in 2 minutes
C expires in 1 hour
memory full -> evict A first
```

Reason: A would become unusable soon anyway.

This is not the same as normal expiration, which happens when TTL reaches zero.

## 17. TTL Strengths

- Encodes freshness/business lifetime.
- Automatically reclaims temporary data.
- Bounds stale duration.
- Short-remaining-TTL eviction wastes less expected lifetime.
- Easy to reason about per key class.

## 18. TTL Weaknesses

- Popular key expires even if heavily used unless TTL is refreshed intentionally.
- Same TTL creates synchronized expirations/stampede.
- Wrong long TTL preserves stale data.
- Wrong short TTL destroys hit rate.
- Sliding TTL can keep stale/session data indefinitely if misused.
- TTL metadata consumes memory.

Add jitter and separate freshness from capacity policy.

## 19. Fixed Versus Sliding TTL

### Fixed/Absolute TTL

Expires a fixed duration after write/load.

Good for freshness:

```text
product copy must reload every 5 minutes
```

### Sliding TTL

Access extends expiration.

Good for inactive-session cleanup:

```text
session expires after 30 minutes of inactivity
```

Risk: frequently accessed stale data never refreshes if sliding TTL is used for source freshness. Keep freshness deadline separate from idle deadline.

## 20. LRU Versus LFU

| Factor | LRU | LFU |
|---|---|---|
| Signal | Recent access | Access frequency with decay |
| Adapts to trend change | Faster | Depends on decay |
| Resists one-time scan | Weaker | Better |
| Protects long-term hot keys | Moderate | Strong |
| New item chance | Good after access | Can be disadvantaged |
| Metadata | Recency | Frequency + decay/recency |

Choose from workload measurement, not theory alone.

## 21. TTL With LRU or LFU

TTL and LRU/LFU solve different dimensions and are commonly combined:

```text
TTL -> entry is not allowed beyond freshness lifetime
LRU/LFU -> choose victim before TTL when memory is full
```

Example product cache:

- TTL 10 minutes for freshness.
- LFU keeps popular products during memory pressure.
- Jitter spreads expiry.

## 22. All Keys Versus Only Expiring Keys

Eviction candidate set may be:

- **All keys:** any key can be evicted.
- **Volatile/expiring keys:** only keys with TTL can be evicted.

If policy only evicts expiring keys and none are eligible, new writes may fail at memory limit.

Mixing non-evictable critical state and evictable cache in one instance creates operational coupling. Separate instances/clusters when policies or durability differ.

## 23. No-Eviction Policy

When memory is full:

- Reads of existing data continue.
- Commands requiring more memory fail according to product semantics.

Useful when silent loss is worse than write failure, such as coordination/session state with deliberate capacity planning.

It is not a normal best choice for a disposable cache expected to admit changing working sets.

## 24. Random Eviction

Randomly chooses victim.

Benefits:

- Very low metadata/selection overhead.
- Can perform acceptably when all keys have similar access probability/value.

Costs:

- May evict very hot key.
- Usually lower hit ratio for skewed workloads.

## 25. Admission Policy

Eviction chooses what leaves. Admission chooses whether a new item deserves entry.

Without admission, a one-time scan can fill cache and evict useful values.

Admission techniques:

- Cache only after second access.
- Frequency sketch compares candidate with victim.
- Reject entries larger than size threshold.
- Separate pools by workload.
- Do not cache negative/one-off values unless useful.

Good admission can matter as much as eviction.

## 26. Size-Aware Eviction

LRU/LFU count keys, but values have different byte sizes.

Value score can consider:

```text
reuse probability * miss cost / size
```

One huge low-cost value may be less valuable than many small hot values.

Many general cache products do not provide full custom size/cost policy, so separate large objects or enforce maximum size.

## 27. Multi-Tenant Fairness

One tenant can fill a shared cache and evict others.

Mitigations:

- Per-tenant quotas
- Separate cache pools
- Namespaced metrics and admission limits
- Key/value size limits
- Rate limits
- Reserve capacity for critical data

Global LRU/LFU optimizes aggregate hit rate, not fairness.

## 28. Per-Shard Eviction

In a sharded distributed cache, each shard typically enforces its own memory limit/policy.

Consequences:

- One skewed shard can evict while cluster-wide memory appears available.
- Hot/large keys distort one shard.
- Rebalancing changes working set and hit rate.

Monitor memory and evictions per shard, not only cluster average.

## 29. Redis-Style Policies

Common Redis `maxmemory-policy` choices include:

| Policy | Candidate behavior |
|---|---|
| `noeviction` | Reject memory-growing writes when limit is reached |
| `allkeys-lru` | Approximate LRU across all keys |
| `volatile-lru` | Approximate LRU among keys with TTL |
| `allkeys-lfu` | Approximate LFU across all keys |
| `volatile-lfu` | Approximate LFU among keys with TTL |
| `volatile-ttl` | Evict expiring keys with shortest remaining TTL |
| `allkeys-random` | Random victim across all keys |
| `volatile-random` | Random victim among expiring keys |

Redis versions/products can add policies and differ in defaults, so verify the deployed version. See the [official Redis key eviction documentation](https://redis.io/docs/latest/develop/reference/eviction/).

## 30. Redis Configuration Example

Conceptual cache-only instance:

```conf
maxmemory 8gb
maxmemory-policy allkeys-lfu
```

Or recency-oriented:

```conf
maxmemory 8gb
maxmemory-policy allkeys-lru
```

Policy applies at the database/instance/shard configuration scope, not per individual key. TTL remains configurable per key.

## 31. Different Policies for Different Business Data

If one workload needs LFU and another LRU, common options are:

1. Separate cache instances/clusters with independent policies and memory budgets.
2. Use one general policy and explicit TTL/admission/key design where trade-off is acceptable.
3. Implement application-managed custom cache behavior, with added complexity.

Separate instances are often clearest when workloads have different:

- Eviction policy
- Durability
- Security
- Failure behavior
- Memory priority

Do not put non-evictable session/coordination state in the same pool as disposable catalog cache unless capacity/policy is deliberately safe.

## 32. Real-World LRU Example

Image transformation metadata:

- Recently requested transformations likely requested again.
- Trend changes quickly.
- Old versions can be recomputed.

Use all-keys LRU plus TTL and value-size limit.

## 33. Real-World LFU Example

Public reference/product data:

- Small group remains popular for months.
- Long-tail is occasionally scanned.
- Source load for popular keys should stay low.

Use LFU with decay, plus TTL for freshness.

## 34. Real-World TTL-Priority Example

Short-lived API result cache:

- Results have business-specific TTL.
- Under pressure, values expiring soon provide least remaining benefit.

TTL-priority can remove near-expiry entries first, but it may evict a very hot key seconds before many requests. Combine with refresh/source protection.

## 35. Eviction and Cache Stampede

Evicting a hot/expensive entry causes simultaneous misses.

Mitigations:

- Single-flight
- Refresh-ahead for known hot keys
- L1 cache
- Source concurrency limits
- Better capacity/admission
- Stale backup where safe

Eviction policy cannot guarantee no stampede.

## 36. Eviction and Persistence

If cache data is persisted, eviction may also remove it from logical dataset and persistence stream depending on product semantics.

Do not assume persistence converts an evictable cache into durable source storage. If data cannot be lost, use no-eviction/durable database design and test recovery semantics.

## 37. Memory Headroom

`maxmemory` should leave room for:

- Replication/output buffers
- Client connections
- Internal fragmentation
- Fork/snapshot overhead where applicable
- Temporary command allocations
- Runtime/OS

Running at the physical memory limit can cause OOM despite eviction configuration.

## 38. Eviction Thrashing

When active working set exceeds cache capacity:

```text
insert -> evict -> soon miss evicted key -> insert -> evict another hot key
```

Symptoms:

- High eviction rate
- Falling hit ratio
- Rising source load
- High latency

Solutions:

- Increase capacity
- Reduce/cache smaller values
- Improve admission
- Split workloads
- Shorten unnecessary retention
- Fix key explosion
- Add outer cache layers

Changing LRU to LFU cannot fix a cache far smaller than the required working set in every workload.

## 39. Metrics

- Used memory and max memory
- Evictions per second
- Expirations per second
- Hit/miss ratio
- Rejected writes/OOM errors
- Per-shard memory and eviction
- Key count and TTL distribution
- LFU/idle metadata samples
- Average/max value size
- Fragmentation
- Source load after eviction
- Working-set estimate
- Admission/rejection rate if available

Correlate eviction changes with source latency and errors.

## 40. How to Choose

1. Determine whether every key is disposable.
2. Define freshness TTL independently.
3. Measure access distribution and trend speed.
4. Estimate working set and value-size distribution.
5. Test LRU and LFU against production-like traces.
6. Separate incompatible workloads.
7. Add admission and size limits.
8. Monitor per-shard evictions and source impact.

Rule-of-thumb starting points:

- Rapidly changing temporal locality: LRU.
- Stable long-term popularity and scan resistance: LFU with decay.
- Business-expiring data: TTL plus an appropriate capacity policy.
- Data that must not disappear: separate no-eviction/durable store, not ordinary cache.

## 41. Common Misconceptions

### "TTL is the same as eviction policy"

TTL controls expiration; TTL-priority can also choose victims under pressure.

### "LRU always evicts the exact oldest key"

Many distributed caches use approximations for efficiency.

### "LFU keeps historically popular keys forever"

Practical LFU often decays counters, though tuning matters.

### "One Redis instance can use LRU for some keys and LFU for others"

The server policy is generally configured at instance/database/shard scope. Use separate instances for materially different policies.

### "Eviction means the cache is broken"

Eviction is expected at capacity; excessive eviction/thrashing is the issue.

### "No-eviction prevents data loss"

It prevents capacity eviction but not failover, persistence, operator, or software failures.

## 42. Design Checklist

- Is data disposable/rebuildable?
- What memory limit and headroom exist?
- Is workload recency- or frequency-driven?
- How fast does popularity change?
- Are scans polluting cache?
- What TTL/freshness does each key class need?
- Are TTLs fixed, sliding, and jittered appropriately?
- Are all keys or only expiring keys eligible?
- Are value sizes bounded?
- Is admission policy needed?
- Are incompatible workloads separated?
- Is eviction per shard balanced?
- Can source survive hot-key eviction/cold cache?

## 43. AWS Example Without Product Dependence

An ElastiCache Redis-compatible cluster can set a memory policy such as LRU or LFU at the relevant cache configuration scope, while applications assign TTL per key. Separate clusters can isolate sessions from disposable product cache. Exact supported policy names/defaults depend on engine/version, so deployment documentation must be checked.

## 44. Interview Summary

- Eviction chooses victims under capacity pressure; expiration and invalidation are different.
- LRU uses recency and adapts quickly but suffers scan pollution.
- LFU uses frequency, protects stable hot items, and needs decay.
- TTL controls freshness; TTL-priority evicts near-expiry candidates.
- Production LRU/LFU are often approximate.
- Combine TTL with LRU/LFU rather than treating them as alternatives.
- Policy scope is normally cache instance/database/shard, not per key.
- Separate workloads needing different eviction/durability behavior.
- Measure eviction, hit ratio, working set, value sizes, and source impact.

## 45. Popular Interview Questions

### 1. What is cache eviction?

Expected answer points:

- Remove entries under memory/capacity pressure.
- Distinguish from TTL expiration and source invalidation.

### 2. Explain LRU with an example.

Expected answer points:

- Remove key unused for longest time.
- Walk through access A, B, C, A, insert D -> evict B.
- Good for temporal locality.

### 3. Explain LFU with an example.

Expected answer points:

- Remove lowest access-frequency key.
- Protect stable popular data.
- Need counter decay for changing popularity.

### 4. LRU versus LFU?

Expected answer points:

- Recency versus frequency.
- LRU adapts faster; LFU resists scans/protects long-term hot keys.
- Validate with workload traces.

### 5. Is TTL an eviction policy?

Expected answer points:

- TTL is primarily expiration/freshness.
- A TTL-priority eviction policy may choose shortest remaining TTL under pressure.

### 6. Why are Redis LRU/LFU approximate?

Expected answer points:

- Exact global metadata update/order is expensive.
- Sampling/compact counters reduce overhead.
- Evaluate observed hit ratio.

### 7. What is scan pollution?

Expected answer points:

- One-time large sequential access makes cold keys recent and evicts hot working set.
- LFU/admission/workload isolation helps.

### 8. Can different keys use different Redis policies?

Expected answer points:

- Eviction policy generally configured for instance/database/shard.
- Per-key TTL varies.
- Separate instances/clusters for materially different policies.

### 9. What is cache thrashing?

Expected answer points:

- Working set exceeds capacity, repeated miss/insert/evict loop.
- Hit ratio falls and source load rises.
- Add capacity, improve admission/size, split workload.

### 10. How do you choose an eviction policy?

Expected answer points:

- Data disposability, access distribution, popularity change, TTL, size, scan behavior.
- Test production-like traces and monitor per-shard/source impact.

### 11. What is `noeviction`?

Expected answer points:

- Memory-growing writes fail at limit while reads can continue according to engine semantics.
- Useful when silent eviction is unacceptable, but not full durability.

### 12. Why separate session and product caches?

Expected answer points:

- Different eviction, durability, security, TTL, and fail-open behavior.
- Shared memory pressure can evict correctness-critical state.
