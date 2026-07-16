# Distributed Cache

## 1. What a Distributed Cache Is

A distributed cache is a shared, network-accessible cache whose data and memory capacity can be spread across multiple nodes.

```mermaid
flowchart LR
    A1["Application instance 1"] --> C["Cache cluster"]
    A2["Application instance 2"] --> C
    A3["Application instance 3"] --> C
    C --> N1[("Cache shard 1")]
    C --> N2[("Cache shard 2")]
    C --> N3[("Cache shard 3")]
    A1 --> DB[("Source database")]
    A2 --> DB
    A3 --> DB
```

Typical technologies include Redis-compatible systems and Memcached. They differ in data structures, persistence, replication, clustering, and consistency, so architecture must be based on actual semantics.

## 2. The Problem Before a Distributed Cache

With only a database:

- Repeated reads consume database CPU and I/O.
- Read latency includes query and network cost.
- Traffic spikes reach the source directly.
- Expensive aggregations repeat.

With only per-instance application caches:

- Every instance loads the same data separately.
- Autoscaling causes cold-start source spikes.
- Memory is duplicated.
- Instances disagree about freshness.
- Hit rate is fragmented.

A distributed cache shares a large reusable working set across application instances.

## 3. Basic Read Flow

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Distributed cache
    participant D as Database

    A->>C: GET product:42
    alt Cache hit
        C-->>A: Cached product
    else Cache miss
        C-->>A: Miss
        A->>D: Query product 42
        D-->>A: Product
        A->>C: SET product:42 TTL=300
    end
```

This is cache-aside. Other write strategies are covered in separate documents.

## 4. Network Cost

A distributed cache is much faster than many database queries, but it is not free:

- Network round trip
- Connection-pool/queueing delay
- Serialization/deserialization
- Cache server processing
- Cross-zone transfer

A tiny in-process computation may be faster than a remote cache lookup. Cache expensive or reusable work, not every value automatically.

## 5. Shared Cache Benefits

- All application instances reuse entries.
- Cache survives individual app restart.
- Larger aggregate memory capacity.
- Central eviction and TTL policy.
- Better protection for database during scale-out.
- Atomic cache primitives can support counters/rate limits where semantics fit.

## 6. New Problems Introduced

- Another network dependency
- Cache cluster can fail or become slow
- Stale data and invalidation complexity
- Serialization/schema compatibility
- Hot keys and uneven shards
- Eviction under memory pressure
- Failover can lose recent cache writes
- Cache outage can overload source
- Operational cost and security exposure

A cache improves performance but can reduce reliability if the source cannot survive misses.

## 7. Key Design

Use structured, namespaced keys:

```text
prod:catalog:product:42:v3
tenant:9:user:17:permissions:v5
```

Include dimensions that change the value:

- Tenant/user scope
- Locale/currency
- Representation/version
- Feature/authorization context when safe
- Query parameters that affect output

Avoid:

- Raw sensitive data in key names
- Unbounded attacker-controlled keys
- Very long keys
- Ambiguous delimiters/collisions
- Missing tenant/locale dimensions

## 8. Value Serialization

Choices:

- JSON: readable, portable, larger/slower
- Binary formats: compact/fast, schema/tooling required
- Plain strings/numbers: simple
- Native data structures: convenient but product-specific

Design for rolling deployments:

- Include schema version.
- New code should tolerate old cached values or change key namespace.
- Validate/decode failures as misses rather than crashing request path.
- Bound value size.

## 9. Partitioning Across Cache Nodes

Keys must map to shards.

Common methods:

- Hash modulo node count
- Consistent hashing with virtual nodes
- Fixed hash slots assigned to nodes
- Proxy-managed routing
- Server-side cluster redirection

Naive modulo hashing remaps most keys when node count changes. Consistent hashing/slots reduce movement and make rebalancing manageable.

## 10. Client-Side Versus Proxy Routing

### Client-Side

The client library maps key to node.

Benefits:

- No proxy hop
- High throughput

Costs:

- Every client needs topology updates and compatible logic.
- Reshard/failover complexity reaches applications.

### Proxy

Applications send requests to a routing tier.

Benefits:

- Centralizes topology and policy.
- Simpler clients.

Costs:

- Extra hop
- Proxy scaling/availability
- Potential bottleneck

### Server-Managed Cluster

Nodes redirect clients or expose cluster-aware endpoints. Client must handle topology changes and retries correctly.

## 11. Replication

Cache shards may have replicas for availability/read scale.

```mermaid
flowchart LR
    A["Applications"] --> P1[("Shard 1 primary")]
    P1 -. "Async replication" .-> R1[("Shard 1 replica")]
    A --> P2[("Shard 2 primary")]
    P2 -. "Async replication" .-> R2[("Shard 2 replica")]
```

Important:

- Replication is often asynchronous.
- A promoted replica may lack a recent cache update.
- Replica reads may be stale.
- Cache is usually rebuildable, so this may be acceptable.
- It is not acceptable if cache has become the only durable source.

## 12. Is the Cache a Source of Truth?

For ordinary application caching, the answer should be no.

If eviction or failover loses a key, the system should rebuild it from authoritative storage.

Using cache as authoritative state requires deliberate durability, backup, consistency, recovery, and memory policies. At that point it acts as a primary database, not merely a cache.

Examples that should not exist only in an evictable cache:

- Completed payment record
- User-generated comment
- Permanent session if loss is unacceptable
- Inventory source of truth

## 13. Cache-Aside

Application reads cache, falls back to source, and populates cache.

Advantages:

- Only requested data is cached.
- Cache failure can fall back to source.
- Simple ownership.

Problems:

- Miss adds cache plus database latency.
- Concurrent misses stampede.
- Write invalidation races can create stale values.

See [Cache-Aside](./06-cache-aside.md).

## 14. Write-Through

Writes update cache and source through a coordinated path before success.

Advantages:

- Cache is warm after write.
- Read behavior is simpler.

Problems:

- Extra write latency.
- Partial failures between cache and source.
- Unread data consumes cache.

See [Write-Through](./07-write-through.md).

## 15. Write-Back

Write is accepted to cache/buffer first and persisted later.

Advantages:

- Low write latency and batching.

Problems:

- Data loss if buffer fails.
- Ordering, retry, durability, and backpressure complexity.

See [Write-Back](./08-write-back.md).

## 16. TTL

TTL limits residence and staleness:

```text
SET product:42 value EX 300
```

Choose TTL from:

- Change frequency
- Allowed staleness
- Source load on misses
- Object recomputation cost
- Memory pressure
- Failure fallback behavior

Add jitter so many related keys do not expire together.

## 17. Eviction

When memory is full, the cache may:

- Reject writes
- Evict only expiring keys
- Evict least recently used/approximated keys
- Evict least frequently used keys
- Remove nearest-expiry/random keys

Eviction is expected behavior, not necessarily an incident. But a sudden eviction spike can collapse hit rate and overload the database.

See [Eviction Policies: LRU, LFU, and TTL](./13-eviction-policies.md).

## 18. Atomic Operations

Distributed caches may support atomic operations on one key:

- Increment
- Compare-and-set
- Set-if-absent
- Conditional expiry
- Server-side script/transaction

Useful for:

- Counters where cache durability semantics are acceptable
- Rate limiting
- Request coalescing locks
- Session updates

Atomic per-key operation does not automatically create multi-key transactions or durable exactly-once behavior.

## 19. Pipelining and Batching

Sending many commands in one network round trip reduces latency:

```text
without pipeline: N network round trips
with pipeline:    1/few network round trips, N commands
```

Risks:

- Large batches increase server queueing and response memory.
- One hot client can monopolize connection.
- Partial failures need mapping to commands.

Use bounded batches and measure tail latency.

## 20. Multi-Get

Fetching several keys at once reduces round trips.

In a sharded cluster, a multi-get may fan out to many shards. One slow shard can determine response latency.

Avoid unbounded fan-out and understand whether the client decomposes the request.

## 21. Connection Management

Applications should reuse connections.

Configure:

- Connection pool/long-lived connections
- Connect and command timeout
- Maximum in-flight commands
- Backpressure
- Reconnect policy with jitter
- Topology refresh
- TLS/authentication

Thousands of app instances each opening many connections can overwhelm cache nodes even when command rate is low.

## 22. Cache Failure Behavior

### Fail Open

On cache error, query source.

Good for normal performance caches.

Risk: cache outage becomes database outage due to surge.

### Fail Closed

Reject request when cache unavailable.

May be correct for rate-limit/security/session semantics, depending on risk.

### Serve Stale Local Copy

Use last known safe value for bounded period.

Choose per use case, not globally.

## 23. Protecting the Source During Cache Failure

- Circuit breaker on cache and source
- Database concurrency limit
- Request coalescing
- Local emergency L1 cache
- Stale-if-safe fallback
- Load shedding
- Rate limiting
- Gradual cache recovery/warming
- Retry budget with jitter

The source should not be sized under the assumption of a permanent 99% hit rate without an outage plan.

## 24. Hot Keys

One popular key maps to one shard and can saturate it even when total cluster capacity is large.

Mitigations:

- L1 local caching
- Read replicas
- Replicate/split key under controlled suffixes
- Request coalescing
- Cache value at CDN/browser if public
- Redesign one large object

See [Hot Key Problem](./12-hot-key-problem.md).

## 25. Cache Stampede

Many requests miss/expire the same key and all fetch source.

Mitigations:

- Single-flight/request coalescing
- Distributed lock with timeout and ownership token
- Stale-while-revalidate
- Refresh-ahead
- TTL jitter
- Source concurrency limits

See [Cache Stampede](./11-cache-stampede.md).

## 26. Multi-Region Cache

Options:

### Independent Regional Caches

- Low local latency
- Simple failure isolation
- Same item can be stale differently by region
- Each region warms independently

### Replicated Global Cache

- Shared updates/possible warm data
- Cross-region lag and conflict
- More operational complexity
- Writes still need authority semantics

For rebuildable data, independent regional caches with region-local source paths are often simpler.

## 27. Security

- Place cache on private network.
- Require authentication and TLS where supported.
- Use least-privilege commands/accounts.
- Do not expose cache directly to internet.
- Do not put secrets/PII in key names.
- Encrypt sensitive values or avoid caching them.
- Separate tenants/environments with reliable namespaces and authorization.
- Disable dangerous administrative commands from application credentials.
- Protect against unbounded user-controlled key creation.

## 28. Example: Product Catalog

```text
key: catalog:product:42:v3
TTL: 10 minutes + jitter
source: product database
strategy: cache-aside
write: commit DB, invalidate key
strict fields: checkout revalidates price and inventory
```

The cache accelerates browsing. It is never used as the sole authority for stock reservation.

## 29. Example: Session Store

A distributed cache can store server sessions for stateless application instances.

Design questions:

- Is session loss acceptable on cache failover?
- Is replication/persistence configured?
- TTL and sliding expiration semantics?
- Logout/revocation behavior?
- Cookie contains only opaque session ID?
- Fail open or closed if cache is unavailable?

Session store may be operationally cache-like but can be correctness-critical. Treat its durability/security separately from ordinary product caching.

## 30. Metrics

Track:

- Hit/miss ratio by use case
- Command latency p50/p95/p99
- Throughput and concurrent connections
- Used memory and fragmentation
- Evictions and expirations
- Key count and average/max value size
- Hot keys/shard skew
- Network bandwidth
- Replication lag and failovers
- Error/timeout/reconnect rate
- Source load caused by misses
- Cache fill and invalidation rate

Aggregate hit rate can hide one overloaded shard. Observe per node and per key class.

## 31. Common Misconceptions

### "Distributed cache is just a faster database"

It often has weaker durability/consistency and eviction by design.

### "Adding cache always reduces database load"

Poor hit ratio, outages, stampedes, or write-through can increase total work.

### "Replication means no cache data loss"

Asynchronous failover can lose recent entries; ordinary cache data should be rebuildable.

### "More cache nodes solve a hot key"

One key still maps to one shard unless reads are replicated/split or cached locally.

### "TTL is enough invalidation"

It bounds stale duration but may be too long for important updates and creates expiry load.

### "Cache should never miss"

Misses are normal due to cold start, expiry, eviction, invalidation, and new keys.

## 32. Design Checklist

- What source can rebuild every cached value?
- What is the complete key and schema version?
- What is allowed staleness and TTL?
- Which caching strategy owns reads/writes?
- How are keys sharded and rebalanced?
- Is replication asynchronous?
- What happens during cache failover/outage?
- Can the source absorb controlled miss traffic?
- How are stampede and hot keys handled?
- What eviction policy and memory limit apply?
- Are values bounded and deployment-compatible?
- What is the multi-region model?
- How are cache and source metrics correlated?

## 33. AWS Example Without Product Dependence

Amazon ElastiCache can provide managed Redis-compatible or Memcached clusters across availability zones. Applications still need key design, TTL, sharding, failover behavior, source protection, invalidation, and security. Managed hosting does not make an evictable asynchronous cache a source of truth.

## 34. Interview Summary

- Distributed cache shares cached data across application instances over a network.
- It reduces source work but adds a new dependency and consistency layer.
- Keys are sharded; consistent hashing or slots reduce remapping.
- Replication improves availability but may be asynchronous.
- Cache data should normally be rebuildable from an authoritative source.
- TTL, eviction, invalidation, stampede, and hot-key handling are core design concerns.
- Cache failure must not create an uncontrolled source failure.
- L1 local cache, pipelines, multi-get, and replicas optimize different bottlenecks.

## 35. Popular Interview Questions

### 1. What is a distributed cache?

Expected answer points:

- Shared network cache across application instances.
- Sharded for capacity and often replicated for availability.
- Source database remains authoritative in normal caching use.

### 2. Why not use only in-process cache?

Expected answer points:

- Per-instance copies, poor shared hit rate, cold autoscaling, memory duplication, hard invalidation.
- Local cache is still useful as L1.

### 3. How are cache keys distributed?

Expected answer points:

- Hashing, consistent hashing, fixed slots, proxy/server routing.
- Rebalancing and skew must be considered.

### 4. What happens if the cache fails?

Expected answer points:

- Fail open to source for normal cache, with concurrency/load protection.
- Fail closed for selected security/session behavior.
- Use circuit breakers, stale safe data, and controlled recovery.

### 5. Should Redis be a source of truth?

Expected answer points:

- Ordinary evictable cache should not.
- Using it as primary storage requires deliberate durability, backup, consistency, and no-loss design.

### 6. How do you choose TTL?

Expected answer points:

- Allowed staleness, update rate, source cost, memory, and outage behavior.
- Add jitter.
- Combine with invalidation/versioning where needed.

### 7. How do you handle cache stampede?

Expected answer points:

- Single-flight/lock, stale-while-revalidate, refresh-ahead, TTL jitter, source limits.

### 8. How do you handle hot keys?

Expected answer points:

- L1 cache, read replicas, controlled key replication, coalescing, CDN, redesign.
- Adding shards alone does not help one key.

### 9. How does replication affect cache consistency?

Expected answer points:

- Replica can lag; failover can lose recent cache writes.
- Stale cache is acceptable only within use-case contract.

### 10. What metrics matter?

Expected answer points:

- Hit/miss, latency, memory, evictions, connections, shard skew/hot keys, errors, replication, and source miss load.

