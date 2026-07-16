# Design a Large-Scale E-Commerce Platform

This mock interview designs catalog browsing, search, cart, checkout, ordering, payment integration, inventory reservation, fulfillment, and notifications. The central skill is separating read-heavy derived shopping experiences from the correctness-critical checkout workflow and assigning one authoritative owner to price, inventory, payment, and order state.

## 1. Interview Prompt

> Design an e-commerce platform similar to Amazon. Users browse products, maintain a cart, place orders, pay, and track fulfillment.

## 2. Clarifying Conversation

**Candidate:** Is this one retailer or a marketplace with multiple sellers and warehouses?

**Interviewer:** It is a marketplace. A cart can contain several sellers, but start with one shipment/order and then discuss splitting.

**Candidate:** Which features should I cover deeply?

**Interviewer:** Catalog/search, cart, checkout, inventory, payment, order state, and basic fulfillment. Recommendations and seller payouts are out of scope.

**Candidate:** What consistency is required for price and inventory?

**Interviewer:** Browse pages may be stale for seconds. Checkout must revalidate price and must not intentionally oversell finite stock.

**Candidate:** What scale?

**Interviewer:** 100 million monthly users, 10 million products, one billion browse/search requests and 10 million orders per day. Discuss flash sales.

**Candidate:** Can checkout return pending?

**Interviewer:** Yes. Never declare failure/success incorrectly merely to stay synchronous.

## 3. Functional Requirements

- Browse/search/filter product offers.
- Show product detail, price, availability estimate, seller, and media.
- Add/update/remove cart items across devices.
- Validate promotions, tax, shipping, price, and stock at checkout.
- Create order idempotently.
- Reserve inventory and authorize/capture payment.
- Track order, shipment, cancellation, refund, and return states.
- Notify customer asynchronously.
- Support flash-sale admission and fairness.

Out of scope initially: recommendation ML, seller onboarding/payout, warehouse robotics, complex return inspection, and tax-engine internals.

## 4. Non-Functional Requirements

| Path | Requirement |
|---|---|
| Browse/search | High availability, low latency, bounded stale data acceptable |
| Cart | Read-your-write, durable enough across devices |
| Checkout | Idempotent, explicit intermediate state, no hidden double charge |
| Inventory | Atomic reservation per SKU/location; defined oversell policy |
| Payment | Auditable state/ledger integration and unknown-outcome recovery |
| Order | Durable lifecycle and customer-visible history |
| Flash sale | Protect scarce stock and dependencies under extreme skew |
| Security | PCI/payment boundary, privacy, fraud, authorization, audit |

## 5. Scale Estimation

~~~text
1 billion browse/search requests/day
~= 11,600 requests/second average
assume 10x peak ~= 116,000 requests/second

10 million orders/day
~= 116 orders/second average
assume 20x peak/flash events > 2,300 orders/second
~~~

If average cart has three items:

~~~text
30 million line-item purchase attempts/day
~~~

Browse dominates ordinary QPS, but checkout creates many downstream operations/events and needs stronger correctness. A single flash-sale SKU may receive hundreds of thousands of requests/second even when total average is modest.

## 6. Domain Boundaries and Ownership

| Domain | Authoritative data |
|---|---|
| Catalog | Product attributes/category/content |
| Offer/Pricing | Seller offer, current price, promotion rules/version |
| Search | Derived searchable product/offer index |
| Cart | User's intended item references and quantities |
| Inventory | On-hand, reserved, available by SKU/location |
| Checkout/Order | Checkout attempt and order lifecycle/snapshot |
| Payment | Payment intent/attempt, provider references, money transitions |
| Fulfillment | Shipment/package/warehouse/carrier state |
| Notification | Delivery intent/status, not order truth |

No service should write another service's authoritative tables directly.

## 7. Core Entities

~~~text
Product(product_id, attributes, category, state, version)
Offer(offer_id, product_id, seller_id, price_minor, currency,
      fulfillment_policy, state, version)
Cart(cart_id, user_id, state, version, updated_at)
CartItem(cart_id, offer_id, quantity, added_price_hint, version)
Checkout(checkout_id, cart_version, idempotency_key, state, expires_at)
Order(order_id, user_id, currency, amount_minor, state, version)
OrderLine(order_id, offer/product/seller snapshots, quantity,
          unit_price_minor, tax_minor, discount_minor, state)
InventoryReservation(reservation_id, order/checkout_id, sku_location,
                     quantity, state, expires_at)
PaymentIntent(payment_id, order_id, amount_minor, state, provider_ref)
Shipment(shipment_id, order_id, warehouse/carrier, state, tracking_ref)
~~~

Order lines snapshot the purchased description, seller, price, tax, and policy. A future catalog edit must not rewrite historical orders.

## 8. API Design

### Cart

~~~http
PUT /v1/carts/current/items/{offerId}
If-Match: "cart-version-18"

{"quantity": 2}
~~~

### Create checkout

~~~http
POST /v1/checkouts
Idempotency-Key: user7-cart91-attempt2

{
  "cartId": "cart-91",
  "cartVersion": 18,
  "shippingAddressId": "addr-4",
  "paymentMethodToken": "pm_tok_...",
  "promotionCodes": ["SAVE10"]
}
~~~

Possible response:

~~~json
{
  "checkoutId": "co-71",
  "orderId": "ord-842",
  "status": "PROCESSING",
  "price": {"amountMinor": 12500, "currency": "INR"}
}
~~~

### Order status

~~~http
GET /v1/orders/ord-842
~~~

Checkout may return `201 CONFIRMED`, `202 PROCESSING`, `409 PRICE_CHANGED/OUT_OF_STOCK`, or a stable prior response for idempotent retry.

## 9. High-Level Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> G["API gateway / BFF"]
    G --> CAT["Catalog/product API"]
    G --> SEARCH["Search API"]
    G --> CART["Cart service"]
    G --> CHECK["Checkout/order orchestrator"]
    CAT --> CDB[("Catalog/offer stores")]
    SEARCH --> IDX[("Search index")]
    CART --> CADB[("Cart store")]
    CHECK --> ODB[("Order/workflow store")]
    CHECK --> INV["Inventory service"]
    CHECK --> PAY["Payment service"]
    CHECK --> FUL["Fulfillment service"]
    ODB --> EV["Outbox/event stream"]
    EV --> NOTIF["Notifications"]
    EV --> READ["Order read models/analytics"]
~~~

Search/catalog pages use caches and derived views. Checkout talks to authoritative domain services through a durable saga.

## 10. Browse and Search Read Path

Search index contains denormalized searchable fields:

~~~text
product_id, title, category, facets, seller/offer summary,
price range, availability hint, popularity, moderation state, version
~~~

Flow:

1. Query search index for ranked product IDs and facets.
2. Batch-hydrate current offer/product summary from cache/read model.
3. Return availability and price as display estimates with freshness/version.
4. Revalidate authoritative price/stock at checkout.

Do not perform distributed joins across catalog, pricing, inventory, reviews, and seller services for every list item. Materialized product views make reads predictable.

## 11. Product View Update

Catalog, offer, inventory, and review services publish versioned events through outboxes. A projector updates search/product views idempotently.

Cross-service updates can arrive out of order. Store source versions independently:

~~~text
catalog_version=18
offer_version=44
inventory_version=901
review_version=72
~~~

One newer inventory event must not cause an older catalog event to overwrite title fields incorrectly.

Search index is derived and rebuildable. Emergency product/legal takedown uses fast denylist/read-time state check in addition to asynchronous index removal.

## 12. Cart Design

Cart stores **intent**, not guaranteed price or stock.

Cart item contains offer ID, quantity, and optional display price hint. At checkout:

- Offer still exists and belongs to expected product/seller.
- Current authoritative price/promotion/tax/shipping are recalculated.
- Inventory is reserved.

Cart requirements:

- Read-your-write across devices.
- Optimistic version for concurrent updates.
- Idempotent item `PUT/DELETE`.
- TTL/archive for abandoned anonymous carts.
- Merge policy on login: union or conflict rules, not blind overwrite.

Do not reserve inventory when an item merely enters a long-lived cart unless product explicitly wants short holds.

## 13. Price Calculation

Money uses integer minor units or exact decimal with currency rules, never binary floating point.

Pricing input:

- Offer/version and quantity
- Customer/segment eligibility
- Promotion codes and usage state
- Shipping address/market
- Tax category and calculation version
- Shipping method

Output is an immutable quote with expiry/version:

~~~text
line subtotal
discount allocation
tax
shipping
grand total
currency
quote_id + expires_at + rule versions
~~~

Checkout shows/accepts price-change policy. Order snapshots the final quote. Promotion redemption that must be limited uses reservation/conditional state, not just cached rules.

## 14. Checkout State Machine

~~~mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATED
    VALIDATED --> INVENTORY_RESERVED
    INVENTORY_RESERVED --> PAYMENT_AUTHORIZED
    PAYMENT_AUTHORIZED --> CONFIRMED
    INVENTORY_RESERVED --> RELEASING: payment rejected/cancelled
    PAYMENT_AUTHORIZED --> REFUNDING: confirmation fails after capture
    RELEASING --> FAILED
    REFUNDING --> FAILED
    CREATED --> EXPIRED
    VALIDATED --> EXPIRED
~~~

Exact order may vary:

- Reserve inventory then authorize payment: avoids charging unavailable stock but holds inventory during payment.
- Authorize payment then reserve inventory: reduces unpaid holds but needs void/release when stock fails.
- Parallel: lower latency but compensation likely.

For scarce goods, reserve first with short expiry, authorize payment, then confirm. Capture may occur at order confirmation or shipment according to business/payment rules.

## 15. Checkout Flow Step by Step

1. Idempotently create checkout/workflow and provisional order.
2. Load cart version; reject if it changed unexpectedly.
3. Validate account/address/seller/product state.
4. Request immutable final quote from pricing/tax/shipping.
5. Ask inventory to reserve each line with checkout ID and expiry.
6. Ask payment service to create/confirm authorization with stable idempotency key.
7. Commit order `CONFIRMED` and line snapshots.
8. Commit promotion usage if not already reserved.
9. Publish `OrderConfirmed` through outbox.
10. Fulfillment creates shipments; notification sends confirmation.
11. Clear purchased cart version asynchronously/conditionally.

Every command is idempotent and every step outcome is durable before moving on.

## 16. Why a Saga Is Needed

Inventory, payment, promotion, order, and fulfillment own separate databases/providers. One ACID transaction cannot atomically commit all of them.

Saga provides:

- Durable workflow state
- Idempotent local commands
- Explicit retries/timeouts
- Compensation or forward recovery
- Manual-resolution state

Example compensation:

~~~text
inventory reserved
payment rejected
-> release inventory reservation
~~~

A refund/void is a new financial operation, not rollback. It can fail and must be retried/reconciled.

The trade-off is that a saga preserves service ownership and availability without a global transaction, but exposes intermediate states and makes compensation, idempotency, timeout, and manual recovery part of the product contract.

## 17. Inventory Reservation Contract

Inventory service atomically enforces:

~~~text
available = on_hand - active_reserved
reserve quantity only if available >= quantity
~~~

Command key `(reservation_id, sku_location)` makes retries return same outcome. Reservation has expiry and state:

~~~text
ACTIVE -> COMMITTED | RELEASED | EXPIRED
~~~

Expiry worker and checkout reconciliation recover abandoned holds. Commit after order confirmation converts reserved units to allocated/sold according to inventory domain.

One order with lines in several warehouses may require several reservations; partial success triggers release or split-order policy.

## 18. Payment Contract

Checkout sends one payment intent reference and amount/currency/merchant context to payment service. Payment service owns provider retries/callbacks and returns:

~~~text
AUTHORIZED | REQUIRES_ACTION | REJECTED | PENDING_UNKNOWN
~~~

Never retry a timed-out charge with a new random key. Query/reconcile the stable payment intent first.

Additional customer authentication may require checkout to pause and return a client action. Workflow resumes after signed callback/client confirmation and authoritative provider query.

Order does not parse raw provider statuses itself.

## 19. Order Model and State

Example high-level order states:

~~~text
PENDING_CHECKOUT
CONFIRMED
PARTIALLY_FULFILLED
SHIPPED
DELIVERED
CANCELLATION_REQUESTED
CANCELLED
RETURN_REQUESTED
PARTIALLY_REFUNDED
REFUNDED
MANUAL_REVIEW
~~~

Line/package states can differ, so do not force every marketplace order into one scalar state without derived summary rules.

State transitions are conditional by current state/version and command ID. An immutable order event history plus current-state row improves audit without requiring full event sourcing.

## 20. Multi-Seller and Shipment Splitting

One customer checkout may create:

- Parent customer order
- Seller suborders
- Fulfillment groups by warehouse/shipping promise
- Separate payment allocation/capture/refund records

Snapshot line-level seller, tax, discount, and fulfillment ownership. Parent status is derived from children.

Do not create cross-seller transactional coupling after checkout. Each fulfillment group progresses independently; customer read model aggregates them.

## 21. Reliable Events and Read Models

Order transaction writes current state, event/outbox, and idempotency outcome atomically.

Consumers:

- Fulfillment
- Notifications
- Search/popularity
- Analytics
- Customer order-history projection
- Seller portal projection

Delivery is normally at least once. Consumers deduplicate by event ID and apply aggregate version monotonically.

Order status API may read a materialized view containing shipment/payment summaries, but critical command validation uses authoritative owners.

## 22. Flash Sale Design

One scarce SKU creates a hot key and demand far above checkout capacity.

Flow:

1. CDN/cache product page.
2. Authenticate and rate-limit per user/device.
3. Issue signed eligibility/queue token if campaign requires.
4. Admission controller allows requests at safe reservation capacity.
5. Partition waiting room; show approximate position/expiry.
6. Inventory authority conditionally reserves finite units.
7. Checkout completes within short hold; expired holds return stock.

Do not let every request hit inventory/payment. Queue admission must be fair enough and resistant to token replay/bots.

Preallocating stock counters to shards improves throughput but can strand units and requires safe rebalance/reconciliation. A single SKU remains one correctness domain even if capacity is leased.

## 23. Cache Strategy

Cacheable:

- Product/catalog summaries
- Public offer display prices with bounded TTL/version
- Category pages and static media through CDN
- Search results for common nonpersonalized queries
- Customer order read model briefly by user/version

Not authoritative:

- Checkout price
- Available-to-promise stock
- Payment state
- Permission/account risk decision

Use request coalescing, TTL jitter, hot-key replication, and stale-while-revalidate for browse. Checkout bypasses stale cache or passes version to authoritative validation.

## 24. Data Storage Choices

| Domain | Possible store reasoning |
|---|---|
| Catalog | Document/KV or relational; flexible attributes plus version |
| Offers/pricing | Relational/KV with conditional/versioned updates |
| Search | Inverted/search index, derived |
| Cart | KV/document keyed by user/cart, optimistic version |
| Order/workflow | Relational strongly transactional/auditable |
| Inventory | SQL/KV supporting atomic conditional reservation |
| Events | Partitioned durable stream plus object archive |
| Analytics | Columnar lake/warehouse, not operational DB |

NoSQL versus SQL is selected per access pattern and invariant, not for the whole company.

## 25. Partitioning and Hot Keys

- Catalog/product by product ID; replicate hot reads.
- Cart by user/cart ID.
- Order/workflow by order ID/customer region; secondary customer index/read model.
- Inventory by SKU-location; flash SKU needs admission/leasing strategy.
- Events by aggregate ID for per-order/SKU ordering.
- Search uses its own distributed shards.

Avoid partitioning all orders by current status or date alone; those create hot/low-cardinality partitions and make customer lookup difficult. Use time buckets for analytical export, not necessarily transactional ownership.

## 26. Cancellation, Refund, and Return

Cancellation is a workflow depending on current state:

- Before payment/fulfillment: release reservation and void payment.
- After capture but before shipment: stop fulfillment if possible and refund.
- After shipment: return workflow rather than instant cancellation.

Customer request creates durable `CANCELLATION_REQUESTED`; it does not promise immediate success.

Refund amount is calculated from immutable order/payment allocation, discounts, tax, shipping, prior refunds, and return result. Every financial command is idempotent and reconciled.

## 27. Consistency Contracts

| Concern | Contract |
|---|---|
| Browse price/stock | Bounded stale display hint |
| Cart | Read-your-write, no stock guarantee |
| Final quote | Immutable/versioned for short expiry |
| Inventory reservation | Atomic per SKU-location/leased allocation |
| Order creation | Idempotent single logical outcome |
| Payment | Stable intent, explicit unknown/pending |
| Order history projection | Eventual but versioned |
| Cancellation/refund | Durable workflow with intermediate state |

## 28. Multi-Region Design

- Serve catalog/search/media regionally from replicated derived data/CDN.
- Assign cart/user a home region or use globally replicated conflict policy.
- Route checkout/order to a home region determined by market/customer/order.
- Inventory SKU-location has one active authority; remote requests route there or use carefully leased stock.
- Payment operations use one owning workflow/provider intent even if callbacks enter elsewhere.
- Replicate order events/read models globally for tracking.
- Failover uses terms/fencing and reconciliation of in-flight payment/reservation outcomes.

Active-active browsing is straightforward. Active-active scarce inventory/payment mutation requires stronger coordination and is not assumed.

## 29. Reliability and Graceful Degradation

- Search unavailable: category/popular cached browse; direct product pages.
- Recommendation unavailable: omit it.
- Product view stale: display; checkout revalidates.
- Inventory unavailable: disable checkout or queue, never invent stock.
- Payment provider slow: checkout `PROCESSING/PENDING`, breaker/bulkhead, reconcile.
- Notification unavailable: order remains confirmed; outbox retries.
- Order projection delayed: query authoritative order for recent checkout or display updating.
- Region failure: browse reroutes; checkout ownership/failover follows RTO/RPO and unknown-state reconciliation.

The system should preserve confirmed orders and money correctness before noncritical UX.

## 30. Security and Compliance

- Authenticate/authorize cart, address, order, return, and seller operations.
- Tokenize payment methods; keep card data out of general services/logs.
- Segment PCI/payment scope and use least privilege.
- Validate server-side price, currency, seller, quantity, promotions, tax, and shipping.
- Prevent IDOR across carts/orders/addresses.
- Sign/expire flash-sale queue and checkout capabilities.
- Rate-limit credential stuffing, card testing, scraping, coupon abuse, and bots.
- Fraud/risk evaluation with manual review and explainable workflow state.
- Encrypt personal data; minimize retention and logs.
- Audit price/promotion/inventory/order/refund/admin changes.
- Protect webhooks with signature/replay checks.

Client totals are display only; server recomputes every authoritative amount.

## 31. Observability and Business SLOs

Browse:

- Search/product latency, availability, cache hit, view freshness
- Empty/no-offer rate and index lag

Checkout funnel:

- Checkout created -> quote -> reserve -> payment -> confirmed conversion
- Step latency/error/timeout/unknown by provider/SKU/market
- Inventory reservation rejection and expiry
- Duplicate/idempotency conflict
- Stuck saga age and compensation/manual-review count
- Order projection/outbox lag

Business correctness:

- Oversell count
- Double-charge/duplicate-order incidents
- Price discrepancy
- Payment/order/inventory reconciliation differences
- Cancellation/refund completion age

Trace one checkout by correlation IDs across services while retaining audit records separately.

## 32. Testing Strategy

- Lost checkout response and duplicate retry
- Cart changes during checkout
- Price/promotion expires during workflow
- Two buyers compete for final unit
- Multi-line partial reservation
- Payment timeout with eventual success callback
- Inventory reserved but order confirmation fails
- Callback duplicate/out of order
- Flash-sale burst/bot/token replay
- Outbox/broker delay and replay
- Region failover mid-payment
- Reconciliation and manual repair drills
- Verify browse degradation never bypasses checkout validation

## 33. AWS Mapping Example

- CloudFront/S3 for product media and cacheable content
- API Gateway/ALB plus stateless services
- OpenSearch for derived product search
- DynamoDB/Aurora per domain according to access/invariant needs
- ElastiCache for catalog/cart/read caches and admission state where appropriate
- MSK/Kinesis/EventBridge/SNS/SQS for outbox-fed events and workflows
- Step Functions or a durable workflow engine for checkout saga where suitable
- Payment provider adapter behind isolated service
- CloudWatch/OpenTelemetry, WAF, KMS, IAM, Secrets Manager

Do not turn one managed workflow into the owner of inventory/payment data; each domain still commits locally.

## 34. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Client retries checkout | Same idempotency key returns same checkout/order outcome |
| Price changed | Explicit requote/confirmation; never charge client-supplied old total silently |
| Last unit has two buyers | Atomic reservation lets only available allocation succeed |
| Payment times out | Mark pending/unknown, query stable intent/callback, no new blind charge |
| Payment rejects after reserve | Saga releases reservation |
| Order confirms but notification fails | Outbox retry; order remains confirmed |
| Fanout/read projection lags | Recent order route/authoritative fallback, versioned status |
| Flash-sale queue fails | Stop admission safely; do not pass all demand to inventory |
| Region fails mid-checkout | New owner fences old, reconciles payment/reservations before continuing |
| Cancel races shipment | Conditional workflow state determines cancel versus return path |

## 35. Common Interview Mistakes

- Treating displayed price/stock as checkout truth
- Reserving inventory indefinitely when adding to cart
- One distributed database transaction across inventory/payment/shipping
- Retrying timed-out payments with a new key
- Saying saga compensation is rollback
- Storing only one scalar order state for all lines/packages
- Synchronous notifications in checkout
- One database/store technology for every domain
- Letting all flash-sale requests hit scarce SKU row
- Floating-point money
- No immutable order snapshot
- No reconciliation/manual-review state

## 36. Five-Minute Interview Answer

> I separate the read-heavy browse path from the correctness-critical checkout path. Catalog, offer, inventory hints, reviews, and search are projected into cacheable product/search views. They may be seconds stale; checkout always revalidates authoritative offer price, promotion, tax, shipping, and inventory. The cart stores user intent and version, not a stock guarantee.
>
> Checkout is an idempotent durable saga. It creates a workflow/provisional order, calculates an immutable short-lived quote, reserves each SKU-location atomically, authorizes a stable payment intent, conditionally confirms the order snapshot, and publishes through an outbox. Payment rejection releases reservations; unknown provider outcomes stay pending and are queried/reconciled, never blindly recharged. Fulfillment, notifications, seller/customer read models, and analytics consume order events independently.
>
> Data ownership is per domain: order/workflow transactional storage, inventory conditional counters/reservations, payment intent/attempt records, search derived index, and media CDN. Flash sales add an authenticated waiting room and safe-rate admission before inventory, plus short holds and bot controls. Multi-region browsing is active-active; checkout, scarce SKU, and payment have explicit owners and fenced failover. I monitor conversion and every saga step, oversell, duplicate order/charge, reservation expiry, unknown payments, outbox/projection lag, and reconciliation differences.

## 37. Design Checklist

- Marketplace/seller/shipment scope and scale clarified
- Browse and checkout consistency separated
- Domain ownership and authoritative data named
- Catalog/search product-view projection explained
- Cart stores intent with version; no implied reservation
- Price/tax/promotion quote uses exact money and snapshots
- Checkout is idempotent durable state machine/saga
- Inventory reservation and payment unknown outcome handled
- Order line/package state, events, and read models included
- Flash-sale admission protects scarce stock/dependencies
- Cancellation/refund/return and compensation covered
- Multi-region, security, observability, reconciliation, and degradation addressed

## 38. Popular Interview Questions

1. **Why can browse data be stale but checkout cannot trust it?**  
   Expected answer points: browse is high-volume estimate/derived view; checkout affects money/stock and revalidates authoritative versions/quote.
2. **Does adding an item to cart reserve inventory?**  
   Expected answer points: usually no; cart is long-lived intent; reserve at checkout with short TTL unless product explicitly uses holds.
3. **How do you prevent duplicate orders?**  
   Expected answer points: checkout idempotency key scoped to user/request hash, durable outcome with order transaction, stable retry response.
4. **How do inventory and payment stay consistent?**  
   Expected answer points: no global transaction; durable saga, local atomic steps, idempotent commands, compensation/forward recovery, reconciliation.
5. **Reserve stock or charge first?**  
   Expected answer points: trade unpaid holds versus void/refund; scarce goods often short reserve then authorize; explicit timeout/compensation.
6. **What if payment times out?**  
   Expected answer points: outcome unknown, stable intent/idempotency, query/provider callback/reconcile, pending state; no blind new attempt.
7. **How does a flash sale work?**  
   Expected answer points: CDN browse, authenticated fair waiting room, rate admission, bot/replay defense, atomic/leased stock, short reservation, backpressure.
8. **How are prices represented?**  
   Expected answer points: integer minor/exact decimal, currency rules, server calculation, immutable quote/order snapshots, promotion/tax versions.
9. **How do multi-seller orders work?**  
   Expected answer points: parent customer order, seller suborders/fulfillment groups, line-level allocation/state, derived parent status, independent workflows.
10. **How are search/product pages updated?**  
    Expected answer points: domain outbox/versioned events, idempotent projections with per-source version, rebuild/reconcile; checkout revalidates.
11. **How do cancellations race with shipping?**  
    Expected answer points: durable request, conditional state/version, stop if possible; otherwise return path, payment/inventory/fulfillment compensation.
12. **Which database would you use?**  
    Expected answer points: per-domain access/invariant: transactional order, conditional inventory, KV cart/catalog, search index, stream/lake; not one blanket answer.
13. **How does multi-region checkout work?**  
    Expected answer points: order/customer home, SKU-location authority, payment owner; global derived reads, terms/fencing and unknown-state reconciliation on failover.
14. **What should be monitored?**  
    Expected answer points: browse freshness/latency, checkout funnel/step age, reservation/unknown payment, outbox/projection, oversell/double charge/reconciliation.
15. **What is the source of truth for an order page?**  
    Expected answer points: order service for lifecycle plus authoritative payment/fulfillment owners; customer page is a versioned materialized aggregate with recent fallback.
