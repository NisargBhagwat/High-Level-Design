# Reliability for High-Level System Design

Reliability is the ability of a system to perform its intended function correctly for the required period, including when components fail, dependencies slow down, traffic spikes, operators make mistakes, or disasters occur.

Reliability is broader than keeping servers running. A response that is available but incorrect, duplicated, too late, or unrecoverable is not reliable.

This module is cloud-neutral. AWS services are used only as concrete examples.

## 1. Learning Path

### Stage 1: Recovery Foundations

1. [Failover](./01-failover.md)
2. [Backup and Restore](./02-backup-and-restore.md)
3. [Disaster Recovery](./03-disaster-recovery.md)
4. [RTO and RPO](./04-rto-and-rpo.md)

Learn the difference between continuing on a replacement and recovering historical data, then connect both to measurable business recovery objectives.

### Stage 2: Failure-Domain Topologies

5. [Multi-AZ Design](./05-multi-az-design.md)
6. [Multi-Region Design](./06-multi-region-design.md)
7. [Active-Active Architecture](./07-active-active.md)
8. [Active-Passive Architecture](./08-active-passive.md)

Learn where copies run, which copies serve traffic, which site owns writes, and what happens during a partition or site loss.

### Stage 3: Runtime Dependency Protection

9. [Circuit Breaker](./09-circuit-breaker.md)
10. [Timeouts and Deadlines](./10-timeout.md)
11. [Retry With Exponential Backoff and Jitter](./11-retry-exponential-backoff-jitter.md)
12. [Bulkhead Pattern](./12-bulkhead-pattern.md)

Learn to bound waiting, avoid duplicate/retry storms, stop sending to unhealthy dependencies, and isolate finite resources.

### Stage 4: Overload and Reduced-Service Behavior

13. [Graceful Degradation](./13-graceful-degradation.md)
14. [Rate Limiting](./14-rate-limiting.md)
15. [Load Shedding](./15-load-shedding.md)

Learn how to preserve the core journey, enforce fair planned limits, and reject work that cannot complete safely.

## 2. Reliability Mental Model

Use five actions for every failure:

1. **Prevent:** reduce avoidable faults through validation, testing, safe deployments, and capacity planning.
2. **Detect:** identify failure quickly using user-journey and dependency signals.
3. **Contain:** prevent spread with isolation, bulkheads, bounded queues, and cells.
4. **Recover:** fail over, restore, reconcile, or degrade within objectives.
5. **Learn:** improve design, runbooks, tests, and objectives after incidents.

```mermaid
flowchart LR
    P["Prevent"] --> D["Detect"]
    D --> C["Contain"]
    C --> R["Recover"]
    R --> L["Learn"]
    L --> P
```

No individual component provides reliability. It emerges from the full request, data, operational, and recovery paths.

## 3. Core Reliability Terms

| Term | Meaning | Typical measure |
|---|---|---|
| Availability | Fraction of intended time/requests service is usable | Success rate, uptime, SLO |
| Reliability | Correct service over time under expected conditions/failures | Journey success, correctness, durability |
| Durability | Probability acknowledged data remains recoverable | Data loss events, durability target |
| Fault tolerance | Ability to continue despite a defined component failure | Survives instance/AZ/Region loss |
| Resilience | Ability to absorb, adapt, and recover from disruption | Degradation and recovery behavior |
| RTO | Maximum targeted time to restore a business capability | Minutes/hours |
| RPO | Maximum targeted data-loss window measured backward in time | Seconds/minutes/hours |
| MTTD | Mean time to detect a failure | Time |
| MTTR | Mean time to restore/repair | Time |
| Error budget | Allowed unreliability under an SLO | `1 - SLO` over a period |

Define exactly what a successful request/journey means. A `200` with stale/wrong state can make an infrastructure metric look healthy while the business is failing.

## 4. Failure Domains

Ask what can fail together:

- Process/thread
- Host/virtual machine
- Rack/power/network domain
- Availability Zone/data center
- Region
- Cloud/provider/control plane
- Database shard/partition/cell
- Tenant or deployment version
- Third-party provider
- Human/operator/security boundary

Architecture should match the required failure scope. Multi-AZ does not protect against every regional or shared dependency failure; Multi-Region does not protect against globally deployed corrupt code.

## 5. Evolution From One Server

### Level 0: Single instance

```mermaid
flowchart LR
    U["Users"] --> A["Application + local state"]
```

Benefits:

- Simple and inexpensive
- Easy consistency and debugging

Problems:

- One process/host failure causes outage
- Deployment and maintenance cause downtime
- Capacity is limited
- Local data may be unrecoverable

### Level 1: Health checks and replacement

Add process supervision, monitored health, durable external storage, and reproducible deployment.

Solved:

- Process/host replacement becomes possible.

New problems:

- Detection and restart take time.
- One AZ/storage authority may remain.
- Recovery from corruption/deletion is not solved.

### Level 2: Multi-instance, Multi-AZ service

```mermaid
flowchart TB
    U["Users"] --> L["Load balancer"]
    L --> A["AZ A stateless instances"]
    L --> B["AZ B stateless instances"]
    A --> D["Multi-AZ data tier"]
    B --> D
```

Solved:

- Instance/AZ traffic can continue without provisioning during failure.

New problems:

- State/session coordination
- Capacity after AZ loss
- Database leader/failover and replication semantics
- Cross-AZ dependencies and cost

### Level 3: Runtime containment

Add per-call deadlines, circuit breakers, isolated resource pools, idempotent bounded retries, and bounded queues.

Solved:

- One slow dependency is less likely to collapse the whole service.

New problems:

- Thresholds, fallback correctness, retry policy, and operational tuning

### Level 4: Overload behavior

Add rate limits, priority, graceful degradation, and load shedding.

Solved:

- The system preserves useful critical work during traffic/capacity stress.

New problems:

- Explicit business decisions about fairness and which work fails

### Level 5: Recovery from data and regional disasters

Add protected backups, tested restore, DR runbooks/automation, and optionally a second Region.

Solved:

- Recovery from corruption, deletion, ransomware, or regional loss.

New problems:

- Replication lag, data authority, global routing, standby drift, conflicts, cost, and failback

Use the simplest level that satisfies the requirements. Complexity without tested need can reduce reliability.

## 6. Pattern Selection Matrix

| Problem | Primary pattern | Important companion |
|---|---|---|
| One instance/host fails | Failover + multiple instances | Health checks, capacity |
| One AZ fails | Multi-AZ | Static capacity, zonal independence |
| Region is unavailable | Multi-Region DR | RTO/RPO, routing, data replication |
| Accidental deletion/corruption | Backup + point-in-time restore | Isolation, immutability, restore testing |
| Dependency hangs | Timeout/deadline | Cancellation, bulkhead |
| Dependency repeatedly fails | Circuit breaker | Timeout, fallback |
| Brief transient fault | Bounded retry | Idempotency, backoff/jitter |
| One dependency/tenant consumes resources | Bulkhead | Concurrency limit, bounded queue |
| Optional feature fails | Graceful degradation | Circuit breaker, cache/fallback |
| Tenant/attacker exceeds fair quota | Rate limiting | Identity, atomic counters |
| Total system is saturated | Load shedding | Priority, deadlines, degradation |

The patterns overlap but are not interchangeable.

## 7. Failover, Backup, and DR

### Failover

Moves service/authority to a replacement so operation can continue.

### Backup and restore

Recovers a historical copy after loss/corruption. It normally has a larger RTO than a ready replica.

### Disaster recovery

The complete organizational and technical plan to restore business capability after a large disruption. It includes application, data, network, identity, people, runbooks, communication, and failback.

```text
replica/standby -> availability and low RTO
backup/history  -> recoverability and clean historical point
DR program      -> end-to-end business recovery
```

A reliable design normally needs all applicable layers.

## 8. RTO/RPO Decision Framework

Start from business impact, not an architecture label.

1. Define the business journey and failure scope.
2. Estimate maximum tolerable downtime and data loss.
3. Assign RTO/RPO tiers per capability/data set.
4. Map the complete dependency/recovery chain.
5. Choose backup/restore, pilot light, warm standby, hot standby, or active-active.
6. Measure actual detection, decision, provisioning, data replay, routing, and verification time.
7. Test at realistic data size and load.

Typical strategy direction:

| Strategy | Relative cost | Typical RTO direction | Typical RPO direction |
|---|---:|---|---|
| Backup/restore | Lowest | Hours or more | Backup/PITR dependent |
| Pilot light | Low-medium | Tens of minutes to hours | Replication dependent |
| Warm standby | Medium-high | Minutes | Seconds/minutes, design dependent |
| Hot standby | High | Short minutes/seconds | Replication dependent |
| Active-active | Highest complexity | Potentially shortest traffic recovery | Data model/consistency dependent |

These are not guarantees. Only tested measurements count.

## 9. Multi-AZ vs Multi-Region

| Dimension | Multi-AZ | Multi-Region |
|---|---|---|
| Failure target | Data center/AZ | Regional disaster, geography/residency |
| Network latency | Usually low | WAN latency |
| Data consistency | Synchronous often practical | Async lag or expensive quorum |
| Routing | Regional load balancer | Global routing/DNS/anycast |
| Cost/operations | Moderate | High |
| Recommended starting point | Most production workloads | Explicit business/regulatory need |

Build a strong Multi-AZ system before adding Multi-Region unless the requirement directly demands otherwise. Each Region in a Multi-Region design should usually be internally Multi-AZ.

## 10. Active-Active vs Active-Passive

| Dimension | Active-active | Active-passive |
|---|---|---|
| Normal traffic | Multiple sites serve | One authority serves protected workload |
| Utilization | Higher | Standby may be underused |
| Failover delay | Often lower for compute | Promotion/routing required |
| Data complexity | High for shared multi-writer state | Clearer single-writer model |
| Drift | Sites exercised continuously | Passive can drift/cool |
| Split-brain risk | Present with multi-writer/ownership | Present during unsafe promotion |
| Best fit | Stateless, partitioned ownership, mergeable state | Strong single-writer invariants, simpler DR |

Always say what is active: compute, reads, writes, or the whole dependency chain.

## 11. Safe Dependency Call Sequence

```mermaid
flowchart TD
    A["Request with deadline"] --> B{"Enough remaining budget?"}
    B -->|"no"| X["Reject/degrade"]
    B -->|"yes"| C{"Bulkhead capacity?"}
    C -->|"no"| X
    C -->|"yes"| D{"Circuit permits call?"}
    D -->|"no"| F["Fallback/fast error"]
    D -->|"yes"| E["Call with timeout/cancellation"]
    E --> G{"Result"}
    G -->|"success"| S["Return"]
    G -->|"permanent"| P["Return clear error"]
    G -->|"transient + idempotent + budget"| R["Backoff with jitter"]
    R --> A
```

Important rules:

- A timeout bounds an attempt; a deadline bounds the complete request.
- The bulkhead bounds current resource use.
- The breaker avoids calls to a known-unhealthy dependency.
- Retry handles selected transient faults, with the same operation identity.
- Fallback must preserve correctness.

## 12. Overload Control Order

A useful layered approach:

1. Reject invalid/unauthorized/oversized work cheaply.
2. Enforce planned tenant/security/product rate limits.
3. Bound concurrency and queues by dependency/priority.
4. Stop optional/background work and degrade expensive features.
5. Shed requests that cannot meet deadlines/capacity.
6. Scale when additional capacity can help.
7. Recover gradually so queued retries do not create another spike.

Autoscaling is not the first or only overload control because it is delayed and downstream capacity may be fixed.

## 13. End-to-End Example: Reliable Checkout

```mermaid
flowchart TB
    U["Client"] --> E["Edge/WAF"]
    E --> G["Multi-AZ API gateway/load balancer"]
    G --> O["Stateless order service"]
    O --> I["Inventory service"]
    O --> P["Payment service"]
    O --> Q["Durable event queue"]
    O -. "optional" .-> R["Recommendation service"]
    I --> ID["Inventory database"]
    P --> PD["Payment operation store"]
    ID --> B["PITR + immutable backups"]
    PD --> B
```

### Normal path

- Edge enforces abuse/size policy.
- Gateway applies tenant/API rate limit.
- Order service uses a request deadline.
- Inventory/payment calls have separate bulkheads, timeouts, and breakers.
- Create-order/payment uses stable idempotency keys.
- Events are durably published using an outbox or equivalent.

### Recommendation failure

- Breaker opens after classified slow/fail calls.
- Recommendation is omitted; checkout remains correct.

### Payment timeout

- Outcome is `unknown`, not immediately failed.
- Retry/status lookup reuses the same idempotency key.
- Order remains pending until reconciled.

### AZ failure

- Load balancer routes to pre-provisioned surviving AZs.
- Stateless service and Multi-AZ data paths continue.
- Survivors have enough critical capacity; optional work is reduced if needed.

### Regional disaster

- DR strategy activates a tested alternate Region according to RTO/RPO.
- Old writer is fenced before promotion.
- Routing moves after destination data/dependencies/capacity are validated.
- Failback occurs only after data authority is reconciled.

### Data corruption

- Failover is insufficient because replicas may contain the same corruption.
- Stop bad writes, identify a clean point, restore non-destructively, replay/reconcile, validate, then cut over.

## 14. Reliability Interview Approach

Use this order in an HLD interview:

1. **Define critical journeys:** what must remain correct and available?
2. **Set objectives:** availability/latency/durability plus RTO/RPO by journey.
3. **Estimate load/capacity:** normal, peak, burst, and failure-mode traffic.
4. **Map dependencies/state:** identify authorities and shared failure points.
5. **Name failure domains:** instance, AZ, Region, dependency, tenant, deployment, data corruption.
6. **Prevent/contain runtime failure:** stateless scale, timeouts, bulkheads, breakers, idempotent bounded retries.
7. **Design overload behavior:** quotas, priority, degradation, shedding, bounded queues.
8. **Design data recovery:** replication/failover plus isolated backup/restore.
9. **Explain partition behavior:** who can write, fencing, lag, conflict, unknown operations.
10. **Operate it:** health, observability, runbooks, testing, deployment safety, failback.

For every component, answer:

> What problem does it solve, what new failure does it create, and how is that failure detected and recovered?

## 15. Production and Interview Checklist

### Requirements

- Critical user journeys and business invariants
- Availability and latency SLOs
- RTO/RPO and disaster scope
- Peak/failure traffic and growth
- Compliance, residency, security, and cost constraints

### Architecture

- Failure domains and shared dependencies
- Stateless/stateful boundaries
- Health-check and failover authority
- Replication acknowledgment and consistency
- Surviving-site capacity
- Write ownership, quorum, and fencing

### Request reliability

- End-to-end deadline and per-hop timeouts
- Cancellation propagation
- Bulkhead/concurrency and bounded queues
- Circuit-breaker scope and fallback
- Retry classification, jitter, budget, idempotency
- Unknown-outcome reconciliation

### Overload

- Rate-limit identity and algorithm
- Priority/fairness and cost units
- Degraded modes and correctness boundaries
- Load-shedding trigger and early admission
- Client `429`/`503`/retry behavior

### Recovery

- Backup scope, isolation, immutability, encryption keys
- Point-in-time restore and clean-point selection
- DR runbook/automation and dependencies
- Failover and failback procedure
- In-flight operation/event reconciliation

### Operations

- User-journey and dependency metrics
- Capacity/lag/queue/pool/breaker/degradation signals
- Safe staged deployments and schema compatibility
- Game days, restore tests, failover exercises
- Actual measured RTO/RPO and lessons learned

## 16. Official AWS References

These references provide concrete AWS guidance while the module remains cloud-neutral:

- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS Disaster Recovery Strategy Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-disaster-recovery/defining.html)
- [Static Stability Using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)
- [Timeouts, Retries, and Backoff With Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Using Load Shedding to Avoid Overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- [AWS Backup Restore Testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html)

## 17. Popular Interview Questions

### 1. What is the difference between availability, reliability, and durability?

Expected answer points:

- Availability is usable service proportion; reliability includes correct service over time.
- Durability concerns acknowledged data remaining recoverable.

### 2. Failover vs backup?

Expected answer points:

- Failover continues service on replacement; backup restores historical data.
- Replicas spread corruption, so both may be needed.

### 3. What are RTO and RPO?

Expected answer points:

- RTO is targeted recovery duration; RPO is tolerated data-loss time window.
- Define per business journey and validate with exercises.

### 4. How do you design DR for a high-traffic application?

Expected answer points:

- Business tiers/objectives, failure scope, dependency/recovery unit.
- Choose strategy, replication/backups, capacity/routing/fencing/runbooks/tests/failback.

### 5. Multi-AZ vs Multi-Region?

Expected answer points:

- AZ failure within a Region versus regional/geographic protection.
- Multi-Region adds WAN consistency, routing, cost, and operational complexity.

### 6. Active-active vs active-passive?

Expected answer points:

- Concurrent production sites versus one authority and standby.
- Compare RTO/utilization with data conflict/promotion/drift complexity.

### 7. Why are timeout, retry, and circuit breaker all needed?

Expected answer points:

- Bound one attempt, recover selected transient fault, stop calls to known-bad dependency.
- Coordinate with one deadline, idempotency, backoff/jitter, and budget.

### 8. What is the bulkhead pattern?

Expected answer points:

- Isolate finite pools by dependency/tenant/priority to contain blast radius.
- Bound queues/concurrency and respect backend capacity.

### 9. How do you prevent retry storms?

Expected answer points:

- Selective capped retries, exponential backoff/jitter, one retry layer.
- Deadlines, retry budget, breaker, rate/load controls.

### 10. How do you handle an ambiguous payment timeout?

Expected answer points:

- Do not treat timeout as rollback or create a new operation.
- Reuse stable idempotency key and query/reconcile durable status.

### 11. Rate limiting vs load shedding?

Expected answer points:

- Planned per-identity/time policy versus adaptive saturation admission.
- Combine both; request within quota can still be shed.

### 12. What is graceful degradation?

Expected answer points:

- Preserve correct core journey by omitting/simplifying/staling/delaying optional work.
- Define correctness, stale limits, visibility, and recovery.

### 13. How do you prevent split brain during failover?

Expected answer points:

- Quorum/consensus ownership and storage-enforced fencing term/token.
- Routing alone cannot revoke stale writers.

### 14. Why does replication not replace backup?

Expected answer points:

- Deletion, application corruption, or ransomware replicates.
- Need isolated immutable history and tested point-in-time restoration.

### 15. How do you prove a system is reliable?

Expected answer points:

- SLO/user-journey metrics, actual RTO/RPO, capacity/load evidence.
- Failure injection, restore/failover/failback exercises, and incident learning.
