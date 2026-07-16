# Readiness, Liveness, and Startup Probes

## 1. Definitions

In an orchestrated container environment:

- **Liveness probe:** should this container be restarted?
- **Readiness probe:** should this instance receive service traffic?
- **Startup probe:** has slow application initialization completed so normal probes can begin?

Kubernetes is the common example, but the concepts apply to any orchestrator.

## 2. Why Separate Probes

A process can be:

- Alive but still starting
- Alive but temporarily unable to serve traffic
- Alive and ready
- Stuck and requiring restart

One check cannot safely drive both routing and restart actions.

## 3. State Flow

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Ready: startup succeeds and readiness true
    Starting --> Restarted: startup repeatedly fails
    Ready --> NotReady: readiness fails
    NotReady --> Ready: dependency/capacity recovers
    Ready --> Restarted: liveness repeatedly fails
    NotReady --> Restarted: true liveness failure
```

Readiness failure removes traffic but does not restart. Liveness failure eventually restarts.

## 4. Liveness Probe

Use liveness for unrecoverable local states where restart is likely to help:

- Deadlock/event loop not progressing
- Corrupted internal state requiring process reset
- Listener/execution engine permanently stuck

Keep it shallow. A database outage normally should not make every application container restart.

## 5. Readiness Probe

Readiness answers whether the instance can safely accept new traffic now.

It can consider:

- Initialization complete
- Required configuration loaded
- Critical local resources available
- Critical data authority reachable enough for assigned operations
- Instance not draining
- Severe local overload policy

Do not include optional dependencies if the app can degrade.

## 6. Startup Probe

Startup protects slow-starting apps from liveness/readiness checks before initialization completes. While startup probe has not succeeded, Kubernetes does not run normal liveness/readiness probes.

Set its total allowed duration from measured worst-case valid startup plus margin, not an arbitrary huge value.

## 7. Initial Delay vs Startup Probe

An initial delay blindly waits a fixed time. A startup probe actively detects completion and can allow both fast and slow valid starts.

Startup probe is generally clearer for variable long initialization; failure eventually restarts a genuinely stuck startup.

## 8. Probe Mechanisms

### HTTP

Calls a dedicated endpoint and interprets status.

### TCP

Tests whether a connection can be established. It does not prove application correctness.

### gRPC

Uses standard gRPC health protocol where supported.

### Exec

Runs command inside container. Flexible but adds process/resource/security overhead and can hang if poorly bounded.

Choose the simplest mechanism that proves the needed condition.

## 9. Kubernetes Example

```yaml
containers:
  - name: orders
    image: example/orders:2026.07.16
    ports:
      - containerPort: 8080
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8080
      periodSeconds: 5
      failureThreshold: 24
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
      periodSeconds: 5
      timeoutSeconds: 1
      failureThreshold: 3
      successThreshold: 2
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      periodSeconds: 10
      timeoutSeconds: 1
      failureThreshold: 3
```

Values are examples only; derive from startup, detection, capacity, and false-positive requirements.

## 10. Why Liveness Must Be Shallow

Bad liveness flow:

```text
database slows -> every pod fails liveness -> all pods restart -> connection storm -> database worsens
```

Restart cannot fix the external database. Use readiness/degradation/circuit breaker and leave liveness for local stuck state.

## 11. Readiness and Shared Dependencies

If every pod marks not ready when one shared dependency fails, the service has zero endpoints even though it might serve cached reads or a subset of operations.

Options:

- Keep ready and fail/degrade affected operation
- Separate read/write deployments/readiness
- Operation-specific routing
- Readiness based on local ability/circuit state, not one probe per dependency call

## 12. Readiness and Overload

Removing overloaded pods shifts traffic to remaining pods and can create cascade. Readiness is a blunt binary control.

Prefer bounded concurrency, load shedding, autoscaling, and graceful degradation. Use not-ready for instance-specific inability, with hysteresis and enough remaining capacity.

## 13. Probe Frequency and Thresholds

Detection time roughly depends on period, timeout, and failure threshold. Faster is not always safer.

Consider:

- Desired detection/recovery time
- Normal tail latency/GC pauses
- Network/transient failure
- Probe load across fleet
- Remaining capacity during removal
- Flap recovery success threshold

Add jitter where platform/checker supports it or avoid synchronized expensive operations.

## 14. Probe Timeout

Probe endpoint must return before `timeoutSeconds`. A timeout counts as failure. Keep endpoint local/lightweight and do not queue behind normal work indefinitely.

Reserve a small execution/resource path so overload remains observable, but do not let health endpoint falsely claim ready when all real workers are unusable.

## 15. Startup Failure

Record startup phase and reason internally:

- Configuration/secret unavailable
- Schema incompatible
- Model/cache loading
- Port bind failed
- Migration lock

Avoid endless crash loops with no useful diagnostics. Use restart backoff and preserve logs/events.

## 16. Deployments

Readiness gates rolling rollout. New pods should become ready only after safe initialization and compatibility checks.

Incorrect probe can:

- Send traffic too early
- Stall rollout forever
- Remove all old capacity too soon
- Hide a broken new version behind always-200 endpoint

Use max unavailable/surge, canary, and rollout timeout together with probes.

## 17. Graceful Termination

Kubernetes endpoint readiness changes during termination, but application should also handle termination signal:

1. Enter draining/not-ready state.
2. Stop accepting new work.
3. Wait for load-balancer/discovery propagation.
4. Finish/cancel in-flight work within grace period.
5. Exit before forced termination.

Coordinate `preStop`/termination grace only when needed; avoid fixed sleeps without understanding propagation.

## 18. Sidecars and Multi-Container Pods

Pod readiness can depend on multiple containers/readiness gates. A healthy app with broken required proxy may be unusable; optional sidecar should not necessarily block.

Define which container owns each dependency and avoid circular probe dependencies.

## 19. Migrations and Initialization

Do not run unsafe global database migrations in every pod startup. Use dedicated migration job/leader and backward-compatible schema rollout.

Readiness can verify schema compatibility, not perform expensive migration repeatedly.

## 20. External Monitoring

Probes are local/orchestrator signals, not user availability monitoring. A pod can be ready while DNS, load balancer, auth, or regional path is broken.

Use service SLI, black-box synthetics, logs, metrics, and traces separately.

## 21. Security

- Minimal response body
- Network-restrict detailed endpoints
- No secrets/config/topology/stacks
- Do not depend on normal user auth if it creates circular failure
- Avoid exec commands influenced by external input
- Limit probe resource use

## 22. AWS-Oriented Example

On EKS, kubelet executes startup/liveness/readiness probes and Kubernetes Services remove not-ready endpoints. ALB target-group health may add another layer with different timing and path.

On ECS, container health and load-balancer target health similarly need coordinated grace periods and thresholds.

## 23. Observability

Monitor probe success/latency/reason, restart count/backoff, ready pod capacity by version/AZ, endpoint transitions, rollout progress, termination drain, and disagreement between readiness and real request SLI.

Alert on user impact and loss of sufficient ready capacity, not every one-pod transient failure.

## 24. Testing

Test slow/failed startup, deadlock, critical/optional dependency loss, GC pause, local overload, shared overload, bad probe path/port, rolling deployment, node/network failure, readiness flap, scale-down drain, and insufficient remaining capacity.

## 25. Advantages

- Separates restart from traffic admission
- Protects slow startup
- Enables automated recovery and safe rollout
- Supports graceful removal/reentry

## 26. Limitations and New Problems

- Incorrect liveness creates restart storms
- Readiness removal can overload survivors
- Binary checks miss partial/operation-specific health
- Probe configuration becomes part of availability
- Local probes do not prove end-to-end service health

## 27. Common Mistakes

- Same endpoint/logic for all probes
- Database in liveness
- No startup probe for slow app
- Always-200 readiness
- Readiness fails on optional dependency
- Aggressive one-failure threshold
- Probe queued behind saturated normal work without thought
- Restart loop hides diagnostic logs
- No graceful drain
- Pods ready but rollout/schema incompatible

## 28. Design Checklist

- What local state requires restart and will restart help?
- What exact conditions permit new traffic?
- How long can valid startup take?
- HTTP/TCP/gRPC/exec mechanism and endpoint cost?
- What period, timeout, failure/success thresholds?
- Which dependencies are critical vs degradable?
- Can removal/restart cascade under shared overload?
- Is enough survivor capacity available?
- How do rollout, schema compatibility, termination/drain work?
- Are probes correlated with real SLI and externally monitored?

## 29. Interview Summary

Liveness asks whether restart can repair a stuck local process; readiness asks whether the instance should receive new traffic; startup delays both normal probes until initialization finishes. Keep liveness shallow and exclude shared dependencies, include only traffic-critical conditions in readiness, and use startup probes for variable initialization. Tune timeouts/thresholds from measured behavior, prevent restart/removal cascades, integrate with rollout and graceful drain, expose minimal secure endpoints, and remember local probes do not replace external SLI monitoring.

## 30. Popular Interview Questions

### 1. Liveness vs readiness?

Expected answer points:

- Liveness failure restarts; readiness failure removes from traffic.
- Alive can be temporarily not ready.

### 2. What is startup probe?

Expected answer points:

- Detects completion of slow initialization and suppresses normal probes until success.
- Repeated failure eventually restarts stuck startup.

### 3. Why not database in liveness?

Expected answer points:

- Restart cannot fix shared DB; all pods restart together and amplify connection load.
- Handle through readiness/degradation/breaker/SLO.

### 4. Should database be in readiness?

Expected answer points:

- Only if assigned traffic cannot be served safely without it.
- Consider operation-specific/degraded modes and cascade risk.

### 5. HTTP vs TCP probe?

Expected answer points:

- TCP proves listener accepts connection; HTTP/gRPC can test application semantics.
- Choose minimal proof for action.

### 6. How tune probe thresholds?

Expected answer points:

- Detection objective vs normal tail pauses/transients/probe load/survivor capacity.
- Timeouts, periods, consecutive failure/success and startup duration.

### 7. Can readiness worsen overload?

Expected answer points:

- Yes, removal shifts traffic to survivors causing cascade/flap.
- Prefer concurrency/load shedding/autoscaling; use hysteresis and capacity.

### 8. How probes support rolling deployments?

Expected answer points:

- New instance only receives traffic when compatible/initialized.
- Coordinate surge/unavailable/canary and preserve old capacity.

### 9. How graceful shutdown works?

Expected answer points:

- Mark/remove readiness, stop new work, allow propagation, drain within grace, exit.
- Handle long-lived connections/messages/idempotency.

### 10. Do probes prove service availability?

Expected answer points:

- No; local pod can be ready while DNS/LB/auth/user path fails.
- Use black-box synthetics, SLIs, metrics/logs/traces.
