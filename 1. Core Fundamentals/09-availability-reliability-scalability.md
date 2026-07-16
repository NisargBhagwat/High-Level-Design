# Availability, Reliability, and Scalability

## 1. Why These Terms Must Be Separated

Availability, reliability, and scalability are related qualities, but they answer different questions:

- **Availability:** Can the system serve an acceptable response now?
- **Reliability:** Does the system continue to behave correctly over time?
- **Scalability:** Can the system handle growth without unacceptable degradation or redesign?

A system can be available but unreliable, reliable at small scale but not scalable, or scalable but unavailable because of a shared failure point.

## 2. Availability

Availability is the proportion of time or requests for which a service is usable according to a defined standard.

A time-based approximation is:

```text
Availability = Uptime / (Uptime + Downtime)
```

Availability must define what "usable" means. A server returning `200 OK` with incorrect data is not meaningfully available for the business operation.

## 3. Availability Percentages

Approximate maximum downtime over a 365-day year:

| Availability | Common name | Approximate downtime/year |
|---:|---|---:|
| 99% | two nines | 3 days 15 hours 36 minutes |
| 99.9% | three nines | 8 hours 46 minutes |
| 99.95% | | 4 hours 23 minutes |
| 99.99% | four nines | 52 minutes 34 seconds |
| 99.999% | five nines | 5 minutes 15 seconds |

These numbers are useful for intuition, but production SLOs may be request-based rather than time-based and may exclude explicitly defined cases.

Each additional nine becomes much more expensive. It requires shorter detection and recovery, fewer shared failure points, stronger testing, and more redundancy.

## 4. MTBF and MTTR

Two useful availability concepts are:

- **Mean Time Between Failures (MTBF):** average operating time between failures.
- **Mean Time To Repair/Recover (MTTR):** average time to restore acceptable service.

An approximation is:

```text
Availability = MTBF / (MTBF + MTTR)
```

Availability can improve by reducing failure frequency or by recovering faster. In complex systems, assuming failures will occur and reducing MTTR is often more practical than trying to prevent every failure.

## 5. Reliability

Reliability is the probability that a system performs its intended function correctly for a specified period and under specified conditions.

Reliability concerns include:

- Correct results
- No lost or duplicated business actions beyond the contract
- Data integrity
- Predictable behavior under faults
- Successful completion over time
- Recovery without corruption

Example: An API may respond to every payment request, giving high availability, but occasionally charge users twice. It is available but not reliable.

Conversely, a batch system may be temporarily offline for maintenance yet process every accepted job exactly according to its contract. It may be reliable but less available.

## 6. Durability Is Related but Different

**Durability** is the probability that accepted data remains intact over time.

A storage system can be:

- Available but not durable: reads work, but acknowledged data can be lost.
- Durable but temporarily unavailable: data is safe but cannot currently be accessed.
- Both highly available and durable: usually through redundancy, recovery, and careful consistency design.

Backups primarily protect durability and recovery from corruption or deletion. Failover primarily protects availability. Both are needed.

## 7. Scalability

Scalability is the ability to handle growth by adding or improving resources while maintaining acceptable performance, correctness, and cost.

Growth can occur in different dimensions:

- More requests per second
- More concurrent users or connections
- More stored data
- Higher write rate
- More regions
- More tenants
- More background jobs
- More complex queries
- Larger payloads

A design that scales reads may not scale writes. A design that scales traffic may not scale operationally across hundreds of services.

## 8. Types of Scalability

### Vertical scalability

Increase CPU, memory, storage, or network capability of a machine.

### Horizontal scalability

Add more machines or instances and distribute work.

### Data scalability

Partition, index, archive, or distribute growing data while preserving acceptable query behavior.

### Geographic scalability

Serve users from multiple locations while addressing latency, replication, sovereignty, and consistency.

### Organizational scalability

Allow more teams to build and operate the system without every change requiring coordination across the entire organization.

## 9. The Single-Server Starting Point

```text
Users -> One application and database server
```

Advantages:

- Simple deployment and debugging
- Low cost
- No distributed coordination
- Strong local consistency is straightforward

Problems as importance and load grow:

- One machine has finite capacity.
- One failure causes an outage.
- Maintenance requires downtime.
- Data loss risk is concentrated.
- All components compete for resources.

## 10. Improving Availability with Redundancy

```mermaid
flowchart LR
    U["Users"] --> LB["Redundant entry/load balancing"]
    LB --> A1["App instance 1"]
    LB --> A2["App instance 2"]
    A1 --> DBP[("Database primary")]
    A2 --> DBP
    DBP --> DBR[("Database replica")]
```

Redundancy removes individual component failures from the user path, but only when:

- Replicas are in independent failure domains.
- Failures are detected correctly.
- Traffic can move to healthy capacity.
- State is replicated or externally stored.
- Recovery has been tested.

Two instances in the same failed power domain do not provide meaningful protection from that domain.

## 11. Failure Domains

A failure domain is a set of components likely to fail together.

Examples:

- Process
- Machine
- Rack
- Network segment
- Data center or availability zone
- Region
- Cloud provider
- Shared identity, DNS, or control-plane dependency

Redundancy should cross the failure domain covered by the requirement. Multi-machine deployment protects against one machine, not a regional outage.

AWS Availability Zones can be used as an example of distinct data-center failure domains within one region, but the principle is cloud-neutral.

## 12. Series Dependencies Reduce Availability

If a request requires every independent component in a chain, approximate path availability is the product of their availabilities.

For three required components, each at 99.9%:

```text
0.999 x 0.999 x 0.999 = 0.997003
```

The complete path is approximately 99.7% available, assuming independence.

Real failures are often correlated, making simplistic multiplication optimistic. Long synchronous dependency chains can reduce both availability and latency.

## 13. Parallel Redundancy Improves Availability

If either of two truly independent components can serve the request, the probability that both are unavailable is lower.

For two independent 99% instances with successful failover:

```text
Combined availability = 1 - (0.01 x 0.01) = 99.99%
```

This idealized formula assumes independence and perfect failure detection/routing. Shared databases, configuration errors, software bugs, overload, and bad deployments often cause correlated failures.

Redundancy without isolation can create the appearance of high availability without delivering it.

## 14. High-Availability Techniques

### Multiple instances

Run enough instances that one can fail without exceeding remaining capacity.

### Health checks and failover

Detect unhealthy components and stop routing work to them. Health checks must reflect real ability to serve, without causing cascading removal during dependency trouble.

### Multi-zone deployment

Distribute capacity and data replicas across independent data-center failure domains.

### Replication

Maintain copies of data or state. Replication mode affects consistency, latency, and potential data loss.

### Graceful degradation

Preserve core features when optional dependencies fail. For example, checkout may continue without recommendations.

### Timeouts, retries, and circuit breakers

Bound waits, retry selected transient failures, and stop repeatedly calling a failing dependency. Poor retry design can worsen an outage.

### Load shedding

Reject low-priority or excess work before the entire system collapses.

### Safe deployment

Use gradual rollout, health monitoring, rollback, and backward-compatible changes so software releases do not become the largest availability risk.

## 15. Reliability Techniques

- Validate inputs and enforce invariants.
- Use database transactions for related changes where appropriate.
- Make retryable operations idempotent.
- Deduplicate repeated messages or commands.
- Persist durable state before acknowledging according to the contract.
- Use checksums and integrity validation.
- Maintain backups independent of live replicas.
- Test restore procedures.
- Define ordering and consistency requirements.
- Use reconciliation jobs to detect and repair mismatches.
- Record audit events for important state transitions.
- Test fault and recovery behavior.

Reliability comes from end-to-end business semantics, not only redundant infrastructure.

## 16. Scalability Techniques

- Optimize inefficient code and queries.
- Scale machines vertically for immediate headroom.
- Add stateless service instances horizontally.
- Cache repeated reads.
- Partition traffic and data.
- Use read replicas where stale reads are acceptable.
- Move slow work to queues and workers.
- Precompute expensive views.
- Archive cold data.
- Apply rate limits and backpressure.
- Scale independent components according to their own bottlenecks.

Scaling is an iterative response to measured constraints, not a requirement to introduce every technique from the beginning.

## 17. How the Three Qualities Interact

### Scalability and availability

Multiple instances can add capacity and tolerate instance failure. However, a shared database may remain a bottleneck and single failure point.

### Availability and reliability

Failover can keep a service reachable, but immediately replicating a corrupt write can make every replica consistently wrong. Backups and validation are still required.

### Scalability and reliability

Sharding increases capacity but introduces routing, rebalancing, cross-shard transaction, and hotspot risks that can reduce reliability if poorly designed.

### Availability and consistency

During a network partition, some systems reject requests to preserve strong consistency; others remain available with potentially stale or conflicting data. The choice depends on business semantics.

## 18. New Problems Created by Redundancy

Adding replicas introduces:

- Replication lag
- Failover correctness
- Split-brain risk
- Duplicate processing
- Stale reads
- More cost
- More complex deployments
- Harder debugging

Mitigations include leader election, quorum rules, fencing tokens, idempotency, health and lag monitoring, tested runbooks, and explicit consistency behavior.

## 19. New Problems Created by Horizontal Scaling

Adding instances introduces:

- Load distribution
- Shared session requirements
- Cache coherence
- Connection draining
- Distributed logs and traces
- Concurrency races
- More partial failures

Adding data partitions introduces further issues:

- Choosing a partition key
- Hot partitions
- Rebalancing
- Cross-partition queries
- Distributed transactions
- Global uniqueness

The system becomes scalable by trading local simplicity for distributed coordination and operations.

## 20. SLI, SLO, and SLA

### Service Level Indicator (SLI)

A measured value, such as successful request ratio or p99 latency.

### Service Level Objective (SLO)

An internal target for an SLI, such as 99.95% successful checkout requests over 28 days.

### Service Level Agreement (SLA)

A formal commitment to customers, often with defined consequences.

Availability should be measured at the user-visible boundary. A healthy CPU metric does not prove successful checkout.

## 21. Error Budgets

If the SLO is 99.9%, the remaining 0.1% is the error budget for the measurement window.

Teams can use error-budget consumption to balance delivery speed and reliability work. Rapid budget burn signals the need to reduce risk, repair recurring causes, or slow deployments.

An error budget does not mean planned carelessness. It recognizes that absolute availability is usually impossible or economically unjustified.

## 22. Capacity and Availability Headroom

A system that needs every machine to handle normal traffic cannot tolerate one machine failing.

Suppose three instances each handle 100 RPS:

- Total theoretical capacity: 300 RPS
- Normal load: 280 RPS
- One instance fails: remaining capacity 200 RPS

The service is redundant but not failure-tolerant at normal load. Capacity planning must account for the expected failure scenario, traffic burst, and autoscaling delay.

## 23. Disaster Recovery

High availability handles common failures with little interruption. Disaster recovery addresses severe events such as regional loss, major corruption, or destructive human error.

Important concepts:

- **RTO:** target time to restore service.
- **RPO:** maximum acceptable data loss measured in time.
- Backup and restore
- Standby region
- Active-passive or active-active deployment
- Recovery exercises

A replica is not a backup because deletion or corruption can replicate. A backup is not failover because restoration takes time.

## 24. Real-World Example: Payment API

### Availability requirement

Clients should receive an acceptable response even if one application instance fails.

### Reliability requirement

One logical payment request must not charge twice, and accepted payment records must not be lost.

### Scalability requirement

The service must handle normal traffic plus a large sale event.

Possible design:

- Multiple stateless API instances across failure domains
- A strongly consistent payment data store according to the business requirement
- Idempotency keys for client retries
- Bounded retries and timeouts for provider calls
- Queue and reconciliation for uncertain provider outcomes
- Capacity headroom and controlled scaling
- Backups, audit records, and recovery exercises

No single mechanism satisfies all three properties.

## 25. Design Guidelines

- Define availability, reliability, and scale requirements separately.
- Measure user-visible success, not only infrastructure uptime.
- Identify failure domains and remove shared single points where justified.
- Maintain enough capacity after the intended failure.
- Reduce MTTR through detection, automation, rollback, and practiced recovery.
- Use graceful degradation for optional capabilities.
- Design retries with deadlines, backoff, jitter, and idempotency.
- Keep backups independent and test restoration.
- State consistency and data-loss behavior explicitly.
- Scale only measured bottlenecks.
- Prefer simple architecture until requirements justify distribution.
- Test correlated failures, not only one process crash.

## 26. Common Mistakes and Misconceptions

### "Availability and reliability are the same"

Availability concerns current usability. Reliability includes correct behavior over time. A fast incorrect response is not reliable.

### "Two servers automatically mean high availability"

They may share power, network, database, configuration, or software failure. Redundancy must cross the relevant failure domain.

### "Autoscaling guarantees availability"

Scaling takes time and depends on healthy control systems, quotas, boot time, and downstream capacity. It does not fix bad deployments or data corruption.

### "A replica is a backup"

Replicas copy live changes, including accidental deletion or corruption. Backups provide historical recovery.

### "Scalable means fast"

A scalable system can add resources to handle growth. One request may still have high latency.

### "Five nines is always desirable"

Higher targets cost more and may not match business value or dependency capability. Set requirements based on impact.

## 27. Interview-Ready Summary

Availability measures whether a service is usable, reliability measures whether it behaves correctly over time, and scalability measures whether it can handle growth while meeting objectives. High availability uses redundancy across real failure domains, health-aware failover, capacity headroom, graceful degradation, and rapid recovery. Reliability additionally requires correct business semantics, data integrity, idempotency, backups, and reconciliation. Scalability uses optimization, vertical and horizontal scaling, caching, partitioning, and asynchronous processing, each introducing new distributed-system trade-offs.

## 28. Popular Interview Questions

### 1. What is the difference between availability and reliability?

Expected answer: Availability asks whether the service can be used now. Reliability asks whether it performs the intended function correctly over time. An always-responsive but incorrect service is available but unreliable.

### 2. What does 99.99% availability mean?

Expected answer: Approximately 52.6 minutes of allowed downtime per 365-day year for a time-based measure, though the exact SLO may be request-based and use a defined window.

### 3. What are MTBF and MTTR?

Expected answer: Mean time between failures and mean time to recover. Availability improves by increasing the former, reducing the latter, or both.

### 4. How do you design for high availability?

Expected answer: Remove justified single points of failure, deploy redundant capacity across independent failure domains, replicate state, health-check and fail over, keep headroom, degrade gracefully, and test recovery.

### 5. Why can adding dependencies reduce availability?

Expected answer: If every dependency must succeed, the end-to-end path fails when any one fails. Serial availability roughly multiplies, and failures may be correlated.

### 6. Does redundancy always improve availability?

Expected answer: Only if replicas are sufficiently independent, routing and failover work, and remaining capacity can handle load. Shared causes can fail all replicas together.

### 7. What is a failure domain?

Expected answer: A set of components likely to fail together, such as a process, machine, rack, zone, region, provider, or shared control system.

### 8. What is scalability?

Expected answer: The ability to handle growth in traffic, data, users, regions, or complexity by adding or improving resources while maintaining acceptable service and cost.

### 9. What is the difference between scalability and elasticity?

Expected answer: Scalability is the ability to handle growth; elasticity is the ability to adjust resources up and down with changing demand, often automatically.

### 10. What is the difference between failover and backup?

Expected answer: Failover switches live service to healthy redundant capacity for availability. Backup restores historical data after loss or corruption; it is a recovery mechanism, not an immediate traffic target.

### 11. What are RTO and RPO?

Expected answer: RTO is the target time to restore service; RPO is the maximum acceptable data-loss window.

### 12. What is graceful degradation?

Expected answer: Preserve critical functions while disabling or simplifying optional features when dependencies or capacity fail.

### 13. Why is capacity headroom required for availability?

Expected answer: Remaining instances must absorb traffic during failure and scaling takes time. Redundancy without spare capacity still overloads.

### 14. What is an error budget?

Expected answer: The allowed unreliability implied by an SLO. Its burn rate helps balance feature delivery and reliability work.

### 15. How can a system be available but not reliable?

Expected answer: It may consistently respond while returning stale or incorrect results, losing acknowledged data, or duplicating actions.

### 16. How do you improve reliability for payment processing?

Expected answer: Idempotency, durable state transitions, explicit consistency, bounded retries, reconciliation, audit history, backups, dependency isolation, and tested recovery.
