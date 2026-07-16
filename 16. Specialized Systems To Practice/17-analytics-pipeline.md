# Design a Large-Scale Analytics Pipeline

This mock interview designs a platform that collects product/business events, produces near-real-time metrics, retains immutable raw data, builds corrected batch tables, and serves dashboards/ad hoc analysis. The core concerns are event contracts, durable ingestion, event time and late data, deduplication, stream checkpoints, lake table layout, backfills, data quality, privacy deletion, and reproducibility.

## 1. Interview Prompt

> Design an analytics pipeline for a large consumer product. Product teams should emit events and query near-real-time and historical metrics at large scale.

## 2. Clarifying Conversation

**Candidate:** Which producers and consumers are in scope?

**Interviewer:** Mobile/web clients and backend services produce events. Consumers need five-minute dashboards, daily corrected reports, experiments, and data science tables.

**Candidate:** What scale and retention?

**Interviewer:** Ten billion events/day with 20x bursts. Keep raw events for two years in object storage; hot dashboards query the recent 90 days.

**Candidate:** How exact must counts be?

**Interviewer:** Near-real-time metrics may be provisional. Daily financial/business reports must be deduplicated, reconciled, reproducible, and corrected for late events.

**Candidate:** Can events arrive late/out of order or duplicate?

**Interviewer:** Yes. Mobile clients can be offline for days, retries duplicate events, and clocks can be wrong.

**Candidate:** Is personally identifiable data allowed?

**Interviewer:** Minimize it, enforce schema policy, and support deletion/access controls.

## 3. Functional Requirements

- Provide SDK/API for client and server event ingestion.
- Validate/version schemas and quarantine invalid events.
- Durably buffer bursts and replay.
- Produce near-real-time aggregates within five minutes.
- Store immutable raw events and curated tables.
- Deduplicate and handle late/out-of-order data.
- Support batch transformations, joins, sessions, funnels, cohorts, experiments.
- Serve dashboards and ad hoc SQL/OLAP queries.
- Support backfill/reprocessing with code/data versions.
- Enforce data quality, lineage, ownership, retention, and privacy deletion.

Out of scope: dashboard UI details, ML training algorithms, billing implementation, and every source connector.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Durability | Regional replicated stream plus immutable raw landing |
| Freshness | Streaming processors and watermark/lag objectives |
| Correctness | Stable IDs, deterministic transforms, reconciliation/backfill |
| Scale | Partitioned ingest/compute and columnar object tables |
| Reproducibility | Immutable inputs, code/schema/reference versions |
| Availability | Producers batch/retry; pipeline stages decoupled |
| Tenant isolation | Quotas, access, compute queues, cost attribution |
| Privacy/security | Minimize fields, classify, encrypt, delete across derived data |

## 5. Scale Estimation

~~~text
10 billion events/day
10,000,000,000 / 86,400 ~= 116,000 events/second average
assume 20x burst          ~= 2.3 million events/second
~~~

At 500 bytes compressed average payload/envelope:

~~~text
10 billion x 500 bytes = 5 TB/day compressed raw
two years ~= 3.65 PB before replicas/table versions/derived data
~~~

If payload is 2 KB uncompressed, ingress bandwidth averages about 230 MB/s and peaks several GB/s. Partition count must accommodate bytes and records, while avoiding tiny underutilized shards.

Query/derived storage can exceed raw storage because one event contributes to many tables/aggregates.

## 6. Event Contract

Common envelope:

~~~json
{
  "eventId": "0190...",
  "eventType": "CheckoutCompleted",
  "schemaVersion": 3,
  "eventTime": "2026-07-17T10:00:02.183Z",
  "observedTime": "2026-07-17T10:00:03.001Z",
  "producer": "checkout-service",
  "producerVersion": "2026.07.17.4",
  "tenantId": "consumer-app",
  "subject": {"userPseudonym": "u_hash_...", "sessionId": "s-91"},
  "context": {"region": "ap-south", "traceId": "..."},
  "payload": {"orderId": "ord-842", "amountMinor": 12500, "currency": "INR"}
}
~~~

`eventId` identifies logical event; `eventTime` is when business action occurred; `observedTime` is when trusted collector saw it.

## 7. Event Design Principles

- Name a business fact in past tense, not a mutable UI action if downstream meaning matters.
- Include stable entity/business references and schema version.
- Use exact money and explicit units/timezones.
- Avoid copying unnecessary PII/secrets.
- Define producer ownership and field semantics.
- Distinguish fact occurrence from processing time.
- Do not reuse field name with changed unit/meaning.
- Include experiment/config versions needed for attribution.

An event contract is an API. A JSON blob without ownership/semantics is not a reliable data product.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    P["Client/server producers"] --> COL["Regional collectors"]
    COL --> BUS["Partitioned durable event log"]
    BUS --> RAW["Immutable raw/bronze object tables"]
    BUS --> SP["Stream processors"]
    SP --> RT[("Real-time OLAP/aggregate store")]
    RAW --> BT["Batch/lake transformations"]
    BT --> CUR[("Validated silver tables")]
    CUR --> MART["Business gold marts"]
    MART --> WH["Warehouse/query engines"]
    RT --> Q["Semantic/query layer"]
    WH --> Q
    Q --> D["Dashboards, experiments, analysts"]
    META["Schema/catalog/lineage/quality"] --> COL
    META --> SP
    META --> BT
~~~

Raw immutable landing is the recovery boundary. Real-time and batch are two consumers with different latency/correction semantics.

## 9. Producer SDK and Delivery

Client SDK:

- Generates event ID before send.
- Batches/compresses.
- Persists bounded local queue for offline/retry.
- Uses backoff/jitter and network/battery policy.
- Drops/aggregates low-priority events when full.
- Records SDK/schema/app version.

Backend critical business events should originate from authoritative server transaction/outbox, not only from a browser success screen. Client events are useful for UX impressions/clicks but can be blocked/forged/lost.

The SDK does not promise exactly-once delivery. Stable IDs and server pipeline deduplicate where required.

## 10. Ingestion API

Gateway responsibilities:

- Authenticate producer and derive tenant/identity.
- Bound batch count/bytes, decompression ratio, and timestamps.
- Validate envelope and schema compatibility.
- Apply PII/secret policy and allowed event types.
- Attach trusted observed time/region/source.
- Enforce quotas and sampling.
- Append durably to regional event log.
- Return accepted event/batch offsets or per-record errors.

For mobile batch, partial acceptance must be explicit so client retries only rejected/transient items with same IDs.

Invalid events go to quarantine with restricted payload access and owner alert; do not poison the main stream indefinitely.

## 11. Schema Registry and Evolution

Schema record:

~~~text
event_type + version
owner
field types/required/default/semantic docs
compatibility policy
classification/retention
quality rules
deprecation date
~~~

Safe changes:

- Add optional field with clear default/absence semantics.
- New event type/version.

Dangerous changes:

- Rename/remove required field.
- Change amount unit/type.
- Change event meaning while retaining name.
- Reuse enum with new incompatible behavior.

Consumers declare supported versions. Upcasters/normalizers convert old versions to a canonical curated schema without rewriting raw history.

## 12. Partitioning the Event Log

Partition key depends on ordering need:

- `order_id` for per-order lifecycle
- `user/session_id` for sessionization sequence
- `device_id` for client event order
- Random/event ID for maximum distribution when no entity order

One global order is unnecessary and impossible at desired scale.

Hot keys such as a global campaign ID should not be partition key alone. Use entity key or salted key and aggregate later.

Partition count considers peak bytes/events, consumer parallelism, retention, failover, and key skew. Too many partitions increase metadata/connection/checkpoint overhead.

## 13. Delivery Semantics

Pipeline generally provides at-least-once delivery:

- Producer retry can duplicate.
- Broker consumer can replay after checkpoint loss.
- Stream job can write output then crash before checkpoint.

Exactly-once processing inside one engine means a defined combination of input offsets, deterministic state, and transactional/idempotent sink. It does not automatically make an arbitrary external API/database side effect exactly once.

State the business target:

- Raw archive may contain duplicates with stable event IDs.
- Corrected facts deduplicate.
- Approximate real-time dashboard may temporarily double-count until correction.

The trade-off is freshness versus correction cost: at-least-once ingestion and early streaming results keep dashboards available and current, but duplicates and late events can temporarily change results. Tighter end-to-end guarantees require transactional sinks or idempotent business keys and increase coupling, state, and operating cost.

## 14. Deduplication

Use stable producer `event_id` plus optional business uniqueness key.

### Streaming dedupe

Keep event IDs in state for bounded time/window. State cost is:

~~~text
events/second x dedupe retention x bytes per ID
~~~

For 116k/s and seven days, about 70 billion IDs are too large without partitioned compact structures. Choose retention from duplicate arrival distribution, use business keys/window, and accept/reconcile very late duplicates.

### Batch dedupe

Curated table chooses deterministic winner by event ID/business key using observed time/source quality and retains duplicate audit count.

Never dedupe unrelated repeated business actions just because payloads match.

## 15. Event Time, Watermarks, and Late Data

- Event time: business occurrence.
- Processing/observed time: pipeline receipt.
- Watermark: estimate that most events before time T have arrived.

Window closes when watermark passes end plus allowed lateness. Later events can:

- Update/retract aggregate in mutable real-time store.
- Enter a correction stream.
- Be included only in next batch corrected table.
- Be dropped from a specific low-value metric with count/alert.

Offline mobile clocks are untrusted. Validate unreasonable skew and use server business events for authoritative metrics.

## 16. Stream Processing

Examples:

- Five-minute active users
- Orders/revenue per minute
- Funnel step counts
- Sessionization
- Anomaly/alert signals
- Real-time experiment guardrails

Stream job:

1. Consumes partition offsets.
2. Validates/normalizes schema.
3. Assigns event time/watermark.
4. Deduplicates within policy.
5. Updates keyed/window state.
6. Emits upsert/retraction/idempotent result.
7. Checkpoints operator state and offsets.

State backend must handle rescale, checkpoints, and recovery. Backpressure propagates to stream/log; durable retention bounds recovery window.

## 17. Real-Time Serving Store

Optimized for:

~~~text
group by bounded dimensions over recent time
filter tenant/product/region/version
time-series dashboard and drilldown
upsert corrected window results
~~~

Partition by time plus hash/dimension according to engine. Preaggregate common cubes, but avoid combinatorial cube explosion.

Real-time results include:

- Data freshness/watermark
- Provisional/corrected status
- Metric definition/version
- Approximation/error where sketches used

Near-real-time store is not necessarily final financial truth.

## 18. Raw/Bronze Storage

Write immutable compressed columnar/raw files partitioned by coarse trusted ingestion time/region/event family:

~~~text
raw/event_type=CheckoutCompleted/ingest_date=2026-07-17/hour=10/region=.../
~~~

Why ingestion time for physical partition:

- Late event time does not require writing into old partitions unpredictably.
- Files can be located from known arrival.

Store event time as column for logical query. Avoid partitioning by high-cardinality user/event ID and avoid tiny file per batch.

Manifest/table format tracks file list, schema, snapshots, and atomic commits.

## 19. Small-File Compaction

Streaming writes create many tiny files, harming object-list/query planning.

Compactor:

1. Select un-compacted files for partition/snapshot.
2. Read and sort/cluster if useful.
3. Write larger target files with checksums/stats.
4. Atomically commit new table snapshot.
5. Retain old files until readers/rollback window expire.
6. Garbage-collect later.

Do not delete source files before metadata commit. Compaction is idempotent by input-set/job ID.

## 20. Silver and Gold Layers

### Silver/curated facts

- Valid schema/types
- Canonical units/time
- Deduplicated
- Privacy policy applied
- Joined to stable reference dimensions at known version/time
- Quality checks passed

### Gold/business marts

- Orders/revenue funnel
- User engagement cohorts
- Experiment assignments/outcomes
- Service/product KPI tables
- Finance reconciled facts

Gold tables publish only after validation and snapshot atomically. Consumers should not read half-updated partitions.

## 21. Batch Processing

Daily corrected job:

1. Resolve input table snapshots/watermarks.
2. Read affected partitions including late-arrival overlap.
3. Normalize/upcast and deduplicate.
4. Join point-in-time dimensions.
5. Calculate facts/aggregates deterministically.
6. Run quality/invariant/reconciliation checks.
7. Write versioned output snapshot.
8. Publish catalog pointer and lineage.
9. Notify downstream only after commit.

Jobs are rerunnable for the same input/code/config versions and produce equivalent result.

## 22. Incremental Processing

Avoid recomputing all history daily.

Track:

- Input snapshot/offset/watermark
- Changed partitions/entities
- Output version
- Code/config/schema versions

Reprocess rolling overlap window for late data, for example last seven days, and selectively backfill older corrections.

Incremental merge needs stable primary key and update/delete semantics. Append-only events can generate upserts to current fact table; table format snapshot makes merge atomic.

## 23. Backfill and Replay

Reasons:

- Bug fix
- New metric/table
- Schema normalization
- Late source recovery
- Privacy deletion

Backfill controls:

- Immutable input snapshot and code artifact/version
- Isolated compute queues and I/O quotas
- New output table/version, not overwrite production in place
- Progress/checkpoint and retry
- Compare counts/distributions/samples against current
- Atomic consumer switch
- Rollback and old-version retention
- Notify dependent datasets through lineage

Backfill should not starve fresh pipeline or overload operational sources.

## 24. Joins and Slowly Changing Dimensions

Joining event to current user/product state can rewrite history incorrectly.

Example: user changed country after purchase. Historical report may need country at event time.

Use:

- Event snapshot fields for essential immutable context.
- Versioned dimension history with effective intervals.
- Point-in-time join where `effective_from <= event_time < effective_to`.
- Explicit late dimension update policy.

Do not copy every dimension field into every event; snapshot only what semantics require.

## 25. Sessions, Funnels, and Unique Counts

### Sessions

Group user/device events with inactivity gap, event-time/watermark and late merge policy. Anonymous-to-authenticated identity stitching is versioned and privacy-sensitive.

### Funnels

Define ordered steps, conversion window, eligibility, dedupe, and same-user/session semantics. SQL count of independent events is not a funnel.

### Unique users

Exact distinct can be expensive. Use exact sets for small/high-value domains or mergeable sketches for dashboards, reporting error bounds and using corrected exact process where required.

## 26. Semantic Layer and Metric Definitions

Metric definition includes:

~~~text
name/owner/description
source fact and filters
numerator/denominator
dimensions and allowed joins
time grain/timezone
late/correction policy
currency/unit
version and deprecation
quality/SLO
~~~

One governed semantic layer prevents teams from defining "active user" differently in every dashboard while preserving versioned intentional variants.

Do not hide raw SQL completely; expose lineage and generated logic for review.

## 27. Query Serving

Separate workloads:

- Dashboard/interactive low latency
- Scheduled reports
- Ad hoc analyst SQL
- Data science/large scans
- Backfills

Use workload queues, resource groups, timeouts, scan limits, result cache, materialized aggregates, and preemption/priority. One accidental Cartesian join should not delay executive dashboards.

Partition pruning, column selection, file statistics, clustering, and columnar compression reduce scans. Query frontend displays freshness and source snapshot/version.

## 28. Data Quality

Tests:

- Schema/type/null/range/enum
- Primary key uniqueness/dedup rate
- Referential integrity where expected
- Event volume/freshness distribution
- Business invariants, such as refund <= captured amount
- Source-to-target counts/sums
- Distribution drift and sudden default/unknown value
- Cross-system reconciliation

Quality result can block gold publication, quarantine partition, or warn according to severity. A failed pipeline must not silently publish zeros.

Assign dataset owner, SLO, runbook, lineage, and incident process.

## 29. Lineage and Catalog

Catalog records:

- Dataset/table/schema versions
- Owner/steward/classification
- Producer and downstream consumers
- Transformation code/config/input snapshots
- Freshness/quality status
- Retention and deletion policy
- Cost/usage

Column-level lineage helps identify impact of changing/removing sensitive fields. Backfill/deletion can find dependent datasets.

Lineage generated from job plans/config is stronger than manually maintained diagrams alone.

## 30. Privacy and Deletion

- Minimize direct identifiers; pseudonymize with controlled mapping.
- Classify fields at schema registration and block forbidden data.
- Separate identity mapping from broad analytics access.
- Encrypt and apply row/column/tenant policy.
- Audit query/export and prevent unrestricted download.
- Apply retention to raw, stream, curated, marts, cache, backups, and ML features.
- Deletion workflow finds subject partitions/files through index/manifest, rewrites/tombstones table snapshots, invalidates derived data, and records proof.
- Aggregate data may be retained only under policy if no longer identifiable.

Append-only object storage makes deletion a rewrite/tombstone/lifecycle problem, not one SQL `DELETE`.

## 31. Multi-Region Design

- Clients/services send to nearest/required regional collector.
- Regional logs absorb network partition and enforce residency.
- Event IDs are globally unique; central/lake ingest deduplicates replicated/retried events.
- Raw data lands regionally and replicates/aggregates per policy.
- Real-time regional metrics aggregate into global rollups with event-time semantics.
- Batch catalog/table snapshots coordinate global datasets.
- Region failure allows producer retries to another region only with same event IDs and declared residency.

Do not require cross-region synchronous acknowledgment for ordinary analytics events. Critical business facts should originate from server outbox and operational source reconciliation.

## 32. Security

- Authenticate producer/workload and derive tenant.
- Schema/event allowlist, payload/field classification, size/rate/cardinality quotas.
- Encrypt in transit/at rest and control keys by region/tenant.
- Least-privilege dataset/column/row access and separate production/raw zones.
- Secrets/PII scanning and quarantine.
- Signed immutable job artifacts and reviewed transformation code.
- Audit catalog, query, export, permission, retention, backfill, deletion changes.
- Protect against SQL/query resource abuse and untrusted UDFs.
- Sandbox connectors/parsers.
- Mask small cohorts/rare dimensions to avoid reidentification.

## 33. Observability and Data SLOs

- Producer/collector accepted, rejected, duplicate, sampled events
- Broker bytes/QPS/partition skew/consumer lag/retention headroom
- Raw landing freshness/completeness/checksum/small-file count
- Stream watermark/state/checkpoint/restart/backpressure
- Real-time versus corrected metric difference
- Batch duration/failure/retry and input/output snapshots
- Table freshness/quality/lineage status
- Query p95/scan bytes/cache/queue/failure
- Late-event distribution and dedupe rate
- Backfill impact/progress/parity
- Privacy deletion age/completeness
- Cost per tenant/event/dataset/query

Use canary events with known IDs and expected aggregates through end-to-end paths.

## 34. Reliability and Recovery

- Regional replicated event log with sufficient replay retention.
- Immutable raw object data/checksums/table manifests.
- Stream checkpoints and deterministic state recovery.
- Batch rerun from pinned snapshots/code.
- Versioned outputs and atomic catalog switch.
- Previous table versions retained for rollback within policy.
- Reconciliation against operational sources for critical facts.
- DR tests for region, broker, catalog, object store, and key compromise.

If curated data is wrong, stop publication, build corrected version, compare, and switch. Do not mutate reports silently without version/communication.

## 35. AWS Mapping Example

- API Gateway/ALB plus regional collectors, Kinesis/MSK for durable ingest
- Firehose or stream sinks to S3 raw zones
- Glue Data Catalog and open table formats on S3 for snapshot/schema management
- Flink on Managed Service for Apache Flink/EMR for streaming
- Glue/EMR/EKS batch engines for transformations/backfills
- Redshift/Athena/OpenSearch/other OLAP stores according to serving workload
- Step Functions/EventBridge for orchestration
- Lake Formation/IAM/KMS/Macie/security tooling and CloudWatch/OpenTelemetry

Managed services do not define event semantics, dedupe, late policy, or metric correctness.

## 36. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Client retries batch | Stable event IDs; raw may duplicate, curated/metrics dedupe by policy |
| Producer sends invalid schema | Per-record reject/quarantine and owner alert; main partitions continue |
| One partition is hot | Better key/salting for aggregate, split/repartition; preserve only required entity order |
| Stream job crashes after sink write | Transactional/idempotent upsert and checkpoint recovery; duplicate output harmless |
| Mobile event arrives three days late | Late policy updates corrected table/window or correction stream; provisional metric marked |
| Daily job produces bad output | Quality blocks publish; previous snapshot remains current |
| Small files explode | Compaction writes new snapshot then delayed old-file GC |
| Backfill consumes all I/O | Isolated resource/quotas/priority; fresh pipeline protected |
| Region fails | Same event IDs retry to allowed region; regional log/raw recover/replicate |
| Deletion requested | Lineage/index drives tombstone/rewrite across raw/curated/marts/features with audit |

## 37. Common Interview Mistakes

- Client analytics event as sole proof of payment/order
- No stable event ID/schema owner
- Claiming Kafka/stream makes arbitrary side effects exactly once
- Ingestion/processing time used for all business windows
- Infinite streaming dedupe state
- Raw frequency counts with duplicate/late/mobile skew ignored
- Partition object files by user ID or create tiny files
- Overwrite production tables during backfill
- Join historical events to current dimensions accidentally
- Dashboard zero when pipeline missing
- One compute queue for dashboards and backfills
- Privacy deletion only from warehouse, not raw/derived/features
- No real-time versus corrected metric contract

## 38. Five-Minute Interview Answer

> Producers generate stable event IDs and versioned business envelopes. Mobile SDKs batch/offline-retry; authoritative backend facts come from transactional outboxes. Regional collectors authenticate, validate schema/PII/time/size/quota, attach trusted observed time, and append to a partitioned durable log. At-least-once is expected, with entity-aware partitioning and bounded streaming dedupe.
>
> One sink lands immutable compressed raw/bronze object tables. Streaming jobs use event time, watermarks, checkpoints, and idempotent/upsert sinks to publish provisional five-minute aggregates with freshness. Batch jobs pin input snapshots, normalize/upcast, deterministically dedupe, perform point-in-time joins and quality/reconciliation, then atomically publish silver facts and gold marts. Real-time and corrected numbers are explicitly versioned.
>
> Object tables use coarse time/event partitions, columnar files, manifest snapshots, and safe compaction. Backfills write new versions under isolated capacity, compare, then switch. A semantic layer owns metric definitions. Regional ingestion avoids synchronous global dependence; global rollups deduplicate IDs. I monitor rejects/duplicates, broker lag/skew, raw completeness, watermarks/checkpoints, late distribution, real-time correction delta, quality/freshness, query cost, backfill, and deletion lineage.

## 39. Design Checklist

- Producer types, consumers, real-time/final accuracy, scale, retention clarified
- Event QPS/bytes/storage/amplification estimated
- Stable event envelope/schema ownership and exact units defined
- Client retry versus authoritative server outbox distinguished
- Regional ingestion, partition/order, and at-least-once semantics designed
- Dedup retention/business key and event-time/watermark/late policy explicit
- Streaming state/checkpoint/idempotent sink covered
- Raw/bronze, silver, gold, table snapshot, file compaction designed
- Incremental batch, point-in-time join, backfill/version switch included
- Semantic metrics, quality, lineage, query fairness covered
- Privacy deletion, security, multi-region, observability, DR addressed

## 40. Popular Interview Questions

1. **What fields should every analytics event have?**  
   Expected answer points: stable ID/type/schema, event/observed time, producer/version/tenant, entity/session refs, context, typed payload/units and ownership.
2. **Can the pipeline guarantee exactly once?**  
   Expected answer points: scoped engine guarantee for offsets/state/transactional sink; producer/external sinks still duplicate; stable IDs/idempotency/dedupe/reconcile.
3. **Event time versus processing time?**  
   Expected answer points: business occurrence versus arrival/processing; offline/late/skew, watermark and correction; store both.
4. **What is a watermark?**  
   Expected answer points: estimate of completeness before event time, closes windows with allowed lateness; late update/retract/correct/drop policy.
5. **How do you deduplicate ten billion events/day?**  
   Expected answer points: stable ID/business key, bounded streaming state based on duplicate delay, compact/partition, batch deterministic winner and very-late correction.
6. **How do you choose a stream partition key?**  
   Expected answer points: required per-entity/session/order ordering and distribution; avoid global/hot campaign key; salting for associative aggregate.
7. **Why keep immutable raw data?**  
   Expected answer points: replay bug fixes/new metrics/audit/reconciliation, decouple transformations; cost/privacy/retention/access controls.
8. **How do real-time and batch results agree?**  
   Expected answer points: shared definitions/schema, provisional watermark, batch corrected dedupe/late/reconcile, compare delta/version and publish correction.
9. **How do you avoid object-store small files?**  
   Expected answer points: buffer/batch writes, compaction with snapshot atomicity, target sizes, delayed GC; no file per event/microbatch.
10. **How are historical dimension joins correct?**  
    Expected answer points: essential event snapshot or slowly changing version/effective interval and point-in-time join; not current profile blindly.
11. **How do backfills work safely?**  
    Expected answer points: pin input/code/config, isolate resources, checkpoint, new output version, quality/parity, atomic switch/rollback/lineage.
12. **How do you ensure data quality?**  
    Expected answer points: schema/range/unique/ref/invariant/volume/freshness/reconcile tests, owner/SLO, block/quarantine not silent zero.
13. **How do queries scale?**  
    Expected answer points: columnar partition pruning/stats/clustering, aggregates/cache, separate workload queues/limits, semantic layer, snapshot/freshness.
14. **How do you delete user data from an append-only lake?**  
    Expected answer points: identity/index/lineage, tombstone/rewrite snapshots and derived data, key/lifecycle/backups, audit/proof; minimize first.
15. **What should be monitored?**  
    Expected answer points: ingest reject/dup, log lag/skew, raw completeness, watermark/checkpoint, batch/quality/freshness, correction delta, query/backfill/deletion/cost.
