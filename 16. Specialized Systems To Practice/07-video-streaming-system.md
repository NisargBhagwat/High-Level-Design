# Design a Video Streaming System

This mock interview designs a global video-on-demand platform similar to YouTube or Netflix, then explains the changes for live streaming. The key ideas are asynchronous ingest/transcoding, adaptive-bitrate segmented media, immutable origin objects, CDN delivery, playback authorization, quality-of-experience telemetry, and capacity planning in terabits per second rather than only API QPS.

## 1. Interview Prompt

> Design a video streaming system. Creators upload videos and viewers play them globally with adaptive quality.

## 2. Clarifying Conversation

**Candidate:** Should I design user-generated video on demand, subscription catalog, live streaming, or all three?

**Interviewer:** Design uploaded video on demand first. Discuss live streaming afterward. Include private/premium content authorization.

**Candidate:** Do we need comments, recommendations, ads, and search?

**Interviewer:** Basic metadata browse is enough. Recommendations, comments, and ad auction are out of scope. Include watch progress and basic view analytics.

**Candidate:** What scale and quality target?

**Interviewer:** 50 million daily viewers, 10 million concurrent peak viewers, one million uploads/day, playback start p95 under two seconds, and low rebuffering worldwide.

**Candidate:** Maximum upload and supported devices?

**Interviewer:** Up to 100 GB source files; mobile, web, and television clients with varying bandwidth and codec support.

## 3. Functional Requirements

- Initiate/resume large video uploads.
- Validate, scan, transcode, package, and publish video.
- Generate multiple resolutions/bitrates/codecs plus thumbnails/captions.
- Browse metadata and request authorized playback.
- Stream using adaptive bitrate and byte/segment requests.
- Resume watch progress across devices.
- Record view/QoE analytics asynchronously.
- Support private, geo-restricted, age-restricted, and premium content.
- Delete/unpublish content and revoke future playback.

Out of scope initially: recommendation ranking, ad decisioning, comments/chat, creator payment, and DRM protocol internals.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Startup | Manifest and first segments close to viewer |
| Rebuffering | Multiple renditions, ABR player, CDN capacity |
| Availability | Playback continues through control-plane degradation where authorized |
| Durability | Source and published assets protected and recoverable |
| Processing | Upload acknowledgment separate from asynchronous transcoding |
| Scale | CDN edge bandwidth and cache fill dominate |
| Security | Signed playback, entitlement, DRM where required, isolated processing |
| Observability | Player QoE is a first-class signal |

## 5. Scale Estimation

Peak delivery bandwidth:

~~~text
10 million concurrent viewers x average 5 Mbps
= 50,000,000 Mbps
= 50 Tbps at the delivery edge
~~~

At 95% CDN byte hit ratio, origin still serves about 2.5 Tbps at peak before regional shielding and hot-miss effects. This is why CDN architecture matters more than adding API replicas.

Uploads, assuming 2 GB average:

~~~text
1 million uploads/day x 2 GB = 2 PB source ingest/day
average ~= 11.6 uploads/second, but byte throughput ~= 185 Gbps
~~~

Transcoded output may be several times source size depending on bitrate ladder, duration, codec, and retention. Storage and compute estimates must include every rendition and segment, not only source files.

## 6. Media Terminology

- **Container:** packaging such as MP4.
- **Codec:** compression/decompression such as H.264, HEVC, AV1.
- **Resolution:** pixel dimensions such as 1920x1080.
- **Bitrate:** encoded bits per second; drives quality and bandwidth.
- **Rendition:** one codec/resolution/bitrate/audio variant.
- **Segment:** small independently downloadable media interval.
- **Manifest:** playlist describing renditions and segments.
- **HLS/DASH:** common adaptive segmented streaming formats.
- **ABR:** player selects rendition dynamically from bandwidth/buffer/device conditions.
- **DRM:** key/license mechanisms controlling protected playback.

## 7. Core Entities

~~~text
Video(video_id, owner_id, title, visibility, state,
      source_asset_id, published_asset_set_id, policy_version, created_at)
UploadSession(upload_id, video_id, storage_key, expected_size,
              state, checksum, expires_at)
ProcessingJob(job_id, video_id, source_version, profile_version,
              step, state, attempt, error)
Rendition(rendition_id, video_id, codec, width, height,
          bitrate, manifest_ref, segment_prefix, state)
PlaybackSession(session_id, user/device, video_id, entitlement_version,
                issued_at, expires_at)
WatchProgress(user_id, video_id, position_ms, event_time, version)
PlaybackEvent(session_id, video_id, event_type, player_time,
              bitrate, buffer_ms, network/device dimensions)
~~~

## 8. API Design

### Initiate upload

~~~http
POST /v1/videos/uploads
Idempotency-Key: creator9-upload44

{
  "title": "Distributed Storage",
  "size": 8589934592,
  "checksum": "sha256:..."
}
~~~

Returns video/upload IDs and scoped multipart upload instructions.

### Complete source upload

~~~http
POST /v1/videos/{videoId}/uploads/{uploadId}/complete
~~~

Returns `202 PROCESSING` after object verification request is durable.

### Playback session

~~~http
POST /v1/videos/{videoId}/playback-sessions
~~~

~~~json
{
  "sessionId": "play-71",
  "manifestUrl": "https://media.example/.../master.m3u8?token=...",
  "expiresAt": "2026-07-17T11:00:00Z",
  "drm": {"licenseUrl": "https://license.example/v1/..."}
}
~~~

Metadata API and media segment path are separate. Segment URLs should not invoke a database query for every few seconds of playback.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    CR["Creators"] --> API["Video control APIs"]
    API --> META[("Video metadata store")]
    API --> UP["Upload session service"]
    CR -->|"multipart source bytes"| SRC[("Source object storage")]
    SRC --> WF["Processing workflow"]
    WF --> TR["Transcode/package workers"]
    TR --> PUB[("Published segments/manifests")]
    V["Viewers"] --> PA["Playback authorization API"]
    PA --> META
    PA --> CDN["Global CDN"]
    CDN --> SH["Origin shield"]
    SH --> PUB
    V --> QE["QoE event intake"]
    QE --> ANA["Streaming analytics and data lake"]
~~~

Three planes:

- **Control plane:** metadata, upload, policy, publish, playback authorization.
- **Media processing plane:** verify, transcode, package, thumbnail/caption, moderation.
- **Data plane:** manifests/segments served by CDN at enormous bandwidth.

## 10. Upload Flow

1. Authenticate creator, enforce quota/size/type policy, create video `UPLOADING`.
2. Return short-lived multipart upload capabilities for one source key.
3. Client uploads parts directly with checksums and resumes failed parts.
4. Complete request verifies expected object/part list and becomes idempotent.
5. Object event/outbox starts workflow; duplicate events map to same source version.
6. Integrity, malware, media probe, and policy checks run.
7. Accepted source advances to `PROCESSING`; invalid source is quarantined/failed.

Never trust filename extension or client codec metadata. Probe bytes in an isolated worker.

## 11. Processing Workflow

~~~mermaid
stateDiagram-v2
    [*] --> UPLOADING
    UPLOADING --> VERIFYING
    VERIFYING --> PROCESSING: checks pass
    VERIFYING --> REJECTED: integrity/policy fail
    PROCESSING --> PACKAGING: renditions complete
    PROCESSING --> FAILED: attempts exhausted
    PACKAGING --> READY_TO_PUBLISH
    READY_TO_PUBLISH --> PUBLISHED: atomic metadata switch
    PUBLISHED --> UNPUBLISHED
~~~

Workflow stores durable step state and retries only idempotent work. Job key includes `(video_id, source_version, processing_profile_version, output_name)`.

Outputs are written to versioned temporary prefixes. Publish atomically switches metadata/alias to a complete asset set; viewers never see half a bitrate ladder.

## 12. Transcoding Ladder

Example ladder:

| Rendition | Approximate use |
|---|---|
| 240p, low bitrate | Constrained/mobile network |
| 360p | Low bandwidth |
| 480p | Standard definition |
| 720p | HD/mobile/desktop |
| 1080p | Full HD |
| 4K | Capable source/device/network only |

Do not upscale beyond useful source resolution. Audio-only and several codec families may be generated based on device reach and cost.

Fixed ladders are simple but waste bits on easy content and harm complex content. Per-title/per-scene encoding analyzes content to choose better bitrate-quality points, adding analysis/processing complexity.

## 13. Segmentation and Manifests

Transcoder/package step creates:

~~~text
master manifest
  -> rendition manifests
      -> immutable segments (for example, 2-6 seconds each)
~~~

Shorter segments reduce startup/switch latency but increase request/manifest overhead and reduce compression efficiency. Longer segments do the opposite.

Use aligned keyframes/segment boundaries across renditions so players can switch quality smoothly.

Manifest and segment names include asset/profile version. Immutable URLs cache safely; publishing changes a small metadata pointer/new manifest URL rather than overwriting cached bytes.

## 14. Adaptive Bitrate Playback

Player loop considers:

- Estimated throughput from recent segment downloads
- Current playback buffer
- Device display/codec capability
- Data-saving preference
- Recent failures and CDN route

The player initially requests a conservative rendition to reduce time-to-first-frame, then increases quality if buffer/network supports it. It should lower quality before the buffer empties.

Server provides ladder; player makes rapid ABR decisions. Do not require a server API call for every quality switch.

## 15. Playback Flow

1. Client requests playback session with authenticated user/device context.
2. Service loads video state and evaluates entitlement, subscription, geo, age, concurrency, and device policy.
3. It issues short-lived signed manifest access and optional DRM license context.
4. Client fetches master manifest from CDN.
5. Client selects rendition and fetches segments from edge.
6. CDN hit serves locally; miss goes through origin shield to object origin.
7. Client batches QoE/progress events asynchronously.

Entitlement is checked at session/license boundaries, not every segment in the primary database.

## 16. CDN and Origin Design

CDN provides:

- Geographic cache proximity
- Massive edge bandwidth
- Request coalescing/origin shielding
- TLS and edge protection
- Signed URL/cookie enforcement where supported

Use multiple cache tiers:

~~~text
viewer -> edge POP -> regional cache/origin shield -> object origin
~~~

Origin shield reduces simultaneous cache-miss fan-in for a newly popular segment.

Cache key includes path/version and only authorization dimensions that change bytes. Putting per-user token in cache key can destroy sharing; validate token separately while caching common encrypted bytes.

## 17. Hot Release and Cache Fill

A new episode can receive millions of first requests before edge caches warm.

Mitigations:

- Preposition/prewarm manifests and initial segments in major regions where justified.
- Origin shield and request coalescing.
- Stagger release or admission only as business permits.
- Multi-origin capacity and failover.
- Keep manifests/small first segments highly available.
- Protect origin with concurrency/rate limits.

Popular content benefits from CDN. Long-tail content produces low hit ratio and may dominate origin request count even if not bytes.

## 18. Metadata and Asset Storage

Metadata access:

- Get video by ID
- List creator/catalog items
- Transition processing/publish state conditionally
- Query job status
- Evaluate policy/entitlement

Relational or distributed key-value storage can work. Use optimistic version/CAS for workflow state.

Media objects:

- Source object immutable per source version
- Processing outputs immutable per profile version
- Published manifests/segments immutable
- Lifecycle old temporary/failed/source versions by policy

Never store segment bytes in the metadata database.

## 19. Idempotency and Workflow Recovery

Duplicate object notifications and retries are normal.

For each output:

~~~text
job key = video + source_version + profile_version + rendition
~~~

Worker checks existing successful output/checksum before recomputing or writes to unique attempt prefix and commits one winner.

Workflow timeout does not prove transcoder failed. Query job state before creating a duplicate expensive job. Persist provider/job reference.

Reconciliation finds:

- Uploaded source with no workflow
- Running job past deadline
- Completed output not published
- Metadata published to missing/incomplete assets
- Orphan temporary prefixes

## 20. Processing Scheduling and Backpressure

Separate queues/pools:

- Fast short videos/previews
- Normal creator uploads
- Premium catalog releases
- Large/4K jobs
- Retries/quarantine

Schedule by estimated compute units, not one job equals one unit. Enforce tenant quotas and fair scheduling.

During overload:

- Publish lower renditions first only if manifests/product support progressive availability honestly.
- Delay high-cost codec/4K output.
- Preserve premium deadlines/reserved capacity.
- Communicate processing estimate.
- Never overload object origin or metadata with unbounded polling.

## 21. Watch Progress

Clients send coalesced progress every N seconds and on pause/exit:

~~~text
(user_id, video_id, device_id, position_ms, event_time, session_id)
~~~

Update user-video progress with event-time/version semantics. A delayed event from an old device should not move progress backward unless product supports rewind intent.

Possible rule:

- Store latest trusted event by `(session event time, sequence)`.
- Treat near-completion as watched.
- Exclude trailers/autoplay previews.

Progress can tolerate seconds of lag; local client state provides immediate UX.

## 22. View Counts and Analytics

Do not increment one video row per segment/view.

Player emits batched events:

- Playback requested/start/first frame
- Segment download result
- Bitrate switch
- Rebuffer start/end
- Playback error/end
- Periodic watch heartbeat

Stream processors derive sessions and metrics. Define a valid view using duration, bot/fraud rules, and dedupe. Counts are eventual; billing/royalty-grade accounting uses retained raw events, deterministic rules, versioning, and reconciliation.

Viral video counters use partitioned time buckets/salts.

## 23. Quality of Experience Metrics

Critical QoE:

- Video start failure rate
- Time to first frame
- Rebuffer ratio and events/hour
- Average delivered bitrate/resolution
- Bitrate-switch frequency
- Playback error by player/CDN/ISP/device/codec
- CDN throughput and segment p95/p99
- Watch completion/abandonment

Server API health can be green while playback is unusable. QoE from clients is essential, sampled/aggregated with privacy controls.

## 24. Authorization, Signed Delivery, and DRM

### Signed URL/cookie

Short-lived token binds asset/path, expiry, possibly region/device/session. CDN validates without database lookup for every segment.

### DRM

Encrypted segments are cacheable common bytes. Authorized player obtains decryption license/key under policy. License service enforces entitlement/device/concurrency and logs issuance.

DRM raises piracy cost; it cannot prevent screen recording or a compromised authorized client completely.

For private user videos, object bucket remains nonpublic. App metadata visibility and CDN capability must agree.

## 25. Geo, Age, and Concurrency Policy

Playback decision considers:

- Rights window and country
- Account subscription/purchase
- User age/parental controls
- Device capability/security
- Maximum concurrent streams
- Content state/takedown

Concurrent-stream leases expire so crashed devices do not block forever. Strong global concurrency enforcement adds latency; regional leases with bounded overshoot may be acceptable.

Do not put all policy only in client/player.

## 26. Delete and Takedown

1. Mark authoritative video `UNPUBLISHED/BLOCKED` with version/reason.
2. Stop issuing new playback/license sessions.
3. Invalidate/purge manifests and sensitive edge entries where urgency requires.
4. Revoke/expire signed tokens and licenses according to capability limits.
5. Remove catalog/search references.
6. Lifecycle media objects after retention/legal policy.

Already downloaded/decrypted content cannot be recalled. Permanent CDN cache keys with long public access conflict with rapid takedown.

## 27. Multi-Region Design

- Upload to nearest allowed ingest region; source replicated according to residency/DR policy.
- Video metadata has one write owner or globally coordinated state transitions.
- Processing jobs run near source/available capacity and write immutable outputs.
- Published outputs replicate to multi-region origin where required.
- CDN routes viewers globally.
- Playback authorization runs regionally with replicated entitlement/policy and bounded authoritative fallback.
- Globally distributed QoE events enter regional streams then aggregate.

Publishing uses an asset version so regions never combine old/new partial ladders.

## 28. Live Streaming Changes

Live path:

~~~mermaid
flowchart LR
    CAM["Live encoder/source"] --> ING["Redundant ingest"]
    ING --> TC["Real-time transcode"]
    TC --> PK["Live packager/origin"]
    PK --> CDN["CDN"]
    CDN --> V["Viewers"]
    TC --> DVR[("DVR/archive segments")]
~~~

Differences from VOD:

- Segments are produced just before consumption, so prewarming is limited.
- End-to-end latency depends on ingest, encode, segment duration, playlist window, CDN, player buffer.
- Redundant encoders/ingest and health failover are critical.
- DVR window and manifest continuously change.
- Massive synchronized audiences create hot-edge/origin load.
- Low-latency modes use shorter chunks and tighter timing at higher overhead/rebuffer risk.

Live chat is a separate high-fanout real-time system.

## 29. Reliability and Degradation

- Metadata/API outage: existing authorized sessions may continue until token/license expiry.
- One rendition missing: manifest excludes it; playback uses remaining ladder.
- Transcode profile fails: retry/quarantine; do not publish partial inconsistent set unless product explicitly supports it.
- CDN POP issue: route to another edge/CDN/origin with capacity.
- Origin failure: multi-zone/region origin, immutable replication.
- QoE pipeline failure: playback continues; client buffers/samples or drops bounded telemetry.
- DRM license outage: protected playback fails; multi-zone service/cache carefully within policy.

Graceful degradation favors lower video quality over rebuffering.

## 30. Security and Privacy

- Scoped short-lived multipart upload and playback capabilities.
- Validate checksums, media structure, MIME, size, duration, and content policy.
- Sandbox transcoders/parsers; limit CPU/memory/decompression.
- Keep origin buckets private; authorize through CDN/playback layer.
- Encrypt in transit/at rest; DRM keys in dedicated managed security boundary.
- Protect creator/premium metadata and entitlement APIs.
- Rate-limit scraping, credential sharing, hotlinking, upload abuse, and license requests.
- Minimize precise viewing history and IP/device data; retention/consent controls.
- Audit publish, takedown, rights, key, and admin changes.
- Defend player event pipeline from forged analytics/fraud.

## 31. Observability and SLOs

Processing:

- Upload throughput/completion/integrity failures
- Workflow queue age and video time-to-publish
- Transcode duration per input minute/profile
- Job retry/failure and output validation

Playback:

- Playback-session API and entitlement latency/error
- CDN hit ratio, first-byte, throughput, origin load/error
- Time to first frame, start failure, rebuffer ratio, average bitrate
- Manifest/segment/DRM license failures
- QoE by geography/ISP/device/player/codec with bounded dimensions

Use canary videos and synthetic players from major regions. Verify actual decoding/playback, not only HTTP `200`.

## 32. Cost Controls

Major costs:

- Transcoding compute by output minute/codec/resolution
- Storage for source and every rendition
- CDN egress and requests
- Long-tail origin traffic
- QoE event volume

Controls:

- Generate renditions justified by source/device/audience.
- Per-title bitrate optimization.
- Archive/delete source/old profiles by policy.
- High CDN hit ratio and origin shielding.
- Batch/sample QoE while preserving SLO signals.
- Avoid repeated transcode through deterministic job/output keys.

## 33. AWS Mapping Example

- S3 multipart upload/checksums for source and published media
- Step Functions/EventBridge/SQS for durable processing orchestration
- AWS Elemental MediaConvert for VOD transcoding and MediaPackage where packaging/DRM workflow requires
- CloudFront for global HLS/DASH delivery and origin shielding
- DynamoDB or Aurora for video/job/policy metadata
- Kinesis/Firehose/S3/analytics services for QoE and view events
- MediaLive/MediaConnect/MediaPackage for applicable live workflows
- KMS/Secrets Manager/IAM/WAF/CloudWatch/OpenTelemetry for security and operations

The AWS VOD reference flow similarly separates S3 ingest, orchestration, MediaConvert output, metadata, and CloudFront delivery.

## 34. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Upload part fails | Retry part/resume session, no visible video |
| Object event duplicates | Idempotent source-version workflow/job keys |
| Transcode succeeds but callback lost | Reconcile provider job/output before duplicate compute |
| One rendition corrupt | Validate/exclude or fail asset publication by policy |
| New release causes CDN miss storm | Origin shield/coalescing/prewarm/multi-origin capacity |
| Viewer bandwidth drops | ABR selects lower rendition before buffer empties |
| Entitlement API fails | Existing session may continue; new premium sessions fail safely/degrade by policy |
| QoE stream is down | Playback unaffected; bounded client buffering/sampling/drop |
| Video is urgently blocked | Stop sessions/licenses, purge manifests, expire capabilities; acknowledge downloaded limits |
| Region fails | CDN and replicated origin/control-plane failover within RTO/RPO |

## 35. Common Interview Mistakes

- Serving one MP4 directly from application servers
- Discussing API QPS but not 50 Tbps edge bandwidth
- One resolution/bitrate for every network/device
- Synchronous transcode before upload response
- Publishing partial output directories
- Per-segment database authorization
- Per-user token included in cache key, destroying CDN sharing
- Incrementing one view count row per player event
- Calling provider job timeout a definite failure
- Ignoring long-tail origin load and hot release cache fill
- Measuring server latency but not rebuffer/startup QoE
- Saying DRM prevents all copying

## 36. Five-Minute Interview Answer

> I separate control, processing, and media delivery. Creators upload source bytes directly to private object storage with scoped multipart sessions and checksums. Completion starts an idempotent durable workflow that probes/scans, transcodes a device-appropriate bitrate ladder, aligns segments, packages HLS/DASH, validates outputs, and atomically publishes one immutable asset-set version. APIs return processing state rather than waiting for encoding.
>
> Viewers request a playback session. The service checks video state, entitlement, geo/age/concurrency policy and returns a short-lived signed manifest plus DRM context if needed. The player fetches manifests and segments through a global CDN and uses buffer/throughput/device information for adaptive bitrate. Origin shield, request coalescing, immutable versioned keys, prewarming for launches, and replicated object origins protect against massive bandwidth and cache-miss storms.
>
> Player QoE events are batched into a stream for time-to-first-frame, rebuffering, bitrate, errors, and view accounting; they never block playback. Multi-region control state publishes one asset version while media replicates globally. I monitor time-to-publish, transcode failures, CDN hit/origin load, playback-session and license errors, startup/rebuffer QoE, and per-device/ISP regressions. For live video I replace batch processing with redundant ingest and real-time encode/package, trading segment length and player buffer against end-to-end latency.

## 37. Design Checklist

- VOD/live/catalog/scope and device/quality targets clarified
- Concurrent bandwidth, ingest bytes, output storage estimated
- Control, processing, and media data planes separated
- Direct multipart source upload and integrity verification designed
- Durable idempotent transcode workflow and atomic asset publish included
- Codec/rendition/segment/manifest/ABR concepts explained
- Playback authorization, CDN cache key, origin shield, and hot release handled
- Progress/view/QoE pipelines separated from playback
- DRM/geo/concurrency/takedown limitations explicit
- Multi-region origin/control state and failover covered
- Live-stream differences understood
- Security, observability, cost, and degradation included

## 38. Popular Interview Questions

1. **Why transcode into multiple renditions?**  
   Expected answer points: devices/network vary; ABR balances quality and rebuffer; codec reach; cost/storage trade-off and no useless upscale.
2. **How does adaptive bitrate work?**  
   Expected answer points: segmented aligned renditions/manifests; player chooses using throughput/buffer/device and switches at boundaries.
3. **Why use a CDN?**  
   Expected answer points: geographic latency and huge edge bandwidth/offload; cache hit, origin shield, hot/long-tail behavior.
4. **How do you upload 100 GB videos?**  
   Expected answer points: scoped direct multipart, parallel/resumable parts, checksums, completion, cleanup; no application proxy.
5. **How is transcoding retry-safe?**  
   Expected answer points: source/profile/output idempotency key, durable workflow, query unknown jobs, attempt prefix/checksum, atomic publish.
6. **When is a video published?**  
   Expected answer points: required outputs validated and immutable; atomic metadata pointer/version; never expose half ladder.
7. **How do you handle a popular new release?**  
   Expected answer points: prewarm first segments where justified, shield/coalescing, multi-origin capacity, immutable cache, stagger/admission only if allowed.
8. **How are premium segments authorized efficiently?**  
   Expected answer points: session entitlement, short-lived signed URL/cookie at edge and DRM license; no DB call per segment; cache common encrypted bytes.
9. **How do you count views?**  
   Expected answer points: batched player events, stream/sessionization, valid-view rule, dedupe/bot policy, async sharded aggregate/raw reconciliation.
10. **What metrics prove playback quality?**  
    Expected answer points: start failure, time to first frame, rebuffer ratio/events, bitrate, errors, CDN throughput by device/ISP/region.
11. **How does live streaming differ?**  
    Expected answer points: redundant real-time ingest/encode/package, continuously changing manifest, latency-buffer/segment trade-off, synchronized audience, DVR.
12. **What if one rendition fails?**  
    Expected answer points: output validation; exclude if product permits sufficient ladder or fail/retry publish; immutable asset-set consistency.
13. **How does deletion/takedown work with CDN?**  
    Expected answer points: authoritative unpublish, stop sessions/licenses, purge manifests/edge, short token expiry, remove indexes; cannot recall downloaded bytes.
14. **What are the largest costs?**  
    Expected answer points: CDN egress/requests, transcode output minutes/codecs, source+rendition storage, long-tail origin, telemetry; lifecycle and per-title optimization.
15. **How do regions work together?**  
    Expected answer points: nearest ingest/view, owned metadata publish, immutable output replication/multi-origin, global CDN, regional auth/analytics and DR.
