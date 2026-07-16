# Design a Distributed Rate Limiter

This mock interview designs a rate-limiting platform used by API gateways and services. The hard part is not naming token bucket. It is defining whose traffic is limited, what correctness is required, where the decision occurs, how state is partitioned, and what happens when the limiter itself is slow or unavailable.

## 1. Interview Prompt

> Design a distributed rate limiter for a large API platform. It should protect services from overload and enforce customer quotas across many gateway instances.

## 2. Clarifying Conversation

**Candidate:** Are limits per IP, user, tenant, API key, endpoint, or globally across the service?

**Interviewer:** Support all of those. A request may be checked against several policies.

**Candidate:** Do we need strict global enforcement or is small temporary overshoot acceptable?

**Interviewer:** Paid tenant quotas should have low overshoot. Abuse limits can be approximate. Availability protection matters more than exact counting.

**Candidate:** What scale and latency?

**Interviewer:** One million API requests per second globally, 10 times peak burst for individual tenants, and less than 2 ms added p99 inside a region.

**Candidate:** Are requests equally expensive?

**Interviewer:** No. Some operations consume weighted units. Also discuss concurrent in-flight limits.

**Candidate:** What happens if the limiter is unavailable?

**Interviewer:** It depends on the route. Payments fail closed; public reads should degrade with a conservative local limit.

The requirements imply a policy-driven, hierarchical, low-latency, highly available decision system rather than one global counter.

## 3. Functional Requirements

- Define and version policies by service, route, tenant, user, API key, and IP.
- Enforce request rate and burst capacity.
- Support weighted request cost.
- Optionally limit concurrent in-flight requests.
- Return allow/deny, retry guidance, and remaining quota when meaningful.
- Apply multiple policies to one request.
- Support dry-run/shadow policies before enforcement.
- Produce usage and rejection telemetry.

Out of scope initially: invoicing ledger, fraud detection, and distributed denial-of-service scrubbing at network scale. Those integrate with, but are not the same as, application rate limiting.

## 4. Non-Functional Requirements

| Requirement | Design implication |
|---|---|
| Decision latency | Local memory or one fast regional state call |
| Availability | Limiter must not become a universal outage source |
| Correctness | Per-policy overshoot/error budget is explicit |
| Scale | Decision traffic is at least application request traffic |
| Isolation | One hot tenant must not overload all limiter shards |
| Dynamic policy | Versioned rollout and fast rollback |
| Security | Clients cannot choose their own limiter identity/cost |
| Observability | Allowed, denied, shadow-denied, errors, and saturation |

## 5. Scale Estimation

At one million incoming requests per second:

~~~text
1,000,000 requests/second
x average 3 applicable policies
= 3,000,000 logical policy checks/second
~~~

Calling a remote store separately for each policy is unacceptable. Batch checks in one atomic operation, evaluate immutable policy metadata locally, and minimize network round trips.

If a decision record averages 100 bytes of memory and 20 million keys are active within TTL:

~~~text
20,000,000 x 100 bytes = 2 GB raw state
~~~

Storage overhead, replication, allocator overhead, and hot-key headroom increase this significantly. State volume is driven by active identity-policy combinations, not registered users alone.

## 6. Terminology and Correctness Contract

- **Rate:** sustained admitted work per time unit.
- **Burst:** temporary work above sustained rate.
- **Quota:** allowed work over a larger period, such as per day.
- **Concurrency limit:** maximum work currently in flight.
- **Descriptor:** normalized trusted key such as `(tenant=42, route=search)`.
- **Overshoot:** requests admitted beyond intended policy.
- **Fail open:** allow when limiter cannot decide.
- **Fail closed:** deny when limiter cannot decide.

State the guarantee per policy:

~~~text
tenant paid quota: at most 0.1% overshoot per minute under normal operation
service overload limit: approximate, prioritize local availability
login abuse limit: fail closed after small local emergency budget
~~~

## 7. API Contract

The gateway usually invokes an internal library/service, not a public endpoint.

~~~json
{
  "requestId": "req-91",
  "descriptors": [
    {"policy": "tenant-route", "key": "t-42:search", "cost": 5},
    {"policy": "user-global", "key": "u-7", "cost": 5},
    {"policy": "service-global", "key": "search", "cost": 5}
  ]
}
~~~

~~~json
{
  "allowed": false,
  "reason": "tenant-route",
  "retryAfterMs": 240,
  "policyVersion": 83
}
~~~

Client response commonly uses:

~~~http
HTTP/1.1 429 Too Many Requests
Retry-After: 1
~~~

Quota headers are useful only when their semantics are stable and do not expose sensitive global capacity.

## 8. Algorithm Comparison

| Algorithm | State | Strength | Weakness |
|---|---|---|---|
| Fixed window counter | Counter per interval | Simple, compact | Boundary burst up to about 2x |
| Sliding log | Timestamp per request | Precise rolling window | Expensive memory and cleanup |
| Sliding-window counter | Current/previous counters | Approximate rolling rate | Approximation near boundaries |
| Token bucket | Tokens plus refill time | Sustained rate plus controlled bursts | Requires atomic refill/consume |
| Leaky bucket/queue | Queue/drain rate | Smooth output | Adds delay/queue; overload still bounded |
| Concurrency limiter | In-flight count | Protects finite work capacity | Completion/release correctness required |

Token bucket is a strong default for API traffic because burst is an explicit parameter. Sliding windows are useful for policy language such as "100 requests in any minute." Concurrency limits address slow work that request-rate limits alone miss.

The authoritative enforcement state for one policy scope is the bucket or window record on its single owning shard. The policy database is authoritative for configured limits; gateway caches and locally leased tokens are bounded derived state. This distinction makes overshoot and recovery behavior explicit.

## 9. Token Bucket Mechanics

For each descriptor:

~~~text
capacity = maximum tokens
refill_rate = tokens per second
tokens = current available tokens
last_refill_time = last state update
request_cost = tokens required
~~~

At decision time:

~~~text
new_tokens = min(capacity,
                 old_tokens + elapsed_seconds * refill_rate)

if new_tokens >= cost:
    allow and store new_tokens - cost
else:
    deny and calculate wait time
~~~

Use monotonic server/store time where possible. Never trust client timestamps.

Example: capacity 20, refill 10 tokens/second. Twenty requests may arrive immediately, then admission settles around ten per second.

## 10. Baseline Design

~~~text
gateway instances -> one Redis-like state store -> application
                         ^
                         |
                    policy database
~~~

Gateway loads versioned policies and atomically updates bucket state in a fast store. This works at moderate scale.

Problems at larger scale:

- Every request adds a network dependency.
- One state cluster becomes a bottleneck and blast radius.
- Hot tenants create hot keys.
- Cross-region checks violate latency target.
- Store failure can block all APIs.

## 11. High-Level Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> E["Edge / API gateways"]
    CP["Policy control plane"] --> CFG["Versioned policy distribution"]
    CFG --> E
    E --> LC["Local limiter / leased tokens"]
    E --> RS["Regional limiter service"]
    RS --> SH[("Partitioned atomic state store")]
    E --> APP["Application services"]
    E --> S["Decision event stream"]
    S --> U["Usage, alerting, policy analysis"]
~~~

Separate planes:

- **Control plane:** policy authoring, validation, versioning, rollout, audit.
- **Data plane:** low-latency decisions using cached policy and bounded state.
- **Analytics plane:** asynchronous usage/rejection aggregation.

The request path must continue safely for a bounded period if the control plane is unavailable.

## 12. Atomic Decision

Refill and consume must be one atomic operation. Separate `GET`, calculation, and `SET` races across gateway instances.

Illustrative Redis Lua logic:

~~~lua
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_per_ms = tonumber(ARGV[2])
local now_ms = tonumber(ARGV[3])
local cost = tonumber(ARGV[4])

local state = redis.call('HMGET', key, 'tokens', 'updated_ms')
local tokens = tonumber(state[1]) or capacity
local updated_ms = tonumber(state[2]) or now_ms
local elapsed = math.max(0, now_ms - updated_ms)
tokens = math.min(capacity, tokens + elapsed * refill_per_ms)

local allowed = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
end

redis.call('HMSET', key, 'tokens', tokens, 'updated_ms', now_ms)
redis.call('PEXPIRE', key, math.ceil(capacity / refill_per_ms) + 60000)
return {allowed, tokens}
~~~

This is educational, not a complete production script. Production code validates arguments, uses store/server time or bounded clock handling, handles zero refill, returns retry time, batches policies atomically as required, and defines numeric precision.

## 13. Multiple and Hierarchical Policies

A request might require:

~~~text
service global:       500,000 units/second
tenant global:         10,000 units/second
tenant + route:         1,000 units/second
user + route:              20 units/second
IP login attempts:          5 units/minute
~~~

Decision should deny if any mandatory policy denies.

Atomicity choices:

- If all keys are on one shard, update all or none atomically.
- If keys span shards, strict all-or-none is expensive.
- Reserve in a deterministic order and refund on failure, accepting bounded error.
- Use local/global leased budgets so request path touches fewer shared keys.
- Treat global service limit as admission control at another layer.

Explain which limits require strict accounting. Do not casually add distributed transactions to a two-millisecond path.

## 14. Partitioning

Partition limiter state by hash of the full normalized descriptor:

~~~text
hash(policy_id + policy_version + descriptor_key)
~~~

Including policy version can simplify rollout but temporarily duplicates state. Alternatively migrate/reset state explicitly based on policy semantics.

Consistent hashing or a managed partition map supports rebalancing. Replicate each shard for failover, understanding that asynchronous promotion can lose recent token consumption and cause overshoot.

## 15. Hot-Key Problem

A service-global or giant-tenant bucket is one logical key and cannot be scaled by ordinary hashing.

Solutions:

### Token leasing

The global owner grants regional/gateway leases:

~~~text
global bucket has 1,000,000 tokens
region A leases 400,000
region B leases 350,000
region C leases 250,000
~~~

Requests consume locally until lease is low, then renew.

**Benefit:** fewer remote operations and lower latency.  
**Cost:** unused leases reduce utilization; crashes/partitions create bounded overshoot until lease expiry.

### Sharded approximate counters

Spread one logical limit across salted subkeys and aggregate. This scales but weakens exactness.

### Hierarchical budgets

Allocate capacity to regions, cells, and gateway groups. Rebalance based on demand while maintaining reserve.

## 16. Local vs Centralized Limiting

### Local only

Each gateway enforces `limit / number_of_gateways`.

Problems:

- Traffic is uneven.
- Autoscaling changes the divisor.
- A client can hit many gateways.
- Unused capacity is stranded.

Useful for emergency protection and approximate limits.

### Centralized regional state

Better aggregate accuracy but adds a network/storage dependency to every request.

### Hybrid

Lease small token batches to gateway-local buckets and reconcile/refill from regional state. This is a common high-scale trade-off: bounded overshoot for low latency and availability.

## 17. Multi-Region Enforcement

Strict global counters require cross-region coordination, which conflicts with a 2 ms decision target and partition availability.

Options:

1. **Independent regional limits:** simplest, maximum overshoot roughly sum of regional budgets.
2. **Static regional quota allocation:** strict global maximum if regions cannot exceed allocation; capacity can strand.
3. **Dynamic token leases:** better utilization; bounded lease overshoot and control complexity.
4. **Single home region per tenant:** accurate tenant limit; remote latency/failover concern.
5. **Globally consistent store:** strongest semantics; higher latency/cost and lower partition availability.

For overload protection, regional limits are usually appropriate. For paid quota, use home ownership or leased quota with reconciliation.

## 18. Weighted Requests

One simple read and one expensive export should not cost the same.

~~~text
GET /profile       cost 1
POST /search       cost 5
POST /export       cost 100
~~~

Cost comes from trusted route configuration and validated request class, not a client-supplied header.

Challenges:

- Actual cost may depend on response size or execution time known only later.
- Estimates can become stale after implementation changes.
- Attackers choose cheap-looking but expensive inputs.

Combine pre-admission estimated units with downstream concurrency/resource limits and periodically calibrate from measured cost.

## 19. Concurrency Limiting

Rate limits do not protect a service when requests become slow:

~~~text
100 requests/second x 30-second duration = about 3,000 in flight
~~~

Acquire a permit before starting and release it on every completion path. Use lease expiry so crashed workers do not leak permits forever.

Adaptive concurrency can adjust limit from queueing/latency feedback, but it needs stability controls. In an interview, begin with a tested static bound and explain the signal before proposing adaptive control.

## 20. Policy Control Plane

Policy object:

~~~text
policy_id
version
match: service/route/identity class
algorithm
rate, capacity, interval, cost rule
scope: local/regional/global
failure_mode
effective_at, expires_at
owner, audit metadata
~~~

Safe rollout:

1. Schema and semantic validation.
2. Detect contradictory or impossible rules.
3. Publish immutable version.
4. Shadow on a small cohort.
5. Compare expected rejects and business impact.
6. Gradually enforce.
7. Roll back by version pointer.

Gateways retain a signed/validated last-known-good policy. Missing policy must not silently mean unlimited traffic unless explicitly designed.

## 21. Policy Precedence

Define deterministic behavior for overlapping policies:

- All matching mandatory policies apply.
- More-specific policy can override only documented fields.
- Deny rules may take precedence over allow unless emergency bypass is authorized.
- Exemptions are scoped, expiring, audited, and capacity-aware.

Return the policy that caused rejection for internal observability, but avoid exposing sensitive abuse rules to untrusted clients.

## 22. Failure Mode: Fail Open or Closed

| Traffic | Limiter failure behavior |
|---|---|
| Payment mutation | Fail closed or tiny audited emergency allowance |
| Login attempts | Conservative local fail-closed protection |
| Public catalog read | Local emergency bucket, then degrade/load shed |
| Internal batch | Queue/pause and retry later |
| Health checks | Separate protected exemption |

Fail open versus closed is not one global switch.

Fallback controls:

- Last-known policy
- Gateway-local token bucket
- Bounded stale lease
- Static per-instance emergency limit
- Circuit breaker around remote limiter
- Alert and explicit degraded-mode metric

## 23. Clock and Window Problems

- Client clocks are untrusted.
- Gateway clocks can skew.
- Wall clock can jump.
- Fixed windows can burst at boundaries.
- Active keys need TTL cleanup.

Use store time or monotonic elapsed time within an owner. Clamp negative elapsed time. For cross-owner leases, use expiration with bounded skew assumptions and conservative safety margin.

Avoid claiming a timestamp-based algorithm is exact without explaining its clock authority.

## 24. Retry Behavior and Client Contract

Denied requests return quickly with `429`. Provide `Retry-After` when the server can estimate a safe time.

Clients should:

- Honor delay.
- Use exponential backoff and jitter.
- Respect total deadline.
- Avoid retrying non-idempotent work without an idempotency key.

If all clients retry exactly at the next second boundary, the limiter creates a synchronized spike. Jitter is part of the system design, not decorative advice.

## 25. Rate Limiting vs Related Controls

| Control | Primary purpose |
|---|---|
| Rate limiter | Bound accepted work per identity/time |
| Quota | Bound usage over a larger accounting period |
| Concurrency limiter | Bound simultaneous work |
| Load shedding | Reject lower-priority work under overload |
| Backpressure | Slow upstream production to downstream capacity |
| Circuit breaker | Stop calls to persistently unhealthy dependency |
| WAF/DDoS protection | Filter malicious network/application patterns |

A robust system uses several layers. Rate limiting cannot prove a dependency is healthy or guarantee bounded request duration.

## 26. Consistency and Overshoot Analysis

Suppose 100 gateways each cache a lease of 20 tokens. During partition, potential unreported consumption can be up to roughly:

~~~text
100 gateways x 20 tokens = 2,000 tokens
~~~

Choose lease size from:

- Allowed overshoot
- Refill request QPS
- Failure detection time
- Traffic skew
- Gateway count and churn

Smaller leases improve accuracy but increase central load. This is the core quantitative trade-off in a high-scale limiter.

## 27. Security and Abuse Resistance

- Derive tenant/user identity after authentication.
- Use trusted proxy configuration before accepting source IP headers.
- Normalize route templates so random IDs do not create unbounded keys.
- Cap key length and active-cardinality per caller.
- Prevent clients from setting cost, policy, bypass, or internal identity headers.
- Audit policy and exemption changes.
- Protect control plane with strong authorization and staged rollout.
- Avoid high-cardinality identity values in metric labels.
- Combine with bot/fraud reputation, but do not make opaque reputation the only overload control.

Attackers may intentionally generate millions of distinct keys to exhaust limiter memory. Admission, normalization, TTL, quotas, and approximate sketches for unknown identities help control this.

## 28. Observability and SLOs

Data-plane SLO example: 99.99% of limiter decisions complete in under 2 ms in-region, excluding upstream network time.

Measure:

- Decision p50/p95/p99 by region and policy class
- Allowed, denied, shadow-denied, and limiter-error rates
- Store operations, CPU, memory, eviction, hot keys, replication lag
- Local fallback and fail-open/fail-closed activation
- Token lease request rate, size, expiry, and unused capacity
- Policy version distribution and stale gateways
- Downstream saturation despite allowed traffic
- False-positive/false-negative business indicators

Do not log every decision synchronously at one million requests per second. Sample allows, retain denials strategically, and aggregate counters asynchronously.

## 29. Testing Strategy

- Deterministic algorithm tests at boundaries
- Concurrent atomic consume test
- Clock skew/jump tests
- Burst, sustained, and weighted traffic tests
- Hot-tenant and high-cardinality attacks
- Gateway autoscaling and uneven load
- Store failover and lost-write overshoot
- Network partition with outstanding leases
- Control-plane bad policy and rollback
- Fail-open/closed behavior by route
- Retry synchronization and jitter
- Verify admitted traffic remains within downstream capacity

Load testing the limiter alone is insufficient. Test the protected service with the configured limits.

## 30. AWS Mapping Example

- API Gateway provides managed throttling for applicable APIs.
- AWS WAF can enforce IP/rule-oriented rate controls at the edge.
- ElastiCache for Redis can hold atomic regional bucket state.
- DynamoDB can store versioned policies and durable quota/accounting data.
- SNS/EventBridge can distribute policy-change notifications; services retain last-known-good config.
- Kinesis or Firehose can carry sampled decision events to S3/analytics.
- CloudWatch and OpenTelemetry can expose data-plane latency and policy outcomes.

Managed service limits still require workload-specific configuration and testing. Throttling is based on known safe capacity, not arbitrary round numbers.

## 31. Failure Walkthrough

| Failure | Expected behavior |
|---|---|
| Two gateways consume last token | Atomic operation permits only valid consumption within chosen guarantee |
| Regional store is unavailable | Per-route local emergency behavior; alert degraded mode |
| One tenant becomes viral | Tenant key isolation, hot-key lease/shard strategy, downstream tenant bulkhead |
| Policy control plane is down | Gateways use validated last-known-good version |
| Bad policy rejects everyone | Shadow/canary, kill switch, immutable rollback |
| Gateway crashes with lease | Bounded tokens unavailable/overshoot until lease expiry; reconcile |
| Region partitions | Regional allocation continues; global quota error bounded by leases |
| Store promotion loses counters | Temporary overshoot is measured and accepted or strict routes fail closed |
| Client retries all at once | `Retry-After` plus jitter; limiter and downstream remain bounded |

## 32. Common Interview Mistakes

- Naming token bucket without defining the key and policy scope
- Doing remote `GET` then `SET` without atomicity
- One global Redis instance for every region
- Claiming exact global limit with local counters
- Ignoring weighted and slow requests
- Dividing a limit equally by dynamic gateway count
- No policy versioning or emergency rollback
- One fail-open decision for every endpoint
- Trusting client IP/cost/timestamp headers
- Unlimited limiter-key cardinality
- Emitting synchronous logs for every request
- Setting limits without load-tested downstream capacity

## 33. Five-Minute Interview Answer

> I would separate the policy control plane from the decision data plane. Gateways cache a validated policy version and derive trusted descriptors such as tenant, user, route, and service. Token bucket is the default for rate plus burst; concurrency permits separately protect slow work. All matching mandatory policies are evaluated, and refill/consume is atomic.
>
> At regional scale, limiter state is hash-partitioned by policy and descriptor. One remote operation can batch relevant policies. For the two-millisecond target and hot global limits, gateways or cells lease small token batches from a regional/global owner and consume locally. Lease size trades central QPS against bounded overshoot. Strict paid quotas can have a tenant home owner or conservative regional allocations; overload protection is regional and approximate.
>
> The failure policy is route-specific. Payments fail closed or use a tiny audited allowance; public reads fall back to conservative local buckets. Gateways keep last-known-good policy, and policy changes use validation, shadow mode, canary enforcement, and rollback. I monitor decision latency, allow/deny/error rates, hot keys, lease overshoot, stale policy versions, fallback activation, and whether admitted traffic still protects downstream SLOs.

## 34. Design Checklist

- Limiting identity, route, scope, cost, and correctness clarified
- Rate, burst, quota, and concurrency separated
- Scale includes checks per request and active key cardinality
- Algorithm selected from required semantics
- Atomic consume implemented
- Multiple-policy behavior defined
- State partitioning and hot global key addressed
- Regional/global accuracy trade-off quantified
- Policy control plane versioned and safely rolled out
- Fail-open/closed behavior defined per route
- Clock, retries, TTL, high cardinality, and abuse covered
- Observability and downstream capacity validation included

## 35. Popular Interview Questions

1. **Token bucket versus leaky bucket?**  
   Expected answer points: token bucket permits configured bursts and sustained refill; leaky bucket smooths output/queues; state, latency, and overload behavior.
2. **Fixed window versus sliding window?**  
   Expected answer points: simple compact boundary burst versus rolling precision/cost; sliding counter approximation as compromise.
3. **How do multiple gateway instances share one limit?**  
   Expected answer points: atomic regional state, partitioned limiter service, or leased local budgets; local-only division is skewed and autoscaling-sensitive.
4. **How do you make token consumption atomic?**  
   Expected answer points: one server-side script/transaction/CAS; no separate read-modify-write; batch keys if guarantee requires.
5. **How do you rate-limit one million requests per second?**  
   Expected answer points: local policy cache, one/batched decision, partitioned regional state, token leases, async telemetry, hot-key strategy.
6. **How do you enforce a global limit across regions?**  
   Expected answer points: impossible to combine strictness, low local latency, and partition availability freely; regional allocation, leases, home region, or coordinated store with trade-offs.
7. **What is rate-limit overshoot?**  
   Expected answer points: admitted work above target due to races/caches/replication/leases; quantify maximum and business tolerance.
8. **What happens if the limiter fails?**  
   Expected answer points: per-route fail policy, last-known config, local emergency bucket, bounded lease, alert/degraded mode; avoid universal outage.
9. **Why also use a concurrency limiter?**  
   Expected answer points: rate ignores request duration; Little's Law/in-flight explosion; lease-safe acquire/release.
10. **How do you handle expensive requests?**  
    Expected answer points: trusted weighted units, calibrate from cost, cap input, combine with concurrency and downstream controls.
11. **How do you prevent a hot tenant from overloading one shard?**  
    Expected answer points: token leasing, hierarchical allocation, salted approximate state, tenant bulkhead; hashing cannot split one key automatically.
12. **How are policies changed safely?**  
    Expected answer points: immutable version, validation, shadow, canary, version telemetry, rollback, last-known-good.
13. **Can IP address be the only limiter key?**  
    Expected answer points: NAT harms many users, IPv6/proxies rotate, spoofed forwarding headers; combine authenticated identity and trusted network signals.
14. **What should a `429` response contain?**  
    Expected answer points: clear rejection, optional safe `Retry-After`, stable quota semantics; client backoff/jitter and idempotent retry.
15. **How do you test a distributed rate limiter?**  
    Expected answer points: atomic races, bursts/windows, skew, hot/high-cardinality keys, store/region failure, lease overshoot, policy rollback, downstream protection.
