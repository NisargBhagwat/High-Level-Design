# Design a Food Delivery System

This mock interview designs a marketplace connecting customers, restaurants, and couriers. It combines catalog/menu browsing, an order/payment saga, restaurant acceptance and preparation, real-time courier location, geo-based dispatch, ETA prediction, live tracking, and city-level failure isolation.

## 1. Interview Prompt

> Design a food delivery platform similar to DoorDash, Swiggy, or Uber Eats. Customers order from restaurants, couriers deliver, and all parties track status.

## 2. Clarifying Conversation

**Candidate:** Should I cover restaurant discovery/menu, ordering/payment, courier dispatch, and live tracking?

**Interviewer:** Yes. Focus most deeply on the order lifecycle and dispatch.

**Candidate:** Can restaurants reject orders or mark menu items unavailable? Is payment captured immediately?

**Interviewer:** Restaurants may reject or time out. Authorize payment at checkout and capture after acceptance according to policy.

**Candidate:** How frequently do couriers send location?

**Interviewer:** Every 2-5 seconds while active. Customers should see updates within a few seconds.

**Candidate:** What scale?

**Interviewer:** 20 million orders/day across 1,000 cities, 5 million active couriers at peak, and 100 million customer browse requests/hour at meal peaks.

**Candidate:** Can one courier carry multiple orders?

**Interviewer:** Start with one active delivery, then discuss batching.

## 3. Functional Requirements

- Discover nearby open restaurants and menus.
- Show estimated delivery time, fees, and item availability hints.
- Create cart and place order idempotently.
- Revalidate menu price/availability and authorize payment.
- Send order to restaurant for accept/reject/preparation updates.
- Find and assign an eligible courier.
- Track courier/order location and status in near real time.
- Capture/void/refund payment according to lifecycle.
- Handle cancellation, timeout, support, and proof of delivery.
- Notify customer, restaurant, and courier.

Out of scope: restaurant payouts, route-navigation engine internals, promotion ML, support-agent UI details, and food-quality dispute policy.

## 4. Non-Functional Requirements

| Concern | Requirement |
|---|---|
| Browse | Low latency/high availability; bounded stale menu/ETA acceptable |
| Order | Durable, idempotent, explicit state and compensation |
| Dispatch | Low seconds latency, geographically local, fair enough |
| Location | High write volume, latest value fast, history lifecycle |
| Tracking | Eventual within a few seconds, droppable intermediate points |
| Payment | No blind duplicate charge; unknown state reconciled |
| Isolation | One city/restaurant/courier/provider issue contained |
| Safety/privacy | Location access tightly scoped and retained minimally |

## 5. Scale Estimation

Orders:

~~~text
20 million/day ~= 231 orders/second average
meal peak 20x  ~= 4,600 orders/second
~~~

Courier location at five-second interval:

~~~text
5 million active couriers / 5 seconds
= 1 million location updates/second
~~~

Location ingestion dominates write QPS. Storing every point forever in the transactional order database would be expensive and unnecessary.

If one order emits 100 status/location-derived tracking updates, 2 billion order-related events/day flow through real-time systems.

## 6. Domain Ownership

| Domain | Authoritative state |
|---|---|
| Restaurant/menu | Restaurant hours, item/option price and availability version |
| Discovery | Derived geo/search index and ETA/fee hints |
| Order | Customer order state, immutable item/price/address snapshot |
| Payment | Intent, authorization, capture/refund/provider attempts |
| Dispatch | Assignment offers and current courier-order assignment |
| Courier | Eligibility, online state, vehicle/capacity |
| Location | Latest courier location/sequence plus retained history policy |
| Delivery | Pickup/dropoff proof and delivery workflow |

Read models aggregate these; they do not become command authority.

## 7. Core Entities

~~~text
Restaurant(restaurant_id, market/city, location, hours, state, version)
MenuItem(item_id, restaurant_id, price_minor, currency,
         availability, options, version)
DeliveryQuote(quote_id, restaurant, address, subtotal, fees,
              estimated_window, rule_versions, expires_at)
Order(order_id, customer_id, restaurant_id, quote_id,
      amount_minor, state, version, created_at)
OrderLine(order_id, item/options/name/price snapshots, quantity)
RestaurantTask(order_id, state, promised_ready_at, version)
Courier(courier_id, city, eligibility, availability_state, version)
Location(courier_id, sequence, lat, lon, accuracy, event_time)
DispatchOffer(offer_id, order_id, courier_id, state, expires_at, score_version)
Assignment(order_id, courier_id, state, version)
Delivery(order_id, pickup/dropoff state, proofs, version)
~~~

## 8. API and Real-Time Contracts

### Place order

~~~http
POST /v1/orders
Idempotency-Key: customer7-cart91-attempt1

{
  "restaurantId": "r-42",
  "cartVersion": 8,
  "deliveryQuoteId": "q-71",
  "paymentMethodToken": "pm_tok_..."
}
~~~

Returns order ID and `PENDING_RESTAURANT/PROCESSING` state.

### Restaurant action

~~~http
POST /v1/restaurant-orders/ord-91/accept
Idempotency-Key: restaurant-device4-ord91-accept

{"estimatedReadyAt": "2026-07-17T13:20:00Z"}
~~~

### Courier location

~~~http
POST /v1/couriers/current/location

{"sequence": 1881, "lat": 19.0760, "lon": 72.8777,
 "accuracyM": 12, "eventTime": "2026-07-17T13:02:01Z"}
~~~

WebSocket/SSE/push channels deliver offers and tracking hints; durable APIs/state recover missed events.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    CU["Customer apps"] --> G["Regional/city API layer"]
    RE["Restaurant apps"] --> G
    CO["Courier apps"] --> LOC["Location ingestion"]
    G --> DISC["Discovery/menu read services"]
    G --> ORD["Order orchestrator"]
    ORD --> RST["Restaurant order service"]
    ORD --> PAY["Payment service"]
    ORD --> DSP["Dispatch service"]
    LOC --> GEO[("Latest geo index")]
    LOC --> LS["Location stream/history"]
    DSP --> GEO
    DSP --> CO
    ORD --> ODB[("Order/workflow store")]
    ODB --> EV["Event stream/outbox"]
    EV --> TRACK["Tracking read model/gateway"]
    TRACK --> CU
    TRACK --> RE
~~~

Partition most real-time work by city/market. A courier in Mumbai should not require a global matching query.

## 10. Discovery and Menu Path

Restaurant discovery index contains:

- Geo cell/location
- Open/closed schedule and temporary state
- Cuisine/tags/rating
- Delivery zone
- Estimated prep/delivery/fee hints
- Menu availability summary/version

Flow:

1. Determine customer geo cell and market.
2. Query nearby eligible restaurants from geo/search index.
3. Rank by ETA, quality, price, relevance, capacity, and policy.
4. Batch-hydrate current summaries.
5. Cache public menu/media.

Discovery is derived and can be slightly stale. Checkout revalidates restaurant state, item/options, price, quote, and address serviceability.

## 11. Quote and Checkout

Delivery quote snapshots:

~~~text
menu subtotal
tax
delivery/platform/small-order fees
promotion
estimated delivery window
restaurant/menu/pricing/ETA rule versions
expiry
~~~

Order creation:

1. Idempotently create order/workflow from current cart and quote.
2. Revalidate menu/version and serviceability.
3. Authorize payment using stable order payment intent.
4. Submit restaurant task with acceptance deadline.
5. Return pending state.

If restaurant rejects/times out, void authorization or refund according to payment stage and notify customer.

## 12. Order State Machine

~~~mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAYMENT_AUTHORIZED
    PAYMENT_AUTHORIZED --> SENT_TO_RESTAURANT
    SENT_TO_RESTAURANT --> RESTAURANT_ACCEPTED
    SENT_TO_RESTAURANT --> REJECTED
    RESTAURANT_ACCEPTED --> COURIER_ASSIGNED
    COURIER_ASSIGNED --> PREPARING
    PREPARING --> READY_FOR_PICKUP
    READY_FOR_PICKUP --> PICKED_UP
    PICKED_UP --> DELIVERED
    PAYMENT_AUTHORIZED --> CANCELLED
    RESTAURANT_ACCEPTED --> CANCELLATION_REQUESTED
    REJECTED --> REFUNDING
    CANCELLED --> REFUNDING
~~~

Restaurant, dispatch, delivery, and payment have their own detailed states. Customer order status is a durable summary derived from coordinated transitions.

## 13. Saga and Compensation

Local transactions cannot span order, restaurant, payment provider, and dispatch.

Saga steps use stable command IDs and durable outcomes:

~~~text
authorize payment
  -> restaurant accepts
      -> find courier
          -> capture at configured milestone
~~~

Failures:

- Restaurant rejects -> void authorization.
- No courier -> retry/widen search; customer can cancel; possibly compensate restaurant and payment.
- Customer cancels after preparation -> policy may charge fee and restaurant compensation.
- Courier cancels -> redispatch without recreating order/payment.

Compensation reflects real business effects and may require manual resolution.

## 14. Restaurant Acceptance and Preparation

Restaurant app receives durable task plus push/WebSocket hint. It can:

- Accept with estimated ready time
- Reject with reason
- Mark preparing/ready
- Report item substitution issue

Acceptance is conditional on task state/version and idempotent. Deadline timer moves unanswered task to timeout/recovery path.

Restaurant connectivity is unreliable. Task remains queryable after reconnect; push is not source of truth.

Preparation estimate is updated from restaurant history/current load and restaurant input. Large changes trigger dispatch/ETA recalculation.

## 15. Courier Location Ingestion

Courier app sends sequence, event time, coordinates, accuracy, heading/speed when useful.

Pipeline:

1. Authenticate courier/device and session.
2. Validate bounds, sequence, plausible speed/accuracy.
3. Update latest-location store only if sequence is newer.
4. Update ephemeral geo index for eligible online courier.
5. Append sampled/raw event to partitioned stream.
6. Fan out relevant tracking update and feed ETA/fraud systems.
7. Lifecycle detailed history according to privacy/operations policy.

Drop or coalesce intermediate points under load; preserve latest and important pickup/dropoff evidence.

## 16. Geo Index

Map coordinates to hierarchical cells such as geohash/H3/S2-style cells.

~~~text
cell -> set of available courier IDs with latest timestamp/capability
~~~

Nearby query:

1. Search pickup cell.
2. Expand neighboring rings until enough candidates or max radius.
3. Filter stale location, vehicle/capacity, assignment state, safety/policy.
4. Compute road ETA for a smaller candidate set.

Cell boundaries mean nearest Euclidean courier can be in neighboring cell. Always include adjacent cells.

Dense downtown cells can become hot; subdivide/adapt cell precision and replicate reads. Sparse areas expand radius.

## 17. Dispatch Candidate Generation

Candidate filter:

- Courier `AVAILABLE` and location fresh
- Correct city/vehicle/capacity
- Within pickup ETA/radius
- Not blocked/suspended/offline
- No conflicting active assignment
- Meets batching constraints

Score may include:

~~~text
pickup ETA
food ready-time alignment
delivery route time
courier idle time/fairness
acceptance probability
future supply positioning
batch compatibility
business/safety constraints
~~~

Do not query a complex route service for thousands of couriers. Use geo/straight-line/learned estimate first, then road ETA for top candidates.

## 18. Assignment Offer Protocol

### Sequential offer

Offer to best courier with short expiry, then next.

**Benefit:** fewer notifications/races.  
**Cost:** slow if several decline/time out.

### Small-batch offer

Offer to a bounded group; first valid accept wins conditional assignment.

**Benefit:** faster.  
**Cost:** rejected winners, courier frustration, more notification load.

Correct acceptance:

~~~text
UPDATE assignment
SET courier_id=:courier, state='ASSIGNED', version=version+1
WHERE order_id=:order AND state='OFFERING'
  AND offer_is_valid(:offer_id, :courier)
~~~

Only one courier wins. Others receive revocation; duplicate accept returns existing outcome.

## 19. Dispatch State and Retries

~~~text
SEARCHING -> OFFERING -> ASSIGNED -> PICKUP_EN_ROUTE
SEARCHING -> NO_COURIER_YET -> SEARCHING
ASSIGNED -> REASSIGNING (courier cancels/no progress)
~~~

Persist search attempt, radius, candidate/offer IDs, deadlines, and assignment version. Retry widens radius/changes score without generating duplicate order.

Dispatch stream partitioned by `order_id` preserves per-order workflow. Courier assignment ownership also needs atomic conditional state so one courier cannot accept two incompatible orders concurrently.

## 20. ETA System

Customer ETA combines:

~~~text
restaurant acceptance/preparation
courier dispatch time
courier travel to restaurant
pickup wait
travel to customer
handoff
~~~

Models use time of day, traffic, weather, restaurant/item history, courier state, route, building/zone, and current events.

Return a range/confidence, not false precision. Recompute on major events and periodically; smooth small changes to avoid UI oscillation.

Track calibration: an 80% interval should contain actual delivery roughly 80% of time. Optimize both accuracy and bias because underestimates harm trust/operations.

## 21. Live Tracking

Tracking read model combines:

- Order state/version
- Restaurant/preparation state
- Assigned courier public-safe location
- Current ETA/window
- Masked contact/action permissions

Client subscribes through WebSocket/SSE or polls. Gateway pushes coalesced location updates every few seconds.

Authorization checks customer belongs to order and sharing window is active. Exact courier location may be hidden before pickup/after delivery or reduced precision for safety.

On reconnect, client fetches current tracking snapshot then resumes events after version; it need not replay every GPS point.

## 22. Courier Batching Extension

Batch compatible orders when:

- Same/nearby restaurant pickup
- Dropoff routes align
- Ready-time windows overlap
- Capacity/food constraints permit
- Added delay stays within promise

This becomes a dynamic pickup-and-delivery optimization problem. Use bounded heuristic, not claim an exact global optimum in milliseconds.

Assignment state must represent ordered stops and version. New offer locks/reserves courier capacity conditionally. ETA is recomputed for every affected order before commit.

Batching improves utilization/cost but can harm lateness, food quality, and tracking complexity.

## 23. Payment Timing

Possible policy:

- Authorize at checkout.
- Capture after restaurant accepts or courier pickup.
- Adjust only through controlled additional charge/refund according to consent/rules.
- Void on early rejection.
- Refund/partial charge on cancellation based on state and responsibility.

Food substitutions/tips/fees create amount changes. Keep item/order financial snapshot and use payment service's idempotent incremental/adjustment workflow.

Never ask dispatch/restaurant service to call provider directly.

## 24. Menu and Availability Consistency

Menu browse can be stale. At checkout:

- Validate restaurant open/accepting orders.
- Validate item and option versions/availability.
- Recalculate amount.
- Respect restaurant capacity/throttling.

Restaurant may sell out while orders race. Use item capacity counters if exact finite quantity is maintained, or allow restaurant rejection/substitution workflow if physical inventory is not accurately digitized.

Display "available" is not an unconditional promise.

## 25. Partitioning and City Cells

Partition real-time systems primarily by city/market:

- Restaurant discovery/menus by city plus restaurant ID
- Dispatch work by city and order ID
- Geo index by city/cell
- Location stream by courier ID within city
- Order by order ID/home region with customer secondary view

Cell architecture limits blast radius and allows city-specific capacity/rules. Global services handle identity, configuration, and analytics without entering every dispatch decision.

Cross-city orders/courier movement uses explicit handoff; do not silently appear in two active city dispatch pools.

## 26. Hot Spots and Surge

Hot spots:

- Meal-time city traffic
- Popular restaurant/menu
- Stadium/weather event geo cells
- Dispatch radius expansion
- Provider/restaurant outage causing retries

Controls:

- City/cell autoscaling and quotas
- Cache restaurant/menu/media
- Adaptive geo subdivision
- Restaurant capacity/admission controls
- Bounded dispatch candidates/offers
- Backoff/jitter and retry budgets
- Degrade map update rate before order state
- Predicted supply incentives/surge fee as business policy

## 27. Cancellation Races

Customer cancel, restaurant acceptance, courier pickup, and payment capture can race.

Cancellation command:

1. Reads authoritative order/workflow state.
2. Checks policy for current milestone.
3. Conditionally transitions to cancellation requested or rejects.
4. Starts compensation: restaurant/courier notification, assignment release, void/refund/fee.
5. Persists every outcome.

Do not promise cancel based on stale tracking page. Return pending when restaurant/courier/payment effect is unresolved.

## 28. Multi-Region and Disaster Recovery

- Each city belongs to an active regional cell; nearby DR region receives order/dispatch state.
- Users/restaurant/couriers connect to city home for real-time operations.
- Global discovery/config may replicate; city operations do not synchronously depend on distant region.
- Region failover fences old workflow/dispatch owners before reassignment/payment action.
- Current courier connections/locations are soft state and rebuild as apps reconnect.
- Confirmed orders, assignments, payment references, and status events are durable/replayed.

During regional partition, prevent two dispatch regions assigning two couriers to one order.

## 29. Security, Fraud, and Privacy

- Authenticate customer, restaurant, courier, device, and service roles distinctly.
- Enforce state-based action authorization and ownership.
- Tokenize payment methods and isolate provider credentials.
- Detect fake GPS, impossible speed, emulator/device abuse, collusion, refund/coupon abuse.
- Mask customer/courier phone and address; reveal only when operationally required.
- Encrypt precise locations and retain detailed history minimally.
- Rate-limit account takeover, menu scraping, fake orders, offer spam, and location flood.
- Verify pickup/dropoff proof according to risk policy without exposing it broadly.
- Audit restaurant/order/assignment/payment/support overrides.
- Secure WebSocket subscriptions and prevent order-ID enumeration.

Location is highly sensitive; support access must be scoped and audited.

## 30. Observability and SLOs

Order funnel:

- Quote -> order -> payment auth -> restaurant accept -> assign -> pickup -> deliver
- Step latency, reject/timeout, compensation, stuck-state age

Dispatch:

- Time to first offer/assignment
- Candidate count/radius, offer accept/timeout
- Reassignment/courier cancel/no-progress
- Pickup ETA and ready-time alignment

Location/tracking:

- Updates/second, stale courier percentage, out-of-order/drop
- Geo index latency/hot cells
- Tracking event age and client reconnect

Business:

- ETA calibration/lateness
- Cancellation by stage/responsibility
- Payment/order mismatches
- Delivery completion/support incidents

## 31. Reliability and Degradation

- Discovery degraded: cached nearby restaurants, no advanced ranking.
- ETA model down: rules/historical estimates with wider range.
- Location stream delayed: show last update/stale state, poll snapshot.
- Dispatch scorer down: nearest eligible heuristic.
- Restaurant socket down: durable task remains; timeout/call support path.
- Payment unknown: order pending; no duplicate charge.
- Notification provider down: app polling/state remains.
- One city cell overloaded: admission/restaurant capacity, isolate from others.

Do not degrade by bypassing payment, assignment ownership, or authorization.

## 32. AWS Mapping Example

- Route 53/Global Accelerator and regional API/load balancing
- Aurora/DynamoDB for order, restaurant task, dispatch state, idempotency
- ElastiCache for latest location/geo cells/session routing, backed by durable stream/state as needed
- Kinesis/MSK for location and domain events
- OpenSearch for restaurant/menu discovery
- API Gateway WebSocket or connection services for tracking/offers
- SQS/EventBridge/Step Functions for workflow timers and retries
- Payment/notification provider adapters
- S3/data lake for lifecycle analytics; CloudWatch/OpenTelemetry for operations

Geospatial libraries/indexes may run in dedicated services; choose from measured query/update behavior.

## 33. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Customer retries order | Same idempotency key returns same order/workflow |
| Restaurant accepts after timeout | Conditional task state decides; late response cannot revive cancelled order |
| Two couriers accept | Atomic assignment allows one; other offer revoked/stable response |
| Courier app sends old location | Sequence check ignores stale point |
| Location processor loses intermediate points | Latest snapshot/next point recovers; order state unaffected |
| Payment auth succeeds but response lost | Pending unknown/query/webhook/reconcile, no new charge |
| Courier cancels after pickup | Escalation/reassignment/support policy, durable state and ETA update |
| Dispatch worker crashes | Lease/event retry resumes from persisted search/offer state |
| City region fails | Fenced DR owner resumes durable orders; couriers reconnect/rebuild geo state |
| Customer cancels while restaurant accepts | Conditional order version and policy choose one valid path/compensation |

## 34. Common Interview Mistakes

- One global nearest-courier database query
- Storing every GPS update forever in order database
- Assigning courier without conditional winner state
- Treating WebSocket/push as durable state
- Exact road routing for millions of candidates
- Ignoring restaurant acceptance/preparation
- Capturing/retrying payment directly from order workers without stable intent
- One scalar ETA with no uncertainty/calibration
- No city/cell isolation
- Showing precise courier location outside active order window
- Assuming menu availability is exact at browse time
- Saga with no timeout/compensation/manual state

## 35. Five-Minute Interview Answer

> I divide the system into city cells. Discovery reads a geo/search projection of restaurants, menus, capacity, and ETA hints; checkout revalidates current menu versions, serviceability, quote, and restaurant state. Placing an order is idempotent and starts a durable saga: authorize a stable payment intent, submit a durable restaurant task, then dispatch and capture at the configured milestone. Rejection, timeout, cancellation, and unknown payment outcomes have explicit compensations/pending states.
>
> Active couriers send sequenced locations every few seconds. Ingestion validates and conditionally updates latest location, updates an ephemeral hierarchical geo-cell index, and appends to a stream. Dispatch expands nearby cells, cheaply filters candidates, road-scores only the top set, and sends sequential or small-batch expiring offers. The first valid conditional assignment wins. Dispatch state persists search radius/offers/deadlines so crashes and retries resume safely.
>
> Tracking is a versioned read model over order, restaurant, assignment, latest public-safe location, and ETA. WebSocket/SSE is a hint; reconnect fetches current snapshot. ETA combines preparation, dispatch, pickup, and route with calibrated ranges. A city regional cell owns workflows and replicates to a fenced DR region; courier location soft state rebuilds on reconnect. I monitor every funnel stage, assignment time/offers, location freshness/hot cells, ETA calibration, cancellations, payment mismatches, and stuck sagas.

## 36. Design Checklist

- Actors, restaurant acceptance, payment timing, tracking, batching, scale clarified
- Order and location update QPS estimated separately
- Domain ownership and city-cell architecture named
- Discovery hints separated from checkout validation
- Idempotent order saga and state machine included
- Restaurant durable task/deadline modeled
- Sequenced latest-location plus stream/history lifecycle designed
- Hierarchical geo search and bounded route scoring explained
- Assignment offer race resolved atomically
- ETA components, range, recalculation, and calibration covered
- Tracking reconnect/auth/privacy and cancellation races included
- Region failover, security, observability, and degradation addressed

## 37. Popular Interview Questions

1. **How do you find nearby couriers?**  
   Expected answer points: latest fresh locations in hierarchical geo cells, expand neighbors/rings, filter, cheap distance then road ETA top set.
2. **How do you assign exactly one courier?**  
   Expected answer points: expiring offer ID, conditional assignment state/version, first valid accept wins, other offers revoked; retries idempotent.
3. **How do location updates scale?**  
   Expected answer points: sequenced regional ingestion, latest KV/geo index, partitioned stream, coalesce/drop intermediates, lifecycle history; not order DB.
4. **How does the order workflow work?**  
   Expected answer points: durable saga across quote/payment/restaurant/dispatch/delivery, local transactions, timeouts, compensation, pending/manual state.
5. **When is payment captured?**  
   Expected answer points: policy-dependent after restaurant acceptance/pickup; authorize first, stable intent, void/refund on failure, unknown outcome handling.
6. **What if restaurant rejects?**  
   Expected answer points: conditional rejection/timeout, void/refund, stop dispatch, order state/notification; late acceptance cannot revive.
7. **How is ETA calculated?**  
   Expected answer points: prep, dispatch, pickup travel/wait, delivery route/handoff; model/rules, recalculation, ranges and calibration.
8. **How does live tracking work?**  
   Expected answer points: versioned snapshot plus coalesced real-time events, authorized subscription, reconnect current state, stale indicator; push/socket not truth.
9. **How do you handle dense hot geo cells?**  
   Expected answer points: adaptive subdivision, partition/replicate reads, bounded candidates, city capacity; sparse cells expand radius.
10. **How would courier batching work?**  
    Expected answer points: pickup/ready/drop route compatibility and capacity, heuristic, conditional stop plan version, recompute ETA, utilization-delay trade-off.
11. **What if courier cancels?**  
    Expected answer points: state-dependent redispatch/escalation, assignment release/fencing, ETA/customer/restaurant update, post-pickup special support.
12. **How do regions work?**  
    Expected answer points: city active regional cell, durable state replica/DR, soft location rebuild, one fenced dispatch/order owner, global noncritical services.
13. **What location privacy controls are needed?**  
    Expected answer points: exact data encrypted/least privilege/minimal retention, active-order window/precision masking, audited support, secure subscription.
14. **How does the system degrade?**  
    Expected answer points: cached discovery, heuristic ETA/nearest scorer, stale tracking indicator/poll; never bypass payment/assignment/auth.
15. **What should be monitored?**  
    Expected answer points: order funnel/stuck saga, restaurant response, dispatch offers/assignment, location freshness/hot cells, ETA/lateness, cancellation/payment mismatch.
