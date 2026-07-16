# Design a Logging and Monitoring System

This mock interview designs a multi-tenant observability platform for logs, metrics, traces, dashboards, and alerts. The key ideas are nonblocking collection, durable buffered ingestion, signal-specific storage, high-cardinality control, event-time handling, tiered retention, fair queries, alert evaluation independent from dashboards, and protecting production applications when telemetry infrastructure is unhealthy.

## 1. Interview Prompt

> Design a centralized logging and monitoring system for thousands of services. Engineers should search logs, query metrics, inspect traces, build dashboards, and receive alerts.

## 2. Clarifying Conversation

**Candidate:** Are logs, metrics, and traces all required, and should the platform ingest from multiple regions/accounts?

**Interviewer:** Yes. It is multi-tenant and global. Prioritize metrics/alerts and recent logs during overload.

**Candidate:** What scale and retention?

**Interviewer:** Five petabytes of raw logs/day, 100 million metric samples/second, 20 million spans/second. Keep searchable logs for seven days, metrics for thirteen months with downsampling, and raw cold data for compliance tiers.

**Candidate:** What query and alert latency?

**Interviewer:** Recent logs searchable within 30 seconds, metrics within 10 seconds, critical alerts evaluated every 15 seconds. Dashboard p95 under two seconds for normal bounded queries.

**Candidate:** Can telemetry ever block application requests?

**Interviewer:** No, except an explicitly configured tiny local audit buffer/path. Normal observability must degrade locally rather than take the service down.

## 3. Functional Requirements

- Collect structured/unstructured logs, metric samples, and spans.
- Enrich with service, environment, region, host/pod, tenant, trace context.
- Buffer, batch, compress, route, and retry telemetry.
- Search recent logs and retrieve cold historical data.
- Query time-series metrics with labels and aggregations.
- Retrieve traces by trace ID and search sampled trace metadata.
- Build dashboards and saved queries.
- Define recording rules, SLOs, and alerts with notification routing.
- Enforce tenant quotas, retention, access, redaction, and cost attribution.
- Support replay/reindex and disaster recovery.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Application isolation | Async local agent/collector, bounded buffers, drop policy |
| Ingest durability | Regional durable log/stream before expensive indexing |
| Freshness | Streaming consumers and event-time watermarks |
| Query scale | Separate ingest/query compute, partition pruning, tiered indexes |
| Tenant isolation | Auth, quotas, fair scheduling, separate cells where needed |
| Cost | Compression, sampling, label/cardinality governance, lifecycle |
| Alert reliability | Independent evaluator/state, no dashboard dependency |
| Security | Redaction, encryption, immutable audit, least privilege |

## 5. Scale Estimation

Logs:

~~~text
5 PB/day / 86,400 ~= 58 GB/second raw average
at 4:1 compression ~= 14.5 GB/second compressed average
~~~

Metrics:

~~~text
100 million samples/second
at 16 bytes raw value+timestamp alone = 1.6 GB/second
labels/index/WAL/replication add much more
~~~

Traces:

~~~text
20 million spans/second x assumed 500 bytes
= 10 GB/second before compression/replication
~~~

At this scale, one global cluster is an unacceptable bottleneck and failure domain. Regional/cell ingestion and tiered storage are mandatory. Search indexing every raw field is economically impossible.

## 6. Signal Differences

| Signal | Shape | Primary access |
|---|---|---|
| Logs | Irregular event/text | Search/filter around time/service/trace |
| Metrics | Numeric time series + bounded labels | Range aggregation and alert evaluation |
| Traces | Causally linked spans | Trace ID retrieval and sampled attribute search |

Do not force all signals into one identical storage/index format. Correlate them through resource attributes, time, trace/span IDs, deployment version, and service identity.

## 7. Telemetry Data Model

### Common resource

~~~text
tenant_id
service.name
service.version
environment
region/zone
host/container/pod identity
telemetry schema version
~~~

### Log record

~~~text
event_time, observed_time, severity, body,
trace_id, span_id, structured attributes
~~~

### Metric sample

~~~text
metric_name + canonical label set -> timestamp, value/type
~~~

### Span

~~~text
trace_id, span_id, parent_span_id, start, duration,
service/operation, status, events, attributes
~~~

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    APP["Applications/hosts"] --> AG["Local agents/SDKs"]
    AG --> RC["Regional collectors"]
    RC --> ING["Authenticated ingest gateways"]
    ING --> BUS["Partitioned durable ingest log"]
    BUS --> LP["Log processors/indexers"]
    BUS --> MP["Metric ingest/compactors"]
    BUS --> TP["Trace processors/samplers"]
    LP --> LS[("Hot log index + object chunks")]
    MP --> TS[("Time-series store")]
    TP --> TR[("Trace store/index")]
    BUS --> RAW[("Compressed object archive")]
    Q["Query frontend"] --> LS
    Q --> TS
    Q --> TR
    AL["Rule/alert evaluators"] --> TS
    AL --> N["Alert router/notifications"]
~~~

Durable ingest log/archive decouples producers from each storage pipeline and enables replay.

## 9. Collection Path

### Application SDK

Creates structured signal and batches asynchronously. It should not perform a remote write per request.

### Node/sidecar agent

Reads stdout/files/system metrics, adds resource metadata, buffers, compresses, and forwards. One node agent reduces per-pod overhead; sidecar gives stronger per-workload isolation at higher cost.

### Regional collector

Receives standard protocol, authenticates, validates, applies redaction/sampling/routing, and exports to durable ingest.

Agents retain bounded disk spool for short outage. Once full, apply priority-aware drop and local metrics rather than consume all host disk.

## 10. Protecting the Application

Telemetry failure policy:

1. Nonblocking in-memory batch queue.
2. Bounded local disk spool.
3. Retry with backoff/jitter under budget.
4. Reduce sampling/drop low-priority debug logs/spans.
5. Preserve critical application metrics and security audit according to separate policy.
6. Emit local drop counters and health signal through independent/next-success path.

Never synchronously wait for central log acknowledgment in an ordinary request. Logging should not create recursive logging loops when its exporter fails.

Audit events may require a dedicated durable local/transactional outbox, not assumptions about normal debug-log delivery.

## 11. Ingestion Gateway

Responsibilities:

- mTLS/workload identity and tenant resolution
- Payload/schema/size/time validation
- Compression and batch limits
- Rate/cardinality quotas
- Resource enrichment from trusted metadata
- Redaction/drop rules
- Routing by signal/tenant/region
- Backpressure response and sampled acknowledgments

Partition durable bus by tenant plus stream/series hash while avoiding one giant tenant hot partition. Preserve order only where needed, such as one log stream or metric series; no global telemetry order.

## 12. Backpressure and Priority

When downstream indexers lag:

- Durable stream absorbs finite burst.
- Scale consumers within storage limits.
- Increase batch/compression.
- Pause expensive enrichment/index fields.
- Sample/drop low-priority debug and successful traces.
- Protect metric/alert and security tiers.
- Enforce tenant quotas/fairness.
- Reject with explicit retry guidance before queues become unrecoverable.

Recovery rate is bounded. Draining petabytes of backlog at full speed can overload storage and delay fresh alert data; use separate fresh/backfill lanes.

## 13. Log Pipeline

Log processor:

1. Parse known formats safely; retain raw body/reference.
2. Normalize timestamp/severity/service fields.
3. Redact secrets/PII and classify retention.
4. Derive a small allowed set of indexed fields.
5. Group into compressed time/tenant/service chunks.
6. Write immutable object chunk.
7. Write metadata/inverted index pointing to chunk ranges.

Indexing every JSON field causes mapping/cardinality explosion. Default index fields such as time, tenant, service, severity, trace ID, deployment; keep other attributes in columnar/chunk payload and scan only pruned candidates.

## 14. Log Storage Tiers

### Hot

Recent hours/day, rich index, low-latency query.

### Warm

Several days/weeks, compressed object chunks with sparse index; slower query.

### Cold/archive

Object storage, coarse partition manifest, restored/scanned asynchronously.

Lifecycle is metadata/state movement, not necessarily copying every object among databases. Query frontend plans across tiers and makes latency/cost visible.

Deleting hot index does not delete archive; retention/deletion must target every copy.

## 15. Metrics Time-Series Storage

A time series is identified by metric name plus canonical labels:

~~~text
http.server.duration{service="orders",route="/orders/{id}",status="2xx"}
~~~

Ingest path:

- Hash series ID to owner shard.
- Append samples to write-ahead log/head block.
- Compress timestamp/value sequences.
- Periodically seal immutable blocks to object storage.
- Build label/series postings index.
- Compact small blocks and apply retention/downsampling.

Query fanouts only to time/tenant/shards containing selected series, then merges aggregates.

## 16. Metric Types and Aggregation

- **Counter:** monotonic except reset; query rate/increase.
- **Gauge:** current arbitrary value.
- **Histogram:** bucket/count/sum or native distribution; mergeable latency distribution.
- **Summary/quantile:** client-calculated quantiles often cannot aggregate correctly across instances.

For p99 across a fleet, aggregate histograms/distributions then compute quantile. Averaging instance p99 values is mathematically wrong.

Recording rules precompute expensive common expressions at fixed intervals, reducing dashboard/alert load.

## 17. Cardinality Problem

Series count approximates Cartesian product of label values:

~~~text
100 services x 100 routes x 5 statuses x 20 regions
= 10 million series
~~~

Adding `user_id` can multiply by millions and destroy memory/index/ingest.

Controls:

- Allowlisted label keys and bounded values
- Normalize route templates, never raw URL IDs
- Reject/drop/hash high-cardinality labels
- Per-tenant active-series quota and cardinality estimator
- Top offenders and cost attribution
- Put request/user/message IDs in logs/traces, not metric labels
- Time-limited diagnostic exceptions with ownership

Cardinality is a design/API concern, not only a storage tuning issue.

## 18. Trace Pipeline and Sampling

Head sampling decides near request start:

- Cheap and immediate
- Cannot know final latency/error

Tail sampling buffers/collects span summaries until trace completes or deadline:

- Keep errors, slow traces, rare routes, policy-important tenants
- Better diagnostic value
- More collector memory/state and cross-node trace routing

Use trace ID hash to send spans of one trace to the same tail-sampler owner. Incomplete/late spans need timeout policy.

Store full sampled spans by trace ID and index selected attributes. Do not promise full tracing of every request at 20 million spans/second without cost justification.

## 19. Context Correlation

Services propagate trace context across HTTP, gRPC, messages, and jobs. Logs include active trace/span IDs. Metrics attach exemplars linking a measurement bucket to sampled trace.

Async messaging needs producer/consumer links rather than pretending the consumer span is always a synchronous child.

Correlation ID can complement trace ID for business workflow, but validate/sanitize external values and generate trusted internal IDs. Do not use unbounded IDs as metric labels.

## 20. Event Time and Clock Skew

Store:

- Event timestamp from producer
- Observed/ingest timestamp at collector
- Optional monotonic duration from process

Problems:

- Host clock skew/future timestamps
- Offline agents send late logs
- Metrics arrive out of order
- Trace parent appears after child

Use time synchronization, validate unreasonable skew, event-time windows/watermarks, and late-data policy. Query UI can expose observed time. Never sort distributed causality solely by wall-clock timestamps.

## 21. Query Architecture

~~~mermaid
flowchart LR
    U["UI/API clients"] --> QF["Query frontend"]
    QF --> AUTH["Auth, quota, query guard"]
    AUTH --> PLAN["Planner / metadata catalog"]
    PLAN --> QC["Result/cache"]
    PLAN --> S1["Hot store queriers"]
    PLAN --> S2["Object/warm queriers"]
    S1 --> M["Merge/aggregate"]
    S2 --> M
    M --> QF
~~~

Frontend:

- Parses/validates query and tenant scope.
- Estimates time range/series/chunk cost.
- Splits by time/shard.
- Enforces timeout, row/byte/cardinality limits.
- Fair-schedules interactive, dashboard, alert, and batch queries.
- Caches immutable/range results where safe.

One unbounded regex over seven days must not starve alerts and on-call dashboards.

## 22. Log Search

Efficient query includes selective indexed predicates:

~~~text
tenant = payments
time = last 15 minutes
service = checkout
severity >= ERROR
trace_id = optional
body contains "provider timeout"
~~~

Planner uses index to identify chunks, then scans/decompresses candidate columns/body. Leading wildcard/full regex across huge range is expensive and subject to guardrails or asynchronous job.

Live tail is a filtered stream subscription with rate/sample limits, not repeated full queries.

## 23. Dashboards

- Versioned dashboard definitions in durable config store.
- Templated variables with bounded allowed values.
- Parallel panels under overall deadline/concurrency.
- Query-result caching and recording rules.
- Show data freshness/partial-error status.
- Avoid auto-refresh faster than data resolution.
- Attribute cost to tenant/dashboard/query.

A dashboard must not silently show zero when data is missing. Distinguish zero, no data, stale, partial, and query error.

## 24. Alert Evaluation

Alert rule includes:

~~~text
expression
evaluation interval/window
for-duration
labels/annotations/runbook
no-data/error behavior
severity/owner
notification policy
~~~

Evaluators shard rules by tenant/rule ID with leases or deterministic ownership and replicate/checkpoint alert state.

State:

~~~text
INACTIVE -> PENDING -> FIRING -> RESOLVED
~~~

The `for` duration reduces transient noise but delays detection. Evaluate from authoritative metric blocks/head with freshness and avoid depending on dashboard frontend.

## 25. Alert Delivery and Noise Control

Alert router provides:

- Grouping related instances
- Deduplication by alert fingerprint
- Inhibition (root cause suppresses dependents)
- Silence/maintenance windows with expiry/audit
- Routing by team/severity/service
- Retry/provider failover
- Escalation and acknowledgment integrations

Notification delivery can duplicate; incident system deduplicates. Alert state remains in monitoring platform.

Monitor alert pipeline itself with independent dead-man signal. Avoid circular dependency where the only alert for monitoring failure relies on failed path.

## 26. SLI/SLO and Error Budgets

SLI calculations use well-defined good/valid event counters or histograms:

~~~text
availability SLI = successful eligible requests / eligible requests
latency SLI      = requests below threshold / eligible requests
~~~

SLO defines target/window; error budget is tolerated bad fraction. Store rule/version and handle missing/late telemetry conservatively.

High-cardinality raw events can be aggregated into low-cardinality service-level SLI streams near ingestion to protect critical alerting from broad query load.

## 27. Multi-Tenancy and Fairness

- Tenant identity from authenticated workload, not payload claim.
- Separate quotas for bytes, samples, active series, spans, index fields, retention, query CPU/bytes/concurrency.
- Fair queues for ingestion and queries.
- Per-tenant encryption/access/retention policy.
- Dedicated cells for giant/compliance tenants.
- Cost attribution and pre-ingest estimates.

One tenant's cardinality explosion or broad query should throttle that tenant without dropping every platform metric.

## 28. Schema Evolution

- Version semantic conventions and field types.
- Reject/quarantine incompatible type changes in indexed fields.
- Preserve raw payload for reprocessing where policy allows.
- Index aliases/migrations for renamed fields.
- Dual-read/dual-write only during bounded migration.
- Dashboard/rule tests against schema versions.

Changing `latency` from milliseconds integer to seconds string without versioning makes historical queries wrong.

## 29. Retention, Deletion, and Reindex

Retention by tenant/signal/class:

- Hot searchable interval
- Warm/cold object interval
- Downsampling interval
- Legal hold

Deletion creates tombstone/job across hot index, object chunks, replicas, caches, and derived aggregates according to policy. Immutable storage may require crypto-shredding/key/lifecycle design.

Reindex reads raw/object chunks into a new versioned index, verifies counts/checksums/query parity, then switches catalog pointer. Keep capacity isolated from live ingest.

## 30. Security and Privacy

- mTLS/workload identity and tenant authorization.
- Encrypt transport/storage and manage keys by policy.
- Redact secrets, tokens, passwords, payment data, and sensitive personal fields before central persistence where possible.
- Structured logging allowlists beat regex-only cleanup.
- Field/tenant/role-level query access and audited break-glass.
- Signed collector/config updates and least-privilege exporters.
- Protect query injection/resource abuse with parser and limits.
- Immutable audit trail for config, alert, retention, access, silence, export.
- Prevent telemetry endpoint from becoming exfiltration tunnel.
- Regional residency and deletion across all tiers.

Assume logs contain accidental secrets despite policy; access and retention still matter.

## 31. Multi-Region and Disaster Recovery

- Regional collectors and durable streams keep telemetry near producers.
- Regional hot stores/evaluators serve local incidents with low latency.
- Global query frontend federates selected regions under deadline.
- Object archives replicate according to retention/residency.
- Critical global SLO aggregates consume regional rollups, not all raw samples.
- Region failure must not cause applications to block; agents buffer/drop by policy.
- Alert ownership fails over with leases/checkpoints and dedupe fingerprint.

Cross-region duplication is acceptable; missing critical alerts is not. Deduplicate at event/rule/notification boundaries.

## 32. Cost Controls

Largest levers:

- Drop debug/noisy signals at source.
- Structured logs and selective indexing.
- Metric label governance and recording rules.
- Trace sampling/tail policy.
- Compression, columnar chunks, immutable object storage.
- Tiered retention and downsampling.
- Query quotas, result cache, asynchronous broad searches.
- Cost attribution by source/team.

Charging teams only for stored bytes ignores index CPU, active series memory, query scans, and egress.

## 33. AWS Mapping Example

- OpenTelemetry SDKs/Collectors or agents for collection/enrichment
- Kinesis/MSK for partitioned durable ingestion
- S3 for compressed raw/cold signal blocks and replay
- OpenSearch for selected hot log/index workloads after shard/mapping design
- Amazon Managed Service for Prometheus/CloudWatch metrics where fit, or custom TSDB tiers
- X-Ray/OpenTelemetry-compatible trace backends where fit
- Athena/EMR/Glue for cold queries/reindex, DynamoDB/Aurora for metadata/config
- SNS/incident integrations for alerts, KMS/IAM/CloudWatch for platform operations

At this scale, expect multiple cells/tier-specific systems rather than one managed cluster.

## 34. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Central ingest unreachable | Agent batches/disk-spools bounded, backoff/jitter, drops by priority; app continues |
| One tenant floods logs | Tenant quota/fair queue; other tenants and critical signals continue |
| Metric label cardinality explodes | Reject/drop offending label/series, alert owner, protect TSDB memory |
| Indexer lags | Durable bus/archive retained; fresh/critical lane prioritized; search freshness metric |
| Hot log index fails | Query warm/raw slower; ingest continues to durable stream/archive |
| Trace is incomplete | Tail sampler deadline and partial marker; do not wait forever |
| Dashboard query is unbounded | Estimate/limit/async job; alerts use separate evaluator resources |
| Alert evaluator fails | Lease/checkpoint failover; dedupe notification, dead-man signal |
| Bad schema rollout | Quarantine/type version, rollback collector/index alias |
| Region fails | Local agents buffer/drop, DR/global queries use surviving regions; alert ownership recovers |

## 35. Common Interview Mistakes

- One database/index for logs, metrics, and traces
- Synchronous remote logging from request path
- Unbounded agent disk spool
- Indexing every JSON field
- User/request ID as metric label
- Averaging p99 values across instances
- Storing every trace with no sampling/cost estimate
- Dashboard system also being sole alert evaluator
- No tenant query/ingest fairness
- Showing zero when telemetry is missing
- No event-time/clock-skew/late-data policy
- Retention only deletes hot index, not archive
- Monitoring platform has no independent monitoring/dead-man path

## 36. Five-Minute Interview Answer

> Applications emit structured logs, metrics, and spans asynchronously to bounded local agents/collectors. Agents batch/compress and use a short disk spool; when central systems fail they back off and drop low-priority data rather than block production. Regional authenticated gateways enforce tenant/schema/cardinality/redaction policy and append to a partitioned durable ingest log plus object archive.
>
> Signal-specific consumers build storage: logs become compressed chunks with selective indexes and hot/warm/cold tiers; metrics use per-series WAL/head blocks, compressed immutable blocks, postings indexes, recording rules and downsampling; traces use trace-ID routing and head/tail sampling. A guarded query frontend plans/prunes/fair-schedules across tiers. Critical alert evaluators have independent resources/state and route grouped, deduplicated notifications.
>
> Regions ingest and alert locally; global queries federate and global SLOs use rollups. High cardinality, hot tenants, query cost, and storage lifecycle are first-class quotas. Reindex/replay builds a new immutable version before switch. I monitor ingest drops/spool, stream/index freshness, active series/cardinality, trace sampling/completeness, query bytes/latency, alert evaluation/no-data/delivery, and tenant cost. Every tier applies encryption, redaction, access audit, retention, and deletion.

## 37. Design Checklist

- Signals, regions, tenants, retention, freshness, query, alert priority clarified
- Raw rates/storage/cardinality magnitude estimated
- App/agent isolation and bounded degradation defined
- Regional durable ingest and signal-specific pipelines designed
- Log index fields and hot/warm/cold tiers explicit
- Metric series, histogram, cardinality, blocks/compaction/downsample covered
- Trace context and head/tail sampling explained
- Event/observed time and late/skew handling included
- Query guard/fairness/cache and missing-data semantics designed
- Alert evaluation/state/routing/dead-man independent from dashboards
- Multi-tenant quota, security, lifecycle, reindex, multi-region DR addressed

## 38. Popular Interview Questions

1. **How do you ensure logging never takes down an application?**  
   Expected answer points: async bounded queue, local agent/batch, bounded disk spool, backoff, priority drop, no recursive/synchronous remote wait; audit separate.
2. **Why use a durable ingest log?**  
   Expected answer points: decouple producers/storage, absorb finite bursts, replay/reindex, independent consumers; retention/backpressure still required.
3. **Why not store logs, metrics, and traces in one system?**  
   Expected answer points: different data/access/compression/index/retention; correlate IDs/resource but optimize signal-specific stores.
4. **How are logs indexed cost-effectively?**  
   Expected answer points: selective stable fields, compressed immutable chunks, sparse/inverted metadata, candidate scan; avoid every JSON field.
5. **What is metric cardinality?**  
   Expected answer points: unique label-set series product, memory/index/ingest explosion; allowlist/normalize/quota/cardinality estimator, IDs in logs/traces.
6. **How do you calculate fleet p99?**  
   Expected answer points: merge histograms/distributions then quantile; do not average per-instance p99; bucket accuracy trade-off.
7. **Head versus tail trace sampling?**  
   Expected answer points: early cheap/no outcome versus buffer/routing and retain errors/slow/rare; trace ID owner/deadline/partial.
8. **How do hot, warm, and cold logs work?**  
   Expected answer points: recent rich index, compressed sparse warm, object archive async; query planner/lifecycle/retention all copies.
9. **How do you handle late/out-of-order telemetry?**  
   Expected answer points: event and observed time, sequence where present, watermark/late policy, clock validation; no global timestamp order assumption.
10. **How do alerts remain reliable?**  
    Expected answer points: independent evaluator shards/state/checkpoints, freshness/no-data semantics, grouping/dedupe/inhibit/retry, dead-man outside path.
11. **How do you protect tenants from each other?**  
    Expected answer points: authenticated tenant, ingest/cardinality/retention/query quotas, fair queues, cells/dedicated tier, cost attribution.
12. **How do you query petabytes quickly?**  
    Expected answer points: narrow time/tenant/index predicates, partition/chunk pruning, parallel bounded query, recording rules/cache, async broad query.
13. **How does reindexing work?**  
    Expected answer points: read raw immutable chunks, build new version isolated, verify counts/query/checksum, atomically switch catalog, rollback.
14. **What security problems do logs create?**  
    Expected answer points: accidental secrets/PII/exfiltration, source redaction/allowlist, encryption/least privilege/audit, retention/deletion and break-glass.
15. **What should monitor the monitoring system?**  
    Expected answer points: independent black-box probes/dead-man alert path, agent drop/spool, ingest freshness, query/alert checks; avoid circular dependency.
