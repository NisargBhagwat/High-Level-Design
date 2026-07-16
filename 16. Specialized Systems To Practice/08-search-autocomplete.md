# Design a Search Autocomplete System

This mock interview designs typeahead suggestions for a large search product. The important choices are client debouncing, extremely fast prefix lookup, precomputed top suggestions, hot-prefix replication, offline plus streaming index construction, Unicode/locale normalization, safe ranking, and privacy-aware query-log use.

## 1. Interview Prompt

> Design search autocomplete. As a user types, return up to ten relevant query suggestions in real time.

## 2. Clarifying Conversation

**Candidate:** Are suggestions historical search queries, catalog entities, or both?

**Interviewer:** Primarily popular query strings, with optional entity suggestions. Focus on query strings first.

**Candidate:** Should results be personalized, typo-tolerant, and localized?

**Interviewer:** Support locale and a small personalization boost. Exact-prefix matching is required; discuss typo tolerance as an extension.

**Candidate:** How fresh should trends be and what latency?

**Interviewer:** Normal popularity can update daily. Breaking trends should appear within one minute. Service p99 should be below 50 ms globally.

**Candidate:** What scale?

**Interviewer:** 100 million daily users, two billion autocomplete requests per day, and a corpus of 500 million candidate queries across locales.

**Candidate:** Must unsafe, private, or low-frequency queries be excluded?

**Interviewer:** Yes. Safety and privacy filtering are required before publication and at serving where emergency removal is needed.

## 3. Functional Requirements

- Return top `K` suggestions for a normalized prefix and locale.
- Rank by popularity, freshness, quality, safety, and optional personalization.
- Update stable popularity in batch and fast trends within one minute.
- Support entity suggestions as a separately typed source.
- Suppress unsafe, private, deleted, and low-confidence candidates.
- Provide deterministic cursor-free response for a small top set.
- Support emergency takedown quickly.

Out of scope initially: full search results, spell correction, semantic search, ads, and complete ranking-model training.

## 4. Non-Functional Requirements

| Requirement | Example target |
|---|---|
| Latency | Service p99 below 50 ms; user-perceived response below about 100 ms |
| Availability | Fall back to cached/base index; autocomplete may disappear without blocking search |
| Throughput | Hundreds of thousands of requests/second peak |
| Freshness | Base daily; trending delta under one minute |
| Relevance | Top suggestions useful, diverse, and safe |
| Privacy | Do not expose unique/private query strings |
| Global | Locale-aware regional/edge serving |

## 5. Scale Estimation

~~~text
2 billion requests/day
2,000,000,000 / 86,400 ~= 23,000 requests/second average
assume 10x peak          ~= 230,000 requests/second peak
~~~

If each response contains ten suggestions averaging 50 bytes plus metadata:

~~~text
about 1 KB/response x 2 billion ~= 2 TB/day response payload
~~~

The 500-million-query corpus may require tens of gigabytes for strings alone and much more with per-locale/ranking metadata. The serving index should contain only eligible retained candidates and precomputed top lists, not every raw query event.

## 6. User Request Amplification

Typing `system` can produce requests for:

~~~text
s, sy, sys, syst, syste, system
~~~

Client controls reduce load and improve UX:

- Wait for minimum prefix length, except explicit trending/zero-prefix UX.
- Debounce 50-150 ms.
- Cancel/ignore older in-flight requests.
- Cache recent prefixes in session.
- Reuse previous results while extending prefix when safe.
- Do not issue while composition input is incomplete.

Server must still handle clients that ignore these controls.

## 7. API Design

~~~http
GET /v1/autocomplete?q=syst&locale=en-IN&limit=10
Authorization: optional-user-context
~~~

~~~json
{
  "normalizedPrefix": "syst",
  "indexVersion": "base-2026-07-17T00:00Z+delta-881",
  "suggestions": [
    {"text": "system design", "type": "QUERY", "scoreClass": "TRENDING"},
    {"text": "system design interview", "type": "QUERY", "scoreClass": "POPULAR"}
  ]
}
~~~

Do not expose raw ranking scores if they reveal abuse/safety logic or create a stable external contract.

Request includes trusted locale/market and optionally a privacy-safe user personalization reference. Prefix length and response size are bounded.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> E["Edge/API layer"]
    E --> S["Autocomplete serving service"]
    S --> BI[("Immutable base prefix index")]
    S --> DI[("Streaming trend delta index")]
    S --> PC[("Hot prefix cache")]
    S --> P["Optional personalization"]
    Q["Search/query events"] --> ST["Stream trend processor"]
    ST --> SAFE["Privacy/safety filters"]
    SAFE --> DI
    Q --> DL["Data lake / batch aggregation"]
    DL --> BUILD["Index builder and validator"]
    BUILD --> BI
~~~

Serving never scans raw query logs. It merges a compact validated base index with a small recent delta and optional user-specific candidates.

## 9. Baseline Database Query

An initial implementation can use an indexed table:

~~~sql
SELECT suggestion, score
FROM suggestion
WHERE locale = :locale
  AND suggestion >= :prefix
  AND suggestion < :prefix_upper_bound
ORDER BY score DESC
LIMIT 10;
~~~

Problems at large corpus/QPS:

- Range scan still reads many candidates for short prefixes.
- Sorting top scores repeatedly is expensive.
- Leading-wildcard queries cannot use ordinary B-tree efficiently.
- Hot prefixes overload the same index pages.
- Frequent trend updates disturb read-optimized structures.

The next step precomputes top `K` at prefix nodes/blocks.

## 10. Prefix Index Options

### Trie

Each path represents characters; node stores top suggestions.

**Benefit:** lookup proportional to prefix length.  
**Cost:** pointer-heavy memory without compression; updates complex at scale.

### Compressed radix tree

Collapses single-child paths. Less memory than naive trie.

### Finite-state transducer (FST)

Compact immutable representation for strings and weights; excellent base index, harder incremental updates.

### Sorted strings plus prefix ranges

Simple disk/object representation with binary search and block top lists. Can be efficient with memory mapping and compression.

Interview answer can choose compressed trie/FST for serving and a separate mutable delta. Explain behavior rather than insisting on one library.

## 11. Precomputed Top K

For every useful prefix, store a bounded candidate list:

~~~text
"syst" -> [system design, system requirements, system architecture, ...]
~~~

Lookup becomes:

~~~text
normalize prefix -> traverse/index lookup -> return/merge top list
~~~

Building every prefix for every long query can multiply storage. Controls:

- Limit maximum indexed prefix length.
- Store lists only for nodes with enough traffic/candidates.
- Use compressed shared string dictionary and suggestion IDs.
- Keep more than display `K` for filtering/personalization/diversity.
- Build locale-specific indexes.

If display `K=10`, storing top 50 may allow safety removals and reranking without missing results.

## 12. Ranking Model

Illustrative score:

~~~text
score = w1 * log(popularity)
      + w2 * freshness_decay
      + w3 * click_success/quality
      + w4 * locale_relevance
      + w5 * user_affinity
      - safety/duplicate penalties
~~~

Raw frequency alone is poor:

- Bots can manipulate it.
- Old queries dominate forever.
- Offensive or private strings can surface.
- Near-duplicate suggestions reduce usefulness.

Use event-time windows, decay, unique-user confidence, bot filtering, quality outcomes, and minimum anonymity thresholds.

## 13. Batch Index Build

Daily pipeline:

1. Read retained search/impression/click events.
2. Normalize query by locale/version.
3. Filter bots, private/rare strings, policy violations.
4. Aggregate popularity/quality over several windows.
5. Join approved entities and safety labels.
6. Generate top candidates for prefixes.
7. Compress into immutable shard files/index.
8. Validate quality, safety, size, lookup latency, and checksums.
9. Publish new version to a canary fleet.
10. Atomically switch index pointer and retain previous version for rollback.

Never update a live memory index partially during build.

## 14. Streaming Trend Delta

Batch-only misses breaking events. Stream processor maintains recent counts such as 1, 5, and 30 minutes.

Controls:

- Unique-user/bot-weighted counts
- Minimum threshold before publication
- Exponential decay/expiry
- Safety moderation before serving
- Per-prefix top bounded heap/list
- Version and event-time watermark

Serving merges base and delta by candidate ID/text, recalculates bounded combined score, filters, diversifies, and returns top `K`.

Delta remains small and mutable. Periodic base rebuild absorbs stable trends and old delta expires.

## 15. Index Partitioning

Naively partitioning by first character is skewed: `s` may be far hotter than `q`, and empty/one-character prefixes are huge.

Options:

- Partition by locale plus adaptive prefix ranges.
- Split hot prefix subtree deeper: `s-a...`, `s-b...`.
- Replicate read-only hot shards widely.
- Route using a versioned prefix-to-shard map.
- Keep top one/two-character results in every serving node/cache.

Immutable base shards can be copied to many replicas. Mutable delta ownership uses partitioning and replication/checkpointing.

## 16. Hot Prefixes

Prefixes such as empty string, `a`, or current-event initials receive disproportionate traffic.

Mitigations:

- Browser/session/edge caching with short TTL and locale key
- Replicate tiny top-prefix tables in every process
- Request coalescing on refresh
- Precompute and push hot results
- Rate-limit abusive clients
- Separate zero-prefix trending endpoint/cache

Hash sharding by full prefix sends one hot prefix to one shard. Read replication and caching, not ordinary hashing alone, solve this hot-key problem.

## 17. Caching

Cache key dimensions:

~~~text
index_version + normalized_prefix + locale + market + safe_experiment_bucket
~~~

Do not include user ID for the shared base result. Retrieve shared top candidates, then apply small personalization locally/service-side.

TTL:

- Base results can live until index version changes.
- Trend-merged results use seconds/minutes.
- Emergency blocklist version can invalidate/filter independently.

Edge cache helps common nonpersonalized prefixes. Personalized response should not be publicly cached.

## 18. Personalization

Personalization sources:

- User's recent searches (often stored/client-encrypted/local according to privacy policy)
- Followed entities/interests
- Locale/device/context

Approach:

1. Fetch 30-50 global/locale candidates.
2. Add a small set of eligible personal recent/entity candidates.
3. Re-rank within strict deadline.
4. Apply safety/privacy filters and diversity.

Fallback to shared suggestions if personal store is unavailable. Autocomplete latency should not wait on a broad profile graph.

Never surface another user's rare query through personalization or shared cache mistakes.

## 19. Unicode and Normalization

Normalization is versioned and locale-aware:

- Unicode normalization form
- Case folding
- Whitespace collapse
- Diacritics policy
- Script/language detection
- Punctuation rules
- Transliteration only when product intends it

Store display form separately from normalized lookup key. Do not apply English lowercasing rules blindly to every language.

Client sends raw prefix; server derives canonical key. Index build and serving must use the same normalization version.

## 20. Typo Tolerance Extension

For prefix with no/gap-poor results:

- Keyboard-aware edit candidates
- Levenshtein automaton over dictionary/FST
- Phonetic/transliteration candidates
- Learned correction model

Run only after exact prefix or in parallel under a small budget. Candidate explosion is bounded by prefix length, edit distance, language, and top dictionary terms.

Clearly label correction versus completion. Do not spend the 50 ms budget doing unrestricted fuzzy scan.

## 21. Entity Suggestions

Typed result:

~~~json
{
  "text": "System Design",
  "type": "TOPIC",
  "entityId": "topic-42",
  "subtitle": "Software engineering",
  "imageUrl": "https://cdn.example/..."
}
~~~

Entity source has authoritative catalog state and aliases. Build its own prefix candidates and merge using source quotas/diversity.

Emergency entity removal is checked by blocklist/version at serving, while index rebuild removes it fully later.

## 22. Safety and Privacy Pipeline

Before a query becomes eligible:

- Minimum unique-user/anonymity threshold
- Bot/spam manipulation detection
- Personal-data/secret pattern detection
- Offensive/self-harm/illegal policy classification
- Region/age policy
- Human review/escalation for high-risk trends
- Source/quality confidence

Rare raw queries must not appear simply because one person typed them. Query logs can contain names, health concerns, addresses, tokens, and passwords pasted accidentally.

Retain raw data minimally, restrict access, redact where possible, and apply deletion policy. Emergency denylist filters at serving with fast propagation.

## 23. Abuse Resistance

Attack: send many automated searches to make a phrase trend.

Controls:

- Rate-limit identities/devices/IP networks
- Weight unique established users, not raw events
- Detect coordinated/burst patterns
- Require dwell/click/search-result success signals
- Delay publication until confidence threshold
- Cap one actor's contribution
- Compare against historical baseline
- Manual review/kill switch for dangerous trends

Trend freshness and abuse resistance trade off. One-minute publication needs a conservative safety gate.

## 24. Consistency and Freshness

| Data | Consistency |
|---|---|
| Base index version | Immutable and atomically switched per serving fleet |
| Trend delta | Eventual within one-minute objective |
| Personal history | Read-your-own-history target; fallback allowed |
| Emergency takedown | Fast denylist/version propagation |
| Popularity score | Approximate/eventual |
| Entity existence | Current enough to avoid deleted entities; serving filter |

Different regions may briefly serve different safe index versions. Include version in telemetry to diagnose result differences.

## 25. Multi-Region Serving

- Build one validated global base plus locale/market shards.
- Distribute immutable index files to every region/edge serving fleet.
- Each instance memory-maps/loads version and reports readiness only after checksum/warmup.
- Regional trend streams aggregate locally, then global/market trends merge according to policy.
- Global emergency blocklist has high-priority propagation.
- DNS/global routing sends users to nearest healthy region.

No cross-region request is needed for ordinary lookup. This is essential for 50 ms p99.

## 26. Index Deployment and Rollback

1. Builder writes immutable version and manifest/checksums.
2. Load in shadow/canary instances.
3. Validate memory, lookup latency, result quality, safety regression, and coverage.
4. Warm hot prefixes.
5. Shift small traffic cohort.
6. Compare technical and product guardrails.
7. Roll out regionally.
8. Keep previous version loaded/available for fast pointer rollback.

Never delete the prior version before rollback and stale-node windows end.

## 27. Failure and Degradation

Fallback order:

1. Full base + delta + personalization.
2. Base + delta.
3. Base only.
4. Hot-prefix cache/previous index version.
5. Return no suggestions while normal search still works.

Autocomplete is not worth making search submission unavailable. Client can submit typed query independently.

If safety service is unavailable, serve already-approved immutable base and conservative denylist, not unreviewed fresh trends.

## 28. Observability and Quality Metrics

Technical:

- p50/p95/p99 by region/prefix length/locale
- Request rate, cancellation/stale response rate
- Cache hit and hot-prefix concentration
- Index memory/load time/version distribution
- Delta freshness/watermark and merge latency
- Empty/error/fallback rate
- Build duration/failure and rollout regression

Quality/safety:

- Suggestion impression, click/accept, search success
- Mean reciprocal rank or normalized ranking metrics offline
- Coverage and diversity
- Trend time-to-appear
- Unsafe/private suggestion incident rate
- Manipulation detection and emergency removal time

Run offline replay and online experiments with safety/latency guardrails.

## 29. Reliability and Recovery

- Immutable base index stored durably and replicated.
- Previous validated versions retained.
- Build inputs/raw aggregates retained according to privacy policy for reproducibility.
- Delta stream checkpointed/replayable; loss falls back to base.
- Serving instances stateless apart from loaded index/cache.
- Bad index rollout can be stopped/rolled back independently by region.
- Test corrupted shard, memory pressure, hot prefix, trend flood, and regional loss.

## 30. AWS Mapping Example

- API Gateway/ALB and stateless low-latency serving on EC2/ECS/EKS/Lambda where latency economics fit
- S3 for immutable versioned index shards and batch data
- CloudFront for cacheable nonpersonalized prefix responses/index distribution where suitable
- Kinesis/MSK for search/trend events
- EMR/Glue/Athena or other batch engines for aggregation/build
- DynamoDB/ElastiCache for mutable trend top lists, policy metadata, hot cache
- OpenSearch completion suggesters as one managed implementation option, after testing memory/update/latency needs
- CloudWatch/OpenTelemetry for signals

The architecture remains base immutable index plus bounded mutable delta, regardless of product choice.

## 31. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Client types faster than responses | Cancel/sequence requests; ignore stale prefix response |
| Hot prefix overloads one shard | Local/edge cache and replicated top-prefix data; not one hash owner |
| Daily index build fails | Continue serving previous validated version |
| New index is unsafe/bad | Canary guardrail and immediate pointer rollback |
| Trend processor lags | Base results continue; expose delta freshness metric |
| Personalization store times out | Shared locale suggestions within deadline |
| Safety service is down | Approved base and denylist only; withhold unreviewed delta |
| One region loses index shard | Instance not ready/reroute or load previous complete version |
| Abuse campaign inflates phrase | unique-user/risk weighting, threshold, delay/review, kill switch |

## 32. Common Interview Mistakes

- Querying raw logs or full database on every keystroke
- Ignoring client debounce/cancellation
- Naive trie with one pointer object per character and no memory estimate
- Storing only top 10, leaving no room for filtering/rerank
- Hash-sharding hot one-character prefixes without replication/cache
- Rebuilding live index in place
- Raw frequency ranking with no decay/abuse/privacy threshold
- Sharing personalized cache across users
- English-only normalization assumptions
- Fuzzy searching entire corpus under 50 ms
- Making autocomplete failure block search
- Measuring clicks without safety/quality guardrails

## 33. Five-Minute Interview Answer

> Clients debounce, require a minimum prefix, cancel stale requests, and cache session results. The service normalizes the prefix with a versioned locale-aware function, then reads a precomputed top-candidate list from an in-memory compressed trie/FST or sorted prefix index. It merges a small streaming trend delta and optional user candidates, applies safety/diversity, and returns ten suggestions under 50 ms.
>
> A daily batch pipeline aggregates privacy-filtered, bot-filtered query and quality events, calculates decayed popularity, builds immutable locale shards with more than display K candidates per useful prefix, validates them, and atomically rolls out by version with rollback. A streaming pipeline maintains bounded one/five/thirty-minute trend top lists with thresholds and safety review; old deltas expire.
>
> Prefix shards use adaptive ranges, but hot empty/one-character results are replicated in every serving node and cached at edge. All regions load complete immutable versions, so lookup is local. Personalized output is never shared-cached. Failures fall back from personalization to delta to base to no suggestions without blocking normal search. I monitor tail latency, hot/cache behavior, index versions, delta freshness, empty/fallback rates, acceptance/search success, manipulation, and emergency takedown time.

## 34. Design Checklist

- Query/entity, personalization, locale, typo, trend, and safety scope clarified
- Request QPS and keystroke amplification estimated
- Client debounce/cancel/cache behavior included
- Prefix index and precomputed top K explained
- Base batch build separated from streaming trend delta
- Ranking includes decay, quality, safety, and abuse controls
- Index partitioning and hot prefix replication addressed
- Cache keys separate shared and personalized output
- Unicode normalization versioned and consistent
- Safety/privacy thresholds and emergency takedown included
- Atomic index rollout, rollback, and degradation designed
- Global local serving, observability, and quality metrics covered

## 35. Popular Interview Questions

1. **Which data structure would you use?**  
   Expected answer points: compressed trie/radix/FST or sorted prefix blocks; precomputed top lists; memory/update/build trade-offs rather than naive trie claim.
2. **How do you meet 50 ms latency?**  
   Expected answer points: client debounce, local in-memory index, precomputed K, hot cache, bounded delta/personalization, no remote scatter/raw scan.
3. **How is the index built?**  
   Expected answer points: aggregate/filter/rank, generate prefix top candidates, immutable shard, validate/canary/warm, atomic version switch/rollback.
4. **How do trends appear within one minute?**  
   Expected answer points: stream event-time window/decay, bot/unique-user/safety thresholds, bounded delta top lists, merge with base, expiry.
5. **How do you handle hot prefixes?**  
   Expected answer points: process/edge cache, replicate tiny prefix tables, coalescing/prewarm, adaptive shard; hashing one key is insufficient.
6. **How do you partition a trie/index?**  
   Expected answer points: locale plus adaptive prefix ranges, deeper split hot subtrees, routing map/version, replicated shallow nodes.
7. **Why store more than ten candidates per prefix?**  
   Expected answer points: safety removal, personalization, diversity, dedupe, unavailable entities; then select display ten.
8. **How do you personalize without hurting cache?**  
   Expected answer points: shared global top candidate cache then small user rerank/additions; user output private/not edge-shared; timeout fallback.
9. **How do you protect query privacy?**  
   Expected answer points: anonymity/unique-user threshold, PII/secret filter, minimal retention/access, no rare query publication, deletion policy.
10. **How do you prevent trend manipulation?**  
    Expected answer points: identity/risk/unique-user weighting, cap actor, quality signal, historical anomaly, publication delay/review/kill switch.
11. **How do languages affect design?**  
    Expected answer points: locale-specific normalization/case/script/diacritics, display vs key, version parity build/serve, separate models/shards.
12. **How would typo tolerance work?**  
    Expected answer points: bounded edit/keyboard/automaton candidates after exact prefix, dictionary top terms, strict budget; no unrestricted fuzzy scan.
13. **What if a new index is bad?**  
    Expected answer points: immutable versions, offline checks, canary quality/safety/latency, atomic pointer, retain/warm previous rollback.
14. **How does the system degrade?**  
    Expected answer points: personal to base+delta to base/previous/hot cache to no suggestions; search submission remains available.
15. **What metrics matter?**  
    Expected answer points: p99, cache/hot/version/freshness/fallback, acceptance/search success, coverage/diversity, unsafe/private incident and takedown time.
