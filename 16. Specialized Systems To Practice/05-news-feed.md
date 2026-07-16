# Design a Personalized News Feed

This mock interview designs a social home feed similar to Facebook, Instagram, LinkedIn, or X. The difficult parts are generating candidates from a large follow graph, handling celebrity fanout, ranking under a strict latency budget, stable pagination, privacy/deletion propagation, and graceful degradation when personalization systems fail.

## 1. Interview Prompt

> Design a personalized news feed. Users create posts, follow other users, and open a ranked feed containing recent eligible posts.

## 2. Clarifying Conversation

**Candidate:** Is the feed purely reverse chronological or personalized by ranking?

**Interviewer:** It is ranked, but a chronological fallback is acceptable.

**Candidate:** What content and relationships are in scope?

**Interviewer:** Text and media posts, follow/unfollow, likes, and hide/report. Assume one-way follows. Ads and stories are out of scope.

**Candidate:** How fresh must new posts and follow/privacy changes be?

**Interviewer:** Ordinary posts should usually appear within five seconds. Blocking/private-content removal should propagate much faster and be checked on reads.

**Candidate:** What scale?

**Interviewer:** 200 million daily active users, 50 million posts per day, 10 billion feed page requests per day, and some accounts have over 100 million followers.

**Candidate:** How many items per page and how far back?

**Interviewer:** Twenty items per page, mainly from the last seven days.

## 3. Functional Requirements

- Create text/media posts.
- Follow and unfollow users.
- Generate a ranked personalized home feed.
- Cursor-paginate without excessive duplicates or gaps.
- Like, hide, and report posts.
- Enforce audience, block, deletion, and moderation rules.
- Update feed candidates when posts/follows change.
- Support celebrity accounts without massive synchronous write latency.

Out of scope initially: ads auction, stories, comments, direct messages, full creator analytics, and model-training internals.

## 4. Non-Functional Requirements

| Requirement | Example target |
|---|---|
| Feed latency | p99 below 300 ms for first page |
| Post creation | p99 below 300 ms, fanout asynchronous |
| Freshness | Ordinary post visible to most eligible followers within 5 seconds |
| Availability | Feed degrades to cached/chronological candidates |
| Consistency | Stronger for privacy/block/delete than ranking freshness |
| Scale | Read-heavy with highly skewed fanout and read traffic |
| Quality | Ranking relevance, diversity, freshness, and safety measurable |

## 5. Scale Estimation

~~~text
50 million posts/day
50,000,000 / 86,400 ~= 580 posts/second average
assume 10x peak           ~= 5,800 posts/second peak

10 billion feed requests/day
10,000,000,000 / 86,400 ~= 116,000 requests/second average
assume 5x peak           ~= 580,000 requests/second peak
~~~

Twenty items per page means over 200 billion feed item impressions/day before retries/prefetch.

Naive fanout amplification:

~~~text
50 million posts/day x average 200 followers
= 10 billion candidate writes/day
~~~

The average hides celebrity skew: one post to 100 million followers is itself 100 million writes. This forces a hybrid architecture.

## 6. Core Entities

~~~text
User(user_id, account_state, privacy_version)
Follow(follower_id, followee_id, state, created_at, version)
Post(post_id, author_id, created_at, audience, body_ref,
     media_refs, state, moderation_version)
FeedCandidate(user_id, candidate_id, post_id, source,
              generated_at, preliminary_score, reason)
Engagement(user_id, post_id, action, occurred_at)
FeedSession(session_id, user_id, ranker_version, watermark, expires_at)
~~~

Posts and follow relationships are authoritative. Feed candidates, scores, counts, and caches are derived and rebuildable.

## 7. API Design

### Create post

~~~http
POST /v1/posts
Idempotency-Key: device7-post91

{
  "text": "System design notes",
  "mediaIds": ["media-42"],
  "audience": "FOLLOWERS"
}
~~~

### Read feed

~~~http
GET /v1/feed?cursor=eyJzZXNzaW9u...&limit=20
~~~

~~~json
{
  "items": [
    {"postId": "p-91", "authorId": "u-8", "rankReason": "FOLLOWING"}
  ],
  "nextCursor": "eyJzZXNzaW9u...",
  "generatedAt": "2026-07-17T10:00:00Z"
}
~~~

Cursor is opaque and signed. It may encode/session-reference a ranking snapshot, last score/tie-breaker, watermark, and expiry. It must not trust user-provided score values.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> API["Feed and post APIs"]
    API --> PDB[("Post store")]
    API --> GDB[("Follow graph store")]
    API --> EV["Post/follow event stream"]
    EV --> FW["Fanout workers"]
    FW --> IN[("Per-user feed inbox / candidate store")]
    API --> CG["Candidate generator"]
    CG --> IN
    CG --> PDB
    CG --> CELEB["Celebrity recent-post index"]
    CG --> R["Ranking service"]
    R --> FS["Feature stores"]
    R --> HYD["Post/profile hydration"]
    HYD --> API
~~~

The feed request is candidate generation, filtering, scoring, selection, and hydration. These stages should have separate deadlines and fallbacks.

## 9. Baseline Design and Its Limit

Simple reverse-chronological query:

~~~text
get followees
query recent posts for each followee
merge by created_at
~~~

This is understandable for small follow sets. At scale it becomes scatter-gather across many authors/partitions on every feed request, with poor tail latency and repeated work.

Precomputing a per-user inbox moves work to post time and makes reads predictable. That creates write amplification and celebrity hot fanout. The production answer is usually hybrid.

## 10. Post Creation Flow

1. Authenticate author and validate content/audience.
2. Commit post metadata/body reference and idempotency outcome.
3. Write outbox/post-created event atomically with post state.
4. Return accepted post after durable commit.
5. Asynchronously scan/moderate media/content according to policy.
6. Fanout system distributes candidate to eligible ordinary followers.
7. Celebrity index stores recent post once for pull-time merge.
8. Search/profile/notification/analytics consumers process independently.

Never synchronously write millions of follower inboxes before acknowledging a celebrity post.

## 11. Fanout-on-Write

On post creation, append candidate to each follower's feed inbox.

### Benefits

- Feed reads are one bounded candidate lookup.
- Stable low read latency.
- Ranking can start from a personalized precomputed set.

### Costs

- Write amplification proportional to follower count.
- Wasted candidates for inactive users.
- Delete/privacy changes must remove or filter many copies.
- Celebrity post creates a fanout storm.

Use for ordinary authors and active followers, with asynchronous workers and per-author/tenant backpressure.

## 12. Fanout-on-Read

Store author posts once and merge followed authors at feed read time.

### Benefits

- Cheap post creation regardless of followers.
- No per-follower candidate storage for inactive users.
- Changes become visible from source more directly.

### Costs

- Expensive scatter/merge for users following many authors.
- Higher and variable tail latency.
- Repeated candidate work across requests.

Use for celebrity/high-fanout authors and perhaps low-activity readers.

## 13. Hybrid Fanout

Classify authors dynamically:

~~~text
ordinary author -> push post ID to active follower inboxes
celebrity author -> store in recent-author index; merge on read
~~~

**Trade-off:** hybrid fanout avoids the worst celebrity write storm while keeping ordinary reads bounded, but the read path must merge two candidate sources, deduplicate them, preserve pagination, and tolerate author-classification changes.

Threshold depends on:

- Follower count
- Posting rate
- Follower activity distribution
- Allowed fanout completion time
- Candidate storage cost
- Read latency budget

Do not hard-code one follower number as universally correct. Measure fanout work per post and periodically reclassify.

When author changes class, duplicate candidates can appear from both paths. Deduplicate by `post_id` during candidate merge.

## 14. Fanout Worker Design

1. Consume committed `PostCreated` event.
2. Snapshot/page followers at a graph version/watermark.
3. Split follower ranges into tasks.
4. Write candidate idempotently to user inbox partitions.
5. Check post state/privacy version before or during batches.
6. Checkpoint progress and expose completion/lag.
7. Stop/cancel remaining work after deletion or critical moderation.

Tasks use deterministic IDs such as `(post_id, follower_range)`. Worker retries must not create unbounded duplicates.

Backlog recovery is rate-limited so fanout does not overload inbox storage.

## 15. Candidate Generation

Candidate sources may include:

- Precomputed followed-author inbox
- Pull-time celebrity recent posts
- Communities/groups
- Recommended posts
- Resurfaced high-quality posts
- Policy-required content

Each source has a budget and returns more candidates than the final page. The generator deduplicates, applies cheap eligibility filters, and sends a bounded set to ranking.

Example:

~~~text
800 inbox candidates
100 celebrity candidates
100 recommendations
-> filter/dedupe to 500
-> score
-> diversify/select 20
~~~

Candidate recall and ranking precision are separate quality concerns.

## 16. Ranking Pipeline

### Stage 1: Cheap filtering

- Deleted/hidden/reported
- Block relationship
- Audience/membership
- Already seen or recently shown
- Region/age/legal restriction

### Stage 2: Feature retrieval

- User-author affinity
- Post age/type
- Predicted engagement
- Author/content quality
- Negative feedback
- Device/network context

### Stage 3: Scoring

Model or weighted rule returns a comparable score. Record model/version and bounded explanation metadata.

### Stage 4: Re-ranking

- Diversity across authors/topics/media
- Freshness constraints
- Safety/integrity policy
- Frequency caps
- Avoid consecutive duplicates

Ranking timeout should fall back to cached scores or chronological ordering rather than fail the feed.

## 17. Online and Offline Feature Stores

- Offline store supports training and historical analysis.
- Online store serves recent low-latency features.
- Streaming processors update counters/embeddings/affinity.

Avoid training-serving skew:

- Shared feature definitions
- Event-time correctness and late-event policy
- Feature version in model deployment
- Freshness/default indicators
- Point-in-time joins for training to prevent future-data leakage

A missing feature should use a tested default and metric, not block every feed request.

## 18. Feed Inbox Storage

Access pattern:

~~~text
get recent candidate IDs for user, ordered by candidate time/pre-score
append/remove candidate idempotently
trim beyond retention/capacity
~~~

Partition by `user_id`; sort by time/sequence. Very active users may use time buckets. Keep only a bounded recent candidate window, not every post ever created.

Inbox entries contain small references and preliminary metadata. Hydrate current post/profile/media state later so deletions and updates do not require rewriting every field in every inbox.

## 19. Pagination Stability

Offset pagination fails when new posts insert ahead of the offset. Options:

### Score cursor

Cursor contains `(score, post_id)` tie-breaker plus model/version/watermark. New ranking can still reorder unseen items.

### Feed session snapshot

Generate/cache a bounded ranked list for a short session. Cursor references session and position.

**Benefit:** stable browsing.  
**Cost:** session storage and results can become stale.

### Seen-set hybrid

Cursor plus server-side/client-provided compact seen IDs prevents duplicates while allowing fresh insertions.

For the first several pages, a short-lived feed session is defensible. Always recheck deletion/privacy at hydration.

## 20. Hydration and N+1 Avoidance

After selecting post IDs, batch-fetch:

- Post records
- Author profile summaries
- Media metadata/URLs
- Viewer-specific like/follow state
- Aggregate counts

Use multi-get/batched services and caches. Avoid one network call per item.

Derived counts can be approximate. Post visibility and block checks need authoritative/current-enough policy data. Drop an item that becomes ineligible and optionally backfill from remaining candidates.

## 21. Caching

Useful caches:

- Recent post by ID
- Author profile summary
- Follow/block membership with version/short TTL
- Celebrity recent-post list
- Short-lived ranked feed session
- Public media through CDN

Avoid long caching of private eligibility decisions. Cache keys include viewer/tenant/locale/model version where output differs. A shared cache must not leak one user's personalized feed to another.

Use request coalescing and TTL jitter for hot profiles/posts.

## 22. Likes and Counts

Like command is idempotent on `(user_id, post_id)`:

~~~text
LIKE when already liked   -> same logical state
UNLIKE when already unliked -> same logical state
~~~

Authoritative relationship stores exact state. Display count can be asynchronously aggregated and temporarily approximate.

One viral post creates a hot counter. Shard increments by time/salt and aggregate, or use stream processing. Do not update one relational row synchronously for every like at massive scale.

## 23. Follow and Unfollow

Maintain both access patterns if required:

~~~text
following by follower_id
followers by followee_id
~~~

These may be two indexes/materializations updated in one database transaction or through reliable change propagation with reconciliation.

On follow:

- New future posts become eligible.
- Optionally backfill a small recent set.

On unfollow/block:

- Prevent future fanout.
- Read-time filter existing candidates immediately enough for policy.
- Asynchronously clean inbox copies.

Read-time authorization is the safety net; cleanup is an optimization.

## 24. Delete, Privacy, and Moderation

Post deletion/takedown flow:

1. Authoritative post state changes with version.
2. High-priority invalidation event publishes through outbox.
3. Feed hydration filters it immediately from current source/cache version.
4. CDN/media access is revoked/purged where required.
5. Inbox/search/recommendation copies are removed asynchronously.
6. Compliance retention follows policy.

Audience change from public to private must not wait for complete fanout cleanup. Enforce current eligibility at read/hydration or through a low-latency policy cache with bounded invalidation.

## 25. Freshness and Consistency

| Concern | Contract |
|---|---|
| New post visibility | Usually within 5 seconds, not atomic for all followers |
| Feed ordering | Ranked, intentionally not chronological consistency |
| Like display count | Eventual/approximate |
| User's own like state | Read-your-write |
| Block/private/delete | Strong/current read-time enforcement target |
| Ranking features | Bounded staleness with defaults |

Feed systems combine several consistency models. State each by business consequence.

## 26. Hot Keys and Celebrity Skew

Hot objects include:

- Celebrity follower list during fanout
- Celebrity recent-post index
- Viral post/profile cache key
- Like/comment counters
- Trending feature keys

Mitigations:

- Pull model for high-fanout authors
- Replicated/salted read caches for immutable summaries
- Time/salt-sharded counters
- Page and cache follower graph partitions
- Request coalescing and CDN media delivery
- Per-author fanout quotas and backpressure
- Separate critical privacy invalidation from bulk candidate work

## 27. Multi-Region Design

- Route users to nearest region for feed reads.
- Assign posts and graph mutations an authoritative home or globally coordinated store.
- Replicate post/graph events to regional candidate and cache systems.
- Generate/rank feeds regionally using local features and globally replicated facts.
- Carry source versions; privacy/delete events use high-priority propagation and authoritative fallback.
- Use globally unique IDs without central sequence.

Active-active derived feeds are acceptable because they can differ. Conflicting authoritative follow/block/post state needs deterministic ownership or conflict semantics.

## 28. Backpressure and Degradation

When fanout/ranking/features are unhealthy:

1. Stop or reduce recommendation sources.
2. Use precomputed inbox plus simple chronological score.
3. Use cached feed session.
4. Reduce candidate count and expensive hydration.
5. Pause fanout to inactive users.
6. Preserve privacy/deletion filtering.

Freshness can degrade; authorization must not.

Queue age and predicted time-to-fanout completion matter more than raw queue length.

## 29. Security and Privacy

- Authenticate post/feed actions and enforce viewer-specific authorization.
- Protect against IDOR on posts/media/feed sessions.
- Use signed short-lived media URLs and object authorization.
- Rate-limit posting, following, engagement, scraping, and report abuse.
- Detect spam/coordinated behavior through separate risk systems.
- Minimize exposure of ranking features and private graph data.
- Avoid logging feed content and sensitive model inputs unnecessarily.
- Audit moderation and administrative actions.
- Implement retention/deletion across posts, media, inboxes, search, feature stores, and training data policy.
- Prevent cache key mistakes from leaking personalized data.

## 30. Observability and SLOs

Technical signals:

- Feed API p50/p95/p99 and availability
- Candidate count/latency by source
- Ranking and feature-store latency/default rate
- Hydration batch latency and dropped-ineligible items
- Fanout event age/completion and worker errors
- Inbox storage hot partitions/throttling
- Cache hit ratio and stampede
- Privacy/delete invalidation age

Product/quality signals:

- Time to first meaningful item
- Duplicate and empty-feed rate
- Post freshness distribution
- Diversity and creator coverage
- Engagement balanced with hide/report/retention
- Ranking model/version experiment guardrails

Do not optimize click-through alone; it can reward low-quality or unsafe content.

## 31. Reliability and Recovery

- Post and graph stores replicated/backed up.
- Outbox/event streams retained long enough to replay fanout.
- Feed inbox is derived and rebuildable from posts/graph/events.
- Ranker/feature outage has chronological/default fallback.
- Reconcile missing/duplicate inbox entries and fanout checkpoints.
- Test region loss, celebrity burst, viral counter, and privacy invalidation under backlog.

If inbox is lost, rebuild active users first and use fanout-on-read fallback during recovery.

## 32. AWS Mapping Example

- API Gateway/ALB and stateless services for post/feed APIs
- DynamoDB or sharded relational stores for posts, graph indexes, inboxes, and engagement state
- MSK/Kinesis for post, graph, engagement, and invalidation events
- ElastiCache for hot posts/profiles/feed sessions
- S3 and CloudFront for media
- SageMaker or custom model serving for ranking, with online/offline feature stores
- OpenSearch for search/discovery if included
- CloudWatch/OpenTelemetry for signals and tracing

Service choice follows access patterns, not the social-media label.

## 33. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Post committed, fanout event delayed | Author sees committed post; followers receive later; pull fallback may surface it |
| Fanout task retries | Deterministic/idempotent inbox insertion prevents harmful duplicates |
| Ranker times out | Chronological/cached-score fallback within request deadline |
| Feature store is stale | Defaults/freshness feature; do not block feed |
| Celebrity posts | Store once in celebrity index and pull/merge, no 100M synchronous writes |
| User blocks author | Read-time filter applies quickly; async inbox cleanup follows |
| Post deleted during feed session | Hydration/current state drops it despite old session candidate |
| Inbox partition is lost | Rebuild derived state; serve pull/chronological fallback |
| Region fails | Nearest healthy region serves replicated facts and local derived feed |

## 34. Common Interview Mistakes

- Choosing only fanout-on-write or only fanout-on-read for every account
- Ignoring celebrity and inactive-user skew
- Ranking before explaining candidate generation
- Running one query per followed user on every request
- Offset pagination for a changing ranked feed
- Copying full post data into every inbox
- Treating deletion/privacy cleanup as eventually safe without read-time filter
- Updating one viral like counter per request
- No ranker/feature fallback
- Measuring only latency, not feed quality/freshness/safety
- Claiming feed inbox is source of truth

## 35. Five-Minute Interview Answer

> Posts and follow relationships are authoritative; feed inboxes and rankings are derived. Post creation commits state and an outbox event, then returns. Ordinary authors use asynchronous fanout-on-write to recent active follower inboxes. Celebrity authors store once in a recent-post index and are pulled during feed reads. This hybrid avoids both large read-time scatter for ordinary content and hundred-million-write celebrity posts.
>
> A feed request combines inbox, celebrity, and optional recommendation candidates; deduplicates and applies cheap privacy/deletion filters; retrieves bounded online features; scores and diversifies; then batch-hydrates current post/profile/media state. Short-lived feed sessions or score cursors provide stable pagination, but every page rechecks eligibility. Ranking failure falls back to chronological candidates.
>
> Inboxes are partitioned by user and trimmed to a recent window. Fanout workers page follower snapshots with deterministic tasks and checkpoints. Likes use exact idempotent user-post state while display counts aggregate asynchronously with hot-counter sharding. Regional feeds are independently derived from replicated facts; privacy and delete invalidations receive priority and authoritative fallback. I monitor feed tail latency, source recall/latency, fanout age, hot partitions, freshness, duplicates, privacy invalidation, and quality guardrails.

## 36. Design Checklist

- Feed type, ranking, follow model, freshness, privacy, and scale clarified
- Read/write/fanout arithmetic includes skew
- Posts/graph authoritative; inbox/ranking derived
- Hybrid fanout decision and threshold inputs explained
- Post and fanout flows durable/idempotent
- Candidate generation separated from ranking and hydration
- Stable cursor/session pagination designed
- Cache and N+1 batch hydration addressed
- Celebrity, viral counter, and follower hot keys handled
- Follow/block/delete consistency separated from ordinary freshness
- Ranker/feature fallback and backlog degradation included
- Quality, security, observability, DR, and rebuild covered

## 37. Popular Interview Questions

1. **Fanout-on-write versus fanout-on-read?**  
   Expected answer points: precompute fast reads/write amplification versus cheap posts/read scatter; hybrid by follower/activity/posting skew.
2. **How do you handle celebrity users?**  
   Expected answer points: store post once, recent-author index, merge on read/active cohort push, no per-follower synchronous fanout.
3. **How is a feed generated?**  
   Expected answer points: candidate sources, dedupe/eligibility, feature fetch, scoring, re-ranking/diversity, batch hydration, cursor/session.
4. **Where is feed data stored?**  
   Expected answer points: authoritative post/graph stores; bounded per-user candidate inbox by user/time; feed is derived/rebuildable.
5. **How do you paginate a changing ranked feed?**  
   Expected answer points: opaque score/tie cursor or short-lived feed session/watermark, seen dedupe, no offset; recheck eligibility.
6. **How do you make fanout retry-safe?**  
   Expected answer points: committed event/outbox, deterministic range tasks, idempotent `(user, post)` insertion, checkpoints/reconciliation.
7. **How quickly does a new post appear?**  
   Expected answer points: explicit freshness SLO; async fanout lag; pull path for celebrity; own-post/read-your-write handling.
8. **How do delete and block work?**  
   Expected answer points: authoritative versioned change, high-priority invalidation, read-time eligibility safety, async derived-copy cleanup.
9. **How do likes scale on a viral post?**  
   Expected answer points: exact idempotent user-post relation, async stream aggregate, salted/time-bucket counters, approximate display count.
10. **What if ranking service fails?**  
    Expected answer points: request deadline, cached/preliminary score or chronological fallback, reduced sources/features; preserve privacy.
11. **How do you avoid N+1 calls?**  
    Expected answer points: select IDs first, batch multi-get posts/profiles/viewer state, cache/CDN, deadline and drop/backfill.
12. **How do multiple regions work?**  
    Expected answer points: authoritative ownership for post/graph mutations, replicate events, region-local derived inbox/ranking, priority invalidation.
13. **What is the main cache risk?**  
    Expected answer points: personalized-key leakage, stale privacy, viral hot keys/stampede; scoped keys, short TTL/version/invalidation, replication/coalescing.
14. **What should be monitored beyond latency?**  
    Expected answer points: fanout freshness, empty/duplicate rate, candidate recall, feature defaults, diversity, negative feedback, safety/privacy propagation.
15. **How would you rebuild lost feed inboxes?**  
    Expected answer points: derived from retained post/graph/events, prioritize active users, replay/checkpoint, pull fallback, verify/reconcile before switch.
