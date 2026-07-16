# Design a Ride-Sharing System

This mock interview designs a real-time ride marketplace similar to Uber or Lyft. It covers rider quotes, dynamic pricing, high-volume driver location, geo indexing, low-latency matching, atomic offer acceptance, trip state, live tracking, payment, safety, and city-level isolation.

## 1. Interview Prompt

> Design a ride-sharing platform. Riders request trips, nearby drivers are matched, both track the trip, and payment occurs after completion.

## 2. Clarifying Conversation

**Candidate:** Which ride types and dispatch model should I support?

**Interviewer:** Start with one rider, one driver, immediate economy rides. Discuss scheduled rides and shared rides briefly.

**Candidate:** How often do driver locations arrive and what matching latency?

**Interviewer:** Active drivers send every two seconds. Most requests should receive a driver offer/assignment within ten seconds.

**Candidate:** Is the quoted fare fixed or estimated?

**Interviewer:** Show an estimate with an expiry and dynamic-pricing multiplier. Final fare may depend on actual trip under transparent rules.

**Candidate:** What scale?

**Interviewer:** 30 million trips/day, 10 million online drivers at peak, 2,000 cities, and five million concurrent active rider/driver connections.

**Candidate:** Is strong consistency required globally?

**Interviewer:** No global order. A driver cannot accept incompatible trips simultaneously, and a ride request gets at most one active assignment.

## 3. Functional Requirements

- Show nearby ride products, pickup ETA, and fare estimate.
- Let rider request/cancel a ride idempotently.
- Match eligible nearby drivers and send expiring offers.
- Ensure one winning driver assignment.
- Let driver accept/reject/cancel and update trip milestones.
- Track driver/rider location and ETA in near real time.
- Start/end trip with appropriate verification/proof.
- Calculate final fare and charge/refund through payment service.
- Support ratings, basic safety events, and support audit.
- Handle driver/rider no-show and reassignment.

Out of scope: autonomous vehicles, map/routing algorithms internally, full fraud ML, insurance claims, and driver payout accounting.

## 4. Non-Functional Requirements

| Concern | Requirement |
|---|---|
| Quote | p99 below 500 ms regionally |
| Match | Most assignments/offers within 10 seconds |
| Location | Latest state within a few seconds; intermediate loss tolerated |
| Assignment | Atomic per request and driver compatibility |
| Trip | Durable ordered lifecycle and audit |
| Payment | Stable intent, no blind duplicate charge |
| Isolation | City/cell failure contained |
| Safety/privacy | Precise location and contact access highly restricted |

## 5. Scale Estimation

Trips:

~~~text
30 million trips/day ~= 347 trips/second average
assume 20x peak      ~= 7,000 requests/second
~~~

Driver locations:

~~~text
10 million online drivers / 2 seconds
= 5 million location updates/second peak
~~~

Location traffic dwarfs trip creation. If each compact update is 100 bytes before protocol/replication:

~~~text
5 million x 100 bytes = 500 MB/second raw payload
~~~

Persisting all raw points forever is petabyte-scale quickly. Latest state, operational trip history, safety retention, and aggregated analytics need separate policies.

## 6. Domain Ownership

| Domain | Authoritative state |
|---|---|
| Driver | Eligibility, vehicle/product capability, availability |
| Location | Latest sequenced driver/rider location and retained events |
| Pricing | Quote, surge/fee/rule versions, final fare calculation |
| Ride request | Rider intent, quote, search state, cancellation |
| Dispatch | Offers and assignment winner |
| Trip | Pickup/start/end milestones and route summary |
| Payment | Payment method token, charge/refund/provider state |
| Safety | Incident records, emergency workflows, access audit |

## 7. Core Entities

~~~text
Driver(driver_id, city_id, vehicle/product capabilities,
       eligibility, availability_state, version)
DriverSession(driver_id, device_id, city_id, connection, lease_expiry)
Location(entity_id, sequence, lat, lon, accuracy, heading,
         speed, event_time, received_time)
RideQuote(quote_id, rider_id, product, pickup, dropoff,
          estimated_fare_range, surge_multiplier, ETA,
          rule_versions, expires_at)
RideRequest(ride_id, rider_id, quote_id, state, version, created_at)
DriverOffer(offer_id, ride_id, driver_id, state, expires_at, score_version)
Assignment(ride_id, driver_id, state, assigned_at, version)
Trip(trip_id, ride_id, driver_id, state, start/end/proof, version)
Fare(trip_id, amount_minor, currency, components, pricing_version)
~~~

## 8. API and Streaming Contracts

### Quote

~~~http
POST /v1/ride-quotes

{"pickup":{"lat":19.076,"lon":72.878},
 "dropoff":{"lat":19.118,"lon":72.908},
 "product":"ECONOMY"}
~~~

### Request ride

~~~http
POST /v1/rides
Idempotency-Key: rider7-request91

{"quoteId":"quote-71", "paymentMethodToken":"pm_tok_..."}
~~~

### Driver offer acceptance

~~~http
POST /v1/driver-offers/offer-88/accept
Idempotency-Key: driver9-offer88-accept
~~~

### Location frame

~~~json
{
  "type": "LOCATION",
  "sequence": 8911,
  "lat": 19.076,
  "lon": 72.878,
  "accuracyM": 8,
  "eventTime": "2026-07-17T14:01:02Z"
}
~~~

WebSocket/gRPC/efficient mobile protocol may carry frequent updates; commands remain idempotent and durable through services.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    R["Rider apps"] --> API["City API/real-time gateways"]
    D["Driver apps"] --> GW["Driver gateways"]
    GW --> LI["Location ingestion"]
    LI --> GEO[("Latest geo index")]
    LI --> LS["Location stream"]
    API --> PR["Quote/pricing service"]
    API --> RR["Ride request service"]
    RR --> DSP["Dispatch/matching"]
    DSP --> GEO
    DSP --> GW
    RR --> TDB[("Ride/trip workflow store")]
    TDB --> EV["Outbox/event stream"]
    EV --> TRACK["Tracking read model"]
    EV --> PAY["Payment service"]
    TRACK --> API
~~~

The city cell is the natural unit because supply, demand, maps, prices, and regulations are local.

## 10. Driver Online and Availability State

Driver states:

~~~text
OFFLINE
AVAILABLE
OFFERED (may still receive bounded policy offers)
ASSIGNED
EN_ROUTE_PICKUP
ON_TRIP
PAUSED/SUSPENDED
~~~

Online socket/location does not automatically mean eligible. Availability derives from driver command, valid documents/vehicle, no conflicting assignment, location freshness, and safety/account state.

Conditional version transitions prevent two systems from independently assigning driver. Session lease expiry removes stale driver from geo index, but durable `ASSIGNED/ON_TRIP` does not vanish just because socket disconnects.

## 11. Location Ingestion Pipeline

1. Authenticate device/session and bind driver ID server-side.
2. Validate coordinate range, accuracy, sequence, event time, and plausible movement.
3. Conditionally replace latest location only when sequence is newer.
4. Update appropriate city/product geo cells if driver eligible.
5. Append partitioned event for tracking, ETA, safety, analytics.
6. Coalesce updates sent to riders and storage.

Use latest KV/geo state for matching. Store selected trip-route points at lower rate or according to legal/safety need. Raw high-rate stream can have short retention/object lifecycle.

Backpressure drops old intermediate updates before newest. An old location is worse than skipping to current.

## 12. Geospatial Index

Hierarchical cells map two-dimensional space to keys. For each city/product cell, keep available driver IDs and latest timestamps.

Search:

~~~text
pickup cell -> neighboring ring 1 -> ring 2 ...
~~~

Filter stale/low-accuracy points and capability before expensive road ETA. Cell radius/precision adapts:

- Dense city center: small cells/subpartition.
- Sparse suburb: larger expansion.

Geo distance is candidate generation, not travel time. Bridges, highways, rivers, and one-way streets require route ETA for top candidates.

## 13. Quote and Pricing

Quote inputs:

- Pickup/dropoff and route estimate
- Product/vehicle type
- Estimated distance/duration/tolls
- Current supply-demand multiplier
- Booking/base/time/distance/minimum fees
- Promotions/taxes/market rules
- Confidence and expiry

Output snapshots rule/model versions and returns amount/range plus expiry. Rider accepts the quote; server revalidates unexpired ID and identity.

Final fare policy may be fixed upfront or recomputed from actual time/distance with bounded adjustments. Be transparent and store itemized components.

## 14. Dynamic Pricing

Aggregate supply/demand by city geo zone and time window:

~~~text
demand = open/new requests + predicted near demand
supply = eligible available drivers adjusted by acceptance probability
~~~

Pricing service smooths noisy ratios, caps changes, uses minimum sample size, and publishes versioned zone multipliers.

Risks:

- Oscillation causes drivers/riders to chase boundaries.
- Sparse zones produce unstable estimates.
- Manipulation/fake demand.
- Legal/emergency caps and fairness concerns.

Use hysteresis, temporal/spatial smoothing, bounded rate of change, fraud filters, experiments, and clear policy. Pricing is not a substitute for dispatch admission control.

## 15. Ride Request State Machine

~~~mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> SEARCHING
    SEARCHING --> OFFERING
    OFFERING --> ASSIGNED
    OFFERING --> SEARCHING: decline/expiry
    SEARCHING --> NO_DRIVER_AVAILABLE
    ASSIGNED --> DRIVER_EN_ROUTE
    DRIVER_EN_ROUTE --> DRIVER_ARRIVED
    DRIVER_ARRIVED --> ON_TRIP
    ON_TRIP --> COMPLETED
    REQUESTED --> CANCELLED
    SEARCHING --> CANCELLED
    ASSIGNED --> CANCELLATION_REQUESTED
    ON_TRIP --> SAFETY_SUPPORT
~~~

Payment/preauthorization and cancellation fee are coordinated workflows, not hidden in one trip-state column.

## 16. Dispatch Candidate Generation

1. Select eligible fresh drivers from pickup and adjacent cells.
2. Filter product/vehicle/accessibility/capacity and conflicts.
3. Estimate pickup time cheaply.
4. Retrieve a bounded top set for road ETA.
5. Score with pickup ETA, acceptance, idle/fairness, destination/supply positioning, driver/rider constraints, and marketplace policy.
6. Create expiring offers.

Limit search rounds/radius/deadline. After threshold, tell rider no driver or ask to wait/requote rather than run unbounded global search.

## 17. Offer Strategy

### Sequential

Best driver gets short exclusive offer.

### Batched

Small set gets same/related offers; first valid accept wins.

### Continuous auction-like matching

Periodically optimize a batch of requests and drivers for total objective. Better marketplace efficiency but more waiting/complexity.

For ten-second target, bounded batches or fast sequential waves are defensible. Avoid blasting every driver: it creates distraction, races, and notification load.

## 18. Atomic Assignment

Acceptance transaction/conditional workflow must establish both:

~~~text
ride has no active driver
driver has no incompatible active assignment
offer is active, unexpired, and belongs to both
~~~

If ride and driver state are on different partitions, options include:

- Co-locate assignment authority in dispatch cell and use reservation/lease on driver.
- Deterministic ordered conditional reservations with compensation.
- Transactional store supporting both records within city shard.

Assignment ID and fencing token are passed to trip/location commands. A stale prior assignment cannot start a new trip.

## 19. Matching Concurrency and Fairness

Multiple matching workers partition by city/request and acquire leases or consume ordered request stream. One request has one active search version.

Fairness/marketplace goals:

- Avoid starving drivers far from hot center.
- Avoid repeatedly offering low-quality requests to same driver.
- Balance pickup ETA with driver idle time/earnings opportunity.
- Respect rider accessibility/safety/product constraints.

Score policy is versioned and evaluated through experiments with cancellation, wait, driver utilization, and fairness guardrails, not acceptance rate alone.

## 20. Trip Lifecycle

After assignment:

1. Driver navigates to pickup; rider sees ETA/location.
2. Driver marks arrived, validated by time/location signals.
3. Rider/driver verifies correct match through PIN/name/vehicle policy.
4. Start command conditionally transitions assignment/trip.
5. On-trip location route is sampled/durable according to safety/billing policy.
6. End command includes location/time and trip evidence.
7. Fare service calculates final itemized amount.
8. Payment service captures/charges stable trip payment intent.
9. Receipts/ratings/events happen asynchronously.

Trip completion can be `PAYMENT_PENDING`; do not keep driver/rider blocked indefinitely on provider response.

## 21. ETA and Routing

ETAs:

- Driver-to-pickup ETA
- Rider wait ETA
- Pickup-to-destination ETA
- Remaining on-trip ETA

Use routing service plus live/historical traffic and pickup overhead. Cache popular route segments/tiles, not arbitrary complete routes blindly.

Update on significant route/location/traffic change. Smooth minor noise and show ranges where uncertainty is high.

Routing outage fallback uses straight-line/historical heuristics for matching and last route for navigation, but safety-critical navigation may rely on client map provider/offline route.

## 22. Real-Time Tracking

Tracking service materializes:

~~~text
ride/trip state version
driver public-safe latest location/time
pickup/destination summary
ETA and route polyline/version
allowed rider/driver actions
~~~

WebSocket/SSE pushes coalesced updates. Client reconnect fetches current snapshot; no need to replay all points.

One driver's location fans out to rider, safety/ETA, and perhaps operations. A stream/pub-sub handles independent consumers. Slow rider socket drops old points and keeps newest.

## 23. Cancellation and No-Show

Cancellation policy depends on state/time/location:

- Before assignment: immediate.
- Driver en route: possible fee after grace period.
- Driver arrived/rider no-show: evidence and timer.
- On trip: safety/support workflow, not ordinary cancel.

Command uses authoritative state/version and creates durable decision/fee workflow. Driver and rider cancellation can race; one conditional transition wins, and payment/assignment compensation follows.

No-show timer is durable and rechecks current state before action.

## 24. Payment Flow

Possible sequence:

- Validate payment method/preauthorize before or during request.
- Create stable payment intent associated with ride.
- On completion, calculate fare then capture/charge idempotently.
- If provider result unknown, trip is completed with payment pending and reconciliation continues.
- Cancellation fee/toll/tip/refund are separate idempotent adjustments.

Driver payout is a separate ledger/settlement domain consuming completed trip/fare/payment events.

Never allow a client-supplied final fare or retry with a new payment identity after timeout.

## 25. Scheduled Rides Extension

Scheduled ride is durable future demand:

- Validate time/market/product and create reservation.
- Forecast/possibly preassign supply close to pickup.
- Start dispatch at planned lead time.
- Requote/confirm policy and reminders.
- Handle driver cancellation with reserved backup/search.

Preassigning too early strands driver flexibility; too late loses reliability. Use service-level tier and city supply forecast.

Scheduled timer system uses due-time buckets, leases, deterministic dispatch-start command, and reconciliation.

## 26. Shared Rides Extension

Shared rides require matching requests whose pickup/drop routes and time windows are compatible.

The system solves a rolling constrained route-insertion problem:

- Candidate active vehicles near pickup
- Check capacity and maximum detour for all riders
- Insert pickup/dropoff stops into route
- Recompute ETAs/fares and accept only within promises
- Version/fence stop plan

Use heuristics under milliseconds/seconds; global optimum is impractical. Shared rides trade utilization/cost for wait/detour and much harder cancellation/state logic.

## 27. Partitioning and Cell Architecture

- City/market is operational cell and failure boundary.
- Geo index partitions by adaptive city cell/product.
- Location stream partitions by driver ID; latest store by driver.
- Ride/dispatch stream partitions by ride ID.
- Driver assignment ownership resides in current city cell.
- Trip/payment records use stable global IDs with city/home region.

Global control plane distributes validated pricing/safety/config, but city data plane keeps last-known-good and continues independently for a bounded period.

When driver crosses city boundary, perform explicit session/availability handoff; on-trip ownership remains with trip cell until completion.

## 28. Multi-Region and Failure Recovery

- Route each city to active regional cell with nearby DR.
- Replicate durable rides, assignments, trips, payment references, and events.
- Latest location/connection geo state is soft and rebuilds after reconnect.
- Failover promotes one fenced dispatch/trip owner; old owner cannot issue valid offer/start tokens.
- Rider/driver clients reconnect, fetch current trip snapshot, and resend latest sequenced location.
- In-flight payment is reconciled before another provider attempt.

During a partition, availability may reduce for new matches rather than assign one driver twice.

## 29. Security, Safety, and Privacy

- Strong rider/driver/device authentication and session binding.
- Verify driver eligibility/vehicle and protect document data.
- Match-specific signed/fenced action tokens for accept/start/end.
- Mask phone and exact pickup/dropoff information by lifecycle/role.
- Encrypt precise location; strict access, minimal retention, audited safety/support use.
- Detect GPS spoofing, impossible movement, fake trips, collusion, account takeover, payment/coupon abuse.
- Rate-limit ride requests, offer actions, location, scraping, and communication.
- Emergency/SOS workflow has reliable high-priority path and location evidence policy.
- Avoid exposing rider live location to unassigned/old drivers.
- Audit manual trip/fare/payment/safety changes.

## 30. Observability and Marketplace Metrics

Technical:

- Location ingest QPS/latency/drop/out-of-order/staleness
- Geo query and route ETA latency/hot cells
- Offer delivery/accept latency and assignment CAS conflicts
- Ride/trip state age and workflow errors
- Tracking socket lag/reconnect/buffer
- Pricing/config version/freshness

Marketplace/product:

- Request-to-match time and no-driver rate
- Pickup ETA error/rider wait
- Driver utilization/idle/pickup distance
- Rider/driver cancellation by stage
- Quote versus final fare discrepancy
- Trip completion, safety incidents, payment pending
- Supply-demand and surge calibration/fairness guardrails

## 31. Reliability and Degradation

- Pricing model down: last-known/rule quote with conservative expiry.
- Route service slow: coarse ETA for candidate generation; top-route deadline/fallback.
- Location pipeline overload: drop old/intermediate, preserve newest/important trip evidence.
- Dispatch model down: nearest eligible heuristic with atomic assignment.
- Tracking push down: polling current snapshot.
- Payment down: trip completes, payment pending/retry/reconcile.
- City cell overloaded: admission/wait/no-driver response; isolate other cities.
- Global config down: validated last-known-good.

Safety, assignment correctness, and trip history are not optional degradation targets.

## 32. AWS Mapping Example

- Global Accelerator/Route 53 and regional load balancers/API layers
- ECS/EKS/EC2 or API Gateway WebSocket for real-time gateways
- Kinesis/MSK for high-volume location and domain events
- ElastiCache/DynamoDB or specialized geo services for latest driver/geo-cell data after benchmarking
- Aurora/DynamoDB for ride, offer, assignment, trip, idempotency state
- SQS/EventBridge/Step Functions for timers/workflows
- Map/routing provider or dedicated routing service
- Payment/notification adapters, S3 analytics lake, CloudWatch/OpenTelemetry

City-cell isolation and state contracts matter more than the exact managed database name.

## 33. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Rider retries request | Same idempotency key returns same ride request |
| Two drivers accept simultaneously | Conditional ride+driver assignment yields one valid winner |
| Driver accepts expired offer | Rejected by authoritative expiry/version |
| Old location arrives after new | Sequence/version ignores it |
| Driver gateway dies | Lease expires, driver reconnects; durable assignment/trip remains |
| Dispatch worker dies | Persisted search/offer state and stream retry resume |
| Route service times out | Coarse ETA/next candidate or explicit delay within deadline |
| Rider cancels while driver accepts | Conditional state chooses valid transition; assignment/payment compensation |
| Payment response lost after trip | Stable intent pending/query/webhook/reconcile, no duplicate charge |
| City region fails | Fenced DR owner, clients reconnect/sync, geo soft state rebuilds |

## 34. Common Interview Mistakes

- Global driver scan or one geo table for every city
- Storing every GPS point in trip relational row
- Treating latest socket state as durable assignment/trip truth
- Non-atomic first-driver-wins in application memory
- Ignoring driver-side conflicting assignment
- Exact expensive routing for every nearby driver
- Dynamic price with no version/expiry/smoothing/guardrail
- One state machine that ignores cancellation/payment side workflows
- No reconnect/current snapshot protocol
- Payment charge blocks trip completion indefinitely
- Showing precise location beyond authorization window
- No city isolation/fenced regional failover

## 35. Five-Minute Interview Answer

> The system is divided into city cells. Driver gateways ingest authenticated sequenced locations every two seconds, update a latest-location and hierarchical geo-cell index, and publish to a stream. Old points are ignored; intermediate points can be coalesced, while latest and trip/safety evidence are preserved. A quote combines route, product, supply-demand, rules, and an expiring pricing version.
>
> An idempotent ride request enters a durable search state. Dispatch expands nearby cells, filters fresh eligible drivers, cheaply estimates pickup, road-scores only a bounded set, and sends short expiring offers. Acceptance conditionally proves both ride unassigned and driver available under the offer/fencing token; one winner persists and all others revoke. Trip start/end and cancellation are versioned durable transitions, while tracking WebSockets push a current read model and reconnect by snapshot.
>
> Final fare uses server route/time/rule evidence and a stable payment intent; unknown payment outcomes remain pending without blocking durable trip completion. Each city has one active regional owner and a fenced DR replica; location/connection soft state rebuilds when apps reconnect. Model/routing outages fall back to rules/nearest eligible matching, never bypassing assignment safety. I monitor location freshness, geo hot cells, request-to-match and offer outcomes, pickup ETA, cancellations, trip-state age, fare variance, safety, and payment pending.

## 36. Design Checklist

- Ride types, quote policy, location cadence, match target, payment timing clarified
- Trip and location QPS/bandwidth estimated separately
- City-cell domain ownership and state entities named
- Sequenced latest location, geo index, stream/history lifecycle designed
- Quote/surge version, expiry, smoothing, and safety discussed
- Candidate generation versus expensive route scoring separated
- Offer strategy and atomic ride+driver winner explained
- Durable ride/trip/cancellation state and reconnect included
- ETA/tracking and slow-client behavior covered
- Payment pending/adjustments and scheduled/shared extensions addressed
- Regional fenced failover, safety/privacy, degradation, observability included

## 37. Popular Interview Questions

1. **How do you find nearby drivers?**  
   Expected answer points: latest fresh eligible state in hierarchical geo cells, adjacent expansion, cheap distance then top road ETA, adaptive density.
2. **How do you ensure one driver per ride and one ride per driver?**  
   Expected answer points: active offer/expiry, conditional transactional reservation/assignment of both invariants, stable assignment/fencing token.
3. **How do five million location updates per second work?**  
   Expected answer points: regional gateways, sequence validation, latest KV/geo index, partitioned stream, coalesce/drop old, separate retention/analytics.
4. **How does dispatch choose a driver?**  
   Expected answer points: filter eligibility/capability/freshness, pickup ETA, acceptance/fairness/position score, bounded offers and search deadline.
5. **Sequential versus batch offers?**  
   Expected answer points: fewer races/slower declines versus lower matching latency/more revocations/load; bounded batch and first conditional winner.
6. **How is surge pricing computed?**  
   Expected answer points: zone/window supply-demand and predictions, smoothing/hysteresis/caps/min samples, versioned quote, manipulation/legal/fairness guardrails.
7. **How do you calculate ETA?**  
   Expected answer points: route/live+historical traffic/pickup overhead, update significant changes, confidence/calibration, coarse fallback.
8. **How does tracking recover after disconnect?**  
   Expected answer points: socket events are hints; authenticated current snapshot/version, latest location, resume future updates; no full GPS replay.
9. **How do cancellations race assignment/start?**  
   Expected answer points: authoritative conditional state/version, durable timer/policy, one valid transition, assignment/payment compensation.
10. **What happens if payment fails after ride?**  
    Expected answer points: trip remains completed, payment state pending/retry/reconcile stable intent, debt/risk workflow; no blind duplicate.
11. **How do scheduled rides work?**  
    Expected answer points: durable due-time demand, lead-time forecast/dispatch, deterministic timers, preassignment trade-off and backup.
12. **How do shared rides change design?**  
    Expected answer points: route insertion/capacity/detour/time constraints, rolling heuristic, versioned stop plan, harder ETA/cancellation.
13. **How do regions fail over?**  
    Expected answer points: city active cell/DR, replicate durable ride/trip, term/fencing, reconcile assignments/payment, clients rebuild location soft state.
14. **What are major safety/privacy controls?**  
    Expected answer points: role/lifecycle location masking, precise-data encryption/retention/audit, match tokens, GPS spoof/fraud detection, SOS path.
15. **What should be monitored?**  
    Expected answer points: location freshness/hot cells, match/offer/assignment, ETA and wait, utilization/cancel, trip state, fare/payment/safety/failover.
