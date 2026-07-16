# Rate Limiting

## 1. Definition

Rate limiting controls how many requests or units of work an identity may submit during time. It protects capacity, enforces fairness/quotas, controls cost, and reduces abuse.

Examples:

```text
100 requests per minute per user
10 login attempts per 15 minutes per account/IP
1,000 write units per second per tenant
20 concurrent report jobs per organization
```

## 2. The Problem Before It

Without limits:

- One tenant can consume shared capacity.
- Bugs/retry loops create traffic storms.
- Brute-force and scraping attacks are easier.
- Expensive endpoints create unexpected cost.
- Dependencies overload before autoscaling reacts.
- Fair service and contractual quotas cannot be enforced.

## 3. What It Solves

- Fairness and tenant isolation
- Abuse/security throttling
- Capacity protection
- Cost and third-party quota control
- Product plan/API quota enforcement
- Smoothing of bursts when required

Rate limiting does not replace authentication, autoscaling, or emergency load shedding.

## 4. Limit Dimensions

A policy has:

- **Key:** user, API key, tenant, IP, device, endpoint, Region
- **Resource:** requests, bytes, tokens, CPU cost, messages, concurrent jobs
- **Rate/window:** units per second/minute/day
- **Burst:** temporary excess allowed
- **Scope:** local instance, Region, or global
- **Response:** reject, delay, degrade, or queue

Limiting only raw request count treats a cheap health check and expensive export as equal.

## 5. Layered Limits

Use several boundaries:

```mermaid
flowchart LR
    C["Client"] --> E["Edge/WAF: abuse/IP"]
    E --> G["Gateway: API key/tenant"]
    G --> S["Service: operation cost/concurrency"]
    S --> D["Dependency: DB/provider capacity"]
```

Reject as early as identity and policy allow. Service-level limits still protect resources that edge limits cannot understand.

## 6. Fixed Window Counter

Count requests in fixed periods:

```text
key = tenant:42:2026-07-14T10:15
limit = 100/minute
```

Advantages:

- Simple and memory-efficient
- Easy distributed implementation with atomic increment/expiry

Problem:

- Boundary burst: 100 requests at `10:15:59` and 100 at `10:16:00` pass within two seconds.

## 7. Sliding Window Log

Store the timestamp of every accepted request and count timestamps inside the last duration.

Advantages:

- Precise rolling-window behavior

Limitations:

- High memory and per-request cleanup cost
- Expensive for high-cardinality/high-rate traffic

Useful for low-volume sensitive actions such as login attempts.

## 8. Sliding Window Counter

Approximate a rolling window by weighting current and previous fixed-window counts.

```text
estimated = current_count + previous_count * remaining_previous_fraction
```

It reduces boundary bursts with much less storage than a full timestamp log, at the cost of approximation.

## 9. Token Bucket

A bucket holds tokens up to capacity. Tokens refill at a steady rate; each request spends tokens.

```text
capacity = 100 tokens
refill = 10 tokens/second
request cost = 1 token
```

It allows a burst of 100 followed by a sustained 10 requests/s.

```mermaid
flowchart LR
    R["Refill tokens over time"] --> B["Bucket"]
    Q["Request"] --> D{"Enough tokens?"}
    B --> D
    D -->|"yes: consume"| A["Accept"]
    D -->|"no"| X["Reject/delay"]
```

Token bucket is a common general-purpose API limiter.

## 10. Leaky Bucket

Requests enter a bounded bucket/queue and leave at a fixed rate.

Advantages:

- Smooth output rate

Limitations:

- Adds queue latency
- Full bucket drops work
- Obsolete requests may wait too long

Token bucket controls admission while allowing burst; leaky bucket emphasizes a steady drain.

## 11. Concurrency Limiting

A rate limit controls arrivals over time. A concurrency limit controls in-flight work now.

Concurrency is often better for protecting a slow dependency because resource use approximately follows:

```text
in_flight ~= arrival_rate * service_time
```

Use both when necessary: rate for quota/fairness, concurrency for current saturation.

## 12. Weighted Cost

Assign different token costs:

```text
GET /product       = 1 token
POST /search       = 5 tokens
POST /report       = 100 tokens
```

Weights should approximate the bottleneck resource and be revisited from measurements. Attackers may choose operations whose real cost exceeds assigned cost.

## 13. Choosing the Key

Possible keys:

- Authenticated user/API key
- Tenant/organization
- Source IP or subnet
- Device/session
- Endpoint/operation
- Combination such as tenant + operation

IP-only limits can punish users behind NAT and can be bypassed with many addresses. Authenticated identity is stronger but may not exist before login. Layer both where appropriate.

## 14. Hierarchical Limits

One request may need all limits:

```text
global service limit
regional limit
tenant plan limit
user limit
endpoint limit
```

Example: a user remains under personal quota, but the tenant has exhausted its plan quota. Reject with a reason that does not expose sensitive details.

## 15. Local Limiter

Each instance keeps counters locally.

Advantages:

- Very low latency
- No remote dependency
- Continues during shared-store outage

Limitations:

- Total limit multiplies with instances unless quota is divided/adaptive
- Traffic imbalance creates inconsistent enforcement
- State resets during restart

Useful for protective approximate limits and per-instance concurrency.

## 16. Distributed Limiter

A shared store, such as Redis, atomically updates counters/tokens.

Advantages:

- Consistent enforcement across instances in one scope
- Easier tenant/API quota accounting

Limitations:

- Extra latency and cost
- Shared limiter can become a bottleneck/hot key
- Store outage needs fail-open/fail-closed policy
- Cross-Region coordination is expensive

Use atomic server-side operation/script; separate read then write races under concurrency.

## 17. Redis Token Bucket Concept

Atomically store:

```text
tokens
last_refill_timestamp
```

For each request:

```text
refilled = min(capacity, tokens + elapsed * refill_rate)
if refilled >= cost:
    tokens = refilled - cost
    allow
else:
    tokens = refilled
    reject and return retry_after
```

Use Lua/server function/transaction appropriate to the Redis version so computation and update are atomic. Add expiry for inactive keys.

## 18. High Cardinality and Hot Keys

Per-user state can create millions of keys; a global counter can create one hot key.

Mitigations:

- Expire inactive state
- Local admission plus periodic/global accounting
- Sharded counters with bounded overshoot
- Hierarchical quotas
- Partition by tenant/Region
- Approximate algorithms when exactness is unnecessary

Exact global limits trade availability and latency for coordination.

## 19. Multi-Region Limits

Options:

### Independent regional budgets

Allocate quota per Region. Fast and resilient, but unused quota is stranded and global total may need reconciliation.

### Home-Region authority

One Region owns tenant quota. More exact but remote requests add latency/dependency.

### Globally coordinated counter

Strong global enforcement, high WAN coordination cost and partition availability trade-off.

### Eventual usage accounting

Local enforcement with delayed aggregate. Good when bounded overshoot is acceptable.

State the acceptable overshoot and partition behavior.

## 20. Fail-Open vs Fail-Closed

If limiter state is unavailable:

### Fail open

Allow requests. Preserves availability but risks overload/abuse/cost.

### Fail closed

Reject requests. Protects hard quota/security but creates outage.

### Fallback local limit

Use conservative local tokens until shared service recovers.

Choose by operation: login abuse, paid quota, public reads, and payment callbacks have different risk.

## 21. Response Semantics

For HTTP APIs commonly return:

- `429 Too Many Requests`
- `Retry-After` when meaningful
- Remaining/reset/limit metadata according to API contract
- Stable machine-readable error code

Clients should back off with jitter. Do not tell all clients to retry at exactly the same instant.

## 22. Queue vs Reject

Queue only if:

- Work remains useful later
- Queue is bounded/durable as required
- Deadline and age are enforced
- User can observe status if asynchronous

Interactive requests that will miss their deadline should be rejected early.

## 23. Rate Limit vs Throttling

The terms are often used interchangeably. Some teams use:

- Rate limiting: policy/quota decision
- Throttling: slowing/rejecting to enforce it

Define terminology in the interview instead of relying on a universal distinction.

## 24. Rate Limiting vs Load Shedding

- Rate limiting is planned policy based mainly on identity/time/quota.
- Load shedding is emergency/adaptive admission based on current system saturation.

A client may be within quota while the system still sheds its low-priority request during an incident.

## 25. Rate Limiting vs Circuit Breaker

- Rate limiter controls caller traffic.
- Circuit breaker stops calls to an unhealthy dependency.
- Bulkhead limits in-flight resources.

All can reject a request for different reasons and should expose distinct metrics/error semantics.

## 26. Security Considerations

- Do not trust spoofable headers for client identity.
- Normalize API key/user/tenant identifiers.
- Protect limiter store from key injection/cardinality attack.
- Layer account and IP limits for credential attacks.
- Do not disclose exact anti-abuse thresholds unnecessarily.
- Ensure internal retries do not bypass policy unintentionally.

## 27. AWS-Oriented Examples

- AWS WAF rate-based rules can limit matching web requests at the edge.
- API Gateway usage plans/throttling can protect API stages/clients, subject to service semantics.
- Application limits in a service/Redis can enforce business tenant and weighted-cost policy.

Edge controls and application controls solve different scopes; one does not eliminate the other.

## 28. Observability

Measure:

- Allowed/rejected/delayed requests by policy/key class
- Token/counter utilization
- Top limited tenants/endpoints/IP ranges
- Retry-after behavior and repeated rejects
- Limiter latency/error/hot keys
- Fail-open/fallback events
- Estimated overshoot
- User conversion/SLO and downstream saturation

Avoid high-cardinality labels containing raw user IDs in metrics; use logs/traces with appropriate controls.

## 29. Testing

Test:

- Window-boundary bursts
- Concurrent atomicity
- Token refill/cap and clock behavior
- Instance scale up/down
- Shared-store outage
- Hot key/high-cardinality traffic
- Multi-Region partition/overshoot
- NAT/shared IP and distributed attackers
- Client backoff and recovery surge
- Expensive weighted operations

## 30. Advantages

- Protects finite capacity and cost
- Enforces fairness/product quotas
- Reduces abuse and retry storms
- Provides predictable API contracts
- Can reject before expensive work

## 31. Limitations and New Problems

- Distributed state/coordination overhead
- False blocking and unfair keys
- Boundary bursts/approximation/overshoot
- Limiter can become bottleneck or shared failure
- Sophisticated distributed abuse can evade simple limits
- Too-strict limits reduce legitimate availability

## 32. Common Mistakes

- One global limit for all operations/tenants
- Non-atomic read-modify-write
- Fixed window without accepting boundary burst
- IP as the only identity
- No policy for limiter outage
- Ignoring local-limit multiplication across instances
- Retrying `429` immediately
- Queueing beyond request deadline
- Confusing rate with concurrency/current load

## 33. Design Checklist

- What resource/business policy is protected?
- What is the limit key and can it be trusted?
- Are requests equally costly or weighted?
- Which algorithm fits burst/precision needs?
- Is scope local, regional, or global?
- What overshoot is acceptable?
- Is distributed update atomic and scalable?
- What happens if limiter state is unavailable?
- Are concurrency/current-load protections also needed?
- What response and retry guidance do clients receive?
- Are fairness, attacks, and scale changes tested?

## 34. Interview Summary

Rate limiting bounds work by identity and time to protect capacity, fairness, cost, and security. Choose a key, resource unit, rate, burst, scope, algorithm, and failure policy. Token bucket is a common API choice; sliding windows improve rolling precision; concurrency limits protect current in-flight capacity. Distributed exactness adds latency and availability trade-offs, especially across Regions. Enforce atomically, reject early, return `429` with bounded retry guidance, and combine with load shedding and bulkheads.

## 35. Popular Interview Questions

### 1. Why do systems use rate limiting?

Expected answer points:

- Fairness, abuse prevention, capacity/cost protection, plan quotas.
- Reject before expensive work where possible.

### 2. Explain token bucket.

Expected answer points:

- Tokens refill at a rate up to capacity; request consumes cost.
- Capacity permits burst, refill controls sustained rate.

### 3. Token bucket vs leaky bucket?

Expected answer points:

- Token bucket allows bounded burst and controls admission.
- Leaky bucket smooths output via bounded queue/drain.

### 4. Fixed vs sliding window?

Expected answer points:

- Fixed is simple but has boundary burst.
- Sliding log exact/costly; sliding counter approximate/efficient.

### 5. Local vs distributed limiter?

Expected answer points:

- Local is fast/resilient but approximate and multiplies with instances.
- Distributed improves shared quota accuracy but adds dependency/latency/hot keys.

### 6. How do you implement a Redis limiter safely?

Expected answer points:

- Atomic server-side script/function/transaction for refill/check/update.
- Expire inactive keys and monitor hot/high-cardinality state.

### 7. How do you rate-limit across Regions?

Expected answer points:

- Regional allocation/home authority/global coordination/eventual accounting.
- State acceptable overshoot, latency, and partition behavior.

### 8. Fail open or fail closed?

Expected answer points:

- Depends on overload/abuse/security/quota risk.
- Conservative local fallback is often useful.

### 9. Rate limit vs load shedding?

Expected answer points:

- Planned quota/fairness over time versus adaptive rejection under current overload.
- A request can pass quota and still be shed.

### 10. What should a limited API return?

Expected answer points:

- `429`, stable error code, optional `Retry-After`/limit metadata.
- Clients use bounded exponential backoff with jitter.
