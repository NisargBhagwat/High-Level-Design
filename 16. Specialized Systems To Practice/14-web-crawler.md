# Design a Distributed Web Crawler

This mock interview designs a polite, scalable crawler that discovers URLs, schedules per-host fetches, respects robots policy, retrieves and validates content, extracts links, deduplicates URLs/content, detects traps, stores snapshots, and decides when to recrawl. The difficult part is a durable distributed frontier with both global priority and per-origin politeness.

## 1. Interview Prompt

> Design a distributed web crawler for a search engine. It should crawl billions of web pages, discover links, respect website policies, and keep content reasonably fresh.

## 2. Clarifying Conversation

**Candidate:** Are we crawling the public web or a known set of sites? Do we need JavaScript rendering?

**Interviewer:** Public web. Start with HTTP-fetched HTML, then discuss selective rendering.

**Candidate:** Is the output only raw pages/links, or should I design the search index too?

**Interviewer:** Store fetched content and metadata; search indexing is a downstream consumer.

**Candidate:** What scale and freshness?

**Interviewer:** Maintain a corpus of 20 billion URLs and fetch one billion pages/day. News/home pages may recrawl in minutes; stable pages in weeks.

**Candidate:** Must we obey robots.txt and per-site rate limits?

**Interviewer:** Yes. Politeness and robots compliance are hard requirements.

**Candidate:** Can pages be duplicated or fetched more than once?

**Interviewer:** Duplicate network fetches should be limited, but at-least-once internal tasks are acceptable. Content deduplication is required.

## 3. Functional Requirements

- Seed crawler with known URLs/sitemaps.
- Normalize and deduplicate discovered URLs.
- Fetch and cache robots policy per origin.
- Schedule fetches by importance/freshness while respecting per-origin politeness.
- Resolve DNS, fetch HTTP safely, follow bounded redirects, and validate content.
- Parse supported pages and extract/canonicalize links/metadata.
- Detect exact/near-duplicate content.
- Store raw content, headers, fetch metadata, and link graph events.
- Estimate change rate and schedule recrawl.
- Handle failures, traps, spam, and selective JavaScript rendering.

Out of scope: final ranking/index serving, image/video understanding, and detailed anti-spam ML.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Politeness | Per-origin queue, next-allowed time, robots rules, bounded concurrency |
| Scale | Partition by origin/URL hash, compressed stores, asynchronous stages |
| Durability | Frontier/checkpoints survive worker and region failures |
| Freshness | Priority/recrawl model, conditional requests, event-time scheduling |
| Safety | Public URLs are untrusted; SSRF/parser/decompression isolation |
| Fairness | One giant site cannot consume all crawler capacity |
| Cost | Avoid duplicate bytes/rendering, use compression and lifecycle |
| Auditability | Fetch reason, policy version, status, timing, and scheduler decisions |

## 5. Scale Estimation

~~~text
1 billion pages/day
1,000,000,000 / 86,400 ~= 11,600 fetches/second average
assume 5x peak           ~= 58,000 fetches/second
~~~

If average HTTP response after compression is 500 KB:

~~~text
1 billion x 500 KB ~= 500 TB/day network/content ingest
~~~

Twenty billion URL records at 200 bytes logical metadata is about 4 TB before indexes, host state, replicas, and history. Raw snapshots dominate storage.

DNS QPS, robots fetches, redirects, retries, and extracted-link volume multiply work. One page with 1,000 links can generate enormous frontier candidates, so dedupe/admission occurs early.

## 6. URL and Origin Terminology

- **URL:** full resource address.
- **Origin:** scheme + host + effective port; useful politeness boundary.
- **Canonical URL:** normalized identity chosen by crawler/site signals.
- **Frontier:** durable set/queues of URLs eligible or scheduled to fetch.
- **Seen set:** records known URL identity/history.
- **Fetch record:** one attempt and result.
- **Content fingerprint:** exact or near-duplicate signature.
- **Recrawl time:** next scheduled fetch based on value/change/policy.

## 7. Core Entities

~~~text
UrlRecord(url_id/hash, canonical_url, origin_id, discovery_time,
          priority, state, last_fetch, next_fetch, content_fingerprint,
          redirect_target, failure_count, version)
Origin(origin_id, scheme/host/port, robots_version/expiry,
       next_allowed_at, crawl_delay, concurrency_limit,
       DNS/address policy, health/reputation)
FrontierItem(url_id, origin_id, priority_bucket, due_at,
             lease_owner, lease_expiry, attempt)
FetchRecord(fetch_id, url_id, request/response metadata,
            started/completed, result, bytes, checksum)
ContentSnapshot(content_id, url_id, storage_ref, headers,
                content_type, language, fingerprint, fetched_at)
LinkEdge(source_url_id, target_url_id, anchor/context, discovered_at)
~~~

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    SEED["Seeds/sitemaps/recrawl planner"] --> DISC["URL normalize/admission/dedupe"]
    DISC --> FRONT["Durable priority frontier"]
    FRONT --> POL["Per-origin politeness scheduler"]
    POL --> FETCH["Fetch workers"]
    FETCH --> DNS["DNS resolver/cache"]
    FETCH --> WEB["Public web"]
    FETCH --> RAW[("Raw content object storage")]
    FETCH --> PARSE["Sandboxed parsers"]
    PARSE --> DISC
    PARSE --> LINKS["Link graph stream/store"]
    PARSE --> DOC["Document metadata/index pipeline"]
    FETCH --> META[("URL/origin/fetch metadata")]
    META --> RE["Recrawl model"]
    RE --> FRONT
~~~

The frontier does not hand arbitrary URLs directly to stateless workers. Origin scheduling owns politeness and leases work.

## 9. URL Normalization

Possible normalization:

- Lowercase scheme/host and normalize international domain form.
- Remove default ports.
- Resolve relative links and dot segments.
- Remove fragments because not sent to server.
- Normalize percent encoding carefully.
- Sort/remove query parameters only with known rules, not universally.
- Enforce length/scheme/host/path limits.

Do not lowercase path or drop query parameters blindly; servers may treat them as distinct.

Store original discovered URL and canonical normalized key. Canonicalization algorithm is versioned because changes can merge/split identities.

## 10. URL Deduplication

At discovery:

1. Normalize URL.
2. Compute stable URL hash/ID.
3. Check local probabilistic filter for obvious known URLs.
4. Perform durable conditional create/update in seen store when necessary.
5. Merge discovery signals/priority without enqueueing duplicate active item.

A Bloom filter saves remote lookups but has false positives. If false positives would permanently skip pages, use it only as a hint followed by durable verification for valuable URLs, or accept a measured recall loss.

Hash collision must be resolved by comparing canonical URL or using sufficiently strong ID plus collision handling.

## 11. Frontier Requirements

The frontier must support:

- Billions of scheduled items
- Priority and due time
- Per-origin grouping
- Deduplicated active state
- Lease/ack/retry
- Pause/block an origin
- Recrawl rescheduling
- Checkpoint/recovery
- Fairness and backpressure

A single global priority queue cannot provide both scale and politeness. Use a two-level design.

## 12. Two-Level Scheduling

### Front queues

Priority/due buckets hold candidate URL IDs, partitioned durably.

### Back queues

Each back queue is associated with one/few origins and ordered by that origin's URL priority/due time. A heap/timing wheel tracks each origin's `next_allowed_at`.

Scheduler:

1. Select an eligible origin whose time has arrived and concurrency is below limit.
2. Lease next URL from its queue.
3. Advance origin next-allowed time.
4. Dispatch to worker.
5. On result, release concurrency and reschedule/retry.

This preserves high global utilization without sending an abusive burst to one server.

## 13. Politeness Policy

Per origin/site define:

- Maximum concurrent requests
- Minimum delay/token refill rate
- Crawl window if requested/contracted
- Backoff after `429`, `503`, timeouts
- Robots crawl rules and cache expiry
- User-agent identity/contact information
- Maximum bytes/pages per period

Honor `Retry-After` where applicable and use exponential backoff/jitter. Adapt lower rate when latency/error increases.

IP-hosting nuance: thousands of hosts may share one IP. Add per-IP/network safety limits without treating all shared hosts as one site forever.

## 14. Robots Exclusion

Before crawling an origin/path:

1. Fetch `/robots.txt` with crawler user agent policy.
2. Parse according to applicable standard semantics.
3. Cache rule group, fetch status, expiry, and version.
4. Evaluate URL path at scheduling/fetch time.
5. Refetch after cache expiry/meaningful status.

Robots is a crawling instruction, not authentication. Still obey it.

Handle timeout/`4xx`/`5xx` according to documented conservative policy and standard requirements. If policy cannot be determined, avoid aggressive crawling.

Robots changes may invalidate queued URLs; recheck rule version before fetch.

## 15. Sitemaps and Seeds

Sources:

- Curated domain seeds
- Links from fetched pages
- Robots-referenced XML sitemaps
- Submitted sitemaps/URLs
- Feeds/change notifications
- Prior corpus recrawl

Sitemap `lastmod` is a hint, not trusted truth. Apply origin quota, URL normalization, and dedupe.

Prioritize newly discovered high-quality domains/pages while reserving capacity for long-tail freshness and avoiding feedback loop where already popular pages receive all crawl budget.

## 16. Fetch Worker

Worker uses leased URL plus origin policy snapshot:

1. Recheck lease, robots, due time, redirect/failure state.
2. Resolve DNS through controlled resolver/cache.
3. Validate destination IP against SSRF/network policy.
4. Establish TLS/HTTP with deadlines, byte/decompression limits.
5. Send conditional headers if prior `ETag`/`Last-Modified` exists.
6. Stream response to bounded storage/parser path while computing checksum.
7. Record status, headers, timing, bytes, final URL.
8. Acknowledge/reschedule through durable metadata.

Workers are replaceable. A lost lease causes possible duplicate fetch, which result processing handles idempotently.

## 17. HTTP and Conditional Fetch

Use:

~~~http
If-None-Match: "previous-etag"
If-Modified-Since: ...
~~~

`304 Not Modified` saves bandwidth and parsing, while updating fetch freshness metadata.

Headers can be wrong/missing; content checksum detects true change.

Support compressed transfer but enforce decompressed-byte and compression-ratio limits to prevent bombs. Limit response body by content type/policy.

Follow only bounded redirects, deduplicate loops, and apply robots/SSRF/politeness to new origin. Permanent redirect updates canonical/recrawl hints carefully.

## 18. DNS Design

- Regional recursive resolver/cache with TTL and negative caching.
- Coalesce concurrent lookups for same host.
- Limit failures/retries and protect authoritative DNS.
- Re-resolve according to TTL; do not pin forever.
- Store resolved address only for connection attempt, not as URL identity.

DNS rebinding can switch from public to private IP. Validate every resolved/redirected address and connection against blocked private/link-local/metadata/control networks.

Huge origin counts make DNS cache memory and miss QPS a capacity dimension.

## 19. Parsing and Link Extraction

Parser runs in sandbox with CPU/memory/time/input limits.

For HTML:

- Detect encoding/content language.
- Extract title, metadata, text, canonical/hreflang/noindex/nofollow signals.
- Resolve links relative to final/base URL.
- Normalize/dedupe links within page.
- Apply link limits and discard unsupported schemes.
- Emit document and link events.

Parser failure does not lose raw content/fetch metadata. New parser version can replay retained snapshots.

Treat `rel=canonical` as a signal, not blindly trusted command; malicious sites can point elsewhere.

## 20. JavaScript Rendering

Headless rendering is expensive and risky.

Use selectively when:

- Static fetch has little content and site is important.
- Prior model/rules indicate rendering value.
- Budget and origin policy permit.

Rendering service is isolated with no internal network, strict time/CPU/memory/download limits, disabled dangerous capabilities, and reusable browser pools with cleanup.

Cache rendered result by URL/content/version and avoid rendering duplicate pages. Do not execute arbitrary web code in ordinary fetch workers.

## 21. Content Deduplication

### Exact duplicate

Hash normalized content bytes/text. Store one blob with references or mark duplicate canonical cluster.

### Near duplicate

Use shingles plus MinHash/SimHash-like fingerprint and locality-sensitive buckets to find candidates, then verify similarity.

Examples:

- Printer/mobile variants
- Tracking query parameters
- Mirrors/syndicated articles
- Calendar pages differing only dates/navigation

Dedup saves index/storage/crawl budget but incorrect merging harms recall. Retain URL-specific fetch/metadata even if content blob is shared.

## 22. Crawl Traps

Traps generate effectively infinite URLs:

- Calendar next/previous links
- Session IDs/tracking parameters
- Faceted search combinations
- Infinite pagination
- Random generated paths
- Redirect loops

Detection:

- Per-origin/path-pattern URL and depth budgets
- Query-parameter normalization rules learned/curated
- Repeated near-duplicate content ratio
- URL length/component entropy
- Low unique-content yield
- Graph cycle/pattern detection
- Maximum redirects/depth

Throttle/quarantine origin pattern rather than exhaust frontier/storage.

## 23. Recrawl Scheduling

Priority combines:

~~~text
page importance/quality
probability of change
cost/size/latency
time since fetch
business/freshness tier
failure/robots/backoff
content value and user demand
~~~

Estimate change interval from historical fetches. News/home pages recrawl quickly; stable PDFs rarely. `ETag`, `Last-Modified`, sitemap hints, feeds, and link activity help.

Objective can maximize freshness value per crawl byte/request under origin/global budgets. Avoid fixed interval for every URL.

## 24. Failure and Retry Classification

| Result | Typical action |
|---|---|
| `200` changed | Parse/store, schedule based on change model |
| `304` | Update last checked, perhaps lengthen interval |
| `301/308` | Record redirect/canonical hint, schedule target safely |
| `404/410` | Reduce/remove after confirmation policy |
| `429` | Honor retry guidance, reduce origin rate |
| `5xx`/timeout | Backoff/jitter with bounded retries |
| DNS NXDOMAIN | Negative cache and long retry/retire policy |
| Robots disallow | Remove/pause URL until policy changes |
| Parser error | Store raw; retry only with new parser/policy |

Do not retry permanent errors rapidly.

## 25. Partitioning and Ownership

Partition URL metadata/seen set by URL hash for distribution. Partition politeness/origin state by `origin_id` so one owner orders requests for an origin.

Challenge: frontier item URL hash owner differs from origin scheduler owner. Use routing/event handoff:

~~~text
discovery/seen owner -> accepted URL event -> origin frontier owner
~~~

Origin ownership uses leases/terms/fencing so failover does not double crawler rate for long. Exact no-duplicate fetch is less important than bounded politeness.

Large origin can be subdivided by path only if central origin-level rate budget remains enforced.

## 26. Multi-Region Crawling

- Assign each origin a home crawl region to avoid duplicate global crawling/politeness violations.
- Choose region based on locality, legal/residency, and network efficiency.
- Replicate frontier/metadata to DR; failover uses ownership term and conservative delay.
- Global seen/content stores deduplicate discoveries/results asynchronously.
- Some geographic content requires regional fetch, but identify separate variant and coordinate total origin budget.
- Store content in regional object storage and replicate/archive by policy.

Multiple regions independently crawling the same host at full rate is not polite active-active.

## 27. Backpressure and Resource Budgets

Bound every stage:

- Frontier active URLs per origin/pattern
- Fetch concurrency/bytes
- Parser CPU/memory queue
- Raw object write throughput
- Link extraction per page
- Render jobs
- Downstream index queue

When parse/index lags, fetch can continue to raw archive only within storage/backlog budget, or reduce crawl rate. Prioritize freshness/importance and avoid unbounded queue.

Recovery uses fresh and backfill lanes so old backlog does not starve current high-value pages.

## 28. Security and Legal/Safety Controls

- Fetch only allowed public schemes/ports; block private, loopback, link-local, cloud metadata, control-plane networks.
- Revalidate DNS/redirect targets to prevent SSRF/rebinding.
- Sandbox parsers/renderers and enforce decompression/size/time limits.
- Use identifiable user agent/contact and respect robots/politeness/legal blocks.
- Treat HTML, headers, TLS, certificates, scripts, archives as hostile.
- Never execute downloaded binaries on host.
- Protect internal seed/admin APIs from arbitrary privileged fetch.
- Encrypt content/metadata; restrict sensitive/removed pages and access logs.
- Honor takedown, privacy, copyright, and regional retention processes.
- Audit policy overrides and manual recrawl.

## 29. Observability

- Fetch QPS/bytes/latency/status by region and bounded origin class
- Frontier size, due age, priority distribution, dedupe rate
- Origin queue delay/concurrency/politeness violations (target zero)
- Robots fetch/parse/cache and disallow counts
- DNS latency/failure/cache hit
- Parse/render queue, CPU, timeout, extracted-link yield
- Exact/near duplicate ratio
- Trap signals and per-origin unique-content yield
- Content freshness/change interval and important-page stale age
- Raw storage/index lag/replay age
- SSRF/policy blocks and sandbox failures

Do not label metrics with raw full URL/host at unbounded cardinality; use logs/sampled top-K reports.

## 30. Reliability and Recovery

- Durable frontier URL/origin state with lease expiry.
- Fetch task/results idempotent by URL/version/fetch ID.
- Raw content object storage and checksums.
- Seen metadata snapshots/backups and event log.
- Rebuild parser/index/link graph from raw snapshots.
- Failover origin owner conservatively to preserve politeness.
- Reconciliation finds leased-stuck URLs, content without metadata, scheduled URLs missing frontier, and duplicate active items.
- Test DNS outage, origin slowness, parser exploit, trap flood, and region loss.

## 31. AWS Mapping Example

- SQS/MSK/Kinesis or purpose-built sharded queues for durable discovery/frontier events
- DynamoDB/Aurora for URL/origin/robots/fetch metadata and conditional ownership
- S3 for compressed raw content, manifests, and replay
- ECS/EKS/EC2 isolated fetch/parser/render worker fleets
- ElastiCache for DNS/robots/hot scheduler caches, never sole frontier truth
- EMR/Glue/Athena for dedupe/fingerprint/recrawl analysis
- OpenSearch or downstream index system for document indexing
- KMS/IAM/WAF/CloudWatch/OpenTelemetry for security/operations

Public fetch workers belong in tightly isolated networks with explicit egress controls.

## 32. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Fetch worker crashes | Lease expires; URL refetched, result deduped; origin concurrency recovers |
| Scheduler owner fails | Fenced lease transfer after conservative delay, no large double-rate burst |
| Robots changes while queued | Version/expiry rechecked before fetch; disallowed URL removed |
| DNS resolves private address | SSRF policy blocks every resolution/redirect attempt |
| Response is compression bomb | Stream/decompressed byte and ratio limit aborts sandboxed fetch |
| Parser crashes | Raw content remains; quarantine/replay with fixed parser |
| Link farm emits millions URLs | Per-page/origin/pattern admission and dedupe/trap limits |
| Index pipeline is down | Raw storage/backlog budget; reduce fetch or prioritize, later replay |
| One origin returns `429` | Origin-specific backoff/rate reduction; others continue |
| Crawl region fails | DR takes origin ownership with term/delay; frontier resumes |

## 33. Common Interview Mistakes

- One global FIFO/priority queue with no per-host scheduling
- Stateless workers choose arbitrary URLs and violate politeness
- Treating robots.txt as optional or as authentication
- Bloom filter false positive silently means URL can never crawl
- Lowercasing/removing all URL query/path data
- Following redirects/DNS into private infrastructure
- Unlimited body/decompression/parser/render resources
- Rendering JavaScript for every page
- Exact duplicate hash only, no traps/near duplicates
- Same recrawl interval for every page
- Multi-region active-active crawling same host at full rate
- Raw host/URL as metric label
- Designing search index but not durable frontier

## 34. Five-Minute Interview Answer

> Discovered URLs are normalized with a versioned conservative canonicalizer, checked through a probabilistic hint plus durable seen-set CAS, and routed to a two-level frontier. Global front queues express due time/priority; per-origin back queues and a next-allowed heap enforce robots, delay, concurrency, byte, and failure backoff. One fenced owner controls each origin, so distributed workers cannot accidentally hammer a site.
>
> A leased fetch worker rechecks policy, resolves DNS through controlled cache, blocks private/rebinding targets, follows bounded redirects, uses conditional HTTP, and streams under byte/decompression/deadline limits. It stores raw content/checksum and fetch metadata before sandboxed parsing. Parsers extract normalized links and metadata; exact/near fingerprints deduplicate content while URL-specific history remains. Trap budgets cap depth, parameter patterns, and low-unique-content origins.
>
> Recrawl priority combines page value, historical change probability, age, cost, hints, and failure policy. Raw snapshots permit parser/index replay. Origins have one home crawl region with conservative fenced failover; global seen/content dedupe converges asynchronously. I monitor frontier due age, origin politeness, robots/DNS, fetch bytes/status, parse/render backlog, duplicate/trap yield, important-page freshness, and security blocks.

## 35. Design Checklist

- Public web/render/index scope, scale, freshness, robots/politeness clarified
- Fetch QPS, bytes, URL/link amplification estimated
- Conservative versioned URL normalization and durable dedupe designed
- Two-level priority plus per-origin frontier explained
- Robots, delay, retries, DNS, redirects, conditional fetch covered
- Fetch/parser/render isolation and SSRF/decompression limits included
- Exact/near content dedupe and trap detection addressed
- Value/change/cost-based recrawl policy designed
- URL versus origin partitioning and fenced owner failover explained
- Multi-region origin home, backpressure, raw replay, observability included
- Security/legal/takedown and recovery handled

## 36. Popular Interview Questions

1. **How do you avoid crawling the same URL twice?**  
   Expected answer points: conservative normalization, strong hash plus canonical comparison, probabilistic local hint, durable conditional seen state; retries still possible/idempotent.
2. **How do you enforce politeness at scale?**  
   Expected answer points: one origin owner/back queue, next-allowed schedule, concurrency/rate/bytes, robots, `429` backoff; front/back frontier.
3. **Why not use one global priority queue?**  
   Expected answer points: cannot enforce per-origin timing/concurrency efficiently, hot lock/scale; two-level priority and host queues.
4. **How do you handle robots.txt?**  
   Expected answer points: fetch/cache/version per origin/user agent, parse standard rules, recheck before fetch, documented status/error policy; not authorization.
5. **How does URL normalization work?**  
   Expected answer points: safe scheme/host/default port/fragment/dot/encoding rules; paths/query may be case/semantic; version and original retained.
6. **Can a Bloom filter be the seen set?**  
   Expected answer points: false positives can lose recall; use hint plus durable verification or explicitly accept measured loss; no false negatives until capacity assumptions.
7. **How do you detect crawl traps?**  
   Expected answer points: origin/path/depth/parameter budgets, duplicate-content yield, URL entropy/patterns, pagination/calendar/redirect cycles, quarantine/throttle.
8. **How do you choose recrawl frequency?**  
   Expected answer points: page importance, historical change probability, staleness, cost, hints/conditional requests, failure/robots; optimize freshness value per budget.
9. **How do you prevent SSRF?**  
   Expected answer points: allowed schemes/ports, validate every DNS result/redirect/connection, block private/link-local/metadata, DNS rebinding defense, isolated egress.
10. **When should JavaScript be rendered?**  
    Expected answer points: selective high-value/static-empty pages, expensive budget, sandbox/limits/cache; not every page.
11. **How do you deduplicate content?**  
    Expected answer points: exact normalized hash, near-duplicate shingles/MinHash/SimHash candidate+verify, retain URL metadata, false-merge trade-off.
12. **What if a worker crashes mid-fetch?**  
    Expected answer points: lease expiry/retry, possible duplicate acceptable, idempotent fetch/content result, origin concurrency lease recovery.
13. **How do regions crawl without violating politeness?**  
    Expected answer points: origin home region/one owner, replicated frontier DR, term/fencing/conservative delay; variants coordinate total budget.
14. **How do you keep indexing failures from stopping crawl?**  
    Expected answer points: raw durable object archive and bus, finite backlog/backpressure, fresh/backfill lanes, replay parser/index, storage budget.
15. **What should be monitored?**  
    Expected answer points: frontier due age, politeness/robots, DNS/fetch bytes/status, parser/render, dedupe/trap yield, freshness, backlog and security blocks.
