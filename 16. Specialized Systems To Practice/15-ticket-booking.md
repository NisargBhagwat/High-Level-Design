# Design a Ticket Booking System

This mock interview designs ticket sales for concerts, cinemas, sports, and transport-like assigned seats. The central challenge is extreme demand for a finite hot resource: users may browse stale availability, but seat holds and bookings need atomic ownership, expiration, idempotent payment, waiting-room admission, and auditable reconciliation.

## 1. Interview Prompt

> Design a ticket booking system. Users browse events and seat maps, hold seats temporarily, pay, and receive tickets. Popular events may sell out in seconds.

## 2. Clarifying Conversation

**Candidate:** Are seats individually assigned, general admission, or both?

**Interviewer:** Support assigned seats first, then explain general admission counters.

**Candidate:** How long is a hold, and can the user hold multiple seats?

**Interviewer:** Up to six seats for five minutes. A hold must expire automatically.

**Candidate:** Can availability shown on the seat map be stale?

**Interviewer:** Yes. Only hold/booking response is authoritative. Do not double book.

**Candidate:** What scale?

**Interviewer:** Ten million users may arrive for one onsale, with 100,000 seats. Platform-wide there are one million events and five million bookings/day.

**Candidate:** What if payment succeeds after the hold expires or the response is lost?

**Interviewer:** Discuss that explicitly. Returning pending/manual resolution is better than double allocation.

## 3. Functional Requirements

- Browse/search events and venue/seat-map metadata.
- Show near-real-time seat availability and price tiers.
- Place an atomic expiring hold on one or several seats.
- Create booking and pay idempotently before hold deadline.
- Confirm seat ownership and issue tickets.
- Expire/release abandoned holds.
- Cancel/refund according to policy.
- Support general admission inventory.
- Provide a fair, bot-resistant waiting room for hot onsales.
- Scan/validate ticket at venue with anti-replay policy.

Out of scope: event recommendation, organizer payout accounting, resale marketplace, venue operations, and dynamic-pricing model internals.

## 4. Non-Functional Requirements

| Requirement | Meaning |
|---|---|
| No double booking | One seat/event has at most one active confirmed booking |
| Hold correctness | At most one valid active hold; expiry semantics explicit |
| Availability | Browse/waiting room highly available; booking may favor consistency |
| Burst handling | Millions of arrivals cannot all hit seat database |
| Idempotency | Retries create one hold/booking/payment logical result |
| Auditability | Every hold, expiry, booking, ticket, refund transition recorded |
| Latency | Hold response within seconds under admitted load |
| Security | Bot/token/payment/ticket fraud controls |

## 5. Scale Estimation

Normal bookings:

~~~text
5 million bookings/day ~= 58/second average
assume 20x ordinary peak ~= 1,200/second
~~~

Hot onsale:

~~~text
10 million users competing for 100,000 seats
demand/supply ratio = 100:1
~~~

Even if all arrive over one minute:

~~~text
10,000,000 / 60 ~= 167,000 arrival requests/second
~~~

Only a small admitted fraction can possibly succeed. Capacity must be spent on waiting-room/session operations, not allowing all clients to repeatedly poll every seat.

## 6. Core Entities

~~~text
Event(event_id, venue_id, start_time, sale_window, state, home_shard, version)
Seat(event_id, seat_id, section/row/number, price_tier, accessibility, state_version)
SeatAllocation(event_id, seat_id, state AVAILABLE|HELD|BOOKED,
               hold_id, booking_id, expires_at, version)
Hold(hold_id, event_id, user_id, seat_ids, state, expires_at, version)
Booking(booking_id, event_id, user_id, hold_id, amount_minor,
        currency, state, payment_id, version)
Ticket(ticket_id, booking_id, seat_id, credential_version, state)
AdmissionToken(token_id, event_id, user/session, allowed_at,
               expires_at, nonce, state)
GeneralAdmissionBucket(event_id, tier_id, capacity, held, booked, version)
~~~

Event-seat allocation is authoritative. Seat map availability caches/read models are hints.

## 7. API Design

### Seat map

~~~http
GET /v1/events/event-42/seats?section=A&availabilityVersion=...
~~~

### Create hold

~~~http
POST /v1/events/event-42/holds
Idempotency-Key: user7-event42-hold3
Admission-Token: signed-queue-token

{"seatIds":["A-10","A-11"]}
~~~

~~~json
{
  "holdId": "hold-91",
  "state": "ACTIVE",
  "seatIds": ["A-10", "A-11"],
  "expiresAt": "2026-07-17T15:05:00Z",
  "price": {"amountMinor": 500000, "currency": "INR"}
}
~~~

### Confirm booking

~~~http
POST /v1/holds/hold-91/bookings
Idempotency-Key: hold91-booking1

{"paymentMethodToken":"pm_tok_..."}
~~~

Return confirmed, requires-action, pending, expired, or stable prior result.

## 8. High-Level Architecture

~~~mermaid
flowchart LR
    U["Users"] --> CDN["CDN / event browse"]
    U --> WR["Waiting room / admission"]
    WR --> API["Booking APIs"]
    API --> CAT[("Event/venue metadata")]
    API --> AL["Seat allocation service"]
    AL --> SDB[("Authoritative seat/hold store")]
    API --> WF["Booking workflow"]
    WF --> PAY["Payment service"]
    WF --> BDB[("Booking state")]
    BDB --> EV["Outbox/event stream"]
    EV --> VIEW["Availability read model/cache"]
    EV --> TIX["Ticket issuance"]
    EV --> NOT["Notifications/analytics"]
~~~

Waiting room limits mutation concurrency before the authoritative seat store. Static event/venue data is heavily cached.

## 9. Browse and Seat-Map Path

Venue geometry, labels, price tiers, and accessibility metadata are mostly static and served from CDN/cache.

Availability overlay is a derived compact bitmap/status stream:

~~~text
AVAILABLE | HELD | BOOKED | BLOCKED
~~~

Clients receive snapshot version plus incremental hints. It may lag. When user selects seats, the hold command performs authoritative conditional transition.

Do not cache personalized hold ownership publicly. A user can see their own held seats through authenticated hold state.

Avoid polling the full 100,000-seat map every second; use section queries, delta subscription, backoff, and server-recommended alternatives.

## 10. Seat Hold Invariant

For every `(event_id, seat_id)`:

~~~text
at most one of:
AVAILABLE
HELD by one unexpired hold
BOOKED by one booking
BLOCKED
~~~

Hold for multiple seats should be all-or-none for user expectation. Within an event shard/transaction:

1. Sort seat IDs deterministically.
2. Verify each allocation is available or same idempotent hold.
3. Create hold with server expiry.
4. Conditionally update all allocations to held by hold ID/version.
5. Append change/outbox.
6. Commit.

If transaction cannot span all selected seats, co-locate event allocations or use reservation with compensation that may return partial failure. Co-location is preferable for six seats.

## 11. SQL/CAS Example

Illustrative per-seat conditional update:

~~~sql
UPDATE seat_allocation
SET state = 'HELD',
    hold_id = :hold_id,
    expires_at = :expires_at,
    version = version + 1
WHERE event_id = :event_id
  AND seat_id = :seat_id
  AND (
    state = 'AVAILABLE'
    OR (state = 'HELD' AND expires_at <= CURRENT_TIMESTAMP)
  );
~~~

Affected row count must be one for every seat inside the enclosing transaction. Expired hold takeover must also invalidate old hold version so its late booking cannot succeed.

Database time/server-authoritative time controls expiry, not client clock.

## 12. Locking Choices

### Pessimistic row locks

`SELECT ... FOR UPDATE` then validate/update. Easy within one SQL shard but waiting/lock queues can collapse under hot contention.

### Optimistic conditional update

CAS state/version; losers fail quickly. Better under high contention when clients can choose alternatives.

### Distributed lock

Usually unnecessary if authoritative database supports conditional transaction. A separate lock adds lease/split-brain failure and must still be backed by durable fencing/CAS.

For onsale seats, fail-fast optimistic conditional mutation plus admission control is a strong design.

## 13. Hold Expiration

Expiry has two layers:

1. **Logical:** every hold/booking command checks server `expires_at`; expired hold cannot confirm even if cleanup is late.
2. **Physical cleanup:** background timer releases allocation/read-model state.

Timer design:

- Due-time buckets plus shard or database expiry index
- Leased workers with idempotent conditional transition
- Event emitted on successful expiry
- Reconciliation scans old active holds

Timer delay may make the seat map look held longer, but must not make an expired hold valid.

Client countdown is informational; server expiry response is authority.

## 14. Booking and Payment Flow

1. Idempotently create booking workflow linked to active hold.
2. Freeze/snapshot price, fees, tax, seat IDs, event policy.
3. Extend hold only under controlled policy before provider action, not indefinitely.
4. Create/confirm stable payment intent.
5. If additional authentication, keep hold until bounded deadline or release/requote.
6. On payment authorization/capture success, atomically transition hold/seat allocations to `BOOKED` and booking `CONFIRMED`.
7. Publish confirmation through outbox.
8. Ticket service issues credentials; notification is asynchronous.

Payment and seat store are separate, so this is a saga with unknown-outcome handling.

## 15. Payment Success Near Expiry

Race:

~~~text
hold expires at T
provider succeeds at T + network delay
expiry worker releases seat
another buyer holds/books seat
~~~

Safe approaches:

- Before provider call, transition hold to `PAYMENT_IN_PROGRESS` with a short bounded grace lease and prevent expiry takeover until grace ends.
- Authorize payment, then atomically book within valid grace; if booking fails, void/refund payment.
- Keep payment pending/manual if outcome and seat ownership conflict.

Never retroactively steal a seat from another confirmed booking. Financial compensation is preferable to double booking.

## 16. Unknown Payment Outcome

Provider may capture/authorize while response is lost.

- Booking becomes `PAYMENT_PENDING_UNKNOWN`.
- Hold remains in bounded payment grace if policy allows.
- Query provider by stable payment intent/idempotency key.
- Process signed webhook idempotently.
- If success and seats still valid for workflow, confirm.
- If success but seats released/unavailable, void/refund and offer support/alternatives.
- If failure, release hold.

Do not issue a second unrelated charge.

## 17. Booking State Machine

~~~mermaid
stateDiagram-v2
    [*] --> HOLD_ACTIVE
    HOLD_ACTIVE --> PAYMENT_IN_PROGRESS
    HOLD_ACTIVE --> EXPIRED
    PAYMENT_IN_PROGRESS --> PAYMENT_PENDING_UNKNOWN
    PAYMENT_IN_PROGRESS --> CONFIRMED
    PAYMENT_IN_PROGRESS --> PAYMENT_FAILED
    PAYMENT_PENDING_UNKNOWN --> CONFIRMED
    PAYMENT_PENDING_UNKNOWN --> PAYMENT_FAILED
    PAYMENT_FAILED --> RELEASED
    CONFIRMED --> TICKET_ISSUED
    CONFIRMED --> CANCELLATION_REQUESTED
    CANCELLATION_REQUESTED --> CANCELLED
    CANCELLED --> REFUNDING
~~~

Every transition has command ID, expected state/version, actor, timestamp, and reason.

## 18. General Admission

General admission has quantity rather than seat IDs:

~~~text
available = capacity - active_held - booked - blocked
~~~

Atomic reservation:

~~~sql
UPDATE ga_bucket
SET held = held + :quantity,
    version = version + 1
WHERE event_id = :event_id
  AND tier_id = :tier_id
  AND capacity - held - booked - blocked >= :quantity;
~~~

One hot counter can bottleneck. Options:

- Admission rate below shard capacity.
- Preallocate inventory leases to multiple booking shards.
- Periodically rebalance unused leases.

Leasing scales writes but can strand tickets and creates bounded accounting complexity. Sum of shard allocations must never exceed authoritative capacity.

## 19. Waiting Room

Purpose: shape demand to safe mutation/payment capacity and improve fairness.

Flow:

1. Before sale, users join with authenticated session/device/risk signals.
2. System assigns random/fair rank within policy window, not fastest network only.
3. Clients poll/receive position with backoff.
4. Admission controller issues short-lived signed token with event, user/session, nonce, expiry, request budget.
5. Booking API validates token and rate-limits actions.
6. Token cannot guarantee a seat; it only permits access.

Waiting room itself must scale independently using partitioned durable queue/order representation or probabilistic cohorts. Exact live position for ten million users is expensive and often unnecessary; show range/estimated wait.

## 20. Admission Capacity

Admission rate derives from:

~~~text
seat transaction capacity
payment provider capacity
booking workflow capacity
current active holds and expiry rate
remaining inventory
target hold success/latency
~~~

Use feedback with safe min/max and smoothing. Stop/reduce admission when seat store or payment saturates.

As inventory approaches zero, avoid admitting huge cohorts. Publish sold-out only after authoritative state/reconciliation, while preserving a small reserve for in-flight valid holds.

Queue does not create capacity; it controls when demand consumes it.

## 21. Event Partitioning

Co-locate all seat allocations/holds for an event or event section in one logical transactional shard.

### Whole event shard

Simple multi-seat transactions and totals; one hot event can exceed shard.

### Section shard

Scales large venue. Selecting seats across sections requires multi-shard transaction or separate holds; cap selection to one section/session where possible.

Assign popular events dedicated shards/cells before onsale. A routing map resolves `event_id -> allocation cluster/shards` and is immutable during the critical sale when possible.

Platform-wide search/catalog remains separately partitioned and cached.

## 22. Availability Read Model

Allocation commits emit versioned events:

~~~text
SeatHeld
HoldExpired
SeatBooked
SeatBlocked
BookingCancelled
~~~

Project into:

- Section availability counts
- Seat bitmap/status overlay
- Price-tier availability
- Sold-out banner

Projection can duplicate/reorder; apply seat/allocation version and reconcile snapshots against authoritative store.

Clients seeing stale available seat simply lose the hold race and receive alternatives. Clients must never infer booking success from map color.

## 23. Alternative Seat Suggestions

On hold conflict, return nearby alternatives from current read model:

- Same row/section/price tier
- Contiguous group of requested size
- Accessibility requirements
- View/quality score

Selection service can precompute contiguous seat groups, but final hold still uses authoritative transaction.

To avoid thundering herd on one suggested seat set, return several randomized/ranked alternatives or offer server-side best-available atomic allocation.

## 24. Best-Available Atomic Allocation

For users who do not choose exact seats:

1. Query candidate contiguous groups from derived index.
2. Attempt conditional multi-seat hold in rank order.
3. Retry bounded alternatives under one request/idempotency key.
4. Return selected group or sold out.

Derived index may be stale; failed CAS is normal. Keep retry count/deadline bounded so one request does not scan entire venue under contention.

## 25. Ticket Issuance and Scanning

Ticket contains opaque ticket ID plus signed/rotating credential associated with event/seat/owner/state.

At venue:

- Scanner verifies signature/offline policy and checks online redemption state when connected.
- First valid redemption conditionally marks `USED` with gate/time/device.
- Duplicate scan returns already-used details to authorized staff.
- Rotating QR reduces screenshot reuse but requires time sync/connectivity design.
- Transfer/reissue revokes old credential version.

Offline validation improves availability but cannot globally prevent simultaneous reuse at disconnected gates without later conflict. Define risk/fallback policy.

## 26. Cancellation and Refund

Cancellation eligibility depends on event policy/time/ticket state. Workflow:

1. Create idempotent cancellation request.
2. Conditionally mark booking/tickets cancellation pending; block scan/transfer.
3. Release/resell seats only when policy permits and ownership transition is committed.
4. Issue stable refund through payment service.
5. Track unknown/refund settlement.
6. Publish availability/ticket events.

Do not release a seat before preventing old ticket redemption.

## 27. Multi-Region Design

- Event browse/seat read models served globally.
- Each event allocation has one home region/shard for holds/bookings.
- Waiting rooms can be regional but issue admission to the event home.
- Payment callbacks enter globally and route to booking owner.
- Booking/ticket/read data replicate to DR/venue regions.
- Failover requires fencing old allocation owner and reconciling active holds/payment attempts before mutation.

Strict seat ownership conflicts with independent active-active regional writes for the same event. Route writes rather than merge double bookings.

## 28. Security and Abuse

- Authenticate user/session and bind admission token to event/user/device/risk context.
- High-entropy signed tokens with nonce, expiry, action/rate limits; prevent replay.
- Bot detection, CAPTCHA/risk where appropriate, per-account/card/address/phone quantity limits.
- Prevent seat-map scraping and hold hoarding with hold quotas/cooldowns.
- Server validates price/tier/fees; client amount is untrusted.
- Tokenize payment; isolate payment credentials and webhooks.
- Ticket credentials signed, versioned, revocable, non-enumerable.
- Protect organizer/admin seat blocks and audit every manual allocation/refund/reissue.
- Encrypt personal data and limit event attendance exposure.
- Avoid exact queue-position manipulation/leakage.

## 29. Observability and Correctness Metrics

- Waiting-room join/admission rate, estimated wait, token validation/replay
- Seat store transaction latency/conflict/lock/CAS rate
- Active holds, expiry lag, payment-grace age
- Hold-to-book conversion and drop-off
- Payment unknown/refund age
- Allocation/read-model version lag and reconciliation mismatches
- Double-booking invariant violations (must be zero)
- Tickets issued/redeemed/duplicate scans
- Hot event/section/shard saturation
- Sold-out accuracy and in-flight inventory
- Bot/hold-hoarding indicators

Use event-level dashboards before onsale and automated stop-admission thresholds.

## 30. Reliability and Recovery

- Multi-zone transactional allocation store.
- Durable hold/booking/payment/ticket history and outbox.
- Timer/reconciliation for expired/grace/stuck holds.
- Point-in-time backup and restore tests without resurrecting sold seats incorrectly.
- Read model rebuild from allocation snapshot/events.
- Dedicated popular-event capacity and load test with realistic contention.
- Runbooks for provider outage, waiting-room failure, event shard failure, duplicate ticket, and regional failover.

Restoring old allocation data after bookings continued creates conflicts; disaster recovery must respect RPO and external payment/ticket evidence.

## 31. AWS Mapping Example

- CloudFront/S3 for event/venue static content
- API Gateway/ALB and stateless booking APIs
- Aurora/RDS for transactional seat/hold/booking allocations, or DynamoDB transactions/conditional writes with event-coherent key design
- ElastiCache/DynamoDB for waiting-room/session/read overlays where semantics fit
- SQS/EventBridge/Step Functions for hold timers, workflow, and outbox consumers
- MSK/Kinesis for allocation/read-model events
- Payment/notification adapters, KMS/IAM/WAF/CloudWatch/OpenTelemetry

Benchmark contention and transaction shape for one hot event; average platform throughput is misleading.

## 32. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Two users hold same seat | One conditional transaction succeeds; loser gets conflict/alternatives |
| Client retries hold | Same key returns same hold and original expiry/outcome |
| Expiry worker is late | Logical expiry blocks booking; map cleanup catches up |
| Payment succeeds after expiry | Payment grace/resolve; if seat unavailable, void/refund, never steal/double book |
| Payment response lost | Pending unknown, query/webhook stable intent, no new charge |
| Booking commits but ticket worker fails | Outbox retries issuance idempotently |
| Availability projection lags | Hold authority remains correct; clients may see stale color |
| Waiting room overloads | Partition/cache/poll backoff; stop admission rather than expose seat DB |
| Event shard region fails | Fenced DR promotion/reconcile active holds/payments before resume |
| Ticket scanned twice | Conditional first redemption; second flagged with authoritative record |

## 33. Common Interview Mistakes

- Treating seat-map cache as booking authority
- Check available then update in separate operations
- Separate lock service without database fencing/CAS
- Client clock controls hold expiration
- Cleanup timer delay makes hold valid
- All ten million users hit seat database
- Waiting-room token promised a seat
- Payment timeout treated as failure/new charge
- Releasing seat before cancelling ticket/redemption rights
- Active-active writes for same event with conflict merge
- No idempotency or multi-seat atomicity
- Average QPS estimate without hot-event contention

## 34. Five-Minute Interview Answer

> Static event/venue/seat geometry is CDN-cached, while availability is a versioned derived bitmap. A hold request reaches the event's home allocation shard only after a waiting-room admission token. Within one transaction it conditionally proves all up-to-six seats available or expired, creates one server-timed hold, updates every allocation, and emits an outbox event. The seat map may be stale; hold outcome is authoritative.
>
> Hold expiry is logical on every command plus asynchronous physical cleanup. Booking starts a durable payment workflow and moves the hold into a short bounded payment-in-progress grace. Provider timeout becomes pending unknown and is resolved by the same payment intent/webhook/query. If payment succeeds but seat can no longer be booked, the system voids/refunds; it never steals a confirmed seat. Confirmation atomically marks seats booked and later issues idempotent signed tickets.
>
> A hot onsale waiting room admits only safe seat/payment capacity, with authenticated short-lived anti-replay tokens and approximate wait. Popular events get dedicated event/section shards; general admission can lease bounded inventory to shards. One event has one regional write authority and fenced DR failover. I monitor admission, hold conflicts/expiry, payment grace/unknown, allocation/read-model divergence, shard saturation, double-booking invariant, and ticket redemption fraud.

## 35. Design Checklist

- Assigned versus general admission, hold duration, quantity, payment semantics clarified
- Normal and hot-event demand/supply calculated
- Seat allocation authority separated from stale seat map
- Multi-seat all-or-none conditional transaction designed
- Logical versus physical expiration explained
- Idempotent hold/booking/payment state machine included
- Payment grace and success-after-expiry conflict handled
- Waiting room/admission capacity/fairness/token semantics covered
- Event/section partitioning and general-admission leasing trade-off included
- Ticket issuance/revocation/scanning and cancellation order designed
- Single event regional owner/fenced recovery, security, observability addressed

## 36. Popular Interview Questions

1. **How do you prevent double booking?**  
   Expected answer points: authoritative per-event seat allocation, atomic conditional multi-seat transition, unique booking, one active regional owner/fencing.
2. **How is a seat hold implemented?**  
   Expected answer points: server-timed hold ID/state/expiry, all-or-none transaction, allocation references, idempotency and version.
3. **What if hold cleanup is delayed?**  
   Expected answer points: logical expiry checked in every hold/booking mutation; cleanup/read projection can lag but cannot restore validity.
4. **What if payment succeeds after hold expires?**  
   Expected answer points: bounded payment grace; if ownership valid confirm, otherwise void/refund/manual support; never double book/steal.
5. **Why use a waiting room?**  
   Expected answer points: demand shaping/fairness/bot control to seat+payment capacity; token grants access, not inventory; queue itself scales.
6. **Pessimistic lock versus optimistic CAS?**  
   Expected answer points: lock waiting/easy transaction versus fail-fast conditional contention; admission plus CAS often better hot sale; DB remains authority.
7. **How do multiple-seat holds remain atomic?**  
   Expected answer points: co-locate event/section and one transaction with sorted IDs; cross-shard limits/product constraints or explicit compensation.
8. **How does general admission scale?**  
   Expected answer points: atomic capacity-held-booked counter; admission; optional bounded shard leases with stranded-capacity/rebalance/reconcile trade-off.
9. **How is seat availability served fast?**  
   Expected answer points: static geometry CDN, versioned bitmap/count read model, deltas/cache; stale is allowed, hold validates authority.
10. **How are tickets protected from reuse?**  
    Expected answer points: opaque signed/versioned credential, conditional first redemption, rotating QR/online-offline trade-off, transfer revokes old.
11. **How does cancellation work?**  
    Expected answer points: eligibility/state, disable ticket first, release/resell allocation atomically, idempotent refund, outbox/read update.
12. **How do popular events partition?**  
    Expected answer points: event or section dedicated shards/routing, selection transaction boundary, avoid moving during sale; browse separate.
13. **How does multi-region work?**  
    Expected answer points: global reads/waiting room, one event write home, callbacks route owner, replicated DR, term/fencing/reconcile before resume.
14. **What should be monitored?**  
    Expected answer points: admission/wait, CAS conflict/shard latency, active/expiry/payment grace, conversion, unknown payment, projection divergence, double book/ticket scans.
15. **How do you test an onsale?**  
    Expected answer points: realistic same-seat/section contention, duplicate requests, timer/payment races, bot/replay, wait admission, failover, invariant/reconciliation.
