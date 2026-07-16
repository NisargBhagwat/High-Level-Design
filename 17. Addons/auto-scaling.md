# Auto Scaling in System Design

This guide explains auto scaling as a system design concept and shows how the ideas map to AWS services. It is intended for interview revision and practical architecture decisions.

## 1. What Auto Scaling Means

Auto scaling automatically adjusts computing capacity as demand changes.

```text
Observe metric
     |
Compare against policy
     |
Change desired capacity
     |
Wait for capacity to become effective
     |
Measure again
```

It is a feedback-control loop. A useful auto-scaling design answers five questions:

1. What resource will scale?
2. Which metric represents demand?
3. When should capacity be added or removed?
4. How quickly does new capacity become useful?
5. Which dependency becomes the next bottleneck?

Auto scaling helps with:

- Traffic growth and sudden bursts
- Availability during instance failures
- Cost reduction during low demand
- Queue and background-job processing
- Scheduled and seasonal demand

It does not automatically fix slow queries, hot partitions, memory leaks, lock contention, or downstream service limits.

## 2. Fundamental Scaling Types

### 2.1 Vertical scaling: scale up/down

Change the capacity of one machine, container, pod, or database node.

```text
2 CPU / 4 GB RAM -> 8 CPU / 32 GB RAM
```

Advantages:

- Simple architecture
- Useful for databases and stateful workloads
- No distributed coordination required just to use a larger machine

Limitations:

- Hardware and instance-size ceiling
- May require restart or replacement
- One machine remains a failure boundary
- Large machines can be expensive

### 2.2 Horizontal scaling: scale out/in

Change the number of resource instances.

```text
2 servers -> 8 servers
8 servers -> 3 servers
```

Advantages:

- Higher capacity ceiling
- Better fault tolerance
- Works naturally with stateless applications

Challenges:

- Requires load balancing or work distribution
- Shared state must be externalized
- Distributed systems add coordination and consistency concerns

### 2.3 Diagonal scaling

"Diagonal scaling" is informal language for using vertical and horizontal scaling together. It is not usually a separate cloud configuration.

```text
1 small server
   -> 1 larger server       (vertical)
   -> several larger servers (horizontal)
```

At the foundational level, the actual operations are still vertical or horizontal.

## 3. Scale-Out, Scale-In, Scale-Up, and Scale-Down

- **Scale out:** Add instances, containers, pods, workers, shards, or replicas.
- **Scale in:** Remove instances, containers, pods, or workers.
- **Scale up:** Increase CPU, memory, IOPS, or another capacity dimension of one resource.
- **Scale down:** Reduce the capacity of one resource.
- **Scale to zero:** Remove all processing capacity when there is no work.
- **Pre-scale:** Add capacity before expected demand.

Scale-out should usually be faster and more aggressive than scale-in. Insufficient capacity affects users immediately; extra capacity mostly affects cost.

## 4. Minimum, Desired, and Maximum Capacity

Most auto-scaled resources have three important values:

```text
Minimum capacity: 2
Desired capacity: 4
Maximum capacity: 20
```

- **Minimum:** Capacity must not fall below this value.
- **Desired:** Capacity the control plane currently wants running.
- **Maximum:** Capacity must not exceed this value.

An auto-scaling policy normally changes desired capacity while respecting minimum and maximum.

### Choosing the bounds

Minimum capacity should consider:

- High availability across availability zones
- Normal baseline traffic
- Deployment safety
- Cold-start and warm-up time
- Failure of one instance or zone

Maximum capacity should consider:

- Cost limits
- Service quotas
- Database and cache connection limits
- Third-party API limits
- Subnet IP availability
- Maximum safe downstream load

A maximum that is too low causes saturation. A maximum that is too high can allow a broken service or attack to create a very expensive incident and overload dependencies.

## 5. Reactive, Scheduled, and Predictive Scaling

### Reactive/dynamic scaling

Responds to current metrics such as CPU, request rate, or queue backlog.

```text
Demand rises -> metric changes -> policy scales out
```

### Scheduled scaling

Changes capacity at known times.

```text
Weekdays 08:45 -> minimum 10
Every day 23:00 -> minimum 2
```

Use it for predictable office traffic, payroll jobs, batch windows, or announced sales.

### Predictive scaling

Uses historical patterns to forecast demand and launches capacity before the expected peak.

Predictive scaling is useful when:

- Demand has repeatable daily or weekly patterns.
- New capacity takes several minutes to initialize.
- Reactive scaling would start too late.

Combine predictive or scheduled scaling with dynamic scaling so unexpected demand can still be handled.

## 6. AWS Dynamic Scaling Policies

For an EC2 Auto Scaling Group, AWS supports target tracking, step scaling, and simple scaling.

### 6.1 Target tracking scaling

You define the metric target AWS should maintain:

```text
Keep average CPU near 50%
Keep ALB requests per target near 1,000/minute
Keep backlog near 100 messages per worker
```

AWS calculates how much capacity to add or remove. This works like a thermostat and is normally the best starting policy.

Example:

```text
Minimum instances: 2
Maximum instances: 20
Target metric: ALB request count per target
Target value: 1,000 requests/minute
```

At 8,000 requests per minute, approximately eight instances may be required if one instance safely handles 1,000 requests per minute.

#### Properties of a good target-tracking metric

The metric should:

- Represent load per unit of capacity.
- Increase when each instance receives more work.
- Decrease when more capacity is added.
- Be emitted frequently and reliably.

Good example:

```text
Requests per target
4,000 requests / 4 instances = 1,000 per target
4,000 requests / 8 instances =   500 per target
```

Potentially poor example:

```text
Total request count remains 4,000 even after instances are added.
```

#### Multiple target-tracking policies

An Auto Scaling Group may use different target-tracking policies:

```text
Policy A: CPU target 50%
Policy B: ALB requests per target 1,000/minute
```

AWS prioritizes availability: it can scale out when any policy requires it and is conservative about scale-in when multiple policies are active.

### 6.2 Step scaling

You define different actions for different alarm-breach levels.

| CPU range | Action |
|---|---:|
| 60-70% | Add 1 instance |
| 70-85% | Add 3 instances |
| Above 85% | Add 6 instances |

Create separate scale-in logic, usually more conservative:

| CPU range | Action |
|---|---:|
| 30-40% | Remove 1 instance |
| Below 30% | Remove 2 instances |

Step scaling is useful when:

- Severe overload should cause a stronger reaction.
- You know the relationship between load and required capacity.
- You need explicit control over scaling increments.
- Scale-out and scale-in should behave very differently.

Adjustment types include:

- **ChangeInCapacity:** Add or remove an exact number.
- **PercentChangeInCapacity:** Change by a percentage.
- **ExactCapacity:** Set desired capacity to a specific value.

### 6.3 Simple scaling

One alarm causes one fixed adjustment, followed by a cooldown.

```text
If CPU > 70% -> add 2 instances -> wait 300 seconds
```

Simple scaling is not limited to CPU. Any suitable CloudWatch alarm can trigger it. Its limitation is that one alarm causes one fixed response:

```text
CPU 71% -> add 2
CPU 99% -> add 2
```

Target tracking is easier for most workloads; step scaling is better when different severities need different actions.

### Policy comparison

| Policy | What you configure | Best use |
|---|---|---|
| Target tracking | Desired metric value | Default for most services |
| Step scaling | Multiple breach ranges and actions | Explicit response by severity |
| Simple scaling | One alarm, one action, cooldown | Basic or legacy configuration |
| Scheduled scaling | Time and capacity | Known events |
| Predictive scaling | Forecast configuration | Recurring patterns |

## 7. Choosing Scaling Metrics

The metric should represent demand or saturation for the specific workload.

| Workload | Useful metrics |
|---|---|
| Compute-heavy API | CPU utilization |
| Memory-heavy service | Memory utilization |
| HTTP API | Requests per target, concurrency, latency |
| WebSocket gateway | Active connections, new connections/sec, messages/sec |
| SQS worker | Backlog per worker, oldest-message age |
| Kafka/Kinesis consumer | Consumer lag |
| Database | CPU, connections, IOPS, queue depth |
| Lambda | Concurrent executions, throttles |

### CPU is not always demand

Consider an API waiting for database connections:

```text
CPU: 25%
Latency: 4 seconds
Database pool: exhausted
```

CPU scaling may do nothing. Adding servers may even create more database connections and worsen the bottleneck.

For I/O-bound services, concurrency, request count per target, queue depth, or latency may be more useful.

### Do not blindly scale on latency

Latency can increase because of:

- Too much application load
- A slow database
- A third-party outage
- Network problems
- Lock contention
- A bad deployment

Adding instances helps only when application capacity is the cause.

## 8. Queue-Based Auto Scaling

Asynchronous workers should usually scale on pending work, not only CPU.

```text
Producer -> SQS -> Worker fleet
```

A useful metric is backlog per worker:

```text
Backlog per worker = visible messages / active workers
```

Suppose:

```text
10,000 pending messages
One worker can process 100 messages within the target time
Required workers = 10,000 / 100 = 100
```

Also monitor:

- Age of oldest message
- Processing time
- Failure/retry rate
- Dead-letter queue size
- In-flight messages

Important protections:

- Make processing idempotent.
- Set visibility timeout above expected processing duration.
- Stop accepting work before terminating a worker.
- Extend visibility or checkpoint long jobs.
- Cap scaling so workers do not overload the database.
- Isolate poison messages using a dead-letter queue.

## 9. Timing and Stability Concepts

### 9.1 Instance warm-up

Warm-up is the time a new instance takes to become fully useful:

```text
Launch
 -> boot operating system
 -> download/start application
 -> initialize caches and connections
 -> pass health checks
 -> serve normal traffic
```

During warm-up, the scaling system must avoid treating incomplete capacity as fully effective or reacting repeatedly to misleading startup metrics.

### 9.2 Cooldown

Cooldown gives a previous scaling action time to affect the metric before another action is taken. It is especially associated with simple scaling.

### 9.3 Health-check grace period

The health-check grace period prevents a newly launched instance from being replaced before the application has had enough time to start.

### 9.4 Stabilization and flapping

Poorly tuned scaling can oscillate:

```text
Add 5 -> utilization falls -> remove 5 -> utilization rises -> add 5
```

Reduce flapping by:

- Scaling out faster than scaling in.
- Requiring low demand for a longer period before scale-in.
- Using warm-up and stabilization windows.
- Keeping capacity headroom.
- Avoiding noisy metrics.
- Removing capacity in smaller increments.

### 9.5 Evaluation periods

A CloudWatch alarm normally evaluates a metric over one or more periods. Short periods react faster but are more sensitive to noise. Long periods are stable but can react too late.

## 10. Graceful Scale-In

Scale-in is more dangerous than scale-out because it removes active capacity.

For an HTTP server:

1. Deregister it from the load balancer.
2. Stop new requests.
3. Drain active requests.
4. Shut down the process.
5. Terminate the instance.

For a worker:

1. Stop polling for new jobs.
2. Finish or checkpoint the current job.
3. Acknowledge completed messages.
4. Terminate only when safe.

For a WebSocket server:

- Stop accepting new connections.
- Notify clients or allow reconnection.
- Maintain shared state outside the server.
- Use a maximum drain period because connections may remain open indefinitely.

AWS Auto Scaling lifecycle hooks can pause launch or termination transitions so initialization or cleanup logic can run.

## 11. EC2 Auto Scaling Architecture

```text
Route 53
   |
Application Load Balancer
   |
Target Group
   |
EC2 Auto Scaling Group across multiple AZs
```

Main components:

- **Launch template:** AMI, instance type, storage, security groups, IAM role, user data.
- **Auto Scaling Group:** Minimum, desired, maximum, subnets/AZs.
- **Scaling policy:** Determines desired-capacity changes.
- **CloudWatch:** Metrics and alarms.
- **Load balancer target group:** Health checks, registration, and draining.

Example:

```text
Minimum: 2
Desired: 4
Maximum: 30
Policy: target tracking
Metric: ALBRequestCountPerTarget
Target: 1,000/minute
Warm-up: 180 seconds
```

### Replacement and refresh

An Auto Scaling Group also replaces unhealthy instances. Instance refresh can roll out a new launch-template version while controlling minimum healthy capacity and warm-up.

### EC2 instance lifecycle

A simplified lifecycle is:

```text
Pending -> Pending:Wait -> InService -> Terminating:Wait -> Terminated
```

- `Pending` means the instance is launching.
- A launch lifecycle hook can place it in `Pending:Wait` while bootstrap work finishes.
- `InService` means it can contribute to the group and receive traffic when healthy.
- A termination lifecycle hook can place it in `Terminating:Wait` while connections or jobs drain.
- The lifecycle hook must eventually continue or abandon the transition; it is not an unlimited pause.

### Which instance is terminated?

During scale-in, the group applies its termination policy while trying to keep capacity balanced across availability zones. Depending on policy and configuration, selection can consider launch-template version, instance age, billing behavior, or explicit preferences.

Do not store irreplaceable data on an instance just because it is currently old or lightly loaded. Any instance in an Auto Scaling Group should normally be replaceable.

### Warm pools

A warm pool keeps pre-initialized instances outside normal service so they can enter service faster than completely new instances. Consider it when startup is slow and maintaining full baseline capacity would be expensive.

Warm pools trade additional cost and operational complexity for faster scale-out. They do not eliminate the need for correct health checks, initialization, or demand forecasting.

### Availability-zone balancing

An Auto Scaling Group should use multiple subnets across availability zones. It attempts to maintain balanced capacity while respecting available capacity and configuration. Design minimum capacity so the application can tolerate an instance or zone failure, rather than relying only on replacement after failure.

### Mixed instances and Spot

An Auto Scaling Group can use multiple instance types and combine On-Demand and Spot capacity. This improves cost and capacity availability, but the application must tolerate Spot interruption and differences in instance capacity.

Use capacity weighting or a design that accounts for heterogeneous instance sizes; otherwise an instance count may not represent actual compute capacity.

## 12. ECS Auto Scaling

ECS may require two independent scaling layers:

```text
ECS Service Auto Scaling -> changes number of tasks
ECS Cluster Auto Scaling -> changes number of EC2 container instances
```

With AWS Fargate, AWS manages the underlying host capacity, so the main visible operation is scaling the task count.

ECS Service Auto Scaling can use:

- Average CPU utilization
- Average memory utilization
- ALB request count per target
- Custom CloudWatch metrics
- Target tracking, step, scheduled, or predictive policies

Example:

```text
Minimum tasks: 2
Maximum tasks: 50
Target CPU: 60%
Scale-out cooldown: 60 seconds
Scale-in cooldown: 300 seconds
```

During a deployment, ensure enough maximum capacity and load-balancer targets exist for both old and new task sets.

## 13. EKS and Kubernetes Auto Scaling

Kubernetes has three separate scaling layers:

```text
HPA -> number of pods
VPA -> CPU/memory requests per pod
Node autoscaler -> number/type of worker nodes
```

### 13.1 Horizontal Pod Autoscaler (HPA)

HPA changes replica count using CPU, memory, or custom/external metrics.

```text
Deployment: min 3 pods, max 30 pods
Target: average CPU utilization 60%
```

HPA changes pods, not EC2 nodes.

### 13.2 Vertical Pod Autoscaler (VPA)

VPA recommends or changes container CPU/memory requests. Applying changes may require replacing pods.

Use care when HPA and VPA both depend on CPU because their control loops can interact. A common approach is HPA for replica count and VPA in recommendation mode for right-sizing.

### 13.3 Node autoscaling

If HPA creates pods that cannot fit on existing nodes:

```text
Traffic increases
 -> HPA requests more pods
 -> pods become Pending
 -> Karpenter / Cluster Autoscaler adds nodes
 -> scheduler places pending pods
```

AWS options include:

- EKS Auto Mode
- Karpenter
- Kubernetes Cluster Autoscaler with EC2 Auto Scaling Groups

Karpenter can choose instance types based on pod compute, storage, architecture, zone, and scheduling requirements.

### Kubernetes configuration dependencies

- Set realistic CPU/memory requests; HPA and scheduling depend on them.
- Configure readiness and liveness probes correctly.
- Use PodDisruptionBudgets for availability during voluntary disruption.
- Spread replicas across zones and nodes.
- Leave room for system pods and daemon sets.
- Ensure nodes can launch quickly enough for burst traffic.

## 14. Serverless and Managed-Service Scaling

### AWS Lambda

Lambda automatically creates execution environments as concurrent requests increase, subject to scaling behavior and concurrency quotas.

Important concepts:

- **Concurrency:** Number of in-flight executions.
- **Reserved concurrency:** Reserves and caps concurrency for a function.
- **Provisioned concurrency:** Pre-initializes environments to reduce cold starts.
- **Throttling:** Requests are rejected or retried when limits are reached.

Provisioned concurrency can itself be managed through Application Auto Scaling using scheduled or target-tracking policies.

### DynamoDB

- **On-demand mode:** AWS manages throughput according to traffic behavior.
- **Provisioned mode with auto scaling:** Application Auto Scaling adjusts read and write capacity units around configured targets and bounds.

Watch for hot partition keys: increasing table-level capacity does not fix poor key distribution.

### Aurora and RDS

- RDS read-replica count can be scaled for supported configurations.
- Aurora Auto Scaling can adjust the number of Aurora Replicas based on demand.
- Aurora Serverless v2 adjusts database compute capacity within configured minimum and maximum ranges.

Database scaling requires caution because connections, transactions, replication lag, and write leadership are stateful concerns.

### SQS, Kinesis, and streaming

- SQS stores backlog; consumers must scale according to queue demand.
- Kinesis capacity and consumer processing capacity are separate scaling decisions.
- Stream consumers should scale on lag, but partition/shard count can limit maximum parallelism.

## 15. Capacity Estimation Before Auto Scaling

Auto scaling still requires capacity planning.

### Request calculation

```text
Average RPS = requests per day / 86,400
Peak RPS = average RPS * peak factor
Required instances = peak RPS / tested RPS per instance
```

Example:

```text
100,000,000 requests/day / 86,400 ~= 1,157 average RPS
10x peak ~= 11,570 peak RPS
One instance safely handles 800 RPS
Required instances ~= 15
```

Add headroom for failures, deployments, and traffic variance.

### Concurrency calculation

Using Little's Law approximately:

```text
Concurrency = requests per second * average duration in seconds
```

At 2,000 RPS and 0.2-second average duration:

```text
Concurrency = 2,000 * 0.2 = 400 in-flight requests
```

This helps estimate connections, threads, Lambda concurrency, and queue workers.

## 16. Backpressure, Rate Limiting, and Load Shedding

Auto scaling is not instantaneous. A system needs overload protection while new capacity starts.

- **Backpressure:** Slow or stop producers when consumers cannot keep up.
- **Rate limiting:** Restrict requests by client, user, tenant, or endpoint.
- **Load shedding:** Reject low-priority work to preserve critical operations.
- **Queues:** Absorb temporary bursts.
- **Circuit breakers:** Stop repeated calls to a failing dependency.
- **Admission control:** Accept only work the system can process safely.

Without these controls, traffic can grow faster than capacity and cause cascading failure before auto scaling takes effect.

## 17. Common Failure Modes

### Wrong metric

Average CPU may hide a hot instance, hot partition, or database bottleneck.

### Slow startup

If instances need ten minutes to initialize, reactive scaling cannot handle a sudden one-minute spike. Use pre-baked images, smaller startup work, warm pools, scheduled/predictive scaling, or more baseline capacity.

### Downstream overload

Adding 100 application instances can create thousands of database connections. Protect dependencies with connection pooling, bounded concurrency, caches, queues, and maximum capacity.

### Scaling from bad traffic

A DDoS attack, retry storm, or software loop can trigger large cost increases. Use WAF, rate limits, retry budgets, alarms, and cost controls.

### Scale-in data loss

Workers may be terminated while jobs are running. Use lifecycle hooks, graceful shutdown, visibility timeouts, idempotency, and checkpointing.

### Maximum-capacity saturation

If desired capacity reaches maximum, auto scaling cannot help further. Alert on:

- Desired capacity near maximum
- High latency/errors while at maximum
- Pending pods or placement failures
- EC2 launch failures and quota errors

### Insufficient infrastructure

Scale-out may fail because of:

- EC2 or service quotas
- No available subnet IP addresses
- Instance-type capacity shortage
- IAM or launch-template errors
- Image-pull or registry limits
- Unschedulable Kubernetes constraints

### Flapping

Noisy metrics and aggressive scale-in can repeatedly add and remove capacity, increasing cost and instability.

## 18. Monitoring and Testing

Monitor the complete scaling loop:

- Demand metric
- Desired, running, pending, and healthy capacity
- Scaling activity successes and failures
- Instance/task/pod startup time
- ALB request count, latency, target errors, and healthy hosts
- CPU, memory, network, and disk
- Queue depth and oldest-message age
- Database connections, latency, IOPS, and throttling
- Application error rate and SLOs
- Cost and service quotas

Test these scenarios:

1. Gradual traffic increase
2. Sudden burst
3. Sustained peak
4. Traffic decrease and scale-in
5. One availability-zone failure
6. Slow or failed instance startup
7. Database saturation
8. Deployment during peak load
9. Queue poison message
10. Reaching configured maximum capacity

## 19. Production Design Checklist

- Keep critical services available across at least two availability zones.
- Make application servers stateless where practical.
- Load-test one unit of capacity before setting targets.
- Choose a demand metric tied to the application's SLO.
- Keep utilization headroom; do not target 100%.
- Configure realistic warm-up and health-check grace periods.
- Scale out quickly and scale in conservatively.
- Drain connections and jobs before termination.
- Protect fixed-size downstream systems.
- Verify subnet space, quotas, and instance availability.
- Use scheduled or predictive scaling for known peaks.
- Alert when maximum capacity is reached.
- Test the entire scaling path, not only the policy configuration.
- Add WAF, queues, rate limits, and backpressure for sudden overload.

## 20. Interview Design Approach

Explain auto scaling in this order:

1. **Workload:** HTTP, WebSocket, queue worker, stream processor, or database?
2. **Scaling unit:** EC2 instance, ECS task, Kubernetes pod/node, Lambda execution, or database capacity?
3. **Metric:** Which measurement represents demand per unit?
4. **Policy:** Target tracking, step, scheduled, or predictive?
5. **Bounds:** Minimum, desired, maximum, and headroom?
6. **Timing:** Startup time, warm-up, cooldown, and stabilization?
7. **Scale-in safety:** Draining, lifecycle hooks, and idempotency?
8. **Dependencies:** Database, cache, queue, and third-party limits?
9. **Failure handling:** Quotas, unavailable capacity, and multi-AZ behavior?
10. **Observability:** How will saturation and failed scaling be detected?

Example interview answer:

> The stateless API runs in an EC2 Auto Scaling Group across three availability zones behind an ALB. I would start with target tracking on ALB request count per target because the service is I/O-bound and CPU does not represent demand well. The group has a minimum of three instances and a load-tested maximum based on database capacity. New instances use a pre-baked AMI and a measured warm-up period. Scale-in uses target deregistration delay and an Auto Scaling lifecycle hook. CloudWatch alarms cover latency, errors, unhealthy hosts, scaling failures, and desired capacity reaching maximum.

For a queue worker:

> Workers scale using SQS backlog per active worker, with oldest-message age as an SLO alarm. Scale-out is aggressive, but maximum worker count is capped according to database write capacity. Workers are idempotent and stop polling before termination. The queue absorbs bursts, and failed messages move to a dead-letter queue.

## 21. Quick Revision

- Vertical scaling changes one resource's size; horizontal scaling changes resource count.
- "Diagonal scaling" is only a combination of those two operations.
- Minimum, desired, and maximum define scaling bounds.
- Target tracking maintains an outcome and is the normal default.
- Step scaling maps different alarm levels to different actions.
- Simple scaling maps one alarm to one action followed by cooldown.
- Scheduled scaling handles known times; predictive scaling handles historical patterns.
- Scale on demand per unit, not blindly on total traffic or CPU.
- Warm-up, grace periods, cooldowns, and stabilization prevent incorrect reactions.
- Scale-out should be faster than scale-in.
- HPA scales pods; VPA adjusts pod resources; Karpenter/Cluster Autoscaler scales nodes.
- Auto scaling must respect database, network, quota, and cost limits.
- Queues, rate limiting, backpressure, and load shedding cover the delay before capacity arrives.
- Graceful draining and idempotency are essential for safe scale-in.

## 22. Useful AWS References

- [EC2 Auto Scaling dynamic policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
- [EC2 target-tracking policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [EC2 predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/predictive-scaling-policy-overview.html)
- [EC2 instance warm-up](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-default-instance-warmup.html)
- [ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)
- [EKS Horizontal Pod Autoscaler](https://docs.aws.amazon.com/eks/latest/userguide/horizontal-pod-autoscaler.html)
- [EKS compute auto scaling](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)
- [Lambda concurrency and scaling](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
