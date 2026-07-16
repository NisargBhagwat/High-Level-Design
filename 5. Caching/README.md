# Caching

Caching stores reusable data or computation closer to where it is needed. It can reduce latency, source load, bandwidth, and cost, but it creates additional copies that can become stale, disappear, or overload the source when they miss.

A professional cache design must answer more than "use Redis":

- What exactly is cached and where?
- What is the source of truth?
- How is a key constructed?
- How stale may a value be?
- How do writes and invalidation work?
- What happens during expiry, eviction, restart, or outage?
- Can the source survive a cold cache?
- How are hot keys and stampedes controlled?

This module begins with cache placement, then explains read/write strategies, and finally covers the production failure modes that interviewers expect.

The documents are cloud-neutral. AWS services appear only as implementation examples.

## Learning Path

### 1. Understand Where Caches Live

1. [Browser Cache](./01-browser-cache.md)
2. [CDN Cache](./02-cdn-cache.md)
3. [Application Cache](./03-application-cache.md)
4. [Distributed Cache](./04-distributed-cache.md)
5. [Database Cache](./05-database-cache.md)

These layers cache different units, have different owners, and provide different invalidation control.

### 2. Understand Read and Write Strategies

1. [Cache-Aside](./06-cache-aside.md)
2. [Write-Through](./07-write-through.md)
3. [Write-Back](./08-write-back.md)
4. [Refresh-Ahead](./09-refresh-ahead.md)

The critical difference between these strategies is the ordering of cache, source, acknowledgement, and refresh operations.

### 3. Handle Production Failure Modes

1. [Cache Invalidation](./10-cache-invalidation.md)
2. [Cache Stampede](./11-cache-stampede.md)
3. [Hot Key Problem](./12-hot-key-problem.md)
4. [Eviction Policies: LRU, LFU, and TTL](./13-eviction-policies.md)

These topics explain why a cache that works in development may fail under concurrency, memory pressure, traffic spikes, or partial failure.

## The Cache Hierarchy

```mermaid
flowchart LR
    U["User"] --> B{"Browser cache"}
    B -->|"miss/revalidate"| CDN{"CDN edge cache"}
    CDN -->|"miss"| A["Application"]
    A --> L1{"Application L1 cache"}
    L1 -->|"miss"| L2{"Distributed L2 cache"}
    L2 -->|"miss"| DB[("Database")]
    DB --> BP["Database buffer/plan cache"]
```

Each inner layer receives only the misses from outer layers.

| Layer | Shared by | Typical data | Main limitation |
|---|---|---|---|
| Browser | One user/device | Assets, private/public HTTP responses | Cannot be reliably centrally purged |
| CDN | Many users near edge | Public assets/pages/API responses | Shared-key security and purge propagation |
| Application L1 | One process/host | Tiny hot/config/computed values | Per-instance inconsistency and memory |
| Distributed L2 | Many application instances | Shared business objects/results/sessions | Network, sharding, eviction, hot keys |
| Database internal | Queries on one DB node | Pages, indexes, plans | Query still reaches database and executes |

## How the Architecture Evolves

```mermaid
flowchart TD
    A["Every read reaches database"] --> B["Add cache-aside for repeated reads"]
    B --> C["Misses and stale data appear"]
    C --> D["Add TTL and invalidation"]
    D --> E["Hot entries expire together"]
    E --> F["Add single-flight, jitter, stale refresh"]
    F --> G["One key overloads one shard"]
    G --> H["Add L1, edge caching, replicas, or split/aggregate"]
    H --> I["Memory fills"]
    I --> J["Choose admission, LRU/LFU, TTL, capacity"]
    J --> K["Cache outage sends misses to source"]
    K --> L["Add source limits, circuit breaking, stale fallback, gradual recovery"]
```

Every optimization creates a new correctness or operational question. The right goal is not a 100% hit rate; it is a stable system that meets latency and freshness requirements during normal operation and failure.

## Strategy Comparison

| Strategy | Read miss | Write acknowledgement | Main benefit | Main risk |
|---|---|---|---|---|
| Cache-aside | Application loads source and fills | Source commit, usually invalidate cache | Simple, caches only demand | Miss latency, invalidation race, stampede |
| Write-through | Cache/source updated synchronously | After backing store according to contract | Cache warm after write | Write latency and partial dual write |
| Write-back | Read latest cache/pending state | Before source persistence | Fast writes and batching | Loss/lag/backpressure unless durable |
| Refresh-ahead | Proactively reload before expiry | Not primarily a write strategy | Avoid hot miss latency | Wasted background source work |

## Choosing What to Cache

Good candidates:

- Frequently read relative to writes
- Expensive to fetch or compute
- Reusable across requests
- Reconstructable from an authority
- Bounded in key/value size
- Tolerant of a defined stale window

Poor candidates:

- Rapidly changing strict decision data
- Unbounded high-cardinality one-time results
- Data whose source cannot reconstruct it
- Large objects better served from object storage/CDN
- Security state with unsafe stale behavior
- Values cheaper to compute than network cache lookup

Use a simple value model:

```text
benefit ~= request frequency * miss cost * expected hit probability
          - cache network/CPU/memory/invalidation cost
```

## The Source of Truth Rule

For ordinary caching:

```text
cache entry can disappear at any time
source can rebuild it
```

If losing a cache entry loses a completed payment, user comment, or permanent business state, the component is acting as a database. It then needs deliberate durability, backup, consistency, recovery, and no-eviction behavior.

## Freshness Classes

Do not give every field the same policy.

| Data | Possible cache behavior |
|---|---|
| Hashed JavaScript/image | Long immutable browser/CDN cache |
| Product description | Minutes with invalidation and TTL |
| User's own profile | Private cache plus read-your-writes/version |
| Search result | Eventual, short/medium TTL |
| Product inventory display | Very short/approximate |
| Inventory reservation | Authoritative atomic source, not stale cache |
| Permission revocation | Version/epoch or authoritative check |
| Analytics dashboard | Materialized/cached with freshness timestamp |

## End-to-End E-Commerce Example

```mermaid
flowchart LR
    U["User"] --> CDN["Browser/CDN: assets and public catalog"]
    CDN --> API["Catalog API"]
    API --> L1["Short L1 product cache"]
    L1 --> L2["Distributed product cache"]
    L2 --> PDB[("Product database")]
    U --> CO["Checkout API"]
    CO --> INV[("Authoritative inventory transaction")]
```

Design:

1. Versioned static assets use long browser/CDN TTL.
2. Public product pages use CDN cache with short revalidation.
3. Catalog API uses L1 plus distributed cache-aside.
4. Product database commits before versioned invalidation event.
5. Hot products use refresh-ahead and single-flight.
6. CDN/L1 absorb read hot keys; Redis is not the only hot layer.
7. Checkout does not trust cached inventory count or price blindly.
8. Inventory reservation uses an authoritative atomic conditional update.
9. Cache outage falls back only under bounded database concurrency.
10. Eviction policy protects popular data but all cache values remain rebuildable.

## A Cache Failure Analysis Method

For every cache use, walk through:

1. Fresh hit.
2. First-ever miss.
3. Many concurrent misses.
4. Source update while a fill is in progress.
5. Invalidation failure.
6. TTL expiry of a hot key.
7. Memory eviction.
8. Cache node restart/failover.
9. Total cache outage.
10. Recovery when the source is already under load.

At every step, state the returned value, source traffic, staleness, and failure response.

## Interview Answer Framework

When proposing a cache in system design:

1. Name the latency/source-load problem.
2. Name the cache layer and ownership.
3. Define exact key and value.
4. State source of truth.
5. Choose read/write pattern.
6. Define TTL and acceptable staleness.
7. Explain write invalidation and race handling.
8. Explain stampede and hot-key controls.
9. Explain eviction/memory policy.
10. Explain cache outage and source protection.
11. Provide metrics and capacity assumptions.

Saying only "put Redis in front of the database" is an incomplete answer.

## Essential Distinctions

Be able to explain:

- Browser cache versus CDN cache
- Application L1 versus distributed L2
- Database buffer hit versus application result-cache hit
- Expiration versus invalidation versus eviction
- Cache-aside versus write-through versus write-back
- Refresh-ahead versus stale-while-revalidate
- Hot key versus hot partition versus stampede
- LRU versus LFU
- TTL freshness versus TTL-priority eviction
- Cache availability versus source durability

## Production Checklist

- Every cache value has an authoritative rebuild source.
- Key contains all representation and tenant dimensions.
- Value schema/version supports rolling deployment.
- TTL and stale behavior are business-defined.
- Invalidation follows source commit and has durable repair.
- Fill/update uses source versions to prevent stale overwrite.
- Concurrent misses are coalesced.
- TTLs and retries use jitter.
- Hot keys are detected by QPS and bytes per key/shard.
- Memory limits, headroom, admission, and eviction are configured.
- Source has concurrency limits for cache failure.
- Sensitive data has explicit fail-open/fail-closed policy.
- Metrics correlate cache events with source latency/errors.
- Cold-start, failover, and total-cache-outage tests exist.

## How to Study This Module

For every topic, practice answering:

1. What performance problem does it solve?
2. What correctness or reliability problem does it introduce?
3. What is the source of truth?
4. How stale can the value be?
5. What happens at high concurrency?
6. What happens when the cache disappears?

Each topic document ends with popular interview questions and expected answer points. Practice explaining one real-world example aloud rather than memorizing only definitions.

