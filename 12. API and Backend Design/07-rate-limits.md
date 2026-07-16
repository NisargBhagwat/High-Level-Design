# API Rate Limits

## 1. What Rate Limiting Is

Rate limiting controls how much work a caller may attempt during a period or burst.

Examples:

~~~text
100 requests/second per API key
10 login attempts/minute per account and IP
1,000 write cost units/hour per tenant
20 concurrent report jobs per organization
~~~

It protects fairness, reliability, security, and commercial quotas.

## 2. The Problem Before Rate Limits

Without limits:

- One client can consume shared capacity.
- A retry loop can amplify an outage.
- Bots can brute-force credentials or scrape data.
- Expensive endpoints can overload databases.
- A popular tenant can starve smaller tenants.
- Cost becomes unbounded.

Autoscaling alone is insufficient. It reacts with delay, costs money, has quotas, and cannot make a fixed database or external provider unlimited.

## 3. Rate Limit vs Quota vs Concurrency Limit

### Rate limit

Controls work per time:

~~~text
100 requests/second
~~~

### Quota

Controls usage over a longer accounting period:

~~~text
1 million requests/month
~~~

### Concurrency limit

Controls simultaneous in-flight work:

~~~text
maximum 20 active exports
~~~

### Resource limit

Controls request cost/size:

~~~text
maximum 10 MB upload
maximum 1,000 records/batch
~~~

A robust API may need all four. A low request rate can still overload a service if each request runs for minutes.

## 4. Limit Identity and Scope

Possible keys:

- IP address
- Authenticated user
- API key/OAuth client
- Tenant/organization
- Route/operation
- Region
- Resource such as account or phone number

Use layered identities:

~~~text
global service limit
+ per-tenant limit
+ per-user/API-key limit
+ sensitive-operation limit
~~~

IP-only limiting is weak behind NAT, proxies, mobile networks, and IPv6 rotation. Prefer authenticated identity for normal quotas, with IP/device signals as additional abuse controls.

## 5. Request Count vs Cost Units

Not all requests cost the same:

~~~text
GET /health                = 1 unit
GET /products/{id}         = 1 unit
POST /search/complex       = 10 units
POST /reports              = 100 units
~~~

Cost can include:

- Database work
- Fan-out/dependency calls
- Bytes read/written
- CPU/GPU time
- Message count
- Third-party cost

Weighted limits improve fairness but require stable, understandable cost definitions.

## 6. Fixed-Window Counter

~~~text
key = caller + current minute
increment counter
allow while counter <= limit
~~~

### Advantages

- Simple
- Low storage and computation
- Natural for coarse quotas

### Disadvantages

A caller can use 100 requests at 12:00:59 and 100 at 12:01:00, creating 200 requests in two seconds.

Use for coarse limits when boundary bursts are acceptable.

## 7. Sliding-Window Log

Store timestamps of requests and remove entries older than the window.

~~~text
remove timestamps <= now - 60s
count remaining
allow and append if count < limit
~~~

### Advantages

- Precise rolling-window behavior

### Disadvantages

- Storage per request
- Cleanup and memory cost
- Hot keys for heavy callers

Suitable for lower-volume sensitive operations such as password reset attempts.

## 8. Sliding-Window Counter

Approximate a rolling window using current and previous buckets:

~~~text
estimated usage =
current_bucket_count
+ previous_bucket_count x remaining_fraction_of_previous
~~~

### Advantages

- Lower storage than timestamp log
- Smoother than fixed windows

### Disadvantages

- Approximate
- More calculation and clock/window handling

Useful for general API limits when small approximation error is acceptable.

## 9. Token Bucket

State:

- Bucket capacity = maximum burst
- Refill rate = sustained rate
- Each request consumes tokens

Example:

~~~text
capacity: 100 tokens
refill:   10 tokens/second
cost:     1 token/request
~~~

A quiet client can accumulate up to 100 tokens and burst, then sustain about 10 RPS.

### Advantages

- Explicit burst plus sustained rate
- Supports weighted costs
- Common for APIs

### Disadvantages

- Requires atomic state updates
- Distributed/global consistency is difficult
- A large allowed burst can still overload downstream capacity

## 10. Leaky Bucket

Requests enter a finite queue and leave at a controlled rate.

### Advantages

- Smooths output toward downstream
- Useful for background work

### Disadvantages

- Adds queue latency
- Queue can fill
- Interactive requests may become stale before processing

For interactive APIs, quick 429/load shedding can be better than silently queueing beyond the caller's deadline.

## 11. Algorithm Selection

| Need | Common fit |
|---|---|
| Simple long-period quota | Fixed window |
| Precise low-volume security action | Sliding log |
| Approximate rolling API limit | Sliding counter |
| Sustained rate plus burst | Token bucket |
| Smooth asynchronous output | Leaky bucket/queue |
| Protect long work | Concurrency limiter |

Combine only where each layer has a clear purpose. Too many overlapping policies become impossible for clients and operators to understand.

## 12. Atomic Distributed Enforcement

Unsafe:

~~~text
read tokens -> 1
request A allows
request B also reads 1 and allows
both write 0
~~~

Use:

- Atomic database conditional update
- Redis Lua/function per key
- Single-owner shard
- Gateway's built-in limiter
- Local limiter plus centralized quota, accepting bounded overshoot

The consistency decision is a trade-off:

- Strong global limit costs coordination/latency and can reduce availability.
- Regional/local limits are available and fast but may overshoot globally.

State the guarantee: exact, best effort, or bounded overshoot.

## 13. Redis Token-Bucket Example

The atomic Lua operation below illustrates per-key token state. Production code needs script loading, server-time/clock policy, cluster key placement, numeric precision, error handling, and tested expiry.

~~~lua
local key = KEYS[1]
local now = tonumber(ARGV[1])
local capacity = tonumber(ARGV[2])
local refill_per_ms = tonumber(ARGV[3])
local cost = tonumber(ARGV[4])

local values = redis.call("HMGET", key, "tokens", "updated_at")
local tokens = tonumber(values[1]) or capacity
local updated_at = tonumber(values[2]) or now

local elapsed = math.max(0, now - updated_at)
tokens = math.min(capacity, tokens + elapsed * refill_per_ms)

local allowed = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
end

redis.call("HSET", key, "tokens", tokens, "updated_at", now)
local ttl_ms = math.ceil((capacity / refill_per_ms) * 2)
redis.call("PEXPIRE", key, ttl_ms)

return {allowed, tokens}
~~~

One Redis key might be:

~~~text
rate-limit:{tenant-42}:search
~~~

In Redis Cluster, braces can keep related state in one hash slot. A very hot tenant can still create a hot key/node.

## 14. Local vs Central Limiting

### Local per-instance limiter

**Pros:** very fast; survives central store failure.  
**Cons:** total allowance changes with instance count; uneven traffic; easy global overshoot.

### Central distributed limiter

**Pros:** consistent shared account view.  
**Cons:** network latency, cost, central dependency, hot keys.

### Hybrid

Lease token batches to instances/Regions or enforce:

- Coarse global tenant quota centrally
- Small local burst/concurrency protection at each instance

Hybrid reduces central calls but permits bounded overshoot and needs lease recovery.

## 15. Multi-Region Limits

Options:

### Region-specific budgets

Split 10,000 global RPS into regional allocations.

**Problem:** unused capacity in one Region while another throttles.

### Globally coordinated counter

**Problem:** cross-Region latency and partition availability.

### Home Region per tenant

**Problem:** routing/failover and hot-region concentration.

### Eventual global accounting

**Problem:** temporary overshoot; suitable for billing quota, not strict safety.

Use regional safety limits plus global commercial accounting in many systems.

## 16. Gateway and Service Layers

Gateway:

- Broad per-key/IP/route protection
- Reject before backend work
- Commercial plan quotas

Service:

- Domain identity and cost
- Resource-specific abuse controls
- Concurrency/database protection

Do not assume the gateway is the only path. Internal calls, queues, and misconfiguration can bypass it. Services protect critical invariants and local capacity too.

## 17. Response Contract

When a limit is exceeded:

~~~http
429 Too Many Requests
Retry-After: 3
Content-Type: application/problem+json
~~~

~~~json
{
  "type": "https://api.example.com/problems/rate-limit",
  "title": "Rate limit exceeded",
  "status": 429,
  "code": "RATE_LIMITED",
  "retryAfterSeconds": 3,
  "limit": {
    "scope": "tenant",
    "policy": "search-burst"
  }
}
~~~

Some APIs expose limit/remaining/reset headers. Treat them as advisory under concurrent/distributed requests unless exact semantics are guaranteed.

Do not reveal sensitive abuse-detection logic.

## 18. Client Retry Behavior

Clients should:

- Honor `Retry-After` where present.
- Use exponential backoff with jitter.
- Stop at an end-to-end deadline.
- Retry only safe/idempotent operations.
- Avoid all workers retrying simultaneously.
- Reduce concurrency.

The server should not return a tiny retry delay if the downstream will remain overloaded.

## 19. Fail-Open vs Fail-Closed

If the rate-limit store is unavailable:

### Fail open

Allow traffic.

**Benefit:** API availability.  
**Risk:** overload/abuse and quota bypass.

### Fail closed

Reject traffic.

**Benefit:** protects scarce/sensitive operation.  
**Risk:** limiter outage becomes API outage.

### Degraded local fallback

Use conservative local limits with short-lived state.

Choose by endpoint:

- Public read may fail open with local safety limit.
- Password reset/payment/provider quota may fail closed or use strict fallback.

## 20. Hot Keys and Skew

A large tenant or public IP can create one limiter hot key.

Mitigations:

- Partition by sub-identity while enforcing approximate aggregate
- Token leases/batches
- Dedicated tenant capacity
- Hierarchical local plus central limits
- Separate high-volume plans
- Rate-limit store sharding and monitoring

Salting exact counters makes global decisions harder because all salts must be summed. State the approximation.

## 21. Rate Limiting vs Load Shedding

Rate limiting enforces a policy for a caller over time.

Load shedding rejects work because the system is currently saturated.

A caller can be below quota and still be rejected during overload:

~~~text
429: caller policy/quota exceeded
503: service cannot safely accept more work
~~~

Some systems use 429 for both. The machine code and retry guidance should distinguish causes.

## 22. Observability

Track:

- Allowed/rejected requests by bounded policy and route
- Active concurrency and queue
- Token-store latency/errors
- Limit-store hot keys/node skew
- Retry amplification after 429
- Top consumers in controlled analytics
- Quota exhaustion forecast
- False positives/support overrides
- Backend saturation before/after limiting

Never put raw API key/user ID in general metric labels.

## 23. Real-World Example: Report API

Initial design:

~~~text
100 requests/minute per tenant
~~~

Problem:

- Small status GET and 10-minute report POST cost the same.
- A tenant submits 100 reports concurrently.
- Workers and database saturate.

Improved policy:

1. 1 unit for status reads.
2. 100 units for report creation.
3. Tenant token bucket for long-term fairness.
4. Maximum 5 concurrent reports per tenant.
5. Global worker load shedding.
6. 202 status resource for accepted work.
7. Backoff/jitter and idempotency for submission retries.

New problems:

- Cost-unit governance
- Distributed concurrency leases
- Queue-age communication
- Premium-plan fairness

## 24. AWS Example

Amazon API Gateway supports route/account throttling with token-bucket-style rate and burst targets. AWS WAF can add abuse-oriented rules, while services can enforce domain cost and concurrency limits using DynamoDB, ElastiCache, or local protection.

Cloud-managed throttles can be best effort and have quotas; critical backends still need their own overload controls.

## 25. Rate-Limit Checklist

- Objective is fairness, abuse, cost, quota, or capacity protection.
- Identity and hierarchy are explicit.
- Request cost and concurrency are considered.
- Algorithm matches burst/window semantics.
- State update is atomic.
- Exact versus bounded/approximate guarantee is stated.
- Multi-Region allocation/failover is designed.
- Gateway and service responsibilities are separated.
- 429 and retry guidance are machine-readable.
- Client retries use backoff, jitter, deadline, and idempotency.
- Limiter-store failure policy is endpoint-specific.
- Hot keys, metrics, overrides, and quota changes are operationalized.

## 26. Popular Interview Questions

1. **Why do APIs need rate limits?**  
   Expected answer points: fairness, overload, abuse, cost, provider quota; autoscaling is delayed and bounded.
2. **Rate limit versus quota versus concurrency limit?**  
   Expected answer points: work/time, long accounting period, simultaneous work; often combine.
3. **Token bucket versus leaky bucket?**  
   Expected answer points: token bucket permits bounded burst/sustained rate; leaky bucket smooths output/queues.
4. **What is the fixed-window boundary problem?**  
   Expected answer points: full allowance at end and start of adjacent windows creates short double burst.
5. **How do you implement a distributed limiter atomically?**  
   Expected answer points: conditional update/Lua/single-owner/managed gateway; avoid read-modify-write race.
6. **Should rate limits be per IP?**  
   Expected answer points: useful abuse signal but NAT/proxies/rotation; prefer authenticated identity plus layered limits.
7. **How do you rate-limit expensive and cheap endpoints fairly?**  
   Expected answer points: weighted cost units, operation-specific limits, concurrency, stable understandable policy.
8. **What happens if the limiter store fails?**  
   Expected answer points: fail-open, fail-closed, conservative local fallback chosen by risk.
9. **How do you enforce a global multi-Region limit?**  
   Expected answer points: allocations, home routing, global coordination, eventual accounting; latency/availability/overshoot trade-off.
10. **How should a client respond to 429?**  
    Expected answer points: Retry-After, exponential backoff/jitter, deadline, reduce concurrency, safe/idempotent retry.
11. **Rate limiting versus load shedding?**  
    Expected answer points: caller policy over time versus current saturation; below-quota caller may still be shed.
12. **How can a rate limiter create a hot key?**  
    Expected answer points: heavy shared identity; one counter/node; leases, hierarchy, partition/dedicated capacity with approximation.

