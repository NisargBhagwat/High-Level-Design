# Content Delivery Network (CDN)

## 1. What a CDN Is

A **Content Delivery Network (CDN)** is a distributed network of edge locations that serves content closer to users and protects or accelerates access to an origin system.

The **origin** is the authoritative source, such as:

- Object storage containing images and videos
- A web server serving application assets
- An API service generating responses
- A media packaging or streaming service

The CDN stores or forwards content at geographically distributed **Points of Presence (PoPs)**.

```mermaid
flowchart LR
    U1["User in region A"] --> E1["Nearby CDN edge"]
    U2["User in region B"] --> E2["Nearby CDN edge"]
    E1 --> O["Origin"]
    E2 --> O
```

## 2. The Problem Before a CDN

Without a CDN, every user request goes to the origin.

```text
Global users -> One origin location
```

At scale this creates:

- High latency for distant users
- Repeated transfer of identical content
- High origin CPU, network, and connection load
- Higher origin bandwidth cost
- A concentrated target for traffic spikes and attacks
- Poor availability when the origin is overloaded or temporarily unreachable

A CDN moves reusable work and traffic handling toward users.

## 3. Core CDN Components

### Edge location or PoP

A site near users that terminates connections, applies rules, and serves cached content where possible.

### Edge cache

Stores reusable responses for a defined lifetime and cache key.

### Origin

The authoritative source contacted on cache miss or when content must be revalidated.

### Distribution configuration

Defines hostnames, origins, cache behavior, TLS, access policy, routing, and security rules.

### Origin shield or regional cache

An intermediate cache between many edge locations and the origin. It reduces duplicate origin fetches for the same content.

```mermaid
flowchart LR
    E1["Edge 1"] --> S["Regional cache/origin shield"]
    E2["Edge 2"] --> S
    E3["Edge 3"] --> S
    S --> O["Origin"]
```

## 4. How Users Reach a CDN

DNS commonly maps a public hostname to CDN infrastructure:

```text
static.example.com -> CDN network
```

The CDN uses routing techniques such as DNS mapping and anycast to direct the client to a suitable edge. "Nearest" may mean lowest expected network cost, not simply geographic distance.

At the edge, the CDN can terminate TLS and inspect HTTP information needed for caching and routing.

## 5. Cache Hit Flow

When a requested object is already fresh at the selected edge:

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN edge
    participant O as Origin
    U->>E: GET /images/product-42-v7.webp
    Note over E: Fresh cache entry exists
    E-->>U: Cached response
    Note over O: Origin is not contacted
```

Benefits:

- Lower user latency
- Less origin traffic
- Better burst handling
- Reduced repeated computation and transfer

## 6. Cache Miss Flow

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN edge
    participant O as Origin
    U->>E: GET /images/product-42-v7.webp
    Note over E: Cache miss
    E->>O: Fetch object
    O-->>E: Object + cache policy
    E->>E: Store cacheable response
    E-->>U: Return response
```

The first request to an edge is slower because it reaches the origin. This is sometimes called a cold-cache request.

## 7. Pull and Push Models

### Pull CDN

The CDN fetches content from the origin on demand after a cache miss.

Advantages:

- Simple publishing workflow
- Only requested content is distributed
- Automatic population

Disadvantages:

- First request at each cache layer has origin latency.
- Sudden demand for uncached content can hit the origin.

### Push or pre-positioned content

Content is uploaded or preloaded into the distribution before user demand.

Advantages:

- Predictable availability for known popular objects
- Reduced first-request miss latency

Disadvantages:

- More publishing and invalidation coordination
- Storage may be used for unpopular content

Many systems use pull by default and pre-warm only content with predictable high demand.

## 8. Cache Keys

A cache key determines which requests share one cached response.

A key can include:

- Hostname
- Path
- Selected query parameters
- Selected headers
- Selected cookies
- Request method where supported

Example:

```text
Host: static.example.com
Path: /products/42
Query: language=en
```

### Key too broad

If the key ignores a value that changes the response, one user or language may receive another variant. This can become a serious security incident for personalized content.

### Key too specific

If the key includes random tracking parameters, all cookies, or unnecessary headers, almost every request becomes unique and cache hit ratio collapses.

Cache-key design is one of the most important CDN decisions.

## 9. Cache-Control and Freshness

Origins communicate cache behavior using HTTP headers.

Example:

```http
Cache-Control: public, max-age=300, s-maxage=3600
```

Typical concepts:

- `public`: shared caches may store the response.
- `private`: only a private client cache should store it.
- `max-age`: freshness lifetime for caches.
- `s-maxage`: freshness for shared caches such as CDNs.
- `no-cache`: may store, but must revalidate before reuse.
- `no-store`: must not store the response.
- `stale-while-revalidate`: may serve stale briefly while refreshing in the background.
- `stale-if-error`: may serve stale when the origin fails, within policy.

CDN-specific configuration can override or supplement headers, but conflicting policies are dangerous and should be explicit.

## 10. Validation with ETag or Last-Modified

After freshness expires, the edge may ask whether content changed:

```http
If-None-Match: "asset-v7"
```

If unchanged, the origin returns `304 Not Modified`. The CDN renews freshness without downloading the body again.

Validation reduces bytes but still creates an origin request. Long-lived immutable assets avoid that request entirely during their freshness window.

## 11. Immutable Versioned Assets

The safest static-asset strategy uses a version or content hash in the filename:

```text
/assets/app.a83f29c.js
/images/product-42.v7.webp
```

Then return a long cache lifetime:

```http
Cache-Control: public, max-age=31536000, immutable
```

When content changes, publish a new URL rather than mutating the old object's contents.

Advantages:

- Excellent cache hit ratio
- No urgent global invalidation
- Old pages still reference valid old assets
- Easy rollback

The HTML or manifest that points to versioned assets usually receives a shorter cache policy.

## 12. Invalidation

Invalidation asks the CDN to remove or mark cached content stale before normal expiry.

Use cases:

- Security-sensitive content was cached accidentally.
- Incorrect content must be removed quickly.
- A stable URL must show a new version.

Problems:

- Invalidation may take time across a global network.
- It may cost money or have rate limits.
- Removing popular content can cause a burst of origin misses.
- Broad wildcard invalidation creates unnecessary cache churn.

Prefer versioned URLs for routine releases and reserve invalidation for exceptions.

## 13. Cache Stampede at the CDN

When a popular object expires, many edges or requests may fetch it simultaneously.

Mitigations:

- Request coalescing: one fetch populates many waiting requests.
- Origin shield: many edges share one upper cache.
- Stale-while-revalidate: continue serving a stale copy during refresh.
- TTL jitter: related objects expire at slightly different times.
- Pre-warming: fetch expected hot content before a major event.
- Origin rate limits and autoscaling.

The origin must still be able to handle a reasonable miss path.

## 14. Static vs Dynamic Content

### Static content

Images, scripts, stylesheets, fonts, videos, and downloads are excellent cache candidates when versioned correctly.

### Dynamic but shared content

Product catalogs, public profiles, news pages, and search suggestions may be cached briefly or by selected parameters.

### Personalized content

Account balances, private messages, and user-specific pages require very careful keying or should bypass shared caching.

### Uncacheable dynamic traffic

Even when a response is not cached, a CDN can still provide:

- Nearby TLS termination
- Optimized long-distance connections to origin
- DDoS absorption
- Web application firewall rules
- Request filtering and routing
- Connection reuse

This is often called dynamic acceleration.

## 15. Origin Protection

A CDN should reduce direct exposure of the origin.

Techniques include:

- Allow origin traffic only from trusted CDN paths where practical.
- Require an origin authentication header or signed request.
- Use private networking between edge and origin where available.
- Rate-limit and firewall origin access.
- Avoid publishing the origin hostname unnecessarily.
- Keep origin capacity and overload controls even with a CDN.

If attackers can bypass the CDN and reach the origin directly, they can avoid edge protections.

## 16. TLS at the CDN

The user normally establishes HTTPS with the edge. The CDN presents a certificate valid for the application's hostname.

The edge then connects to the origin using:

- HTTPS, preferred for end-to-end transport protection
- A trusted private connection with an explicitly accepted security model

```mermaid
flowchart LR
    U["User"] -->|HTTPS| E["CDN edge"]
    E -->|HTTPS| O["Origin"]
```

TLS termination at the edge reduces handshake distance and allows HTTP caching and security rules. The CDN becomes a trusted intermediary that can see decrypted HTTP content.

## 17. Signed URLs and Signed Cookies

Private content can be delivered through the CDN using time-limited authorization.

### Signed URL

A URL contains or references a signature, expiry, and policy. Useful for one file or object.

### Signed cookie

Authorization applies to a group of URLs, useful for a protected media session or content area.

Design requirements:

- Short appropriate expiry
- Secure signature verification
- User authorization before issuing access
- Protection against URL leakage
- Optional binding to contextual constraints where justified
- Revocation strategy for high-risk content

Do not make an object publicly cacheable merely because its name is difficult to guess.

## 18. Large Files, Range Requests, and Video

HTTP range requests allow clients to request part of a file:

```http
Range: bytes=1000000-1999999
```

Benefits:

- Resume interrupted downloads
- Seek within video
- Avoid downloading an entire large object

CDN cache behavior must account for ranges and object versioning. Adaptive video streaming divides media into segments at several quality levels. The player selects segments based on bandwidth and buffer conditions, while the CDN caches those segments near viewers.

## 19. Edge Compute

Some CDNs can execute small functions near users for:

- URL rewriting
- Authentication checks
- Header normalization
- A/B routing
- Lightweight personalization
- Bot filtering

Benefits:

- Lower latency
- Less origin traffic

New problems:

- Distributed deployments and version propagation
- Runtime and execution limits
- Harder debugging
- Data-access constraints
- Risk of placing too much business logic at the edge

Keep edge logic small, deterministic, secure, and observable.

## 20. Availability and Origin Failure

A CDN can continue serving fresh cached objects during a brief origin outage. With explicitly configured stale-if-error behavior, it may serve expired content for a bounded period.

This improves read availability but introduces staleness. It does not help uncached writes or personalized dynamic operations.

For multiple origins, a CDN may fail over based on origin health or error behavior. Ensure operations are safe to retry and that the secondary has compatible data.

## 21. Security Risks

### Cache poisoning

An attacker manipulates request inputs so a malicious or incorrect response is cached for others. Normalize keys, restrict forwarded headers, validate hostnames, and avoid caching error or untrusted variants unintentionally.

### Cross-user data leakage

A personalized response is stored under a shared key. Use correct `private`/`no-store` behavior, vary only on controlled dimensions, and test authenticated paths.

### Cache deception

A URL is crafted to make a CDN treat sensitive dynamic content as a static cacheable object. Base caching on explicit routes and response policies, not only file-like suffixes.

### Origin bypass

Attackers send traffic directly to the origin. Restrict origin exposure.

### Signed-link leakage

A valid private URL is copied or logged. Use short expiry and avoid logging sensitive query values.

## 22. Observability and Important Metrics

- Cache hit ratio
- Origin request rate
- Edge and origin latency
- Bytes served from edge versus origin
- Error rate by edge and origin
- Evictions and invalidations
- Top cache keys and objects
- Geographic traffic distribution
- TLS handshake errors
- WAF or bot-blocking results
- Origin shield hit ratio
- Stale responses served

A high overall hit ratio can still hide poor caching for the most expensive route. Measure by path, content class, and byte volume.

## 23. Cost Trade-Offs

A CDN adds edge transfer and request cost but may reduce:

- Origin bandwidth
- Origin compute
- Database and application load
- Required peak capacity
- Impact of attacks

Costs rise with invalidations, many unique uncacheable requests, expensive edge functions, and transfer between CDN and origin. Evaluate cost per successfully delivered byte or request, not only CDN price in isolation.

## 24. Real-World Example: E-commerce Product Media

Architecture:

```mermaid
flowchart LR
    B["Browser/mobile app"] --> CDN["CDN"]
    CDN --> O["Object storage origin"]
    A["Application"] --> M[("Product metadata database")]
```

Design:

1. Upload images to object storage.
2. Process several sizes and formats asynchronously.
3. Give each result a versioned or content-hashed URL.
4. Return long immutable cache headers.
5. Serve through a CDN.
6. Store only object metadata and URLs in the product database.

Amazon CloudFront with Amazon S3 is one implementation example. The design applies to any CDN and object store.

## 25. Advantages

- Lower latency through geographic proximity
- Reduced origin traffic and bandwidth
- Better handling of popular-content bursts
- Improved static-content availability
- DDoS absorption and edge security controls
- Faster TLS establishment near users
- Efficient delivery of large files and media
- Ability to accelerate some uncacheable traffic

## 26. Disadvantages and New Problems

- Stale content and invalidation complexity
- Cache-key mistakes can leak private data
- Cold misses still reach the origin
- Global behavior is harder to debug
- Another vendor or infrastructure dependency
- Cost for edge transfer, requests, and functions
- Configuration changes can have a global blast radius
- Purges can trigger origin stampedes

## 27. When to Use a CDN

Strong candidates:

- Static website assets
- Images, video, audio, and downloads
- Globally distributed users
- Popular public API reads with safe cache semantics
- Traffic requiring DDoS and web-edge protection
- Large software or document distribution

Limited benefit or additional caution:

- Internal systems with users near the origin
- Highly personalized responses
- Strictly fresh data that cannot be cached
- Low-traffic applications where complexity outweighs benefit
- Write-heavy APIs, though edge security can still help

## 28. Design Guidelines

- Use versioned immutable URLs for static assets.
- Design cache keys explicitly and minimize unnecessary variation.
- Never share-cache personalized data without proven isolation.
- Let origins communicate intentional cache policy.
- Use origin shield or request coalescing for hot miss protection.
- Keep the origin healthy and overload-protected.
- Restrict direct origin access where practical.
- Encrypt edge-to-origin traffic.
- Test invalidation and rollback before emergencies.
- Monitor hit ratio, origin rate, latency, errors, and cost by content class.
- Separate static media delivery from application metadata.

## 29. Common Misconceptions

### "A CDN is only a cache"

It can also terminate TLS, protect against attacks, route requests, reuse connections, and accelerate dynamic traffic.

### "A CDN makes the origin unnecessary"

The origin remains authoritative and must serve misses, writes, and recovery traffic.

### "All GET responses are safe to cache"

GET responses may contain personalized or sensitive data. Cacheability depends on semantics and policy.

### "Invalidation is immediate everywhere"

Global invalidation takes time and can generate origin load. Versioned URLs are safer for routine releases.

### "High cache hit ratio proves optimal caching"

It may be inflated by many tiny objects while expensive large or dynamic requests miss. Segment metrics by route and bytes.

### "CDN automatically solves DDoS"

It increases distributed absorption and filtering capacity, but configuration, origin protection, rate limits, and incident plans are still required.

## 30. Interview-Ready Summary

A CDN routes users to distributed edge locations that cache or accelerate content from an origin. On a hit, the edge responds without the origin; on a miss, it fetches, stores according to cache policy, and returns the response. Cache keys, TTLs, versioned URLs, validation, origin shielding, and private-data isolation determine correctness and efficiency. CDNs reduce latency and origin load while adding staleness, invalidation, security, and operational trade-offs. They can also terminate TLS, absorb attacks, deliver media ranges, and accelerate uncacheable requests.

## 31. Popular Interview Questions

### 1. What is a CDN, and what problem does it solve?

Expected answer: A geographically distributed edge network that serves content near users, reducing latency, repeated origin work, bandwidth, and exposure to traffic spikes.

### 2. Explain a CDN cache hit and cache miss.

Expected answer: On a hit, a fresh edge copy is returned. On a miss, the edge fetches from the origin or upper cache, stores it according to policy, and returns it.

### 3. How does a user reach the nearest CDN edge?

Expected answer: Commonly through DNS-based mapping, anycast routing, or a combination. Selection reflects network topology and health, not only physical distance.

### 4. What is a CDN cache key?

Expected answer: The request attributes used to identify one cached variant, commonly host and path plus selected query, header, or cookie values.

### 5. What happens if the cache key is wrong?

Expected answer: Too broad can serve an incorrect or private variant to others; too narrow destroys hit ratio and increases origin traffic.

### 6. How do you update cached static files safely?

Expected answer: Publish a new content-hashed or versioned URL with long immutable caching, then update the short-lived referencing document.

### 7. Invalidation or versioned URLs?

Expected answer: Use versioned URLs for normal releases because they avoid stale replacement and purge storms. Use invalidation for exceptional removal or stable-URL requirements.

### 8. What is an origin shield?

Expected answer: An upper cache shared by many edges that coalesces misses and reduces duplicate origin fetches.

### 9. Can a CDN cache dynamic content?

Expected answer: Yes, if responses are safely shareable and keys and TTLs are correct. Personalized data needs strict isolation or bypass.

### 10. How does a CDN help if content is uncacheable?

Expected answer: Edge TLS termination, optimized origin connections, request routing, DDoS absorption, WAF rules, and connection reuse can still improve performance and security.

### 11. How do you prevent origin bypass?

Expected answer: Restrict origin ingress to trusted CDN paths, authenticate origin requests, use private connectivity where possible, and do not expose origin addresses unnecessarily.

### 12. What is cache poisoning?

Expected answer: Causing a shared cache to store an attacker-influenced response that is later served to others. Prevent with explicit keying, input normalization, and controlled cache policy.

### 13. How does a CDN behave during origin failure?

Expected answer: It can serve fresh cached content and optionally bounded stale content, but misses, writes, and uncached personalized requests may still fail.

### 14. Which CDN metrics matter?

Expected answer: Hit ratio by requests and bytes, origin request rate, edge/origin latency, errors, invalidations, evictions, stale serving, geographic distribution, and cost.

### 15. Design CDN delivery for video streaming.

Expected answer: Store segmented multi-bitrate media at an origin, serve versioned segments through edge caches, support range or segment requests, secure private access, and monitor startup latency, buffering, hit ratio, and origin load.
