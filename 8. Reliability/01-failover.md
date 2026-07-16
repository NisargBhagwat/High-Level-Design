# Failover

## 1. What Failover Is

Failover is the controlled switch of traffic or responsibility from an unhealthy primary component to a healthy alternate.

```mermaid
flowchart LR
    C["Clients"] --> P["Primary"]
    P -. "failure detected" .-> X["Unavailable"]
    C --> S["Standby / replica"]
```

The alternate can be another process, instance, Availability Zone, database replica, Region, network path, or complete site.

## 2. Problem It Solves

A single instance or primary creates a single point of failure:

```text
primary fails -> service stops until repair
```

Redundancy creates another copy, but redundancy alone is not availability. The system also needs to:

1. Detect that the current target is unusable.
2. Decide which alternate is safe.
3. Redirect work.
4. Prevent the old primary from continuing as a conflicting writer.
5. Recover and validate service.

Failover is that transition process.

## 3. Failover Versus High Availability

- **High availability (HA):** architecture and operations designed to keep service available despite expected failures.
- **Failover:** one mechanism used by HA to move responsibility.

HA also needs redundancy, capacity, health checks, load balancing, data replication, automation, observability, and testing.

## 4. Failover Versus Backup

| Failover | Backup/restore |
|---|---|
| Switches to a ready/current copy | Rebuilds from historical recovery point |
| Optimizes service continuity | Optimizes data recoverability |
| Seconds/minutes common | Minutes/hours/days possible |
| Replica may contain same corruption | Older clean state can survive corruption |

Failover cannot recover a record deleted from every replica. Backup cannot usually meet second-level service continuity.

## 5. Failover Versus Disaster Recovery

Failover is a technical action. Disaster recovery is the complete plan for restoring business service after a major disruption, including people, process, data, infrastructure, communication, testing, and failback.

A DR plan can use failover, restore, or both.

## 6. Failover Scope

Failover can happen at several levels:

- Process/container restart
- Instance replacement
- Load balancer target removal
- Database primary promotion
- Availability Zone evacuation
- Network/provider path switch
- Region/site switch
- Entire dependency graph/business journey switch

The scope must include all dependencies needed by the user journey. Failing over the API while its database, identity provider, or queue remains unavailable does not restore service.

## 7. Active-Active Failover

All healthy targets already serve traffic.

```mermaid
flowchart LR
    LB["Load balancer"] --> A["Active instance A"]
    LB --> B["Active instance B"]
    LB --> C["Active instance C"]
```

When A fails, it is removed and B/C continue. This is often traffic rebalancing rather than a visible standby promotion.

Benefits:

- Capacity is already running and exercised.
- Faster recovery.

Costs:

- Remaining targets need enough headroom.
- State/write conflicts are harder across active sites.

## 8. Active-Passive Failover

One primary serves while an alternate waits.

```mermaid
flowchart LR
    C["Clients"] --> P["Active primary"]
    P -->|"replication"| S["Passive standby"]
```

On failure, the standby is promoted and routing changes.

Benefits:

- Simpler single-writer model.

Costs:

- Promotion and scaling add recovery time.
- Standby can drift or be untested.
- Unused capacity costs money or may be undersized.

## 9. Automatic Versus Manual Failover

### Automatic

Software detects and switches without human approval.

Good for:

- Clear local failures
- Fast RTO
- Well-tested deterministic promotion

Risk:

- False positive can create unnecessary outage or split brain.

### Manual/controlled

Operator confirms impact and starts workflow.

Good for:

- Ambiguous regional/data-corruption incidents
- Irreversible or risky promotion
- Regulatory/business coordination

Risk:

- Human decision and access delay increases RTO.

Many systems automate component/AZ failover and require controlled approval for Region failover.

## 10. Failure Detection

Signals can include:

- Health-check failures
- Heartbeat/lease expiry
- Error/timeout rate
- Replication status
- Dependency reachability
- Synthetic user-journey checks
- Infrastructure/service events
- Business metrics

No detector is perfect. It must distinguish a failed server from a broken observer/network path.

## 11. Health Check Design

### Liveness

Is the process alive enough to be restarted only when truly stuck?

### Readiness

Can it serve new traffic now, including critical local dependencies?

### Deep/synthetic check

Can a representative user workflow complete?

Do not make every target's readiness depend synchronously on every optional shared dependency. One optional outage can remove the entire healthy fleet.

## 12. Thresholds and Hysteresis

One failed probe should rarely trigger a major failover.

Use:

- Consecutive failure threshold
- Evaluation window/error percentage
- Multiple independent observers
- Success threshold before declaring recovery
- Cooldown/hysteresis to avoid oscillation

Trade-off:

- Aggressive detection reduces outage time but increases false positives.
- Conservative detection avoids flapping but increases RTO.

## 13. Gray Failure

A gray failure is partial or observer-dependent:

- Some clients fail, others succeed.
- Reads work, writes time out.
- One AZ-to-AZ path is broken.
- Service is slow rather than completely down.
- Health endpoint is green while business requests fail.

Use client-side metrics, per-zone/per-operation telemetry, synthetic workflows, and quorum/independent observations. Binary host health alone is insufficient.

## 14. Failover Decision

The decision should answer:

- Is impact real and within failover scope?
- Is the alternate healthier?
- Is replication caught up enough for RPO?
- Can alternate handle peak/failover capacity?
- Are all dependencies/configuration/secrets present?
- Will promotion create split brain?
- Can the operation be reversed safely?

Failing over to an unready destination turns one incident into two.

## 15. Data Plane Versus Control Plane

- **Data plane:** serves normal workload requests.
- **Control plane:** creates/modifies resources/configuration.

Reliable designs keep enough standby capacity/configuration ready so recovery does not depend heavily on creating many new resources while an incident is already affecting control planes or quotas.

AWS Well-Architected guidance emphasizes data-plane recovery and static stability where practical.

## 16. Static Stability

A statically stable system keeps working after a failure without first needing to launch new capacity or make risky control-plane changes.

Example with three AZs:

- Each AZ normally runs below its tested limit.
- Losing one AZ leaves two AZs with enough existing capacity.

Autoscaling can replenish later, but immediate survival does not depend on it.

## 17. Capacity During Failover

If three equal zones each run at 90%, losing one leaves demand that remaining zones cannot absorb.

For `N` equal failure domains tolerating one loss, rough normal utilization must leave capacity for `N-1` domains:

```text
required total capacity >= peak load * N / (N - 1)
```

This is a starting model. Add uneven traffic, deployment headroom, recovery work, retries, and downstream limits.

## 18. Database Failover

Typical steps:

```mermaid
sequenceDiagram
    participant M as Monitor/coordinator
    participant P as Old primary
    participant S as Replica
    participant C as Clients
    M->>M: Confirm primary failure + replica eligibility
    M->>P: Fence/expire old writer
    M->>S: Promote to primary
    S->>S: Recover/apply durable logs
    M->>C: Update endpoint/routing
    C->>S: Reconnect and resume
```

Promotion without fencing can create two writers.

## 19. Fencing and Split Brain

Split brain occurs when two nodes/sites believe they are primary and accept conflicting writes.

Fencing methods:

- Quorum/consensus leadership
- Lease with monotonic fencing token
- Storage/network isolation of old primary
- Conditional writes using epoch/generation
- Disable old credentials/endpoint

A timeout only proves communication failed, not that the old primary stopped.

## 20. Replication Lag and Data Loss

With asynchronous replication:

```text
primary accepts write W
primary fails before W reaches standby
standby promoted -> W is absent
```

The data loss is part of actual RPO. Before planned failover, stop writes and wait for catch-up. During unplanned failover, choose between longer recovery and possible loss based on business policy.

## 21. Client Routing

Traffic can switch through:

- Load balancer target health
- Service discovery
- Virtual IP
- Proxy/database endpoint
- DNS failover/latency routing
- Anycast/global accelerator
- Client-side endpoint list

Each has propagation, caching, connection, and health semantics.

## 22. DNS Failover

DNS changes are not instantaneous:

- Resolver/client caches honor TTL imperfectly.
- Existing connections stay open.
- Negative caching can occur.
- Health-check control plane may have delay.

Use reasonable TTL before incident, ensure both destinations have certificates/configuration, and make clients reconnect. Do not assume setting TTL to zero gives immediate global switch.

## 23. Connection Draining

During planned switch:

1. Mark old target unready for new work.
2. Stop new connections/requests.
3. Drain in-flight work within deadline.
4. Persist/checkpoint state.
5. Terminate or fence.

For unplanned failure, clients need timeouts, idempotency, and bounded retry because completion may be unknown.

## 24. Retry During Failover

Retries can help clients reconnect to new targets, but can also overload the recovering destination.

Use:

- End-to-end deadline
- Bounded attempts
- Exponential backoff and jitter
- Idempotency keys
- Retry at one layer
- Circuit breaker/load shedding
- Priority for recovery-critical traffic

Account for retry traffic in failover capacity.

## 25. Stateful Sessions

Failover breaks in-memory sessions stored on one instance.

Options:

- Stateless signed session with minimal non-sensitive claims
- Shared/distributed session store across failure domains
- Session replication
- Re-authentication/recovery on loss
- Sticky sessions only as optimization, not sole correctness

Session store itself needs failover and capacity.

## 26. Queues and In-Flight Work

Consumer failover can cause:

- Redelivery after acknowledgement loss
- Lease/visibility timeout overlap
- Partition reassignment
- Duplicate side effects

Use idempotent operations/inbox, fencing for exclusive ownership, and checkpoint only after durable effects.

## 27. Partial Failover

Failing one component independently can create unsupported combinations:

- API in Region B writes database in Region A over high latency.
- Order service fails over but payment dependency does not.
- Event producer and consumer use different regional streams.

Define failover unit from dependency graph/business journey. Component-level failover is useful only when cross-site dependencies remain supported and tested.

## 28. Failback

Failback returns service to the original/repaired primary.

It is a separate risky migration:

1. Rebuild/reconcile old site from current authority.
2. Validate data/config/capacity.
3. Catch up replication.
4. Schedule/approve traffic switch.
5. Fence old active writer where required.
6. Monitor and retain rollback path.

Do not automatically fail back the moment health returns; flapping can cause repeated outages.

## 29. Planned Switchover

A planned failover/switchover for maintenance can:

- Quiesce writes
- Wait for zero lag
- Drain connections
- Verify destination
- Switch with minimal/no data loss

Regular switchovers exercise the same path used in emergencies and expose configuration drift.

## 30. Automation and Runbooks

Automate deterministic steps:

- Gather health/replication/capacity evidence
- Fence old primary
- Promote destination
- Update routing
- Scale/validate
- Notify and record timeline

Keep human decision points explicit for ambiguous/destructive operations. Automation should be idempotent and resumable after partial execution.

## 31. Observability

Monitor:

- Health by target/AZ/Region and operation
- Error/timeout/saturation rate
- Replication lag and replica eligibility
- Failover state/epoch
- Routing propagation and connection counts
- Destination capacity
- Data divergence/reconciliation
- Time for detect, decide, promote, route, validate
- Customer/business impact
- Failover/failback audit events

## 32. Testing

Test:

- Instance/process kill
- Target/AZ isolation
- Primary database failure
- Network partition and gray latency
- Replica lag
- Capacity after losing a failure domain
- DNS/endpoint switch
- Duplicate requests/in-flight writes
- Control-plane unavailability assumptions
- Failback

Use game days and controlled fault injection. A diagram is not evidence of failover readiness.

## 33. AWS Examples

- Elastic Load Balancing removes unhealthy targets.
- Auto Scaling replaces unhealthy compute.
- Amazon RDS/Aurora Multi-AZ can promote a standby according to service behavior.
- Route 53/Global Accelerator/CloudFront can participate in global routing.
- ECS/EKS distribute tasks across AZs.
- AWS Elastic Disaster Recovery and service backups support recovery workflows.

The architecture still owns end-to-end health, capacity, data consistency, and user-journey recovery.

## 34. Failure Scenarios

### Health checker is partitioned, primary is healthy

False failover can cause split brain. Require quorum/independent evidence and fence before promotion.

### Standby is behind

Promotion loses acknowledged writes. Compare lag to RPO and decide wait/restore/reconcile.

### Standby starts but cannot handle load

Static capacity/quota testing was missing. Shed/degrade traffic and provision ready headroom.

### Routing switches but clients still use old endpoint

DNS/connection caching. Use low-enough preconfigured TTL, endpoint indirection, connection deadlines, and old-site fencing/redirect where safe.

### Primary recovers and accepts writes

Missing fencing. Enforce epoch/lease at storage and isolate old node.

### Failback corrupts newer data

Old primary was treated as authority. Rebuild it from current active state and validate before switch.

## 35. Advantages

- Reduces downtime after component/site failure
- Automates use of redundant capacity
- Supports maintenance and deployments
- Can meet low RTO
- Limits user impact when scope and capacity are correct

## 36. Limitations and New Problems

- False positives and flapping
- Split brain and data divergence
- Replication lag/data loss
- Standby cost and configuration drift
- Routing/connection propagation delay
- Retry surge and destination overload
- Failback complexity
- End-to-end dependency coordination

## 37. Common Misconceptions

### "A replica means failover is solved"

No. Detection, promotion, fencing, routing, capacity, clients, and validation remain.

### "Failover means zero data loss"

Not with asynchronous replication; actual RPO depends on durable replicated progress.

### "DNS failover is instant"

Resolvers and clients cache; existing connections persist.

### "Automatic failover is always better"

Only when failure detection and promotion are safe enough; regional/data incidents can need controlled decisions.

### "Failback is just reverse failover"

It requires rebuilding/reconciling the old site from the new authority and is its own risky event.

## 38. Design Checklist

- What exact failure and failover scope?
- Active-active or active-passive?
- Automatic or controlled decision, and why?
- Health signals, observers, thresholds, and gray failures?
- Is alternate healthy, caught up, configured, and load-tested?
- Existing capacity after failure without control-plane scaling?
- Synchronous/asynchronous replication and possible loss?
- Leader election, lease, epoch, and fencing?
- Routing mechanism and propagation/connection behavior?
- Client timeout, idempotency, retry, and overload protection?
- Stateful sessions/in-flight jobs/queues behavior?
- Dependency graph and supported partial failover combinations?
- Runbook automation, permissions, and audit?
- Failback/reconciliation plan?
- Game-day evidence for actual RTO/RPO?

## 39. Official References

- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [AWS multi-Region operational readiness](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-multi-region-fundamentals/fundamental-4.html)

## 40. Interview Summary

Failover moves traffic or write authority from an unhealthy primary to a healthy alternate. Redundancy alone is insufficient: detect failures without false promotion, verify destination capacity and replication, fence the old writer, promote/recover, update routing, make clients reconnect safely, and validate the user journey. Active-active usually rebalances existing traffic; active-passive promotes a standby. Asynchronous lag can lose data, DNS is not instant, retries can overload recovery, and failback is a separate reconciliation event. Test failover and failback under realistic capacity and network-partition conditions.

## 41. Popular Interview Questions

### 1. What is failover?

Expected answer points:

- Transfer traffic/responsibility/write authority to healthy alternate after failure.
- Includes detection, promotion, routing, fencing, validation.

### 2. Failover versus backup?

Expected answer points:

- Failover uses current standby for continuity.
- Backup restores historical clean state after loss/corruption.

### 3. Automatic versus manual failover?

Expected answer points:

- Automatic meets low RTO for unambiguous tested failures.
- Controlled avoids false/destructive regional or data failover; adds decision time.

### 4. What is split brain?

Expected answer points:

- Two primaries accept conflicting writes after partition/false promotion.
- Prevent with quorum/lease plus fencing epoch/token/isolation.

### 5. Why can failover lose data?

Expected answer points:

- Async replica may not contain latest acknowledged writes.
- Measure lag/RPO, reconcile or wait when possible.

### 6. Why is DNS failover not immediate?

Expected answer points:

- Resolver/client caching, TTL behavior, existing connections, propagation.
- Preconfigure TTL/endpoints and force safe reconnection/fencing.

### 7. What is static stability?

Expected answer points:

- Survive failure with already provisioned capacity/config, without first using impaired control plane.
- Remaining zones handle peak plus retries/recovery.

### 8. How do you design database failover?

Expected answer points:

- Detect/quorum, verify replica, fence old primary, promote/recover, route/reconnect.
- Idempotency, lag/RPO, capacity, failback.

### 9. What should a failover test include?

Expected answer points:

- Failure/partition/lag/capacity/routing/in-flight requests and duplicates.
- Measure detect-to-validated-service time, data loss, and failback.

### 10. Why can component-level failover fail end to end?

Expected answer points:

- Dependencies remain in failed/remote location or unsupported combination.
- Define failover unit from business-journey dependency graph.

