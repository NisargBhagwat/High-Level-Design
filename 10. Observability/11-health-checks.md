# Health Checks

## 1. Definition

A health check is a diagnostic used by load balancers, orchestrators, service discovery, operators, or monitoring systems to determine whether a component can perform a defined responsibility.

"Healthy" is not universal. It must state healthy **for what purpose**.

## 2. The Problem Before Health Checks

A process can exist while:

- Deadlocked
- Unable to accept connections
- Missing required configuration
- Disconnected from critical data authority
- Overloaded beyond useful response
- Serving corrupted/incorrect output

Without health signals, routing continues to broken instances or restarts healthy-but-temporarily-unready ones incorrectly.

## 3. Health Check Consumers

- Load balancer: should this target receive traffic?
- Orchestrator: should this process/container restart?
- Service discovery: should endpoint be advertised?
- Deployment controller: can rollout continue?
- Autoscaler: does capacity/traffic need adjustment?
- Monitoring: can users complete a synthetic journey?
- Operator: which dependency/configuration is degraded?

One endpoint should not necessarily drive all decisions.

## 4. Health Dimensions

### Process health

Event loop/thread can make progress.

### Traffic readiness

Instance can safely accept new work.

### Dependency health

Required downstreams/config/data are usable.

### Service health

Fleet can meet user SLO.

### Business journey health

Synthetic or real transaction completes correctly end to end.

## 5. Shallow vs Deep Checks

### Shallow

Checks local process/listener/basic state. Fast, stable, low dependency amplification.

### Deep

Calls database/dependencies or performs synthetic transaction. Detects more failures but can be slow, expensive, and create correlated failure.

Use shallow checks for frequent restart/liveness decisions and deeper checks for readiness or external monitoring with careful frequency/timeouts.

## 6. Reference Architecture

```mermaid
flowchart TB
    O["Orchestrator"] -->|"liveness"| I["Instance"]
    L["Load balancer"] -->|"readiness/target health"| I
    M["External monitor"] -->|"synthetic user journey"| G["Public service"]
    I --> D["Dependencies"]
    G --> I
```

These checks answer different questions and should have different failure actions.

## 7. Endpoint Design

Health endpoints should:

- Be lightweight and bounded
- Use strict timeout
- Return minimal body
- Avoid secrets/internal stack details
- Be accessible only to intended checkers where possible
- Avoid normal authentication dependency if it creates circular failure, while remaining network-restricted
- Expose machine-readable reason internally

Do not perform expensive full-table queries.

## 8. Status Semantics

Possible model:

```json
{
  "status": "degraded",
  "checks": {
    "database": "healthy",
    "recommendations": "degraded"
  }
}
```

Public endpoints should usually reveal only minimal status. Detailed dependency names/versions belong behind authenticated/internal access.

## 9. Critical vs Optional Dependencies

Readiness should fail only when the instance cannot safely serve the traffic it will receive.

Example:

- Order database unavailable: checkout writer not ready.
- Recommendations unavailable: checkout may remain ready and degrade.
- Metrics backend unavailable: application should normally remain ready.

Treating every dependency as critical spreads one outage across the whole system.

## 10. Shared Dependency Collapse

If 1,000 instances run a deep database query every second, health checks add 1,000 QPS precisely during database stress. Then checks fail together, load balancer removes every instance, and the outage worsens.

Mitigate with shallow local checks, lower frequency, jitter, caching, bounded timeouts, and dependency circuit/bulkhead controls.

## 11. Failure Thresholds

Use consecutive failures/successes and intervals:

- Failure threshold avoids removal from one transient packet.
- Success threshold avoids immediate flapping back.
- Timeout bounds checker resource.
- Jitter prevents synchronized probes.

Thresholds trade detection speed against false failover.

## 12. Gray Failures

An instance may work for health endpoint but fail specific users/routes/dependencies. One shallow check cannot detect every gray failure.

Use user SLI, operation-specific metrics, synthetic transactions, passive load-balancer outcomes, and targeted checks in addition to endpoint health.

## 13. Active vs Passive Health

- **Active:** explicit periodic probe.
- **Passive:** real request errors/latency indicate target failure.

Active checks work during no traffic; passive checks reflect real paths but can remove targets based on client-specific or downstream errors. Combine carefully.

## 14. Synthetic Monitoring

Synthetic checks execute a representative journey from outside or controlled locations:

- DNS/TLS/login/read/write
- Create then clean up test order
- Verify regional endpoint
- Validate data freshness

Use dedicated test tenants/data, idempotency, cleanup, rate controls, and prevent synthetic activity contaminating business metrics.

## 15. Black-Box vs White-Box

Black-box checks observe public behavior and catch total internal monitoring failure. White-box telemetry explains internal state.

One synthetic location cannot represent every geography/client; real-user monitoring and regional checks add coverage.

## 16. Health Aggregation

Do not calculate service health as "all dependencies green" blindly. Model:

- Critical journey and operation
- Partial capacity
- Regional impact
- Degraded optional features
- Error-budget burn

Service health is often a set of outcomes, not one Boolean.

## 17. Load Balancer Health

Target health should verify the instance can accept the relevant traffic. Ensure check path/host/port/TLS/network resembles production enough without being expensive.

Destination group capacity must tolerate removals. One bad deployment/check configuration can mark every target unhealthy.

## 18. Startup and Warmup

Do not route traffic before configuration, migrations compatibility, caches/models, and connection pools are ready. Separate startup/readiness from liveness so slow initialization does not cause restart loops.

Warmup should be bounded and observable; do not require full cache warm before serving if safe gradual readiness works.

## 19. Graceful Shutdown

On termination:

1. Mark not ready/remove from discovery.
2. Stop accepting new work.
3. Drain in-flight requests/messages within deadline.
4. Flush critical state/telemetry as bounded best effort.
5. Exit.

Coordinate load balancer propagation and application termination grace period.

## 20. Security

- Restrict detailed health endpoints.
- Do not expose credentials, environment, versions, topology, stack traces.
- Limit rate and body size.
- Prevent health endpoint from becoming SSRF/dependency scanner.
- Separate public generic status from internal diagnostics.

## 21. AWS-Oriented Example

ALB/NLB target groups perform active target health checks. Route 53 can evaluate endpoint health for DNS routing. CloudWatch Synthetics can execute external canaries.

EC2/ECS/EKS also have platform/container health semantics. Configure the check and failure action according to its exact purpose.

## 22. Metrics

Monitor:

- Check latency/status/reason
- Consecutive failures and state transitions
- Ready/healthy capacity by AZ/Region/version
- Targets added/removed/flapping
- Deep-check dependency load
- Synthetic success/latency/freshness
- Real request SLI vs health status disagreement

## 23. Testing

Test process deadlock, port failure, critical/optional dependency loss, overload, slow startup, bad health configuration, network partition, all-target removal, stale health cache, graceful drain, false recovery, and external journey failure.

## 24. Advantages

- Automatic routing/removal/recovery decisions
- Detects dead or unready instances
- Supports safe deployment and failover
- External synthetics verify user path

## 25. Limitations and New Problems

- False positives cause failover/restart cascades
- False negatives miss gray/business failure
- Deep checks amplify dependency load
- Boolean health hides partial capacity/degradation
- Check system itself can fail or be misconfigured

## 26. Common Mistakes

- Same deep endpoint for liveness/readiness/external monitor
- Every dependency considered critical
- Health endpoint always returns 200 without meaningful state
- Expensive DB query per instance/second
- No thresholds/jitter/timeouts
- Detailed public topology/stack output
- No graceful not-ready drain
- Health Boolean replaces SLI monitoring
- Removing all targets during shared dependency outage

## 27. Design Checklist

- Who consumes each health signal and what action follows?
- What local/critical/deep condition does it prove?
- Which dependencies are critical vs degradable?
- What timeout/interval/jitter/failure-success thresholds?
- Can the check amplify shared failure?
- How are gray failures covered by real SLI/synthetics?
- How does startup, deployment, and graceful shutdown interact?
- What happens if all targets fail?
- Are details access-restricted and safe?
- Are check state/capacity/flapping monitored/tested?

## 28. Interview Summary

A health check must be defined for a consumer and action: restart, traffic admission, service discovery, deployment, or external user verification. Use shallow stable checks for process/liveness, readiness for ability to accept traffic, and separate deep/synthetic checks for dependencies and journeys. Classify critical versus optional dependencies, bound timeout/frequency/load, add hysteresis/jitter, prevent all-target cascades, support startup and graceful drain, restrict diagnostic details, and supplement Boolean checks with real SLI/gray-failure monitoring.

## 29. Popular Interview Questions

### 1. What is a health check?

Expected answer points:

- Diagnostic for a defined responsibility/consumer/action.
- Healthy for restart differs from traffic/user journey.

### 2. Shallow vs deep check?

Expected answer points:

- Local lightweight process versus dependency/synthetic operation.
- Deep detects more but adds latency/load/shared failure.

### 3. Should all dependencies be in readiness?

Expected answer points:

- Only dependencies required to safely serve assigned traffic.
- Optional dependencies degrade; avoid cascading removal.

### 4. How can health checks cause outage?

Expected answer points:

- Synchronized expensive checks overload dependency; false failure removes/restarts all capacity.
- Timeouts/jitter/thresholds/shallow design/fail-safe routing.

### 5. What is a gray failure?

Expected answer points:

- Instance passes simple check but fails some routes/users/dependencies.
- Detect with SLIs, passive outcomes, synthetics, operation segmentation.

### 6. Active vs passive health?

Expected answer points:

- Explicit periodic probes versus real traffic outcomes.
- Combine with care for no-traffic and false attribution.

### 7. How handle slow startup?

Expected answer points:

- Separate startup/readiness from liveness; do not restart during valid initialization.
- Observe/bound warmup and route only when safe.

### 8. How perform graceful shutdown?

Expected answer points:

- Mark not ready, remove from routing, drain, flush bounded work, exit.
- Coordinate propagation and grace period.

### 9. Health check vs SLI?

Expected answer points:

- Check drives component action; SLI measures aggregate user outcome.
- Both required; Boolean check cannot represent all partial failures.

### 10. How secure health endpoints?

Expected answer points:

- Minimal public output, internal access restriction, no secrets/topology/stacks.
- Rate/timeout and prevent dependency scanning.
