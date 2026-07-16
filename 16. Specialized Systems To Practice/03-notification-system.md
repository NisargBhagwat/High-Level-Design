# Design a Multi-Channel Notification System

This mock interview designs a platform that sends email, SMS, mobile push, and in-app notifications. The system must separate durable business intent from channel delivery, respect user preferences and legal policy, isolate tenants/providers, and expose honest delivery states.

## 1. Interview Prompt

> Design a notification system used by many product teams to send transactional and marketing messages through email, SMS, push, and in-app channels.

## 2. Clarifying Conversation

**Candidate:** Are notifications triggered one recipient at a time, by events, by schedules, or by large campaigns?

**Interviewer:** All four. Focus first on transactional events, then discuss campaigns and scheduling.

**Candidate:** Which delivery guarantees and latency targets matter?

**Interviewer:** Transactional notifications should be accepted durably and usually reach a provider within five seconds. Marketing can take minutes. Duplicate user-visible messages should be rare.

**Candidate:** Must the platform enforce user preferences, quiet hours, and regulatory consent?

**Interviewer:** Yes. Some mandatory security messages can bypass ordinary preferences but not invalid destinations.

**Candidate:** Do providers return final delivery status?

**Interviewer:** They return immediate acceptance and later callbacks such as delivered, bounced, or failed.

**Candidate:** What scale?

**Interviewer:** One billion channel deliveries per day, with 10x bursts after major events. Multi-tenant and multi-region.

The design therefore needs durable intent, asynchronous channel pipelines, policy evaluation, per-priority fairness, provider adaptation, callbacks, and reconciliation.

## 3. Functional Requirements

- Accept a notification request idempotently.
- Consume domain events through supported subscriptions.
- Select channels from product policy and recipient preferences.
- Render versioned localized templates.
- Schedule future delivery and respect quiet hours.
- Send through multiple providers per channel.
- Retry transient failures without uncontrolled duplicates.
- Track accepted, suppressed, queued, submitted, delivered, failed, and expired states.
- Process provider callbacks idempotently.
- Support cancellation before an irreversible provider submission where possible.
- Provide campaign fanout without starving transactional traffic.

## 4. Non-Functional Requirements

| Class | Example target |
|---|---|
| Security/OTP | p99 provider submission under 2 seconds, high priority |
| Transactional | p99 submission under 5 seconds |
| Marketing | Complete within campaign window |
| Durability | Accepted intent survives process/zone failure |
| Availability | Product request should not synchronously depend on provider |
| Duplicate control | At-least-once internals, idempotent boundaries, rare visible duplicates |
| Isolation | Tenant, channel, provider, and priority bulkheads |
| Compliance | Consent, suppression, audit, retention, regional rules |

"Delivered" cannot be guaranteed end to end. The platform can durably accept intent and submit to providers; final device/inbox delivery depends on external systems.

## 5. Scale Estimation

~~~text
1 billion channel deliveries/day
1,000,000,000 / 86,400 ~= 11,600 deliveries/second average
assume 10x event burst     ~= 116,000 deliveries/second peak
~~~

If one logical notification uses 1.5 channels on average:

~~~text
logical notifications/day ~= 667 million
~~~

If an event/message plus metadata averages 1 KB, raw pipeline traffic is about 1 TB/day before replication, indexes, logs, callbacks, and rendered payloads.

Provider quotas are often lower than burst arrival. Queues are required to absorb mismatch, but queue capacity does not remove campaign deadlines or expiration.

## 6. Core Concepts and States

### Notification intent

One business reason to contact one recipient, with one stable notification ID.

### Channel delivery

One attemptable delivery through email, SMS, push, or in-app. A notification may produce zero or several channel deliveries.

### Attempt

One provider submission. Retries create attempts, not new logical notifications.

Suggested state model:

~~~text
RECEIVED
  -> SUPPRESSED | SCHEDULED | QUEUED
QUEUED
  -> SUBMITTING -> PROVIDER_ACCEPTED
  -> RETRY_WAIT | FAILED | EXPIRED
PROVIDER_ACCEPTED
  -> DELIVERED | BOUNCED | UNDELIVERABLE | UNKNOWN
~~~

State transitions are conditional and monotonic where provider semantics permit.

## 7. API Design

### Send one logical notification

~~~http
POST /v1/notifications
Idempotency-Key: order-842-confirmation-v1
Authorization: Bearer service-token

{
  "recipientId": "user-71",
  "type": "ORDER_CONFIRMED",
  "templateVersion": 4,
  "data": {"orderId": "order-842", "amount": 4999},
  "requestedChannels": ["PUSH", "EMAIL"],
  "priority": "TRANSACTIONAL",
  "expiresAt": "2026-07-18T10:00:00Z"
}
~~~

Response:

~~~json
{
  "notificationId": "ntf-991",
  "status": "RECEIVED"
}
~~~

Return `202 Accepted` after durable intent, not after provider delivery.

### Query status

~~~http
GET /v1/notifications/ntf-991
~~~

### Provider callback

~~~http
POST /v1/providers/{provider}/callbacks
Provider-Signature: ...
~~~

Callbacks require signature verification, replay protection, deduplication, and provider-event retention.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    P["Product services"] --> API["Notification API / event adapters"]
    API --> NDB[("Intent and status store")]
    API --> Q["Durable intake stream"]
    Q --> POL["Preference and policy engine"]
    POL --> TMP["Template renderer"]
    TMP --> CQ["Priority/channel queues"]
    CQ --> E["Email workers"]
    CQ --> S["SMS workers"]
    CQ --> PU["Push workers"]
    CQ --> IA["In-app workers"]
    E --> PR["External providers"]
    S --> PR
    PU --> PR
    PR --> CB["Callback service"]
    CB --> NDB
~~~

The product request path ends after durable acceptance. Each downstream stage is independently scalable, retryable, and observable.

## 9. Why Not Call Providers Synchronously

Baseline:

~~~text
Order service -> email provider -> respond to order request
~~~

Problems:

- Provider latency increases order latency.
- Provider outage makes order creation fail.
- Product service owns templates, retries, credentials, quotas, and callbacks.
- A traffic burst hits the provider directly.
- Adding SMS/push expands synchronous coupling.

The platform replaces remote delivery with durable asynchronous intent. New problems are queueing delay, eventual status, duplicate handling, and operational pipeline state.

**Trade-off:** durable asynchronous delivery isolates product latency and provider outages, but gives the caller an accepted status rather than immediate proof of delivery. The design must expose that distinction and operate the extra queues, retries, callbacks, and reconciliation paths.

## 10. Durable Intake and Dual-Write Safety

When a product event and notification request are separate writes, crashes can lose intent.

Preferred integration options:

- Product service writes an outbox event in its local transaction; notification consumer deduplicates.
- Product calls notification API with an idempotency key after its business transaction and retries safely.
- Notification API commits intent and its own outbox/intake record atomically.

Do not require a product database and notification broker to participate in one distributed transaction.

Acceptance invariant:

~~~text
If API returns accepted, durable intent exists and can be resumed.
~~~

## 11. Idempotency and Duplicate Control

Duplicate sources:

- Product retries after timeout.
- Broker redelivery.
- Worker crash after provider accepts but before local checkpoint.
- Provider callback retry.
- Campaign job restart.

Use several identities:

~~~text
business dedupe key: order-842-confirmation-v1
notification_id:     ntf-991
channel_delivery_id: del-551-email
attempt_id:          att-3
provider_message_id: provider-abc
~~~

Idempotency record and intent should commit atomically. Reusing a key with different canonical request payload returns conflict.

Even then, an external provider may accept a request while the network response is lost. Use provider idempotency keys when available; otherwise query by client reference, delay retry, or accept a small duplicate risk according to channel semantics.

## 12. Preferences, Consent, and Suppression

Policy inputs:

- Notification category: security, transactional, product, marketing
- User opt-in/opt-out per channel/category
- Verified destination and bounce/suppression status
- Tenant/business policy
- Country/legal policy
- Quiet hours and user timezone
- Frequency caps
- Mandatory-message exceptions

Policy output records a reason:

~~~text
ALLOW EMAIL using destination version 8
SUPPRESS SMS reason USER_OPT_OUT
DEFER PUSH until 08:00 Asia/Kolkata
~~~

Store the policy version and relevant preference version used for the decision so support can explain behavior.

Race decision: if a user opts out after a campaign is queued, check suppression again near provider submission for marketing traffic. A stale decision must not override a current legal suppression.

## 13. Recipient and Destination Model

Do not copy mutable email/phone/device tokens blindly into months of queued work.

Options:

- Resolve current destination at send time.
- Snapshot destination version at intent time for legally required records.
- Store encrypted channel endpoint reference, not raw endpoint in every queue message.

Device tokens can expire or rotate. One user can have several devices. Push fanout becomes one channel delivery per eligible device or a provider-level topic, depending on semantics.

Destination changes need verification and audit. A user ID alone is not enough to send safely.

## 14. Template System

Template key:

~~~text
tenant + notification_type + channel + locale + immutable_version
~~~

Template publication flow:

1. Author and review.
2. Validate required variables and output constraints.
3. Render test fixtures for locales/channels.
4. Security scan links/content.
5. Publish immutable version.
6. Roll out/canary.
7. Retain old versions while queued work references them.

Render from typed data, not arbitrary code. Escape by channel context to prevent HTML/script injection. Do not log rendered OTPs or sensitive personal values.

If template version is missing, fail/quarantine that delivery rather than silently sending unrelated content.

## 15. Localization and Personalization

Locale fallback example:

~~~text
user locale: hi-IN
try: hi-IN -> hi -> tenant default -> platform default
~~~

Formatting of currency, time, pluralization, and right-to-left text belongs in tested localization libraries/templates.

Personalization data can change between scheduling and send. Define whether each field is:

- Snapshot at business event time, such as order amount
- Resolved near send time, such as first name
- Forbidden because it is too sensitive

Avoid synchronous calls to many product services during rendering. Include stable event facts or use a bounded replicated profile view.

## 16. Scheduling and Quiet Hours

Do not keep millions of long-delay messages invisible in worker memory.

Architecture:

~~~text
schedule store partitioned by due-time bucket
    -> scheduler claims due range with lease
    -> emits notification IDs to channel queues
~~~

Use `(due_time_bucket, shard)` to distribute hot moments. Workers claim idempotently and mark/advance status conditionally.

Quiet-hour calculation needs a named timezone and daylight-saving rules. Store UTC instant plus timezone/rule version used. Re-evaluate marketing suppression close to send.

Expired OTP/order-status messages should be dropped, not delivered late after backlog recovery.

## 17. Queue and Priority Design

Separate at least:

- Security/OTP
- Transactional
- Bulk marketing
- Each channel
- Potentially tenant/cell isolation

One FIFO queue for everything causes head-of-line blocking. Separate queues/pools let transactional work proceed during a campaign burst.

Within a class, apply weighted fair scheduling so one tenant cannot consume every provider quota. A global queue plus unbounded autoscaling can exceed downstream provider rates; consumer concurrency and token buckets must reflect provider/account quotas.

## 18. Channel Worker Contract

Each channel adapter maps a normalized delivery to provider-specific request/response.

Worker steps:

1. Claim message with visibility/lease.
2. Load delivery and verify state/version.
3. Recheck expiration and applicable suppression.
4. Render or load approved rendered payload.
5. Acquire tenant/provider/channel quota.
6. Submit with stable provider idempotency/reference key.
7. Persist attempt and state.
8. Acknowledge queue message only after durable outcome.

Never keep a database transaction open during a slow provider network call. Model `SUBMITTING` and unknown outcomes explicitly.

## 19. Provider Routing and Failover

Provider selection can consider:

- Channel and destination country/carrier
- Cost
- Historical delivery/latency
- Tenant contract
- Current health and quota
- Required features such as Unicode or sender ID

Use per-provider circuit breakers, concurrency pools, quotas, and health metrics.

Failover risks:

- First provider may have accepted despite timeout.
- Different providers format/truncate content differently.
- Sender identity and compliance registration differ.
- Callback semantics differ.

For OTP, duplicate SMS through two providers may be confusing but preferable to no code only under an explicit policy. For payment confirmation, a short delay/query before failover may better avoid duplicates.

## 20. Retry Classification

### Retryable

- Timeout with safe provider idempotency/outcome lookup
- Provider `429` with retry guidance
- Provider `5xx`
- Temporary network failure

### Permanent

- Invalid/unverified destination
- Hard bounce
- Unsubscribed recipient
- Invalid template/content
- Unsupported country/channel

Retry with exponential backoff, jitter, maximum attempts, and notification expiration. Respect provider `Retry-After` and global outage controls.

After exhaustion, move to a DLQ/quarantine with reason and support workflow. A DLQ does not automatically repair a permanent invalid phone number.

## 21. Provider Callbacks

Callbacks are untrusted, duplicated, delayed, and may arrive out of order.

Processing:

1. Verify provider signature and timestamp.
2. Persist raw callback/event ID for audit and replay.
3. Map provider message ID to channel delivery.
4. Apply idempotent monotonic state transition.
5. Update bounce/suppression list when appropriate.
6. Publish normalized delivery-status event.

Example ordering problem:

~~~text
DELIVERED callback arrives
then delayed PROVIDER_ACCEPTED callback arrives
~~~

Do not move state backward. Provider-specific state precedence is part of the adapter contract.

## 22. Status Semantics

| Status | What it honestly means |
|---|---|
| RECEIVED | Platform durably stored intent |
| SUPPRESSED | Policy intentionally prevented delivery |
| QUEUED | Eligible channel work is waiting |
| PROVIDER_ACCEPTED | Provider accepted request, not necessarily delivered |
| DELIVERED | Provider reported delivery under its definition |
| BOUNCED/UNDELIVERABLE | Provider reported permanent delivery failure |
| UNKNOWN | Submission outcome cannot yet be proven |
| EXPIRED | Business deadline passed before submission/completion |

Email "delivered" often means accepted by a recipient mail server, not read by a human. Push provider acceptance does not prove device display. Use channel-specific definitions.

## 23. Campaign Fanout

Never materialize a billion-recipient campaign in one transaction.

~~~mermaid
flowchart LR
    C["Campaign definition"] --> S["Audience snapshot/version"]
    S --> P["Partition planner"]
    P --> W1["Fanout worker shard 1"]
    P --> W2["Fanout worker shard N"]
    W1 --> Q["Bulk notification queue"]
    W2 --> Q
    Q --> CH["Channel pipelines"]
~~~

Use a versioned audience snapshot or deterministic query watermark so restart does not silently change membership. Workers checkpoint partition progress and generate deterministic notification IDs.

Controls:

- Campaign rate and deadline
- Tenant quota/budget
- Global unsubscribe/suppression near send
- Pause/cancel state checked between batches
- Transactional capacity reservation
- Duplicate and completion reconciliation

## 24. Data Model and Storage

### Operational tables

~~~text
notification(notification_id, tenant_id, recipient_id, type,
             priority, state, created_at, expires_at, idempotency_key,
             policy_version, template_version)

channel_delivery(delivery_id, notification_id, channel, destination_ref,
                 state, provider, provider_message_id, next_attempt_at,
                 attempt_count, version)

delivery_attempt(attempt_id, delivery_id, provider, started_at,
                 completed_at, result_class, provider_code)
~~~

Partition notification/delivery by stable ID or recipient/tenant according to access paths. A separate due-time index/store supports retries and schedules. Archive detailed attempts/events after operational retention.

Status queries may use a materialized view. Analytics should consume events rather than scan the operational store.

## 25. Ordering

Global ordering is neither feasible nor useful. Define scope.

Cases that need ordering:

- Password changed should not arrive before password-change OTP if both are valid.
- Order shipped should not appear before order confirmed.
- Marketing messages may have no strict order.

Partition by `(recipient_id, ordering_group)` where needed and attach sequence/version. This can make a high-volume recipient hot and can create head-of-line blocking.

Often state-based suppression is better: before sending `ORDER_CONFIRMED`, check whether it is still relevant. Do not pay for strict order when an obsolete-message rule solves the product requirement.

## 26. Multi-Region Design

- Route API writes to a notification home region by tenant/recipient or use globally unique IDs.
- Replicate intent/status for disaster recovery and local query.
- Process a delivery in one owning region at a time using lease/partition ownership.
- Keep provider credentials and sender identities regionally controlled.
- Deduplicate after failover because old-region attempts may have unknown outcomes.
- Respect data residency for destinations, template data, and event logs.

Active-active acceptance is easier than active-active delivery ownership. Duplicate provider submissions during regional split are the central risk.

## 27. Backpressure and Overload

Queues absorb finite bursts, not infinite demand.

Measure queue age against business deadline. When providers slow:

1. Preserve security/transactional reserved capacity.
2. Pause or reduce marketing fanout.
3. Enforce tenant fairness and quotas.
4. Expire obsolete work before provider calls.
5. Autoscale only within provider and storage capacity.
6. Communicate degraded status.

Recovery must be rate-limited. Draining a large backlog at maximum speed can cause another provider outage.

## 28. Security, Privacy, and Compliance

- Strong service authentication and tenant authorization at intake.
- Encrypt destinations and sensitive template data; minimize queue payloads.
- Separate provider credentials by channel/tenant where needed and rotate them.
- Verify callbacks cryptographically and protect against replay.
- Enforce consent, suppression, quiet hours, sender identity, and regional rules.
- Never put secrets/OTPs in logs, traces, DLQs, or analytics.
- Sanitize/escape templates and validate URLs.
- Audit preference, template, campaign, policy, and manual replay changes.
- Apply retention/deletion to operational data, raw callbacks, and analytics copies.
- Limit who can preview or send to arbitrary destinations.

The notification platform is a high-impact exfiltration channel. Administrative send permissions deserve strong controls and alerts.

## 29. Observability and SLOs

Measure by tenant, priority, channel, provider, and region using bounded dimensions:

- Intake acceptance latency/error
- Queue depth and oldest age at every stage
- End-to-end time from intent to provider submission
- Delivery/failure/bounce/suppression/expiration rate
- Retry and duplicate indicators
- Provider latency, errors, quota, and circuit state
- Callback delay and unknown-outcome age
- Template/render failures
- Policy version and preference lookup failures
- Campaign progress and estimated completion

Trace using `notification_id`, `delivery_id`, and attempt ID in logs, not as high-cardinality metric labels.

SLOs should distinguish platform submission from provider-reported delivery.

## 30. Reliability and Recovery

- Replicate operational state across zones.
- Use durable queues/streams with replay window.
- Back up intent/status, templates, policies, preferences/suppression, and provider references.
- Reconcile stuck `SUBMITTING`, old `UNKNOWN`, due-but-not-enqueued schedules, and callback gaps.
- Test provider and regional failover.
- Keep a manual repair workflow with audited replay/suppress/mark-resolved actions.

Reconciliation queries state, provider when possible, and event history. Blindly replaying all unknown messages can produce duplicate notifications.

## 31. AWS Mapping Example

- API Gateway/ALB and stateless compute for intake/status APIs
- DynamoDB or Aurora for intent, delivery state, templates, and policy metadata
- SQS queues separated by priority/channel; SNS/EventBridge for event fanout
- EventBridge Scheduler or a sharded schedule store for delayed work
- SES for email, SNS or provider adapters for SMS/mobile push
- Kinesis/Firehose and S3 for delivery events and analytics
- KMS/Secrets Manager/IAM for keys, provider credentials, and service identity
- CloudWatch/OpenTelemetry for metrics, traces, and logs

Provider abstraction remains valuable even when one channel uses an AWS managed provider.

## 32. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Product retries intake | Same idempotency key returns original notification |
| Worker crashes after provider accepted | Provider idempotency/outcome lookup; otherwise `UNKNOWN` and controlled reconciliation |
| Callback is duplicated/out of order | Event dedupe and monotonic transition |
| Email provider fails | Circuit/bulkhead, bounded retry or policy-approved failover |
| Marketing campaign floods queues | Separate bulk queue/pool; transactional reserved capacity |
| User opts out while queued | Recheck suppression near marketing submission |
| Scheduler worker crashes | Lease expires; another worker emits deterministic delivery ID |
| Region fails mid-send | New owner reconciles unknown attempts before replay |
| Template version is deleted | Immutable retention prevents deletion while referenced; otherwise quarantine |
| Backlog exceeds OTP expiry | Expire without sending and report failure |

## 33. Common Interview Mistakes

- Claiming exactly-once delivery to email/phone/device
- Calling providers synchronously from product transactions
- One queue and worker pool for OTP and marketing
- Retrying every error, including invalid addresses
- Treating provider accepted as delivered/read
- No stable business idempotency key
- Ignoring opt-out race and quiet-hour timezone
- Rendering arbitrary templates without version/security controls
- Failing over providers immediately after unknown timeout
- Storing OTPs and destinations in logs/DLQs
- Autoscaling consumers beyond provider quota
- No reconciliation for stuck or unknown state

## 34. Five-Minute Interview Answer

> I model one notification intent separately from its channel deliveries and provider attempts. The intake API returns `202` only after idempotently storing durable intent; product services use an outbox or safely retry the API. A policy engine resolves category, preferences, consent, verified destinations, quiet hours, and frequency caps, then creates channel work using immutable template versions.
>
> Separate priority and channel queues protect OTP/transactional traffic from campaigns. Workers recheck expiration and suppression, acquire tenant/provider quota, submit with stable idempotency references, persist the attempt, and only then acknowledge. Provider callbacks are signed, persisted, deduplicated, and applied as monotonic transitions. `PROVIDER_ACCEPTED` is not called delivered.
>
> At scale I partition status by stable IDs, schedules by due-time bucket plus shard, and campaign audiences into restartable partitions. Each provider has its own bulkhead, rate limiter, breaker, retry classification, and controlled failover because timeout may mean unknown acceptance. I monitor queue age, intent-to-submit latency, provider outcomes, retries, suppressions, callback delay, unknown state, and campaign completion. Regional failover changes delivery ownership only after reconciling outstanding attempts.

## 35. Design Checklist

- Transactional, campaign, scheduled, and event intake clarified
- Accepted/submitted/delivered semantics separated
- Logical notification, channel delivery, and attempt modeled
- Durable idempotent intake and outbox integration included
- Preferences, consent, quiet hours, and destination verification handled
- Templates immutable, localized, typed, and safely rendered
- Priority/channel/tenant/provider isolation designed
- Retryable/permanent/unknown outcomes distinguished
- Provider callbacks verified, deduplicated, and ordered
- Campaign fanout restartable and fair
- Backpressure, expiration, multi-region ownership, and reconciliation covered
- Security, privacy, observability, and recovery addressed

## 36. Popular Interview Questions

1. **How do you guarantee notification delivery?**  
   Expected answer points: guarantee durable acceptance and retries within system; provider/device final delivery cannot be guaranteed; honest states and reconciliation.
2. **How do you prevent duplicate notifications?**  
   Expected answer points: business idempotency key, notification/delivery/attempt IDs, atomic dedupe, provider idempotency, callback dedupe; unknown external outcome remains.
3. **Why use queues?**  
   Expected answer points: decouple product/provider latency, absorb finite bursts, independent retry/scale/isolation; queue adds lag and must be bounded/monitored.
4. **How do OTPs avoid being delayed by campaigns?**  
   Expected answer points: separate priority queues, worker pools, provider quota/reserved capacity, tenant fairness, expiry-aware scheduling.
5. **How do you handle user preferences?**  
   Expected answer points: category/channel consent, verified destination, quiet hours/timezone, policy version/reason, recheck legal suppression near send.
6. **How do templates work?**  
   Expected answer points: tenant/type/channel/locale/immutable version, typed data, escaping, review/test/rollout, retain referenced versions.
7. **What do you retry?**  
   Expected answer points: transient network/429/5xx with backoff/jitter/deadline; permanent invalid destination/content suppressed; unknown provider outcome reconciled.
8. **How do provider callbacks work?**  
   Expected answer points: signature/timestamp/replay check, raw event persistence, ID mapping, dedupe, monotonic transitions, normalized event.
9. **How do you choose/fail over providers?**  
   Expected answer points: country, health, quota, cost, features; circuit/bulkhead; unknown acceptance and duplicate risk before failover.
10. **How do you schedule millions of notifications?**  
    Expected answer points: durable due-time buckets plus shards, leased scanners/scheduler, deterministic emission, timezone/DST and expiry.
11. **How do campaigns scale?**  
    Expected answer points: audience snapshot/watermark, partitioned fanout/checkpoints, deterministic IDs, rate/budget, pause/cancel, transactional isolation.
12. **What is the source of truth for delivery status?**  
    Expected answer points: platform operational state plus immutable attempts/provider callbacks; provider definitions are channel-specific; reconcile unknowns.
13. **How does multi-region delivery avoid duplicates?**  
    Expected answer points: one owning region/lease per delivery, stable IDs, failover fencing, reconcile unknown external attempts before replay.
14. **What should be monitored?**  
    Expected answer points: intake, queue age, intent-to-submit, provider outcomes/quota, retries, suppression, callback delay, unknown/expired, campaign progress.
15. **What data is sensitive?**  
    Expected answer points: phone/email/device tokens, rendered personal content, OTP, callbacks; encryption, least privilege, redaction, retention/deletion, audited admin sends.
