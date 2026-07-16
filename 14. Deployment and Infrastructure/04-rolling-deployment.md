# Rolling Deployment

## 1. What a Rolling Deployment Is

A rolling deployment gradually replaces instances of the old application version with instances of the new version while the service continues running.

~~~text
start:  [v1] [v1] [v1] [v1]
step 1: [v2] [v1] [v1] [v1]
step 2: [v2] [v2] [v1] [v1]
finish: [v2] [v2] [v2] [v2]
~~~

Old and new versions coexist during the rollout.

## 2. The Problem Before Rolling Deployment

An all-at-once in-place deployment stops or replaces every instance together.

Problems:

- Planned downtime or complete capacity loss
- One defect affects all users immediately
- No healthy old instances remain
- Recovery requires redeploying the whole fleet
- Sudden cache/connection/startup load

Rolling deployment preserves some serving capacity while progressively replacing it, without requiring a full duplicate environment.

## 3. Basic Architecture

~~~mermaid
sequenceDiagram
    participant C as Deployment controller
    participant O as Old instances
    participant N as New instances
    participant L as Load balancer
    C->>N: Start first batch
    N->>N: Startup and readiness checks
    N->>L: Become eligible
    C->>O: Drain and terminate old batch
    C->>N: Start next batch
    Note over O,N: Old and new versions coexist
~~~

The controller repeats until desired capacity runs the new version or the rollout is halted.

## 4. Advantages

- No full parallel environment required
- Can preserve service availability
- Lower temporary cost than blue-green
- Gradual replacement limits immediate exposure
- Works naturally with replica-based orchestrators
- Straightforward for stateless, backward-compatible services

## 5. Limitations and New Problems

- Old and new versions share one environment.
- Mixed versions must interoperate.
- Some users see new behavior before others.
- Rollback requires another rolling replacement.
- A subtle defect can spread before detection.
- Capacity is reduced unless surge is allowed.
- Database/event changes cannot assume atomic fleet switch.
- Long-lived connections may remain on old instances.
- Debugging includes version-dependent behavior.

Rolling is a deployment mechanism, not automatically a canary analysis strategy.

## 6. Main Control Knobs

### Batch size

How many instances are replaced at one time.

### Maximum unavailable

How many desired instances may be unavailable during rollout.

### Maximum surge

How many extra instances may run above desired capacity.

### Readiness/stabilization

How long a new instance must prove healthy before progress.

### Progress deadline

How long a rollout may stall before failure is declared.

### Pause

Whether operator/automation stops between stages for analysis.

## 7. Capacity Mathematics

Assume:

~~~text
desired replicas = 10
maxUnavailable = 2
maxSurge = 3
~~~

During rollout:

- At least 8 desired instances should remain available according to controller semantics.
- Up to 13 instances may exist temporarily.

But availability is not capacity. If normal traffic already uses 85% of ten instances, serving it with eight can overload the fleet.

Choose rollout values from:

- Safe requests per instance
- Current utilization
- Zone failure headroom
- Startup/warm-up time
- Load-test results
- Dependency connection limits

## 8. Zero-Downtime Requirements

A rolling controller alone cannot guarantee zero downtime.

Required conditions:

- At least two replicas for meaningful overlap
- Correct readiness check
- New capacity available before old capacity leaves
- Graceful traffic draining
- Compatible old/new contracts and state
- Sufficient node/cluster capacity for surge
- Load balancer removes terminating endpoints promptly
- No single-instance state/session dependency
- Database and dependencies remain available

With one replica and no surge capacity, a rolling update may still interrupt service.

## 9. Readiness and Warm-Up

A process may be alive but not ready because it is:

- Loading models/configuration
- Establishing connection pools
- Warming JIT/runtime
- Filling local cache
- Registering with dependencies

Only send production traffic after required initialization succeeds.

Avoid declaring readiness only when all caches are fully warm if that takes too long. Possible strategy:

1. Start with bounded minimum readiness.
2. Route a controlled amount of traffic.
3. Warm naturally or through safe pre-warm.
4. Observe latency and saturation.

Readiness should reflect ability to serve, not simply process existence.

## 10. Graceful Drain

Safe old-instance removal:

1. Mark instance unready/deregister.
2. Wait for routing propagation.
3. Stop accepting new requests/jobs.
4. Finish or safely abandon in-flight work.
5. Close connections and flush bounded telemetry.
6. Exit before termination deadline.

Handle:

- HTTP keep-alive
- WebSocket/gRPC streams
- Queue leases/acknowledgements
- Scheduled jobs
- Background threads

Force-kill after a short grace period can duplicate work or reset user requests.

## 11. Mixed-Version Compatibility

During rollout, all reachable combinations may occur:

~~~text
old caller -> old provider
old caller -> new provider
new caller -> old provider
new caller -> new provider
~~~

Rules:

- APIs remain backward compatible.
- Events remain readable by old/new consumers.
- Shared cache values include compatible schema/version.
- Session/token formats work across versions.
- Database schema supports both versions.
- Feature flags have safe defaults in both versions.

A release requiring every instance to change atomically is incompatible with rolling deployment.

## 12. Database Migration

Unsafe:

~~~text
rename/drop column -> deploy code that expects new name
~~~

Old instances fail during coexistence.

Use expand-migrate-contract:

1. Add new nullable column/table/index.
2. Deploy code compatible with old and new schema.
3. Backfill in bounded batches.
4. Switch reads/writes using controlled state/flag.
5. Verify and stop old use.
6. Remove old schema in a later release.

Destructive database changes often prevent binary rollback. The release plan must distinguish app rollback from data rollback/forward repair.

## 13. Sessions and Local State

If sessions exist only in instance memory, replacing instances logs users out or loses workflow state.

Prefer:

- Signed stateless session/token when appropriate
- Distributed session store
- Durable workflow state

Sticky sessions can reduce movement but complicate drain and leave old instances serving indefinitely. If used, define maximum session lifetime and forced migration behavior.

## 14. Long-Lived Connections

WebSockets, streaming gRPC, and long polling can keep old versions alive.

Options:

- Server sends reconnect signal before shutdown.
- Client reconnects with backoff and idempotent resume token.
- Set bounded maximum connection duration.
- Drain old fleet for a documented period.
- Maintain protocol compatibility longer than rollout.

Do not wait forever: deployment completion and security patching need a bounded old-version lifetime.

## 15. Jobs and Queue Consumers

For workers:

- New worker starts and proves broker/dependency readiness.
- Old worker stops claiming new messages.
- It completes within lease or releases/renews safely.
- Message handling is idempotent.
- Old/new workers understand message schemas.

Scheduled jobs require singleton/concurrency control if both versions may run the schedule. Deployment overlap must not execute billing or cleanup twice accidentally.

## 16. Rollout Verification

Platform signals:

- Desired/current/ready replicas
- Startup and readiness failures
- Restarts/OOM
- Scheduling/image-pull errors

Application signals:

- Request rate, error, latency, saturation
- Dependency timeout/retry
- Queue age and failures
- Business success/rejection
- Data correctness/reconciliation
- New-version versus old-version comparison

Passing readiness is necessary but insufficient. A release can return HTTP 200 while calculating wrong totals.

## 17. Failure and Rollback

On clear regression:

1. Stop further replacement.
2. Remove new version from new traffic.
3. Restore old desired version/capacity.
4. Verify user and business recovery.
5. Reconcile side effects/data.

Rollback risks:

- New version wrote incompatible state.
- Events were published with incompatible meaning.
- Database migration was destructive.
- External messages/payments cannot be undone.
- Old image/config/secret is unavailable.

Sometimes safest response is roll forward with a fix or disable behavior through a tested feature flag.

## 18. Rolling vs Canary

Rolling controls **how instances are replaced**. Canary controls **how much traffic or which cohort is exposed and how progression is judged**.

A basic rolling update may send normal traffic to each new instance as soon as it is ready, causing exposure to rise with replacement.

A canary may:

- Keep one small new pool at 1% traffic for 30 minutes.
- Compare it against stable.
- Increase to 5%, 25%, 50%, then 100%.

They can be combined: first canary a new version, then perform rolling replacement after approval.

## 19. Autoscaling Interaction

Autoscaling and rollout both change replica counts.

Risks:

- Scale-in removes old/new instances unexpectedly.
- Startup CPU causes HPA overreaction.
- New version uses more CPU, changing desired replicas.
- Surge cannot schedule because cluster is full.
- Traffic drops during deploy, HPA scales down needed headroom.

Mitigations:

- Set enough minimum capacity during rollout.
- Coordinate surge with cluster/node capacity.
- Use startup/readiness behavior that produces valid metrics.
- Compare per-version resource use.
- Stabilize scale-in.
- Keep downstream connection/capacity limits safe.

## 20. Multi-Zone and Multi-Region

Roll within failure domains:

- Preserve capacity in every zone.
- Do not update all instances in one zone simultaneously without reason.
- Account for an unrelated zone failure during deployment.
- Stagger regions/cells and use one as an early exposure stage.
- Keep old/new contracts compatible across longer regional skew.

A global simultaneous rolling release can turn one defect into a global incident.

## 21. Security Patches

Rolling is useful for host, base image, and application security updates.

Security response still requires:

- Known deployed inventory
- Rebuilt/scanned immutable artifact
- Compatibility
- Sufficient rollout speed
- Bounded drain for long connections
- Verified removal of vulnerable digest
- Emergency strategy if normal canary duration is too slow

Risk-based acceleration should preserve a minimum correctness signal and rollback/forward plan.

## 22. Kubernetes Example

~~~yaml
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 3
      maxUnavailable: 1
  minReadySeconds: 30
  progressDeadlineSeconds: 900
~~~

Interpretation:

- Up to three temporary Pods above desired.
- At most one desired Pod unavailable according to rollout status.
- A new Pod must remain ready for 30 seconds before considered available.
- Stalled progress fails after the configured deadline.

Choose values from workload capacity, not copied defaults. Add rollout monitoring and business verification outside this manifest.

## 23. AWS Example

- ECS services can replace tasks under minimum/maximum healthy percentage settings.
- EKS Deployments use Kubernetes rolling strategy.
- EC2 Auto Scaling/CodeDeploy can update instances in batches.
- Elastic Load Balancing health and deregistration delay support traffic drain.

Example:

~~~text
ECS desired tasks: 20
start new tasks -> ALB health -> route
drain old targets -> stop old tasks
CloudWatch/app metrics gate progression
~~~

Exact service behavior differs; the cloud service does not solve schema compatibility or business validation.

## 24. Common Mistakes

- Assuming rolling equals canary
- One replica and no surge
- Readiness only checks process existence
- Killing before load-balancer drain
- Breaking API/event/database changes
- No old/new version metric dimension
- Rollback plan ignores data and side effects
- Surge exceeds cluster IP/CPU/database connections
- HPA scales away rollout headroom
- Sticky/long-lived sessions keep old version indefinitely
- Scheduled jobs run twice
- Global rollout without cell/region staging

## 25. Rolling Deployment Checklist

- Desired, batch, surge, and unavailable values preserve real capacity.
- Cluster/node/subnet/dependency capacity supports surge.
- New instances pass meaningful startup/readiness and warm-up.
- Old instances deregister and drain within a tested deadline.
- Old/new APIs, events, caches, sessions, and schema coexist.
- Database uses expand-migrate-contract.
- Queue workers and schedules handle overlap safely.
- Metrics compare new and stable technical/business outcomes.
- Progress pause, timeout, and rollback/forward triggers are explicit.
- Data/event/external side-effect recovery is documented.
- HPA/cluster autoscaler interaction is tested.
- Zones/regions/cells are staged to control blast radius.

## 26. Popular Interview Questions

1. **What is a rolling deployment?**  
   Expected answer points: gradually replace old instances with new while serving traffic; versions coexist.
2. **What problem does rolling deployment solve?**  
   Expected answer points: avoid all-at-once downtime/full exposure with less duplicate capacity than blue-green.
3. **What are max surge and max unavailable?**  
   Expected answer points: temporary capacity above desired and allowed desired capacity unavailable; choose from load/headroom.
4. **Does rolling deployment guarantee zero downtime?**  
   Expected answer points: no; replicas, surge/capacity, readiness, drain, compatibility, and dependencies are required.
5. **Why must versions be backward compatible?**  
   Expected answer points: old/new callers/providers/events/schema coexist and route unpredictably during rollout.
6. **How do you migrate a database safely?**  
   Expected answer points: expand, compatible deploy, backfill, switch/verify, stop old use, contract later.
7. **How is rolling different from canary?**  
   Expected answer points: instance replacement mechanism versus controlled traffic/cohort exposure and comparative progression.
8. **How do you roll back a rolling deployment?**  
   Expected answer points: halt, route/remove new, roll old artifact back through fleet, verify; data/effects may require forward repair/reconciliation.
9. **How do long-lived connections affect rollout?**  
   Expected answer points: keep old instances/protocols alive; reconnect/resume, max lifetime, bounded drain and compatibility.
10. **How can autoscaling interfere?**  
    Expected answer points: concurrent replica changes, startup metrics, lost headroom, unschedulable surge; coordinate minima/stabilization/capacity.
11. **What metrics gate a rollout?**  
    Expected answer points: readiness/restarts plus errors, tail latency, saturation, dependencies, business outcomes, data correctness by version.
12. **How do rolling workers avoid duplicate jobs?**  
    Expected answer points: stop claiming, lease/ack semantics, idempotency, compatible messages, singleton control for schedules.
