# Canary Deployment

## 1. What a Canary Deployment Is

A canary deployment exposes a new version to a small, controlled portion of real traffic or users, compares its behavior with the stable version, and increases exposure only when defined signals remain healthy.

~~~text
stable v1: 99% traffic
canary v2:  1% traffic
       -> observe
       -> 5% -> 25% -> 50% -> 100%
~~~

The purpose is to reduce blast radius and learn from production conditions before full rollout.

## 2. The Problem Before Canary

Testing cannot reproduce every production characteristic:

- Real data variety
- Traffic shape and concurrency
- Dependency behavior
- User/device/network diversity
- Cache state
- Scale and tail latency
- Rare business flows

All-at-once deployment exposes everyone. Rolling deployment may still increase exposure automatically as instances become ready. Canary adds deliberate traffic stages and comparative analysis.

## 3. Core Architecture

~~~mermaid
flowchart LR
    C["Clients"] --> R["Traffic router"]
    R -->|"95%"| S["Stable v1 pool"]
    R -->|"5%"| N["Canary v2 pool"]
    S --> D[("Compatible dependencies/data")]
    N --> D
    S --> O["Metrics/logs/traces"]
    N --> O
    O --> A["Automated/manual analysis"]
    A -->|"promote / pause / rollback"| R
~~~

The router, version labels, observability, analysis, and rollback automation are all part of the design.

## 4. Advantages

- Limits initial customer impact
- Tests with real production traffic and dependencies
- Enables stable-versus-canary comparison
- Supports automated progressive delivery
- Detects performance/resource regressions before full scale
- Allows cohort/tenant/region-specific release
- Can be combined with rolling or blue-green environments

## 5. Limitations and New Problems

- Routing and analysis complexity
- Small samples can hide rare failures
- Canary traffic may not be representative
- Old/new versions and data must coexist
- User experience can change between requests without stickiness
- Long workflows may cross versions
- Low-volume services need longer stages
- Metrics can be noisy or delayed
- Rollback does not undo data or side effects
- More release time and operational maturity

## 6. Traffic Selection Strategies

### Random percentage

Each request is weighted randomly. Simple, but one user may move between versions.

### Sticky user/account/tenant

Hash stable identity to a cohort:

~~~text
bucket = hash(accountId + flagSalt) mod 10000
canary if bucket < 500  // 5%
~~~

Preserves experience and multi-request workflows.

### Geography/cell/region

Release one isolated cell or region first. Good blast-radius boundary, but traffic may differ.

### Internal employees/beta users

Safe early functional feedback; not representative of all scale/use.

### One instance

One new instance behind normal balancing. Actual exposure varies with balancing, load, and connection duration.

State the canary unit: request, user, tenant, instance, cell, or region.

## 7. Representative Traffic

A canary can pass because it did not receive:

- Large tenants
- Write-heavy operations
- Rare endpoints
- Mobile/old clients
- Specific geography
- Peak load
- Long-running jobs

Check exposure distribution by:

- Route and method
- Client/app version
- Tenant tier
- Region/device
- Read/write type
- Payload/cost class

Do not expose a high-value tenant merely to improve sample size without policy and communication.

## 8. Progressive Stages

Example:

| Stage | Traffic | Minimum time/volume | Decision |
|---|---:|---|---|
| Internal | selected users | critical journeys | promote/fix |
| Initial | 1% | 10,000 requests and 15 min | compare |
| Small | 5% | 100,000 requests and 30 min | compare |
| Medium | 25% | peak or full business cycle | compare |
| Large | 50% | enough rare flows | compare |
| Full | 100% | post-deploy observation | complete |

Use both minimum duration and minimum sample volume. Time-only gates fail on low traffic; count-only gates can miss delayed/background effects.

## 9. Canary Analysis Metrics

### Technical

- Error/timeout/cancellation rate
- p50/p95/p99 latency
- CPU, memory, throttling, OOM
- Dependency latency/error/retry
- Queue lag/DLQ
- Restart/readiness failure

### Business

- Checkout/payment success
- Search conversion or zero-result rate
- Login success
- Order amount/tax correctness
- Job completion
- Data reconciliation violations

### Security

- Authentication/authorization failure
- Policy denial changes
- Suspicious data exposure/logging

A canary that is fast but produces wrong prices must fail.

## 10. Compare Against a Baseline

Absolute threshold:

~~~text
canary error rate < 1%
~~~

can be misleading if a shared dependency makes stable error rate 3%.

Comparative:

~~~text
canary error rate must not exceed stable by > 0.3 percentage points
canary p99 must not regress by > 10%
~~~

Use both:

- Absolute SLO protects users.
- Relative comparison detects version regression.
- Minimum sample/confidence prevents premature decisions.
- Guardrails stop catastrophic failure quickly.

## 11. Statistical Caution

At 1% traffic, rare failures may produce zero observations.

Example:

~~~text
true defect rate: 1 in 100,000 requests
canary sample: 20,000 requests
seeing zero failures is unsurprising
~~~

Do not claim certainty from a small clean sample. Increase exposure/duration, target relevant flows, and combine metrics, traces, logs, tests, and business reconciliation.

Statistical significance is useful for experiments but release safety also uses deterministic guardrails.

## 12. Sticky Routing and Workflow Consistency

Sticky cohorting helps when:

- Response/UI behavior spans multiple requests.
- New version creates state old version cannot understand.
- WebSocket/session should remain consistent.

But stickiness can:

- Concentrate load by tenant.
- Hide failures from aggregate metrics.
- Complicate failover.
- Keep users on unhealthy canary.

Keep state formats compatible even with stickiness. Routing is not a substitute for contract compatibility.

## 13. Database and Event Compatibility

Canary and stable use the system simultaneously.

Required:

- Expand-first schema
- Both versions read/write compatible state
- Events readable by old/new consumers
- Idempotent migrations and handlers
- Versioned cache/session values
- No destructive cleanup before full rollout and rollback window

If canary writes a new format that stable cannot read, one canary request can break a later stable request.

## 14. Queue Consumers

Traffic weighting is less direct for queue workers.

Options:

- Separate canary subscription/queue with copied safe traffic.
- Route a percentage by deterministic message key.
- Run one canary consumer in the same group and compare outcomes.
- Shadow processing without committing side effects.
- Canary one partition/tenant/cell.

Challenges:

- Broker assigns uneven partitions.
- Processing effects are durable.
- Ordering can change.
- Duplicate shadow side effects.

Use idempotency and clear ownership of acknowledgement/offsets.

## 15. Shadow Traffic

Shadowing sends a copy of production input to the new version but keeps stable response/effects authoritative.

~~~text
client -> stable -> real response/effect
       `-> shadow new version -> discarded/compared result
~~~

**Benefits:** production-shaped load without user response risk.  
**Risks:** duplicate writes/external calls, personal data exposure, doubled dependency load, response comparison difficulty.

Make shadow processing read-only or isolate/suppress side effects. Shadowing complements but does not replace a real canary.

## 16. Canary vs A/B Testing

### Canary

Goal: release safety and operational correctness. Prefer no intentional product difference after full rollout.

### A/B experiment

Goal: compare user/product outcomes of different experiences. Requires experiment design and stable assignment.

The same flag/router can implement both, but metrics, duration, ethics, and decisions differ.

## 17. Automated Promotion

Progressive delivery controller/pipeline may:

1. Set traffic weight.
2. Wait for minimum time/volume.
3. Query metrics.
4. Evaluate guardrails and comparisons.
5. Promote, pause, or rollback.

Automation needs:

- Version-attributed metrics
- Reliable query and missing-data policy
- Controlled analysis configuration
- Audit trail
- Manual pause/override
- Maximum rollout duration
- Safe rollback action

Missing telemetry should not be interpreted as success.

## 18. Rollback and Kill Switch

On regression:

- Stop promotion.
- Route new requests back to stable.
- Disable risky feature through an independently tested flag if useful.
- Keep evidence and isolate canary.
- Reconcile writes/messages/external effects.
- Restore capacity and verify stable health.

Automatic rollback is appropriate for clear technical regressions. If the canary performed an irreversible migration, stop and investigate/roll forward rather than blindly routing old code to incompatible state.

## 19. Capacity and Shared Dependencies

Canary requires:

- Enough stable capacity to receive traffic back instantly.
- Enough canary capacity for assigned traffic and realistic load.
- Router/load balancer capacity.
- Database/cache/API headroom.

A bad canary can overload a shared database and affect stable. Use connection/concurrency limits, bulkheads, and query guards. Canary limits user exposure, not necessarily dependency blast radius.

## 20. Long-Running and Delayed Effects

Some regressions appear after:

- Cache TTL
- Billing cycle
- Queue delay
- Batch job
- Data compaction
- Token/session expiry
- Memory leak over hours

Canary stage duration should reflect these mechanisms. Continue post-full-rollout monitoring; 100% traffic is not the end of validation.

## 21. Multi-Region and Cell Canary

Release order:

~~~text
internal -> one cell -> one small region -> larger region -> global
~~~

Benefits:

- Natural blast-radius boundary
- Exercises full stack in one cell

Risks:

- Region/cell traffic not representative
- Version skew lasts longer
- Global schema/events must remain compatible
- Failure in shared global dependency can escape boundary

Keep rollback independent per region/cell and avoid one global control-plane action.

## 22. AWS Example

Possible mappings:

- Lambda alias weighted routing
- API Gateway canary settings for applicable stages
- ALB target-group weighted forwarding
- ECS/CodeDeploy traffic shifting
- EKS with ingress/service mesh/progressive delivery controller
- Route 53 weighted routing for coarse regional/environment exposure
- CloudWatch plus application/business metrics for analysis

Example:

~~~text
ALB: stable target group 95%, canary 5%
metrics tagged by task definition/image digest
pipeline pauses 30 min and checks technical + order-success guardrails
promote to 25% or route 100% back to stable
~~~

## 23. Common Mistakes

- Calling one new instance a canary without analysis
- Random per-request routing for stateful workflows
- Too little traffic to detect the target risk
- Canary cohort not representative
- Only CPU/HTTP 5xx gates, no business correctness
- Averages hide p99 and tenant-specific failure
- Missing metrics treated as healthy
- No old/new version dimension
- Canary writes incompatible data/events
- Stable lacks capacity for rollback
- Shared dependency overload affects everyone
- Immediate full promotion after a short stage

## 24. Canary Checklist

- Canary unit/cohort and routing stickiness are explicit.
- Stages have minimum traffic volume and duration.
- Stable remains fully compatible and can absorb rollback.
- Canary receives representative routes/clients/tenants safely.
- Technical, business, security, and data signals are attributed by version.
- Absolute SLO and relative regression thresholds exist.
- Missing/noisy data behavior and manual pause are defined.
- Schema, cache, session, API, and events support coexistence.
- Queue/shadow processing cannot duplicate unsafe side effects.
- Shared dependencies have headroom and canary-specific limits.
- Rollback/kill switch includes data and side-effect reconciliation.
- Delayed effects and post-100% observation are covered.

## 25. Popular Interview Questions

1. **What is a canary deployment?**  
   Expected answer points: small controlled production exposure, compare stable/new signals, progressive promotion or rollback.
2. **Canary versus rolling deployment?**  
   Expected answer points: traffic/cohort exposure and analysis versus instance batch replacement; can be combined.
3. **Canary versus blue-green?**  
   Expected answer points: incremental exposure versus parallel environments/traffic switch; green can receive canary weights.
4. **How do you select canary users?**  
   Expected answer points: weighted request, deterministic user/tenant hash, internal, cell/region; representativeness and stickiness.
5. **Which metrics should gate promotion?**  
   Expected answer points: error/tail latency/saturation/dependencies plus business correctness, data, security; compare version baseline and SLO.
6. **Why is one percent sometimes insufficient?**  
   Expected answer points: low sample misses rare paths/tenants/delayed effects; require volume, duration, targeted exposure and confidence.
7. **What is sticky canary routing?**  
   Expected answer points: stable identity keeps user/tenant on version; workflow consistency but skew/failover and compatibility concerns.
8. **How do canaries handle database changes?**  
   Expected answer points: expand-compatible schema/state/events, no destructive cleanup, stable must read canary writes.
9. **How do you canary queue consumers?**  
   Expected answer points: separate/copy queue, deterministic message cohort, one consumer/partition, shadow safely; idempotency and offsets.
10. **What is shadow traffic?**  
    Expected answer points: copy real input to non-authoritative version; suppress writes/effects and protect data/dependency capacity.
11. **Can automatic rollback always be used?**  
    Expected answer points: only clear reversible regressions; data migration/external side effects may require stop, reconcile, roll forward/flag.
12. **What is the difference between canary and A/B test?**  
    Expected answer points: release safety/operability versus product hypothesis/outcome; similar routing, different goals and analysis.
