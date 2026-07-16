# Graceful Degradation

## 1. Definition

Graceful degradation means preserving the most important user journey when some capacity, data, or dependencies are unavailable, while deliberately reducing noncritical functionality or quality.

The system returns a smaller but correct service instead of failing the entire request.

## 2. The Problem Before It

A product page depends on:

- Product/catalog data
- Price and inventory
- Reviews
- Recommendations
- Personalization
- Analytics

If the implementation treats every dependency as mandatory, a recommendation outage makes the product page unavailable. Optional dependencies become critical through request composition.

## 3. What It Solves

- Prevents optional failure from breaking core workflows
- Reduces cascading failure and dependency pressure
- Preserves useful service during overload or partial outage
- Buys time for recovery
- Improves perceived availability
- Allows priority traffic to use scarce capacity

## 4. Core vs Optional Capabilities

Classify each operation by business correctness:

### Critical

Must succeed or the operation cannot safely claim success.

Examples: payment authorization, order persistence, inventory reservation.

### Important but degradable

Can use reduced quality or a stale/read-only mode.

Examples: shipment estimate, search ranking, profile display.

### Optional

Can be omitted temporarily.

Examples: recommendations, presence indicator, analytics enrichment.

This classification must be agreed with product/business owners, not guessed during an outage.

## 5. Reference Flow

```mermaid
flowchart TB
    U["User request"] --> C["Core operation"]
    C --> D{"Optional dependency healthy and budget available?"}
    D -->|"yes"| F["Full experience"]
    D -->|"no"| G["Correct degraded response"]
```

Degradation is a designed response mode with explicit semantics and metrics.

## 6. Common Degradation Techniques

- Omit optional section/field
- Serve stale cache or last-known-good value
- Return a static safe default
- Reduce result count, precision, image quality, or freshness
- Use simpler algorithm/model
- Switch write workflow to pending/asynchronous
- Preserve reads while disabling writes
- Serve anonymous experience without personalization
- Disable expensive secondary work/analytics
- Queue nonurgent work for later

## 7. Product Page Example

Normal response:

```text
product + current price + inventory + reviews + recommendations
```

During recommendation outage:

```text
product + current price + inventory + reviews
```

During review outage, cached review summary may be shown with an age indicator. Current inventory should not be replaced by an unbounded stale value if it can cause overselling.

## 8. Correctness Boundary

Never degrade by lying about a completed critical action.

Unsafe examples:

- Show payment successful when authorization is unknown
- Confirm inventory when reservation failed
- Grant access using stale revoked permissions
- Return an old account balance as current without disclosure

Safe alternatives are explicit states such as `pending`, `temporarily unavailable`, `read-only`, or `confirmation delayed` with reconciliation.

## 9. Stale Data Fallback

Stale data is safe only when the domain defines:

- Maximum acceptable age
- Source and timestamp/version
- Whether stale can be used for display or decisions
- Recovery and refresh behavior
- User disclosure requirement

Stale product description may be acceptable. Stale stock or fraud status may not be.

## 10. Last-Known-Good Configuration

When dynamic configuration/control plane fails, services can continue with a validated last-known-good snapshot.

Requirements:

- Durable local copy
- Version/signature validation
- Expiration policy
- Observable age
- Safe behavior if no valid copy exists

This is static stability: normal data-plane service should not always require a control-plane call.

## 11. Read-Only Mode

If write authority/database is unavailable but replicas/snapshots are readable, a service may offer read-only behavior.

Define:

- Which reads are current enough
- Which UI/API actions are disabled
- How clients distinguish read-only response
- What happens to attempted writes
- How normal mode is restored

Do not silently accept writes into memory without durable recovery semantics.

## 12. Pending/Asynchronous Mode

When a synchronous dependency is unavailable, a request may become a durable workflow:

```text
accepted -> pending -> completed or failed -> user notified
```

Use only when:

- Durable queue/state exists
- Duplicate processing is idempotent
- User can query status
- There is a completion/failure deadline
- Compensation/reconciliation is defined

`202 Accepted` is not success; it means processing was accepted.

## 13. Reduced Quality

Under load, choose a cheaper implementation:

- Basic search ranking instead of personalized ranking
- Smaller page size
- Lower image/video quality
- Approximate analytics
- Cached report instead of live aggregation
- Skip optional joins/enrichment

Quality reduction should save a measured bottleneck, not just change the UI.

## 14. Brownout

A brownout automatically or operationally disables optional work when health/capacity crosses thresholds.

Example:

```text
if checkout CPU > 75% or p99 > 1 s:
    disable recommendation and analytics calls
```

Use hysteresis and minimum dwell time to prevent rapid on/off oscillation.

## 15. Feature Flags and Kill Switches

Operational controls can disable a failing or expensive feature.

They need:

- Safe default if flag service is unavailable
- Local cached/last-known-good configuration
- Audited access
- Scope by Region/tenant/version
- Automatic expiry/ownership for temporary flags
- Tested code path

A kill switch that depends synchronously on a failed control plane is not reliable.

## 16. Dependency Criticality Matrix

Document a matrix:

| Dependency | Journey | Required? | Timeout | Fallback | Max stale age |
|---|---|---:|---:|---|---:|
| Inventory | Checkout | Yes | 300 ms | Fail/pending | 0 |
| Reviews | Product view | No | 200 ms | Cached/omit | 1 hour |
| Recommendations | Product view | No | 150 ms | Empty/default | 1 day |

This turns vague resilience into testable policy.

## 17. Time Budget

Optional work must not consume the entire request deadline. Give it a smaller timeout and cancel it when the core path needs the remaining budget.

Parallel calls still consume connections, CPU, and downstream capacity. Optional does not mean free.

## 18. Failure Isolation

Graceful degradation relies on containment:

- Separate bulkhead for optional dependency
- Circuit breaker to fail fast
- Timeout/cancellation
- Bounded retry
- Cache or fallback source
- Feature-level observability

Without isolation, the optional dependency may exhaust shared resources before fallback runs.

## 19. Load and Capacity Degradation

When the system is overloaded:

1. Stop optional background work.
2. Reduce expensive enrichment/quality.
3. Reserve resources for critical journeys.
4. Rate-limit abusive/excess traffic.
5. Shed work that cannot meet deadlines.

The order depends on business priority, but degradation should reduce actual bottleneck use.

## 20. User and API Semantics

The response should be honest and machine-readable where needed:

- Omitted optional field or explicit `degraded` metadata
- `stale_at`/version for freshness-sensitive data
- `202` plus operation/status URL for pending work
- `503` for unavailable critical operation
- Retry guidance only when retry is useful

Avoid leaking internal dependency names or sensitive incident details.

## 21. Recovery to Full Service

Recovery can itself create a surge:

- Cache refreshes
- Queued jobs replay
- Clients retry
- Optional features all re-enable

Restore gradually with jitter, controlled concurrency, queue age/priority, canaries, and capacity monitoring.

## 22. Multi-Region Degradation

During regional failure, the surviving Region may not have enough capacity for the full experience.

It can preserve:

- Authentication and account access
- Critical reads/writes
- Checkout/payment

while reducing search complexity, media quality, recommendations, exports, and batch processing.

This can produce a better RTO than waiting for full capacity.

## 23. Security and Compliance

Security controls are rarely optional. Do not bypass:

- Authentication/authorization
- Encryption
- Audit requirements for protected actions
- Fraud/legal checks required before execution

If a mandatory control is unavailable, fail closed or move to a compliant pending/manual process. Availability does not justify violating policy.

## 24. Observability

Measure:

- Percentage of requests served in each degradation mode
- Trigger/reason and duration
- Fallback success/error/latency
- Stale age and cache hit
- Disabled feature traffic saved
- Pending queue depth/age/completion
- Core user-journey success
- Recovery surge and time to full mode

Do not let successful fallback hide a permanently broken dependency.

## 25. Testing

Test every mode deliberately:

- Optional dependency hard failure and slowness
- Cache unavailable or stale beyond limit
- Flag/config service unavailable
- Critical dependency ambiguous outcome
- Capacity threshold/brownout oscillation
- Region loss and reduced capacity
- Recovery, cache warming, and queue replay
- User/API correctness and accessibility

## 26. Advantages

- Preserves core availability
- Reduces cascading failure
- Improves response latency during partial outage
- Allows prioritization under constrained capacity
- Provides operational recovery time

## 27. Limitations and New Problems

- More code paths and testing
- Stale/default data may confuse users
- Degradation can hide long-lived failures
- Feature interactions become complex
- Queued/pending work needs reconciliation
- Incorrect fallback can violate business/security rules

## 28. Common Mistakes

- Treat every dependency as required
- Return false success for unknown critical operation
- Serve stale data without age/business limit
- Fallback uses the same failed dependency
- Optional calls share all caller resources
- Kill switch requires live control plane
- No metrics for degraded responses
- Re-enable everything at once
- Never test degraded paths

## 29. Design Checklist

- What is the core user journey?
- Which dependencies are critical, degradable, or optional?
- Is fallback correct for this data/operation?
- What is maximum stale age?
- Are pending operations durable and queryable?
- Does degradation reduce the actual bottleneck?
- Are optional paths isolated by timeout/bulkhead/breaker?
- Are security/compliance controls preserved?
- Is degraded state visible to users/operators?
- How is full service restored gradually?
- Is every mode exercised regularly?

## 30. Interview Summary

Graceful degradation preserves a correct core experience by omitting, simplifying, caching, delaying, or making optional features read-only when dependencies or capacity fail. Start by classifying the user journey and correctness boundaries. Combine explicit fallback semantics with timeouts, circuit breakers, bulkheads, flags, and observability. Never convert an unknown critical outcome into false success, and test recovery from degraded mode as carefully as entry into it.

## 31. Popular Interview Questions

### 1. What is graceful degradation?

Expected answer points:

- Preserve core useful service while reducing noncritical features/quality.
- Fallback behavior is explicit, correct, and observable.

### 2. Give an e-commerce example.

Expected answer points:

- Omit recommendations/reviews if unavailable.
- Never fake inventory reservation or payment success.

### 3. When is stale cache an acceptable fallback?

Expected answer points:

- Domain-defined max age and safe for display/decision.
- Expose freshness where necessary; never use unbounded stale correctness data.

### 4. What is brownout?

Expected answer points:

- Deliberately disable/reduce optional work during stress.
- Use health thresholds, hysteresis, observability, and tested recovery.

### 5. How is graceful degradation different from failover?

Expected answer points:

- Failover moves work to a replacement.
- Degradation changes service scope/quality; they can be combined.

### 6. How do circuit breakers support degradation?

Expected answer points:

- Fail optional dependency calls fast when unhealthy.
- Route to a validated fallback without consuming caller resources.

### 7. Can a write be degraded to asynchronous processing?

Expected answer points:

- Yes with durable pending state, idempotency, status, deadline/reconciliation.
- `202 Accepted` must not be presented as completed success.

### 8. Should authorization degrade open?

Expected answer points:

- Usually no; mandatory security/compliance controls fail closed or safe pending.
- Business policy and risk model must be explicit.

### 9. How do you prevent degradation from hiding outages?

Expected answer points:

- Metrics/alerts on mode, duration, fallback, stale age, core SLO.
- Ownership and recovery target for the failed dependency.

### 10. What should be tested?

Expected answer points:

- Hard/slow dependency failure, stale/missing fallback, control-plane loss.
- Overload entry, correctness, recovery surge, and gradual restoration.
