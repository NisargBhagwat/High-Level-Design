# Design an Ad Impression, Click, and Conversion Tracking System

This mock interview designs a global advertising measurement system. It records impressions, redirects clicks with minimal latency, ingests conversions, deduplicates transport retries, detects fraud, attributes conversions under versioned rules, computes provisional and billable aggregates, and reconciles events with campaign budgets and financial ledgers.

## 1. Interview Prompt

> Design an ad click tracking system. It should track impressions, clicks, and conversions for campaigns at internet scale and support reporting and billing.

## 2. Clarifying Conversation

**Candidate:** Am I designing ad selection/auction or measurement after an ad is selected?

**Interviewer:** Focus on measurement. Assume an ad server returns a signed tracking token and destination URL reference.

**Candidate:** Which events and pricing models matter?

**Interviewer:** Impression, click, and conversion. Support CPM, CPC, and CPA-like reporting/billing.

**Candidate:** How exact and how fast?

**Interviewer:** Advertiser dashboards may be provisional within five minutes. Daily billing must be deduplicated, fraud-adjusted, reproducible, and reconciled.

**Candidate:** What scale?

**Interviewer:** 100 billion impressions, one billion clicks, and 100 million conversions/day, with 10x campaign bursts.

**Candidate:** What attribution model?

**Interviewer:** Start with last eligible click within a configurable window. Discuss view-through and multi-touch as extensions.

## 3. Functional Requirements

- Record impression beacons/events.
- Redirect valid clicks quickly to approved destination.
- Record click event durably enough for reporting/billing policy.
- Accept server/client conversion events idempotently.
- Join events to campaign, creative, publisher, placement, and user/device privacy-safe context.
- Deduplicate retries and classify raw, valid, invalid, and billable events.
- Detect bot/replay/click-farm/anomalous activity.
- Attribute conversions under versioned rules/windows.
- Produce near-real-time dashboards and daily corrected billing tables.
- Enforce budgets/frequency caps through downstream near-real-time signals.
- Reconcile ad-server delivery, tracking, advertiser conversion, and financial records.

Out of scope: ad auction/ranking, advertiser billing UI, payment collection, and detailed fraud-ML algorithms.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Click latency | Redirect p99 below 50 ms at edge/region |
| Availability | Tracking failure should not unnecessarily block safe redirect |
| Durability | Raw accepted events retained for replay/audit according to policy |
| Correctness | Stable IDs, event-time, versioned validity/attribution/billing |
| Scale | Millions of events/second and campaign hot keys |
| Fraud resistance | Signed tokens, rate/risk signals, corrected classification |
| Privacy | Consent, minimization, pseudonymization, retention/deletion |
| Reproducibility | Immutable raw inputs and rule/model/reference versions |

## 5. Scale Estimation

~~~text
100 billion impressions/day ~= 1.16 million/second average
10x peak                  ~= 11.6 million/second

1 billion clicks/day      ~= 11,600/second average
100 million conversions/day ~= 1,160/second average
~~~

If an impression envelope averages 300 bytes compressed:

~~~text
100 billion x 300 bytes = 30 TB/day impressions alone
~~~

Indexes, replication, click/conversion context, fraud features, and derived aggregates multiply storage. The redirect service QPS is smaller than impression ingestion, but latency/business impact is higher.

## 6. Event Identity and Semantics

### Impression opportunity versus viewable impression

Ad response/markup rendered does not necessarily mean user viewed it. Define event:

- Served impression
- Rendered impression
- Viewable impression under product measurement rule

### Click

Raw redirect request can include bots, prefetchers, refreshes, duplicates, and invalid tokens. Keep raw click and derive valid/billable click.

### Conversion

Business action such as purchase/signup. Server-authoritative conversion is stronger than a browser pixel.

Do not use one `count` without event definition/version.

## 7. Core Entities

~~~text
Campaign(campaign_id, advertiser_id, pricing_model, budget,
         start/end, state, policy_version)
Creative(creative_id, campaign_id, destination_ref, state, version)
AdOpportunity(opportunity_id, campaign/creative/publisher/placement,
              issued_at, token_version, expiry)
RawEvent(event_id, type, event_time, observed_time,
         opportunity/click/conversion refs, context, payload_ref)
Click(click_id, opportunity_id, state RAW|VALID|INVALID|BILLABLE,
      reason/rule_version, event_time)
Conversion(conversion_id, advertiser_id, type, value_minor,
           currency, state, occurred_at, source)
Attribution(conversion_id, touch_id, model_version, credit, window)
BillingFact(fact_id, advertiser/publisher/campaign, event_ref,
            pricing_model, amount_minor, state, rule_version)
~~~

## 8. Tracking Token

Ad server issues compact signed/encrypted token or opaque reference containing/binding:

~~~text
opportunity_id
campaign/creative/publisher/placement IDs or lookup reference
destination identifier (not arbitrary client URL)
issued/expiry time
nonce/token version
privacy/consent/market context
signature/MAC
~~~

Tracker validates signature, expiry, key version, and approved destination. Clients cannot change campaign/publisher/destination to steal credit or create open redirect.

Avoid huge tokens in URLs; they leak through logs/referrers. Use minimal opaque ID where lookup latency/cache permits.

## 9. APIs and Endpoints

### Impression beacon

~~~http
GET /i.gif?t={signed-token}&e={event-id}
-> 1x1 response or 204
~~~

`POST`/batch/beacon transport may be preferable for richer clients.

### Click redirect

~~~http
GET /c?t={signed-token}&click_id={client-or-server-id}
-> 302 Location: https://approved-advertiser.example/landing?...
~~~

### Server conversion

~~~http
POST /v1/conversions
Idempotency-Key: advertiser8-order842-purchase

{
  "advertiserId": "adv-8",
  "conversionId": "order-842-purchase",
  "type": "PURCHASE",
  "occurredAt": "2026-07-17T10:22:00Z",
  "valueMinor": 12500,
  "currency": "INR",
  "clickId": "clk-91"
}
~~~

Conversion endpoint strongly authenticates advertiser/server and validates ownership.

## 10. High-Level Architecture

~~~mermaid
flowchart LR
    AD["Ad server/publisher clients"] --> EDGE["Global tracking edge"]
    EDGE --> VAL["Token/destination validator"]
    VAL --> RED["Click redirect"]
    EDGE --> BUS["Regional durable event log"]
    ADV["Advertiser servers/SDKs"] --> CONV["Conversion API"]
    CONV --> BUS
    BUS --> RAW[("Immutable raw event lake")]
    BUS --> STR["Stream validation/fraud/aggregates"]
    STR --> RT[("Real-time reporting/budget store")]
    RAW --> BAT["Daily correction/attribution/billing"]
    BAT --> FACT[("Curated billable facts/warehouse")]
    FACT --> REC["Reconciliation/ledger export"]
~~~

Click redirect and event processing are decoupled enough that analytics backlog does not add user navigation latency.

## 11. Impression Flow

1. Client/ad markup triggers beacon when defined condition occurs.
2. Edge validates token cheaply and assigns/accepts stable event ID.
3. Attach trusted observed time, network/agent risk signals, consent/region.
4. Append to regional buffered/durable log according to measurement tier.
5. Return tiny cache-controlled response quickly.
6. Stream processors classify, deduplicate, aggregate, and feed budget/frequency systems.
7. Raw event lands immutably for correction/replay.

Beacon can be blocked/lost; impression counts are measurement under defined collection method, not omniscient truth.

## 12. Click Redirect Flow

~~~mermaid
sequenceDiagram
    participant B as Browser/app
    participant E as Tracking edge
    participant C as Local cache/config
    participant Q as Event buffer/log
    B->>E: GET click token
    E->>E: Validate signature, expiry, abuse, URL policy
    E->>C: Resolve approved destination/context
    E->>Q: Nonblocking/bounded durable click append
    E-->>B: 302 approved destination
~~~

Durability-latency policy choices:

- Wait for regional durable append before redirect: stronger click record, adds latency/availability dependency.
- Write to replicated local/edge buffer and redirect: lower latency, small loss risk during catastrophic edge failure.
- Redirect even if telemetry unavailable for valid token: best UX, measured click can be lost.

For billable CPC, a fast regional replicated append with tight deadline and fallback policy is defensible. State the loss/latency contract.

## 13. Open Redirect Prevention

Never redirect to an arbitrary `url=` parameter supplied by browser.

Options:

- Signed token binds exact normalized destination.
- Token references creative/destination in low-latency cache.
- Allowlisted HTTPS domains/path policy by advertiser/creative version.

Revalidate destination on creative change/takedown. Block `javascript:`, data, internal/private schemes, CRLF/header injection, and malformed international domains.

An invalid/expired token returns safe error/interstitial, not supplied destination.

## 14. Raw vs Unique vs Valid vs Billable

Keep classifications separately:

~~~text
raw click:       received redirect request
unique click:    deduped under reporting key/window
valid click:     passes token/policy/basic fraud rules
billable click:  valid and satisfies contract/pricing/rule version
~~~

A user can legitimately click the same ad twice. Event dedupe should remove transport duplicate/replay, not every repeated behavior. Billing uniqueness might be `(opportunity_id, user/device risk identity, time window)` depending contract.

Rules are versioned so historical reports explain why an event was excluded.

## 15. Event Deduplication

Sources:

- Browser retry/double navigation
- Beacon retry
- Broker replay
- SDK offline resend
- Provider/advertiser conversion retry
- Malicious token replay

Layers:

- Stable event/click/conversion ID idempotency
- Token nonce/opportunity reference
- Bounded stream event-ID state
- Batch deterministic dedupe
- Business billing uniqueness rule

Do not rely only on IP+timestamp; NAT/proxies collide and attackers rotate. Retain raw events for fraud while curated facts choose one billable result.

The trade-off is that aggressive online deduplication and fraud blocking reduce immediate overcounting, but can reject legitimate repeated behavior and cannot use future evidence. Preserve immutable raw events and publish versioned corrected billing facts so later decisions remain explainable.

## 16. Conversion Ingestion

Prefer server-to-server events for purchases:

1. Authenticate advertiser and authorize conversion namespace.
2. Validate idempotency key/request hash, amount/currency/type/time.
3. Verify click/opportunity reference belongs to advertiser/campaign if supplied.
4. Persist/append durable conversion.
5. Return stable accepted ID.
6. Attribution runs asynchronously and can update when late touches arrive within correction window.

Browser pixels are weaker and may be blocked/forged. Mark source/trust level. Never accept client-supplied purchase value as billing/ROI truth without advertiser/server validation.

## 17. Attribution

Last-click example:

~~~text
conversion at T
eligible clicks by same privacy-safe subject/advertiser
within 7 days and before T
choose latest valid click
~~~

Need:

- Identity/linking policy and consent
- Event-time ordering
- Attribution window and timezone
- Campaign/creative eligibility
- Click/view priority
- Cross-device limitations
- Model/version
- Late correction cutoff

Attribution is a business model, not natural truth. Store selected touch and rule version; retain enough evidence to recompute under permitted retention.

## 18. View-Through and Multi-Touch Extensions

### View-through

Use eligible viewable impression when no eligible click, usually shorter window. Higher fraud/measurement uncertainty.

### Multi-touch

Allocate credit among touches with model (linear, position/time decay, data-driven):

~~~text
sum(attribution credits for conversion) = 1.0
~~~

Reporting attribution credit and billing event are separate. A model change can restate analytics but should not retroactively change invoices without contractual process.

## 19. Event Time and Late Data

Store event and observed time. Mobile/browser/advertiser conversions may arrive late.

Real-time dashboard uses watermark/allowed lateness and marks provisional. Daily job reprocesses overlap (for example attribution window plus late margin) and publishes corrections.

Clock abuse/skew:

- Signed opportunity issue time is trusted.
- Collector observed time is trusted.
- Client event time is bounded/flagged.
- Server conversion time has higher trust than browser time.

Attribution cannot select a click after conversion event time, while processing arrival can be later.

## 20. Stream Processing

Real-time jobs:

- Validate/normalize token context
- Bounded dedupe
- Basic bot/risk classification
- Aggregate impressions/clicks/conversions by minute/campaign/publisher
- Budget pacing consumption estimates
- Frequency-cap state/signals
- Anomaly/fraud features
- Real-time attribution preview

Partition event stream by opportunity/user/campaign according to operation. Campaign is hot; use salted partial aggregates:

~~~text
(campaign_id, minute_bucket, salt)
-> partial counts
-> second-stage campaign total
~~~

## 21. Campaign Hot Keys

A global campaign can produce millions of impressions/second. Do not update one budget/counter row per event.

Use:

- Partitioned/salted time-bucket counters
- Local/regional budget token allocations
- Streaming partial aggregates
- Approximate sketches for unique reach
- Asynchronous durable facts for corrected billing

Budget service leases spend/impression allowance to ad-serving regions. Real-time tracking updates pacing, but lease bounds overspend during lag/partition.

Tracking reports budget state; ad server remains responsible for admission under allocated budget.

## 22. Fraud and Invalid Traffic

Signals:

- Datacenter/bot user agents/IP reputation
- Click/impression timing and impossible rates
- No viewability/interaction
- Repeated token/opportunity replay
- Publisher click-through/conversion anomalies
- Device/account graph/coordinated patterns
- Geographic/device mismatch
- Post-click dwell/conversion quality

Classification levels:

- Real-time obvious-invalid block/exclude
- Near-real-time provisional risk
- Batch/model corrected invalid traffic
- Manual investigation/appeal

Do not block redirect solely because a model times out. Use safe validated destination and record risk for correction unless traffic is clearly malicious/security-blocked.

## 23. Billing Facts

For CPM/CPC/CPA, create one immutable billable fact per contract-eligible event/unit with stable ID:

~~~text
billing_fact_id
advertiser/publisher/campaign/creative
pricing model and contract/rule version
source event(s)
quantity/price/amount/currency
validity/fraud decision version
service date
state: PROVISIONAL | FINAL | ADJUSTED
~~~

Daily finalization:

1. Pin raw/input/reference/rule snapshots.
2. Deduplicate and fraud-adjust.
3. Attribute where pricing requires.
4. Calculate exact amount.
5. Reconcile counts with ad-serving/publisher/advertiser evidence.
6. Quality/invariant checks.
7. Publish versioned billing facts.
8. Post ledger/invoice export idempotently.

Corrections create adjustments, not silent deletion of invoiced history.

## 24. Reconciliation

Compare:

- Ad server opportunities/served count versus impression tracker
- Click redirects versus stream/raw/curated clicks
- Advertiser conversions/order totals versus ingested conversions
- Campaign budget allocations/spend versus billable facts
- Publisher reports versus platform counts
- Billing facts versus ledger/invoice

Classify expected measurement loss/timing, duplicate, missing partition, rule exclusion, amount mismatch, or fraud adjustment.

Use thresholds by money and percentage. Create auditable case and rerun/correct from immutable input.

## 25. Raw and Curated Storage

Raw object partition example:

~~~text
event_type=click/ingest_date=2026-07-17/hour=10/region=.../
~~~

Curated fact tables partition by service date/time and cluster by advertiser/campaign/publisher depending query.

Avoid campaign ID as physical object partition if it creates millions of tiny partitions/files. Columnar format, file statistics, compaction, snapshot table metadata, and versioned rule columns support queries/backfills.

Event time can differ from ingest partition; curated job rewrites correct service-date partitions atomically.

## 26. Reporting and Query Serving

Near-real-time store supports recent group-by:

- Campaign/creative/publisher/placement
- Time, country/device, approved dimensions
- Impressions, viewability, clicks, conversions, spend

Warehouse/lake serves long-range corrected reports and billing drilldown.

Semantic definitions include event class and status:

~~~text
CTR = valid unique clicks / valid viewable impressions
~~~

Dashboard labels data `PROVISIONAL` with watermark and later corrected snapshot. Row/tenant authorization prevents advertisers/publishers seeing each other's data.

## 27. Frequency Capping

Goal: limit impressions per subject/campaign/time.

Strict global per-user counts are expensive and identity/privacy constrained. Options:

- Device/client local cap plus signed state
- Regional keyed counters with TTL
- Token allocation/approximate global merge
- Campaign-group cap rather than every creative

Frequency capping belongs near ad serving for admission latency. Tracking events update counters and reconcile, but delayed tracker cannot undo an impression.

Define overshoot tolerance and behavior for anonymous/no-consent users.

## 28. Privacy and Identity

- Collect only consented/necessary fields and purpose-bind use.
- Prefer pseudonymous rotating identifiers; separate identity mapping access.
- Respect opt-out/do-not-track/regional rules.
- Avoid fingerprinting beyond policy.
- Restrict small-cohort reporting and apply threshold/noise where required.
- Encrypt event data and audit raw/query/export access.
- Retain fine-grained identity/touch data only through attribution/fraud/legal window.
- Deletion propagates through raw indexes/tombstones, curated facts, audiences/features, and reports per policy.
- Aggregated billing evidence retention follows contractual/legal policy without unnecessary user identity.

Cross-device attribution is incomplete without a permitted identity graph; state limitations honestly.

## 29. Security

- Signed/versioned/expiring opportunity token and approved destination reference.
- Prevent open redirects and header/script injection.
- Authenticate advertiser conversion API; bind IDs to advertiser.
- Rate-limit beacon/click/conversion endpoints and payload sizes.
- Protect signing keys with rotation and overlap; reject unknown old versions after policy.
- Detect token replay/tampering and invalid publisher context.
- WAF/DDoS/network protections at edge.
- Least privilege for campaign, raw data, billing, and fraud systems.
- Audit creative destination, key, rule, billing, correction, and manual fraud changes.
- Do not log complete tracking tokens/identifiers unnecessarily.

## 30. Multi-Region Design

- Global DNS/anycast sends beacons/clicks to nearest region.
- Token validates locally using cached rotating public/shared verification material.
- Regional durable logs accept events and replicate/land to raw storage.
- Stable event IDs deduplicate cross-region retry.
- Click destination config cached/versioned regionally.
- Stream provisional aggregates run regional then merge global.
- Daily correction uses global immutable snapshots under residency policy.
- Budget/frequency systems allocate bounded regional quotas to limit overspend.
- Region failure redirects tracking; producers reuse IDs and data may duplicate.

Do not add cross-region synchronous query to the 50 ms click redirect.

## 31. Reliability and Degradation

- Event bus slow: edge/local bounded buffer; redirect valid click under declared durability/loss policy.
- Destination config unavailable: use signed bound destination/cache; otherwise safe interstitial, never arbitrary URL.
- Fraud model down: basic rules/mark provisional; do not silently call all traffic valid final.
- Real-time aggregation down: raw events retained; dashboards stale; batch corrects.
- Attribution job fails: previous report remains; billing publication blocked.
- Budget signal lags: regional leases cap overspend; ad serving throttles.
- Conversion API unavailable: advertiser retries same ID; no duplicate conversion.

Billing correctness can wait for correction; click navigation should remain fast and safe.

## 32. Observability and Correctness Metrics

- Impression/click/conversion intake QPS/latency/error by region/source
- Click redirect p95/p99 and invalid/expired token/open-redirect blocks
- Event log partition skew/lag and raw landing completeness
- Duplicate/replay/late-event distribution
- Provisional versus corrected count/spend delta
- Fraud/invalid rate and model/rule version distribution
- Attribution matched/unmatched/late correction
- Campaign hot keys, budget lease utilization/overspend
- Billing fact count/amount/invariant and reconciliation discrepancy
- Reporting freshness/query cost
- Privacy deletion and key rotation progress

Synthetic signed opportunities test impression, redirect destination, conversion, raw landing, aggregate, and report end to end.

## 33. AWS Mapping Example

- CloudFront/WAF/Global Accelerator and regional low-latency tracking services
- Kinesis/MSK for durable regional event streams
- S3 for immutable raw and curated columnar tables
- Managed Flink/EMR/Glue/EKS engines for stream/batch/fraud/attribution
- DynamoDB/ElastiCache for token config, dedupe windows, real-time counters/budget leases where semantics fit
- Redshift/Athena/OpenSearch/other OLAP stores for reporting
- Aurora for billing fact/ledger coordination where transactional guarantees require
- KMS/IAM/Secrets Manager/CloudWatch/OpenTelemetry/security services

Signed token validation and destination policy remain application contracts, not CDN defaults.

## 34. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Browser retries impression | Same event/opportunity ID deduped in curated policy; raw retains evidence |
| Click request repeats | Raw clicks retained; transport/billing uniqueness rules classify; safe redirect still works |
| Event append exceeds click deadline | Declared edge buffer/loss or fail policy; never delay indefinitely/open redirect |
| Token destination tampered | Signature/binding fails; no redirect to supplied URL |
| Conversion API response lost | Advertiser retries same idempotency/conversion ID; stable outcome |
| Conversion arrives before delayed click | Attribution waits/corrects within watermark/window; daily recompute |
| Hot campaign overloads counter | Salted time partial aggregates and regional budget leases |
| Stream job double-writes after crash | Idempotent/upsert window key and checkpoint; batch correction |
| Fraud model version changes | Facts retain decision version; correction/adjustment, no silent historical rewrite |
| Region fails | Nearest region accepts same IDs; cross-region duplicates dedupe; regional quotas bound spend |

## 35. Common Interview Mistakes

- Designing ad auction instead of tracking scope
- Click URL accepts arbitrary destination
- Blocking redirect on slow warehouse/fraud query
- One row increment per global campaign
- Calling every raw request a unique billable click
- Deduping all repeated legitimate clicks by payload
- Ignoring prefetchers/bots/replay
- Client pixel purchase as final revenue truth
- Processing time used for attribution order
- Reporting model change silently changes invoice history
- No provisional versus corrected label
- Cross-region synchronous call on redirect path
- Privacy/consent and small cohort ignored
- No reconciliation with ad server/advertiser/ledger

## 36. Five-Minute Interview Answer

> The ad server issues a compact signed opportunity token binding IDs, expiry, privacy context, and an approved destination reference. Global edge trackers validate locally. Impression beacons append asynchronously; click service resolves only the bound destination, performs a tightly bounded regional durable/local-buffer append, and returns `302` under an explicit loss/latency policy. It never accepts an arbitrary redirect URL. Advertiser server conversions use strong auth and stable business idempotency IDs.
>
> Regional durable logs feed immutable raw object storage and stream jobs. Raw, unique, valid, and billable events are separate. Stable IDs remove transport duplicates; contract rules decide repeated-user uniqueness. Stream jobs use event time/watermarks, bounded dedupe, basic fraud, salted campaign-minute aggregates, and provisional budget/report signals. Daily jobs pin raw/rule/reference snapshots, deduplicate, fraud-adjust, attribute last eligible click, reconcile, and atomically publish corrected billing facts.
>
> Attribution/model/rule versions remain on every fact; invoice corrections become adjustments. Hot campaigns use regional budget leases and partial aggregates. Multi-region tracking has no synchronous global dependency and deduplicates retries by event ID. I monitor redirect p99, token failures, log/raw completeness, duplicate/late/fraud rates, provisional-corrected delta, attribution, budget overspend, billable money/reconciliation, and privacy/key lifecycle.

## 37. Design Checklist

- Tracking versus auction, event definitions, pricing, attribution, accuracy clarified
- Impression/click/conversion QPS and bytes estimated
- Signed opportunity/destination and no-open-redirect design explicit
- Redirect durability/latency/failure policy stated
- Raw/unique/valid/billable event semantics separated
- Stable IDs, bounded dedupe, event-time/watermark/late correction included
- Server conversion auth/idempotency and attribution rules versioned
- Stream provisional plus batch corrected/billing pipeline designed
- Fraud stages and hot campaign salted aggregates/budget leases covered
- Reconciliation/ledger adjustment and reproducibility included
- Multi-region, privacy, security, degradation, observability addressed

## 38. Popular Interview Questions

1. **How do you keep click redirects below 50 ms?**  
   Expected answer points: edge/regional validation/cache, signed bound destination, one bounded local/durable append, async processing, no warehouse/fraud/global query.
2. **How do you prevent an open redirect?**  
   Expected answer points: signed token binds approved destination/reference, allowlisted HTTPS policy, no arbitrary client URL, validate expiry/key/header/domain.
3. **What counts as an impression?**  
   Expected answer points: served/rendered/viewable definitions differ; versioned measurement rule and collection limits; do not conflate.
4. **How do you deduplicate clicks?**  
   Expected answer points: stable transport ID/opportunity/nonce and bounded state/batch; raw retained; repeated legitimate behavior versus contract billable uniqueness.
5. **How do conversions arrive reliably?**  
   Expected answer points: authenticated server API preferred, advertiser business ID/idempotency/request hash, durable append/retry; client pixel lower trust.
6. **How does last-click attribution work?**  
   Expected answer points: eligible subject/advertiser clicks before conversion within event-time window, validity/consent/model version, late correction.
7. **How do you handle late conversions/clicks?**  
   Expected answer points: event vs observed time, watermark/provisional results, correction window/overlap daily recompute, cutoff/version.
8. **How do hot campaigns scale?**  
   Expected answer points: salted time-bucket partial aggregates, stream second-stage merge, regional budget token leases, no one-row increments.
9. **How do dashboards and billing differ?**  
   Expected answer points: five-minute provisional approximate/fraud-incomplete versus pinned deduped/reconciled versioned daily facts and ledger/invoice.
10. **How is invalid traffic handled?**  
    Expected answer points: real-time obvious block, provisional risk, batch model/manual correction, retained reason/version and appeal/adjustment.
11. **Can the pipeline be exactly once?**  
    Expected answer points: network retries/streams duplicate; scoped transactional engine only; stable IDs/idempotent sinks/dedupe/reconciliation for billable facts.
12. **How do campaign budgets stay current?**  
    Expected answer points: ad-serving admission with regional leases, tracking provisional consumption, bounded overspend, reconcile corrected spend; lag cannot undo serve.
13. **How does multi-region work?**  
    Expected answer points: nearest local token validation/log, stable IDs, replicate raw/merge aggregates, regional quotas, no global redirect dependency.
14. **What privacy concerns exist?**  
    Expected answer points: consent/purpose, pseudonymous rotating identity, minimal attribution window, access/audit/deletion, cohort threshold, cross-device limits.
15. **What should be monitored?**  
    Expected answer points: redirect/token, ingest/raw/lag, duplicate/late/fraud, provisional-corrected, attribution, hot/budget, billing/reconcile, privacy/key lifecycle.
