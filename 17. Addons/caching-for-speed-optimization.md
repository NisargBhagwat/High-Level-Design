# Caching for Speed Optimization

This document explains caching for high level design interviews and practical system design.

Caching is one of the most important techniques for improving speed, reducing latency, reducing database load, and handling high traffic.

The goal is to understand:

- What caching is.
- Why caching improves performance.
- Different caching layers.
- Different caching technologies.
- Caching strategies.
- Cache invalidation.
- Pros and cons.
- Failure modes.
- Real-world applications.
- How to explain caching in interviews.

---

## Table of Contents

1. [What Is Caching?](#1-what-is-caching)
2. [Why Caching Improves Speed](#2-why-caching-improves-speed)
3. [Caching Layers](#3-caching-layers)
4. [Client-Side Caching](#4-client-side-caching)
5. [Browser and HTTP Caching](#5-browser-and-http-caching)
6. [CDN and Edge Caching](#6-cdn-and-edge-caching)
7. [Load Balancer and Reverse Proxy Caching](#7-load-balancer-and-reverse-proxy-caching)
8. [Application-Level In-Memory Caching](#8-application-level-in-memory-caching)
9. [Distributed Caching](#9-distributed-caching)
10. [Database Caching](#10-database-caching)
11. [Query Result Caching](#11-query-result-caching)
12. [Materialized Views and Precomputed Caches](#12-materialized-views-and-precomputed-caches)
13. [Operating System and Disk Caching](#13-operating-system-and-disk-caching)
14. [Caching Strategies](#14-caching-strategies)
15. [Cache Invalidation](#15-cache-invalidation)
16. [TTL and Expiration](#16-ttl-and-expiration)
17. [Eviction Policies](#17-eviction-policies)
18. [Cache Consistency](#18-cache-consistency)
19. [Common Cache Problems](#19-common-cache-problems)
20. [Redis](#20-redis)
21. [Memcached](#21-memcached)
22. [Redis vs Memcached](#22-redis-vs-memcached)
23. [Caching in Microservices](#23-caching-in-microservices)
24. [Caching for APIs](#24-caching-for-apis)
25. [Caching for Databases](#25-caching-for-databases)
26. [Caching for Media and Static Assets](#26-caching-for-media-and-static-assets)
27. [Caching for Feeds and Timelines](#27-caching-for-feeds-and-timelines)
28. [Caching for Authentication and Authorization](#28-caching-for-authentication-and-authorization)
29. [Caching Metrics](#29-caching-metrics)
30. [Cache Design Decision Framework](#30-cache-design-decision-framework)
31. [Caching Scaling Journey](#31-caching-scaling-journey)
32. [Common Interview Architectures](#32-common-interview-architectures)
33. [Common Interview Questions](#33-common-interview-questions)
34. [Final Mental Model](#34-final-mental-model)

---

## 1. What Is Caching?

Caching means storing frequently used or expensive-to-compute data in a faster place so future requests can be served faster.

Simple flow without cache:

```text
Request -> Application -> Database -> Application -> Response
```

Flow with cache:

```text
Request -> Application -> Cache
                      -> Database only if cache miss
```

Cache stores a copy of data.

Example:

```text
Product details are stored in database.
Popular product details are also stored in Redis.
Next request reads from Redis instead of database.
```

### Cache Hit

A cache hit means requested data is found in cache.

```text
Request -> Cache -> Data found -> Fast response
```

### Cache Miss

A cache miss means requested data is not found in cache.

```text
Request -> Cache -> Not found -> Database -> Store in cache -> Response
```

### Cache Hit Ratio

```text
Cache hit ratio = cache hits / total cache lookups
```

Example:

```text
900 cache hits out of 1000 requests = 90% hit ratio
```

Higher hit ratio usually means better cache effectiveness.

---

## 2. Why Caching Improves Speed

Caching improves speed because cache is usually closer, faster, or less expensive than the original source.

### Without Cache

```mermaid
flowchart LR
    User["User"] --> App["Application"]
    App --> DB["Database"]
```

Problems:

- Database handles every request.
- Expensive queries repeat.
- Latency increases under traffic.
- Database CPU and I/O increase.
- Scaling database is costly.

### With Cache

```mermaid
flowchart LR
    User["User"] --> App["Application"]
    App --> Cache["Cache"]
    Cache --> DB["Database on miss"]
```

Benefits:

- Lower latency.
- Lower database load.
- Better throughput.
- Better user experience.
- Lower infrastructure cost.
- Better handling of traffic spikes.

### Why Cache Is Faster

Cache may be faster because:

- Data is in memory.
- Data is closer to user.
- Data is precomputed.
- Data avoids database joins.
- Data avoids repeated network calls.
- Data avoids expensive computation.

---

## 3. Caching Layers

Caching can exist at many layers.

```mermaid
flowchart LR
    Browser["Browser Cache"] --> CDN["CDN / Edge Cache"]
    CDN --> Proxy["Reverse Proxy Cache"]
    Proxy --> App["Application"]
    App --> Local["In-Process Cache"]
    App --> Distributed["Redis / Memcached"]
    App --> DB["Database"]
    DB --> DBCache["DB Buffer Cache"]
```

| Layer | Example | Best For |
|---|---|---|
| Browser cache | HTTP cache | Static assets |
| Mobile app cache | Local storage/SQLite | Offline or repeated app data |
| CDN cache | CloudFront, Fastly, Akamai | Static/media/global content |
| Reverse proxy cache | NGINX, Varnish | HTTP responses |
| Application cache | In-memory map, Caffeine | Small local hot data |
| Distributed cache | Redis, Memcached | Shared hot data across servers |
| Database cache | Buffer pool | Frequently accessed DB pages |
| Search cache | Elasticsearch query cache | Repeated search filters |
| OS cache | Page cache | Disk read acceleration |

Interview point:

> Caching is not only Redis. Caching can happen in browser, CDN, app memory, distributed cache, database, and operating system.

---

## 4. Client-Side Caching

Client-side caching stores data on the user's device.

Examples:

- Browser memory.
- Browser localStorage/sessionStorage.
- IndexedDB.
- Mobile app SQLite.
- Mobile app file cache.

### Use Cases

- User preferences.
- Static configuration.
- Recently viewed items.
- Offline mode.
- Images and media.
- API responses that do not change often.

### Pros

- Very fast.
- Reduces network calls.
- Improves offline experience.
- Reduces server load.

### Cons

- Hard to invalidate.
- User may have stale data.
- Limited storage.
- Security risk if sensitive data is stored.
- Different devices have different cache state.

### Best Practices

- Avoid storing secrets in localStorage.
- Use secure cookies for auth tokens where appropriate.
- Use versioning for cached data.
- Use TTL for cached API responses.
- Sync with server when online.

---

## 5. Browser and HTTP Caching

HTTP caching lets browsers and intermediaries cache responses.

### Important Headers

```http
Cache-Control: public, max-age=31536000, immutable
ETag: "abc123"
Last-Modified: Sun, 12 Jul 2026 10:00:00 GMT
```

### Cache-Control

Common directives:

| Directive | Meaning |
|---|---|
| `public` | Can be cached by browser and shared caches |
| `private` | Only browser should cache |
| `no-store` | Do not store response |
| `no-cache` | Must revalidate before reuse |
| `max-age` | Cache lifetime in seconds |
| `immutable` | Resource will not change during lifetime |

### ETag

ETag is a version identifier for a response.

Flow:

```text
Browser has cached response with ETag "v1"
Browser asks server: If-None-Match: "v1"
Server says: 304 Not Modified
Browser reuses cached response
```

### Best Use

Static assets:

```http
Cache-Control: public, max-age=31536000, immutable
```

Sensitive user data:

```http
Cache-Control: no-store
```

### Pros

- Reduces server requests.
- Improves page load.
- Works automatically with browsers.
- Reduces bandwidth.

### Cons

- Stale content if headers are wrong.
- Sensitive data can be accidentally cached.
- Invalidation can be tricky.

### Application

Use for:

- CSS.
- JavaScript bundles.
- Images.
- Fonts.
- Public static files.

Avoid for:

- Banking data.
- Personal sensitive data.
- Highly dynamic private API responses.

---

## 6. CDN and Edge Caching

CDN caches content near users globally.

AWS example:

- Amazon CloudFront.

Other examples:

- Akamai.
- Fastly.
- Cloudflare.

### Architecture

```mermaid
flowchart LR
    User["User"] --> CDN["CDN Edge Location"]
    CDN --> Origin["Origin Server / S3 / API"]
```

### How It Works

```text
User requests image.
CDN checks edge cache.
If hit, CDN returns image.
If miss, CDN fetches from origin and caches it.
```

### Best For

- Images.
- Videos.
- Static assets.
- Download files.
- Public APIs with cacheable responses.
- Product catalog pages.
- News pages.

### Pros

- Very low latency for global users.
- Reduces origin load.
- Absorbs traffic spikes.
- Reduces bandwidth cost.
- Improves availability during origin stress.

### Cons

- Cache invalidation complexity.
- Stale content.
- Dynamic personalized data is harder to cache.
- Purge/invalidation can cost money or time.

### CDN Cache Invalidation

Approaches:

1. Versioned URLs.
2. Short TTL.
3. Explicit purge/invalidation.

Best practice for static assets:

```text
/app.abc123.js
/style.def456.css
/image.v2.png
```

Do not overwrite the same URL if long cache TTL is used.

### Interview Example

For video streaming:

```text
S3 stores video segments.
CloudFront caches segments near users.
Players request HLS/DASH chunks from CDN.
```

---

## 7. Load Balancer and Reverse Proxy Caching

Reverse proxies can cache HTTP responses before requests reach the application.

Examples:

- NGINX cache.
- Varnish.
- Envoy cache filters.
- API Gateway caching.

### Architecture

```mermaid
flowchart LR
    User["User"] --> Proxy["Reverse Proxy Cache"]
    Proxy --> App["Application"]
```

### Use Cases

- Public pages.
- API responses.
- Expensive rendered HTML.
- Product category pages.
- Documentation pages.

### Pros

- Reduces app server load.
- Works at HTTP layer.
- Can cache whole responses.
- Useful for read-heavy websites.

### Cons

- Not ideal for personalized responses.
- Invalidation complexity.
- Cache key must include important request headers/query params.

### Cache Key

Cache key may include:

```text
method + URL + query params + selected headers
```

Danger:

```text
If Authorization header or user identity is ignored, one user's private data may be served to another user.
```

---

## 8. Application-Level In-Memory Caching

Application cache stores data inside the application process memory.

Examples:

- Java Caffeine.
- Guava Cache.
- Node.js Map/LRU cache.
- Python functools cache.
- Go in-memory map with TTL.

### Architecture

```mermaid
flowchart LR
    App1["App Server 1<br/>Local Cache"] --> DB["Database"]
    App2["App Server 2<br/>Local Cache"] --> DB
    App3["App Server 3<br/>Local Cache"] --> DB
```

### Use Cases

- Feature flags.
- Static config.
- Small reference data.
- Public keys.
- Expensive pure-function results.
- Local rate limit counters for rough limits.

### Pros

- Extremely fast.
- No network call.
- Simple.
- Reduces distributed cache load.

### Cons

- Each app instance has separate cache.
- Hard to invalidate globally.
- Data lost on restart.
- Memory pressure.
- Can become inconsistent across instances.

### Application

Good:

```text
Currency list
Country codes
Public key set
Feature flag snapshot
Small configuration
```

Bad:

```text
Large user-specific data
Frequently changing permissions without invalidation
Large datasets
Critical shared counters
```

---

## 9. Distributed Caching

Distributed cache is shared by multiple application servers.

Examples:

- Redis.
- Memcached.
- Hazelcast.
- Apache Ignite.
- Aerospike.
- Amazon ElastiCache.

### Architecture

```mermaid
flowchart LR
    App1["App Server 1"] --> Cache["Distributed Cache"]
    App2["App Server 2"] --> Cache
    App3["App Server 3"] --> Cache
    Cache --> DB["Database on miss"]
```

### Use Cases

- User sessions.
- Auth/permission cache.
- Product cache.
- Feed cache.
- API response cache.
- Rate limit counters.
- Temporary tokens.
- Leaderboards.
- Frequently accessed database rows.

### Pros

- Shared across application servers.
- Fast memory access.
- Reduces DB load.
- Supports TTL.
- Can scale independently.

### Cons

- Network call required.
- Cache availability becomes important.
- Serialization/deserialization cost.
- Hot key problem.
- Invalidation complexity.
- Memory cost.

### Interview Point

> Use distributed cache when many app servers need a shared fast cache and local in-memory cache is not enough.

---

## 10. Database Caching

Databases have internal caches.

Examples:

- PostgreSQL shared buffers.
- MySQL InnoDB buffer pool.
- MongoDB WiredTiger cache.
- OS page cache.

### What Database Cache Stores

- Data pages.
- Index pages.
- Query execution buffers.
- Frequently accessed blocks.

### Pros

- Transparent to application.
- Speeds repeated queries.
- Reduces disk I/O.

### Cons

- Still goes through database engine.
- Does not reduce DB CPU completely.
- Cache can be evicted by large scans.
- Limited by DB memory.

### Interview Point

> Even without Redis, databases use internal caches. But external caches like Redis reduce database query execution and connection load, not just disk I/O.

---

## 11. Query Result Caching

Query result cache stores the result of a database query.

Example:

```text
Query:
SELECT * FROM products WHERE category='mobile' ORDER BY rating DESC LIMIT 20

Cache key:
products:category:mobile:sort:rating:page:1
```

### Use Cases

- Product listing.
- Search filters.
- Dashboard summaries.
- Expensive reports.
- Public leaderboard.

### Pros

- Avoids repeated expensive queries.
- Good for read-heavy data.
- Easy to understand.

### Cons

- Invalidation is hard.
- Cache key explosion.
- Data can become stale.
- Query variations create many keys.

### Best Practice

Cache stable or slightly stale-tolerant query results.

Avoid caching highly personalized, frequently changing, or transaction-critical query results unless carefully designed.

---

## 12. Materialized Views and Precomputed Caches

Materialized views store precomputed results.

Examples:

```text
Daily sales summary
User feed
Product recommendation list
Leaderboard
Analytics dashboard
```

### Architecture

```mermaid
flowchart LR
    DB["Source DB"] --> Job["Batch/Stream Job"]
    Job --> View["Materialized View / Precomputed Cache"]
    App["Application"] --> View
```

### Use Cases

- Expensive aggregation.
- Feed ranking.
- Analytics dashboard.
- Leaderboards.
- Report pages.

### Pros

- Very fast reads.
- Reduces runtime computation.
- Good for expensive aggregations.

### Cons

- Data may be stale.
- Extra storage.
- Update pipeline complexity.
- Backfill/recompute needed.

### Application

Good:

```text
Top products today
User home feed
Daily revenue dashboard
Trending hashtags
```

Bad:

```text
Bank balance
Inventory decrement
Payment status requiring latest data
```

---

## 13. Operating System and Disk Caching

Operating systems cache disk data in memory.

### OS Page Cache

When a file is read from disk, OS may keep pages in memory.

Next read:

```text
Memory instead of disk
```

### Use Cases

- File servers.
- Databases.
- Search indexes.
- Log readers.

### Pros

- Transparent.
- Faster disk reads.
- Helps many applications automatically.

### Cons

- Less application control.
- Large scans can evict useful pages.
- Memory pressure affects cache.

### Interview Point

> Performance can improve due to OS page cache even when the application has no explicit cache.

---

## 14. Caching Strategies

## 14.1 Cache-Aside / Lazy Loading

Application checks cache first. On miss, it reads DB and fills cache.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB

    App->>Cache: GET key
    alt Hit
        Cache-->>App: value
    else Miss
        App->>DB: SELECT data
        DB-->>App: data
        App->>Cache: SET key value TTL
    end
```

### Pros

- Simple.
- Cache contains only requested data.
- Works well for read-heavy workloads.
- Application controls caching logic.

### Cons

- First request is slow.
- Stale data possible.
- Cache stampede possible.

### Application

Use for:

- Product details.
- User profiles.
- Blog posts.
- Catalog data.

---

## 14.2 Read-Through Cache

Application talks to cache. Cache loads from DB on miss.

```text
App -> Cache -> DB if miss
```

### Pros

- Application code is simpler.
- Cache loading logic centralized.

### Cons

- Cache layer is more complex.
- Less common in simple web apps.
- Cache must know how to load data.

### Application

Use when cache provider/framework supports loader logic cleanly.

---

## 14.3 Write-Through Cache

Application writes to cache, and cache writes to database synchronously.

```text
App -> Cache -> DB
```

### Pros

- Cache and DB stay more consistent.
- Reads after writes are fast.

### Cons

- Writes are slower.
- Cache stores data that may never be read.
- Cache becomes part of write path.

### Application

Good for:

- Data read frequently after write.
- Systems needing cache always warm.

---

## 14.4 Write-Around Cache

Application writes directly to DB and does not update cache immediately.

```text
Write -> DB
Read -> Cache miss -> DB -> cache
```

### Pros

- Avoids filling cache with rarely read data.
- Good for write-heavy workloads.

### Cons

- First read after write is cache miss.
- Stale old cache must be invalidated.

### Application

Good for:

- Logs.
- Audit records.
- Data written often but read rarely.

---

## 14.5 Write-Back / Write-Behind Cache

Application writes to cache first. Cache writes to DB later asynchronously.

```text
App -> Cache -> async DB write
```

### Pros

- Very fast writes.
- Can batch DB writes.
- Reduces database write pressure.

### Cons

- Risk of data loss if cache fails before DB write.
- More complex.
- Harder correctness.
- Not suitable for critical transactions without strong durability design.

### Application

Good for:

- Metrics counters.
- Analytics.
- Non-critical events.
- Buffered writes.

Bad for:

- Payments.
- Bank balance.
- Inventory reservation.

---

## 14.6 Refresh-Ahead Cache

Cache refreshes hot keys before they expire.

### Pros

- Reduces cache misses.
- Good for predictable hot data.
- Smooth user latency.

### Cons

- More complexity.
- May refresh data that is not used.
- Needs hot-key tracking.

### Application

Use for:

- Popular product pages.
- Trending feeds.
- Config data.
- High-traffic landing pages.

---

## 15. Cache Invalidation

Cache invalidation means removing or updating stale cached data.

This is one of the hardest parts of caching.

### Invalidation Methods

| Method | Meaning |
|---|---|
| TTL expiration | Data expires automatically |
| Explicit delete | Delete cache when source changes |
| Update cache | Update cache when source changes |
| Versioned key | New data uses new key |
| Event-based invalidation | Publish event to invalidate caches |
| Tag-based invalidation | Delete group of related keys |

### Example: Product Update

```text
1. Admin updates product in DB.
2. Application deletes product:123 from Redis.
3. Next read gets fresh DB data and caches again.
```

### Event-Based Invalidation

```mermaid
flowchart LR
    Product["Product Service"] --> DB["Database"]
    Product --> Event["ProductUpdated Event"]
    Event --> Cache["Cache Invalidation Worker"]
    Cache --> Redis["Delete product cache keys"]
    Event --> CDN["Invalidate CDN if needed"]
```

### Pros

- Keeps cache fresher.
- Decouples services.
- Good for distributed systems.

### Cons

- Event delivery must be reliable.
- Duplicate events possible.
- Invalidations can be missed.
- More moving parts.

### Versioned Keys

Instead of updating same key:

```text
product:123:v1
product:123:v2
```

For static assets:

```text
app.abc123.js
app.def456.js
```

Pros:

- Avoids stale overwrite issue.
- CDN/browser caching becomes easier.

Cons:

- Old keys need cleanup.
- Application must know current version.

---

## 16. TTL and Expiration

TTL means Time To Live.

Example:

```text
SET product:123 value EX 600
```

This means key expires after 600 seconds.

### Choosing TTL

Short TTL:

```text
Fresher data, lower cache hit ratio
```

Long TTL:

```text
Better hit ratio, more stale data risk
```

### TTL Examples

| Data | Example TTL |
|---|---|
| Feature flags | 30 seconds to 5 minutes |
| Product details | 5 minutes to 1 hour |
| User permissions | 5 to 15 minutes |
| Static assets | 1 year with versioned filename |
| Trending list | 30 seconds to 5 minutes |
| Auth session | Session duration |

### TTL Jitter

Add randomness to TTL to prevent many keys expiring together.

Example:

```text
base TTL = 600 seconds
actual TTL = 600 + random(0 to 120)
```

This reduces cache avalanche.

---

## 17. Eviction Policies

When cache memory is full, cache removes some keys.

Common policies:

| Policy | Meaning |
|---|---|
| LRU | Least recently used |
| LFU | Least frequently used |
| FIFO | First in, first out |
| TTL-based | Expired keys removed |
| Random | Random keys removed |
| No eviction | Writes fail when memory full |

### LRU

Removes keys not used recently.

Good for:

- General-purpose caches.

### LFU

Removes keys used least frequently.

Good for:

- Stable popularity patterns.

### No Eviction

Good for:

- Session store where losing keys unexpectedly is bad.

Bad because:

- New writes fail when memory full.

### Interview Point

> Eviction policy must match use case. For pure cache, eviction is acceptable. For sessions or critical temporary state, accidental eviction can log users out or break flows.

---

## 18. Cache Consistency

Cache consistency means cached data matches source of truth.

### Strong Consistency

Every read sees latest write.

Hard with caches.

Use for:

- Payments.
- Inventory.
- Bank balance.

Usually avoid cache for critical mutable values unless carefully designed.

### Eventual Consistency

Cache may be stale for a short time but eventually becomes correct.

Use for:

- Product descriptions.
- Feeds.
- Profile data.
- Like counts.
- View counts.

### Read-Your-Writes

User should see their own update immediately.

Example:

```text
User changes display name.
Next page should show new name.
```

Solutions:

- Update cache after write.
- Delete cache after write.
- Read from DB for short period after write.
- Use session/local override.

---

## 19. Common Cache Problems

## 19.1 Cache Stampede

Many requests miss the same key at the same time and all hit DB.

```text
Hot key expires.
10,000 requests arrive.
All miss cache.
All hit DB.
DB overloads.
```

Solutions:

- Request coalescing.
- Distributed lock.
- Serve stale while revalidating.
- Refresh-ahead.
- TTL jitter.

### Request Coalescing

Only one request rebuilds the cache. Others wait or receive stale value.

---

## 19.2 Cache Avalanche

Many keys expire at the same time.

Solutions:

- Add TTL jitter.
- Stagger warmup.
- Avoid same TTL for all keys.
- Preload important keys gradually.

---

## 19.3 Cache Penetration

Requests for non-existing data repeatedly hit DB.

Example:

```text
GET product:invalid-id
Cache miss every time.
DB queried every time.
```

Solutions:

- Cache null values for short TTL.
- Bloom filter.
- Validate IDs.
- Rate limiting.

---

## 19.4 Hot Key

One key receives huge traffic.

Example:

```text
celebrity_profile:123
viral_video:999
sale_product:777
```

Solutions:

- Local cache.
- Replicate hot key.
- Split key into parts.
- CDN if content is static.
- Increase cache cluster capacity.

---

## 19.5 Stale Data

Cache returns old value.

Solutions:

- TTL.
- Explicit invalidation.
- Versioned keys.
- Read from source for critical operations.

---

## 19.6 Thundering Herd

Large number of clients retry or request same resource simultaneously.

Solutions:

- Backoff with jitter.
- Rate limiting.
- Queueing.
- Request coalescing.
- Serve stale data temporarily.

---

## 20. Redis

Redis is an in-memory data store commonly used as distributed cache.

### Data Structures

Redis supports:

- Strings.
- Hashes.
- Lists.
- Sets.
- Sorted sets.
- Streams.
- Bitmaps.
- HyperLogLog.
- Geospatial indexes.

### Use Cases

- Cache.
- Session store.
- Rate limiting.
- Leaderboards.
- Counters.
- Pub/Sub.
- Lightweight queues with Streams.
- Distributed locks, with care.

### Pros

- Very fast.
- Rich data structures.
- TTL support.
- Atomic operations.
- Good ecosystem.
- Persistence options available.

### Cons

- Memory can be expensive.
- Single-threaded command execution model can bottleneck on heavy commands.
- Persistence is not same as durable database guarantee.
- Hot keys can overload node.
- Requires careful eviction and memory settings.

### Common Redis Cache Pattern

```text
GET key
If found -> return
If not found -> query DB -> SET key with TTL -> return
```

### Good Redis Cache Keys

```text
user:123:profile
product:456:details
authz:user:789
feed:user:123:page:1
rate_limit:login:ip:1.2.3.4
```

### Bad Redis Usage

- Store huge objects without need.
- Use Redis as permanent source of truth without durability planning.
- No TTL on cache keys.
- Cache sensitive data unnecessarily.
- Run expensive commands like `KEYS *` in production.

---

## 21. Memcached

Memcached is a simple distributed in-memory key-value cache.

### Use Cases

- Simple object caching.
- API response caching.
- Database row caching.
- Session-like cache where simple key-value is enough.

### Pros

- Very simple.
- Very fast.
- Multi-threaded.
- Good for simple key-value caching.
- Easy horizontal scaling.

### Cons

- Simple data model only.
- No rich data structures like Redis.
- No built-in persistence.
- Less flexible.

### Application

Use Memcached when:

```text
You need simple high-speed key-value cache.
No advanced data structures are needed.
Persistence is not needed.
```

---

## 22. Redis vs Memcached

| Feature | Redis | Memcached |
|---|---|---|
| Data structures | Rich | Simple key-value |
| Persistence | Optional | No |
| Pub/Sub | Yes | No |
| Streams | Yes | No |
| Sorted sets | Yes | No |
| Atomic counters | Yes | Yes |
| TTL | Yes | Yes |
| Complexity | Higher | Lower |
| Best for | Flexible caching + data structures | Simple object cache |

### Choose Redis When

- Need data structures.
- Need counters/rate limits.
- Need sorted sets/leaderboards.
- Need sessions with TTL.
- Need pub/sub or streams.

### Choose Memcached When

- Need simple key-value cache.
- Need very simple scale-out cache.
- Do not need persistence or advanced structures.

---

## 23. Caching in Microservices

Microservices can cache data in multiple places.

### Problem

Service A needs user data from User Service frequently.

Without cache:

```text
Service A -> User Service -> DB
```

With cache:

```text
Service A -> local/distributed cache
```

### Types

1. Local cache inside service.
2. Shared distributed cache.
3. API gateway cache.
4. Service-owned cache.

### Risk

Each service caching another service's data can create stale copies.

### Best Practice

- Cache only stable data.
- Use TTL.
- Use events for invalidation.
- Keep source of truth clear.
- Do not let every service directly cache every other service's database.

### Event-Based Cache Invalidation

```mermaid
flowchart LR
    UserSvc["User Service"] --> Event["UserUpdated Event"]
    Event --> OrderSvc["Order Service clears user cache"]
    Event --> NotificationSvc["Notification Service clears user cache"]
```

---

## 24. Caching for APIs

API response caching stores full or partial API responses.

### Cacheable API

Good:

```http
GET /products/123
GET /categories
GET /public/articles/abc
```

Risky:

```http
GET /me
GET /bank/balance
POST /orders
```

### Cache Key

Include all inputs that affect response:

```text
method + path + query params + user/tenant if personalized + language + headers
```

Example:

```text
GET:/products?category=mobile&page=1:lang=en
```

### Pros

- Very fast.
- Reduces app and DB load.
- Easy for public GET APIs.

### Cons

- Cache key mistakes can leak data.
- Personalized responses are harder.
- Invalidation complexity.

---

## 25. Caching for Databases

### Row Cache

Cache individual DB rows.

```text
user:123 -> user row
product:456 -> product row
```

Good for:

- Frequently accessed entities.

### Query Cache

Cache query result.

```text
products:category:mobile:page:1
```

Good for:

- Expensive read queries.

### Aggregation Cache

Cache computed aggregates.

```text
daily_sales:2026-07-12
```

Good for:

- Dashboards.
- Reports.

### Counter Cache

Cache counters.

```text
post:123:like_count
video:999:view_count
```

Good for:

- Likes.
- Views.
- Metrics.

Careful:

- Need periodic persistence or reconciliation.

---

## 26. Caching for Media and Static Assets

Media and static assets are ideal for caching.

### Architecture

```mermaid
flowchart LR
    User["User"] --> CDN["CDN"]
    CDN --> S3["Object Storage"]
```

### Use Cases

- Images.
- Videos.
- CSS.
- JS.
- Fonts.
- Downloads.

### Best Practices

- Use CDN.
- Use versioned filenames.
- Use long TTL for immutable assets.
- Compress assets.
- Use correct content type.

### Pros

- Massive latency improvement.
- Reduces origin bandwidth.
- Handles global traffic.

### Cons

- Invalidation can be tricky.
- Personalized/private media needs signed URLs/cookies.

---

## 27. Caching for Feeds and Timelines

Feeds are expensive to generate repeatedly.

### Options

1. Cache feed pages.
2. Precompute feed in timeline store.
3. Cache candidate posts.
4. Cache ranking features.

### Architecture

```mermaid
flowchart LR
    FeedSvc["Feed Service"] --> Cache["Feed Cache"]
    FeedSvc --> Store["Timeline Store"]
    Store --> Cache
```

### Pros

- Fast feed load.
- Reduces ranking computation.
- Handles high read volume.

### Cons

- Feed can become stale.
- Personalization cache key explosion.
- Invalidation is complex.

### Application

Use for:

- Twitter/X home timeline.
- Instagram feed.
- LinkedIn feed.
- News apps.

---

## 28. Caching for Authentication and Authorization

Caching can reduce DB lookups for auth.

### Example

JWT contains user ID. Roles/permissions are cached in Redis.

```text
JWT -> userId
Redis -> user role, permissions, status
DB -> source of truth
```

### Architecture

```mermaid
flowchart LR
    Req["Request"] --> JWT["Verify JWT"]
    JWT --> Redis["Authz Cache"]
    Redis --> Auth["Authorize"]
    Redis -. miss .-> DB["User/Auth DB"]
```

### Pros

- Avoids DB call on every request.
- Fast authorization.
- TTL limits staleness.

### Cons

- Permissions may be stale.
- Need invalidation on role change.
- Redis availability matters.

### Best Practice

```text
Cache minimal auth data.
Use TTL.
Invalidate on permission/status change.
Check DB directly for very sensitive actions if needed.
```

---

## 29. Caching Metrics

Track cache health.

### Important Metrics

| Metric | Meaning |
|---|---|
| Hit ratio | Percentage of cache hits |
| Miss ratio | Percentage of cache misses |
| Latency | Time to read/write cache |
| Evictions | Keys removed due to memory pressure |
| Memory usage | Cache memory consumed |
| Hot keys | Keys receiving high traffic |
| Error rate | Failed cache operations |
| Connection count | Active client connections |
| CPU usage | Cache server CPU |
| Network throughput | Data in/out |

### Healthy Cache

Usually:

```text
high hit ratio
low latency
low errors
controlled memory usage
few unexpected evictions
```

### Alert Examples

```text
Cache hit ratio drops below 70%
Redis memory above 85%
Evictions suddenly increase
Cache latency p95 > 10 ms
Hot key detected
Redis connection count near limit
```

---

## 30. Cache Design Decision Framework

Use this in interviews.

### Step 1: Identify Expensive Operation

Ask:

```text
What is slow or expensive?
Database query?
External API?
File download?
Computation?
Rendering?
```

### Step 2: Check Cacheability

Good cache candidate:

- Read frequently.
- Changes rarely.
- Expensive to compute/fetch.
- Slight staleness acceptable.
- Same data requested repeatedly.

Bad cache candidate:

- Changes every request.
- Must always be strongly consistent.
- Sensitive and hard to isolate.
- Cheap to compute.

### Step 3: Choose Cache Layer

```text
Static global content -> CDN/browser
Small local config -> app memory
Shared hot data -> Redis/Memcached
Expensive query -> query cache/materialized view
Database pages -> DB internal cache
```

### Step 4: Choose Strategy

```text
Read-heavy data -> cache-aside
Always warm cache -> write-through
Write-heavy rare reads -> write-around
Fast non-critical writes -> write-back
Predictable hot data -> refresh-ahead
```

### Step 5: Define Invalidation

```text
TTL?
Explicit delete?
Versioned keys?
Event-based invalidation?
```

### Step 6: Define Failure Behavior

If cache is down:

```text
Can app bypass cache and hit DB?
Should app fail closed?
Should app serve stale data?
Should app rate limit?
```

### Step 7: Monitor Metrics

Track:

```text
hit ratio, latency, evictions, hot keys, memory, errors
```

---

## 31. Caching Scaling Journey

This section explains why each new caching layer appears.

### Level 1: No Cache

```mermaid
flowchart LR
    User["User"] --> App["Application"]
    App --> DB["Database"]
```

Works for:

- Small traffic.
- Simple applications.
- Low data volume.

Problem:

- Every request hits database.
- Repeated reads waste resources.
- Latency increases under load.

Next solution:

```text
Add cache for repeated reads.
```

### Level 2: Application Local Cache

```mermaid
flowchart LR
    App["Application<br/>Local Cache"] --> DB["Database"]
```

Solves:

- Very fast access for small hot data.
- No network call.
- Reduces repeated DB reads per instance.

New problem:

- Each app server has separate cache.
- Invalidation across servers is hard.
- Cache is lost on restart.

Next solution:

```text
Use shared distributed cache.
```

### Level 3: Distributed Cache

```mermaid
flowchart LR
    App1["App 1"] --> Redis["Redis / Memcached"]
    App2["App 2"] --> Redis
    App3["App 3"] --> Redis
    Redis --> DB["Database on miss"]
```

Solves:

- Shared cache across app servers.
- Reduces database load.
- TTL and invalidation are centralized.

New problem:

- Cache becomes network dependency.
- Hot keys can overload cache.
- Cache consistency must be managed.

Next solution:

```text
Use CDN/browser cache for static/global content.
```

### Level 4: CDN and Browser Cache

```mermaid
flowchart LR
    Browser["Browser Cache"] --> CDN["CDN"]
    CDN --> Origin["Origin / S3 / App"]
```

Solves:

- Reduces global latency.
- Reduces origin traffic.
- Handles large static/media traffic.

New problem:

- Invalidation at edge is harder.
- Personalized data is difficult to cache safely.

Next solution:

```text
Use precomputed/materialized caches for expensive dynamic data.
```

### Level 5: Precomputed Cache

```mermaid
flowchart LR
    Source["Source DB / Events"] --> Job["Batch/Stream Processor"]
    Job --> Cache["Precomputed Result"]
    App["Application"] --> Cache
```

Solves:

- Expensive computation is not done per request.
- Feeds, dashboards, leaderboards, and reports become fast.

New problem:

- Data can be stale.
- Update pipeline must be maintained.
- Rebuild/backfill is needed.

Interview summary:

```text
No cache is simple but slow under repeated reads.
Local cache is fastest but not shared.
Distributed cache is shared but adds consistency and dependency concerns.
CDN/browser cache reduces global latency for static content.
Precomputed caches make expensive dynamic reads fast but introduce staleness.
```

---

## 32. Common Interview Architectures

### Architecture 1: Product Detail Cache

```mermaid
flowchart LR
    User["User"] --> App["Product API"]
    App --> Redis["Redis product:123"]
    Redis --> DB["Product DB on miss"]
```

Flow:

```text
GET product:123
Check Redis
If hit, return product
If miss, query DB, cache with TTL, return
On product update, delete product:123
```

### Architecture 2: CDN for Static Assets

```mermaid
flowchart LR
    User["User"] --> CDN["CloudFront/CDN"]
    CDN --> S3["S3 Static Assets"]
```

Flow:

```text
Browser requests app.abc123.js
CDN serves from edge if cached
Long TTL because filename is versioned
```

### Architecture 3: Auth Permission Cache

```mermaid
flowchart LR
    API["API"] --> JWT["Verify JWT"]
    JWT --> Redis["authz:user:123"]
    Redis -. miss .-> DB["User DB"]
```

Flow:

```text
JWT gives userId
Redis gives permissions
DB only on miss
On permission change, invalidate Redis key
```

### Architecture 4: Feed Cache

```mermaid
flowchart LR
    Feed["Feed API"] --> Cache["Redis Feed Page"]
    Cache --> Timeline["Timeline Store on miss"]
    Timeline --> Rank["Ranking Service"]
```

Flow:

```text
Cache first page of feed
Short TTL
Invalidate or refresh when new posts arrive
```

### Architecture 5: Cache With Event Invalidation

```mermaid
flowchart LR
    Service["Product Service"] --> DB["DB"]
    Service --> Event["ProductUpdated"]
    Event --> Worker["Invalidation Worker"]
    Worker --> Redis["Delete Redis Keys"]
    Worker --> CDN["Purge CDN Path"]
```

---

## 33. Common Interview Questions

### Q1. What is caching?

Caching stores frequently used or expensive data in a faster layer so future requests are faster and backend load is reduced.

### Q2. What is cache-aside?

Application checks cache first. On miss, it reads from DB and stores result in cache. It is simple and common for read-heavy systems.

### Q3. What is cache invalidation?

Cache invalidation removes or updates stale cached data when source data changes. It can be done using TTL, explicit delete, versioned keys, or events.

### Q4. What is cache stampede?

Many requests miss the same key at once and all hit DB. Fix with locks, request coalescing, refresh-ahead, stale-while-revalidate, or TTL jitter.

### Q5. What is cache avalanche?

Many keys expire at the same time and overload DB. Fix with TTL jitter and staggered expiration.

### Q6. What is cache penetration?

Requests for non-existing data repeatedly miss cache and hit DB. Fix by caching nulls, Bloom filters, validation, and rate limiting.

### Q7. Redis vs Memcached?

Redis has rich data structures, persistence options, pub/sub, streams, sorted sets, and more flexibility. Memcached is simpler and good for pure key-value caching.

### Q8. When should you not cache?

Do not cache when data must always be strongly consistent, changes too frequently, is cheap to compute, or is sensitive and hard to isolate safely.

### Q9. How do you cache user permissions?

Store minimal authorization data in Redis with TTL. DB remains source of truth. Invalidate Redis when permissions change. For sensitive actions, optionally recheck DB.

### Q10. How do you cache static assets?

Use CDN and browser cache with long TTL and versioned filenames. Example: `app.abc123.js`.

---

## 34. Final Mental Model

Caching exists because:

```text
Repeated work is waste.
Repeated database reads are expensive.
Long-distance network calls are slow.
Precomputed data is faster than computing every time.
```

Remember the full flow:

```text
Browser cache
-> CDN cache
-> reverse proxy cache
-> app local cache
-> distributed cache
-> database cache
-> source of truth
```

The best cache design answers:

```text
What data is cached?
Where is it cached?
What is the cache key?
What is the TTL?
How is it invalidated?
What happens on cache miss?
What happens if cache is down?
What consistency is required?
How do we monitor it?
```

Interview summary:

> Caching improves speed by serving repeated reads from faster storage. I would choose the cache layer based on the data type: browser/CDN for static assets, local cache for small config, Redis/Memcached for shared hot data, and materialized views for expensive computed results. I would define TTL, invalidation, fallback behavior, and monitor hit ratio, latency, memory, evictions, and hot keys.
