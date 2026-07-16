# Kubernetes Basics

## 1. What Kubernetes Is

Kubernetes is a container orchestration platform. You declare the desired state of workloads and supporting resources; control-plane controllers continuously reconcile actual state toward that desired state.

~~~text
desired: 3 ready replicas of orders:v12
actual:  2 ready replicas
controller action: create/recover another replica
~~~

It provides scheduling, self-healing, service discovery, rollout, configuration integration, storage attachment, and extensible automation across a cluster of machines.

## 2. The Problem Before Orchestration

Running a few containers manually is manageable. At scale, operators must answer:

- Which machine should run each container?
- What happens after a process or machine fails?
- How are replicas added and removed?
- How do callers find changing instances?
- How is a release rolled out without downtime?
- How are resources, volumes, identities, and config attached?
- How are many environments kept consistent?

Shell scripts and manual host lists become a fragile custom scheduler. Kubernetes provides a declarative API and reconciliation control loops.

## 3. What Kubernetes Does Not Solve

Kubernetes does not automatically provide:

- Good service boundaries
- Correct application/data consistency
- A secure image
- Database replication and backup
- Meaningful application SLOs
- Safe retry/idempotency
- Cost efficiency
- A release strategy with valid business signals
- CI/CD or Infrastructure as Code by itself

It can restart a broken application repeatedly and very reliably. Application and platform design still matter.

## 4. Desired State and Reconciliation

~~~mermaid
flowchart LR
    U["User / CI / GitOps"] -->|"desired objects"| API["API server"]
    API --> STATE[("Cluster state")]
    CTRL["Controllers"] -->|"watch"| API
    CTRL -->|"create/update/delete"| API
    SCH["Scheduler"] -->|"bind Pod to node"| API
    NODE["Kubelet on node"] -->|"report actual state"| API
~~~

Reconciliation means:

1. Observe desired and actual state.
2. Compute a difference.
3. Take an idempotent action.
4. Repeat.

This is eventually convergent, not one atomic global transaction. Controllers may briefly observe stale/intermediate state.

## 5. Cluster Architecture

### Control plane

- **API server:** authenticated/authorized API entry and object validation.
- **etcd:** durable cluster state.
- **Scheduler:** chooses nodes for unscheduled Pods.
- **Controller manager:** runs reconciliation controllers.
- **Cloud controller integration:** manages supported cloud resources.

### Worker node

- **Kubelet:** ensures assigned Pods/containers run and reports status.
- **Container runtime:** pulls images and runs containers.
- **Networking components:** implement Pod/Service connectivity.
- **Storage/node agents:** attach/mount volumes and provide node facilities.

Managed Kubernetes often operates much of the control plane, while the customer remains responsible for workloads, access, networking choices, policies, capacity, and frequently worker nodes.

## 6. Pod

A Pod is the smallest schedulable Kubernetes workload unit. It contains one or more tightly coupled containers that share:

- Network namespace/IP and localhost
- Pod lifecycle and scheduling
- Mounted volumes
- Some configuration and security context

Pods are ephemeral. A replacement Pod receives a new identity/IP unless a higher-level workload and service provide stability.

Do not create individual Pods for long-running applications; use a controller such as a Deployment or StatefulSet.

## 7. Workload Controllers

| Controller | Use |
|---|---|
| Deployment | Interchangeable stateless replicas and rolling updates |
| ReplicaSet | Maintains Pod replica count; commonly managed by Deployment |
| StatefulSet | Stable identity, ordered behavior, persistent volume association |
| DaemonSet | One Pod on each/selected node, such as node agent |
| Job | Finite task that runs to completion |
| CronJob | Creates Jobs on a schedule |

Choose based on lifecycle and identity. Do not use a Deployment for a workload requiring stable member identity merely because it is familiar.

## 8. Deployment, ReplicaSet, and Pod

~~~mermaid
flowchart TB
    D["Deployment: desired version and replicas"] --> RS1["ReplicaSet v1"]
    D --> RS2["ReplicaSet v2"]
    RS1 --> P1["Old Pod"]
    RS2 --> P2["New Pod"]
    RS2 --> P3["New Pod"]
    S["Service"] -->|"selects ready labels"| P1
    S --> P2
    S --> P3
~~~

A Deployment manages ReplicaSets. ReplicaSets maintain Pods. During rollout, old and new ReplicaSets coexist according to rollout policy.

## 9. Labels and Selectors

Labels are key-value metadata used to group/select objects:

~~~yaml
labels:
  app.kubernetes.io/name: orders
  app.kubernetes.io/version: "1.4.2"
  environment: production
~~~

Selectors connect:

- Deployment to Pods
- Service to ready endpoints
- Network policies to workloads
- Monitoring rules to resources

A selector mistake can route traffic to the wrong Pods or orphan workloads. Treat label conventions and immutable identity labels as governed API design.

## 10. Service and Discovery

Pod IPs change. A Kubernetes Service provides a stable logical endpoint for a selected set of ready Pods.

~~~text
order Pod -> inventory.default.svc -> Service -> ready Inventory Pod
~~~

Common Service types:

- `ClusterIP`: internal virtual service
- `NodePort`: exposes a port on nodes
- `LoadBalancer`: asks supported infrastructure for an external/internal load balancer
- Headless Service: exposes individual endpoint identities through DNS

Service discovery answers where an endpoint is. Workload identity, TLS, and authorization answer who may call it.

## 11. Ingress and Gateway

External HTTP traffic may use:

~~~text
internet -> cloud load balancer -> Ingress/Gateway implementation -> Service -> Pod
~~~

- **Ingress:** API for HTTP(S) routing implemented by an ingress controller.
- **Gateway API:** newer, more expressive role-oriented networking APIs where supported.
- **Service LoadBalancer:** can expose one service directly.

Kubernetes defines APIs; an installed controller/provider implements the actual data plane. Creating an Ingress object without a compatible controller does not produce routing.

## 12. Complete Stateless Example

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-config
data:
  LOG_LEVEL: info
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      serviceAccountName: orders
      containers:
        - name: orders
          image: registry.example/orders@sha256:abc123
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: orders-config
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              memory: 512Mi
          startupProbe:
            httpGet:
              path: /startup
              port: http
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet:
              path: /live
              port: http
            periodSeconds: 10
            failureThreshold: 3
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
---
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  selector:
    app: orders
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

This is illustrative, not a universal production manifest. Namespace policy, temporary writable mounts, Pod security context, availability spread, network policy, secrets, autoscaling, disruption budget, and telemetry may also be required.

## 13. Requests, Limits, and Scheduling

The scheduler uses **requests** to place Pods on nodes with sufficient allocatable capacity.

~~~text
node allocatable CPU: 4 cores
scheduled Pod requests: 3.5 cores
new Pod request: 1 core -> cannot fit
~~~

Limits constrain runtime usage:

- CPU limit can throttle.
- Memory limit can cause OOM termination.

HPA CPU utilization commonly compares actual CPU with requested CPU. Incorrect requests therefore affect both scheduling and autoscaling.

Do not set values by guess alone. Load test, observe production, and account for startup, traffic bursts, sidecars, and node/system overhead.

## 14. Scheduling Controls

- **Node selector/affinity:** prefer or require node labels/regions/hardware.
- **Pod affinity:** place workloads together.
- **Pod anti-affinity/topology spread:** separate replicas across nodes/zones.
- **Taints and tolerations:** keep general workloads off dedicated/special nodes.
- **Priority/preemption:** favor critical workloads under constrained capacity.

Overly strict rules can make Pods unschedulable during failure. Availability spread must match actual cluster capacity in each zone.

## 15. Probes

### Startup probe

Protects a slow-starting process from liveness checks until initialization succeeds.

### Readiness probe

Controls whether the Pod receives new Service traffic.

### Liveness probe

Triggers restart when the local process is irrecoverably stuck.

Common mistake:

~~~text
database down -> every liveness probe fails -> every app Pod restarts
~~~

This amplifies the outage. Keep liveness local/shallow. Readiness may consider required capability but should avoid fleet-wide flapping from optional dependencies.

## 16. Graceful Termination

When a Pod is terminated:

1. Endpoint readiness/routing begins removal.
2. Optional lifecycle hook may run.
3. Containers receive `SIGTERM`.
4. Application stops new work and drains.
5. At grace-period expiry, remaining processes receive force kill.

There are propagation races: traffic can arrive briefly after termination begins. Applications and load balancers need bounded retries/idempotency and adequate drain time.

Long-running queue consumers must stop polling, finish or safely release current work, and acknowledge according to broker semantics.

## 17. ConfigMaps and Secrets

### ConfigMap

Stores non-confidential configuration, consumable as environment variables, command arguments, or mounted files.

### Secret

Stores confidential values for controlled use. Base64 representation is encoding, not encryption.

Important:

- Environment variables generally do not update inside a running process.
- Mounted projected files may update eventually, but application reload behavior is separate.
- Many teams deploy a new Pod revision when config changes for auditable consistency.
- Restrict RBAC and which containers receive each secret.
- Prefer external secret manager and workload identity for mature systems.

Do not store large application data in ConfigMaps.

## 18. Persistent Storage

Core abstractions:

- **Volume:** storage available to containers in one Pod.
- **PersistentVolume (PV):** cluster storage resource.
- **PersistentVolumeClaim (PVC):** workload request for storage.
- **StorageClass:** provisioning class/policy.
- **CSI driver:** storage-system integration.

Stateful design must define:

- Access mode and concurrent writers
- Zone attachment constraints
- Performance/IOPS
- Expansion
- Snapshot/backup/restore
- Failover and data consistency
- Reclaim/deletion policy

A PVC makes storage persistent across Pod replacement; it does not automatically create application-level replication or backup.

## 19. Namespaces

Namespaces partition names and policy scope within a cluster.

They can organize:

- Teams
- Environments
- Applications
- RBAC
- Resource quotas
- Network policy

Namespaces are not always a strong multi-tenant security boundary by themselves. Cluster-scoped resources, node/kernel sharing, privileged workloads, and control-plane permissions matter.

## 20. Identity and RBAC

### ServiceAccount

Identity associated with a Pod for Kubernetes API and integrated workload identity.

### RBAC

Roles/ClusterRoles define permitted actions; bindings grant them to users/groups/service accounts.

Principles:

- One workload identity per service/use case.
- Do not mount API credentials when not needed.
- Avoid wildcard verbs/resources.
- Separate deploy permission from runtime permission.
- Use cloud workload identity rather than static cloud access keys.
- Audit sensitive API actions.

Ability to create a Pod that mounts a secret or host path can be equivalent to reading that data or controlling a node.

## 21. Pod and Network Security

Runtime hardening:

- Non-root UID/GID
- No privilege escalation
- Drop capabilities
- Read-only root filesystem
- Seccomp profile
- Controlled volume types
- No host network/PID/IPC unless justified
- No privileged containers

Network policies can restrict Pod ingress/egress when the network implementation enforces them. A policy API object without supported enforcement has no effect.

Use admission policy to reject unsafe manifests before they run.

## 22. Rolling Updates

Deployment rolling strategy controls:

- `maxSurge`: extra Pods above desired replicas
- `maxUnavailable`: desired Pods allowed unavailable
- `minReadySeconds`: stable ready time before progress
- `progressDeadlineSeconds`: detect stalled rollout

Zero downtime also requires:

- More than one replica
- Correct readiness
- Available cluster capacity
- Compatible old/new versions
- Graceful termination
- Healthy dependencies
- Sufficient load-balancer convergence

Kubernetes rollout success means desired Pods became ready. Business and performance signals need external verification.

## 23. Autoscaling

### Horizontal Pod Autoscaler (HPA)

Changes workload replicas from CPU, memory, custom, or external metrics.

### Vertical Pod Autoscaler (VPA)

Recommends or changes resource requests according to configured behavior.

### Node/cluster autoscaler

Adds/removes machines when Pods cannot schedule or nodes are underused according to provider/controller logic.

Control loops interact:

~~~text
load -> HPA requests more Pods -> no node capacity
     -> node autoscaler adds node -> image pulls/startup -> ready capacity
~~~

Metric choice, requests, startup time, stabilization, maximum capacity, and downstream limits determine success.

## 24. Availability and Disruptions

Use:

- Multiple replicas
- Topology spread across nodes/zones
- Pod disruption budgets for voluntary disruptions
- Readiness and graceful shutdown
- Capacity headroom/surge
- Anti-affinity where justified
- Control-plane and node recovery

A PodDisruptionBudget limits certain voluntary evictions; it does not protect against node crash, application failure, or all upgrade scenarios.

Also ensure the application/data dependencies are multi-zone. Three Pods across zones do not help if they all require one unavailable database node.

## 25. Observability and Debugging

Observe:

- Workload desired/available/ready replica counts
- Pending Pods and scheduling reasons
- Restart count, exit reason, OOM
- Probe failures
- CPU throttling/memory/node pressure
- Deployment revision and rollout progress
- Service endpoints/network errors
- Volume attach/mount latency
- HPA desired/current replicas and metric availability
- Application SLOs and business outcomes

Useful conceptual workflow:

~~~text
alert -> workload status/events -> application metrics/trace
      -> logs -> node/network/storage only as required
~~~

Cluster health and application health are separate layers.

## 26. Common Failure Modes

| Symptom | Likely areas |
|---|---|
| `Pending` Pod | Insufficient capacity, constraints, PVC, quota |
| `ImagePullBackOff` | Image name/digest, registry auth/network |
| `CrashLoopBackOff` | Process exits, bad config, startup dependency |
| OOM killed | Memory limit/leak/burst |
| Ready but errors | Shallow readiness, app/dependency problem |
| Rollout stuck | New Pods unready, capacity/scheduling, bad image |
| Service no endpoints | Selector mismatch or all Pods unready |
| DNS/network timeout | Service/endpoints, policy, CNI, dependency |
| Volume attach failure | Zone, driver, access mode, provider |
| HPA not scaling | Missing metrics, wrong request/target, max bound |

Backoff is protection against tight retry loops, not root-cause repair.

## 27. When Not to Use Kubernetes

Kubernetes may be excessive when:

- A small team has a few stable workloads.
- Managed serverless/container service meets requirements.
- Platform/on-call capability is limited.
- There is no need for its scheduling/extensibility.
- Cluster overhead and upgrade/security work outweigh benefits.

Simpler options include managed functions, application platforms, or ECS-like orchestrators. Choose the operational model the team can own.

## 28. AWS Example

On Amazon EKS:

- AWS manages the Kubernetes control-plane service.
- Worker compute may use managed node groups, self-managed EC2, or Fargate for supported workloads.
- ECR stores images.
- VPC CNI/network/load-balancer integrations connect workloads.
- EBS/EFS CSI drivers provide persistent storage options.
- IAM roles for service accounts or EKS workload identity provide AWS permissions without static keys.

Managed control plane does not remove responsibility for Kubernetes versions, add-ons, node capacity, workload security, RBAC, network policy, cost, data, and application reliability.

If Kubernetes APIs/ecosystem are not required, compare ECS for a simpler AWS-native orchestration model.

## 29. Kubernetes Checklist

- Workload controller matches stateless/stateful/job lifecycle.
- Image is immutable and pinned by digest.
- Labels/selectors are governed and tested.
- Requests/limits reflect measured use.
- Replicas spread across real failure domains.
- Startup/readiness/liveness have distinct bounded behavior.
- Termination/draining and retry/idempotency are tested.
- Service and ingress/gateway implementation are explicit.
- Config and secret update behavior is understood.
- Storage includes backup, zone, performance, and recovery design.
- ServiceAccount/RBAC/network/runtime policy are least privilege.
- Rollout, HPA, node capacity, telemetry, and business SLOs align.

## 30. Popular Interview Questions

1. **What problem does Kubernetes solve?**  
   Expected answer points: declarative scheduling/reconciliation, self-healing, scaling, discovery, rollout, config/storage integration across container nodes.
2. **What is a Pod?**  
   Expected answer points: smallest schedulable unit; one/more co-located containers sharing network, volumes, lifecycle; ephemeral.
3. **Deployment versus StatefulSet?**  
   Expected answer points: interchangeable stateless replicas/rolling update versus stable identity, ordered behavior, persistent-volume association.
4. **How does Kubernetes self-healing work?**  
   Expected answer points: controllers compare desired/actual state and replace/reschedule failed workload; app/data correctness remains.
5. **Service versus Ingress?**  
   Expected answer points: stable endpoint/load balancing for selected Pods versus external HTTP routing API implemented by controller.
6. **Requests versus limits?**  
   Expected answer points: scheduler reservation/placement versus runtime bound; CPU throttling, memory OOM; requests affect HPA utilization.
7. **Readiness versus liveness versus startup probe?**  
   Expected answer points: traffic eligibility, restart stuck process, protect initialization; avoid dependency restart storms.
8. **How does a rolling update work in Kubernetes?**  
   Expected answer points: Deployment creates new ReplicaSet and replaces old Pods within surge/unavailable; readiness/compatibility/capacity required.
9. **ConfigMap versus Secret?**  
   Expected answer points: non-confidential versus confidential API data; base64 not encryption, RBAC/encryption/external manager/update semantics.
10. **How does HPA work conceptually?**  
    Expected answer points: periodic control loop changes replicas from resource/custom/external metrics; metric, requests, startup and limits matter.
11. **Does a PVC guarantee data safety?**  
    Expected answer points: persistent attachment abstraction only; replication, backup, consistency, zone failover and restore remain.
12. **Why might a Pod remain Pending?**  
    Expected answer points: insufficient requested capacity, affinity/taints, quota, PVC/zone constraints; inspect scheduler events.
13. **What is a Pod disruption budget?**  
    Expected answer points: limits selected voluntary disruptions; not protection from crashes/app failure or guaranteed availability.
14. **When would you avoid Kubernetes?**  
    Expected answer points: few/simple workloads, small ops capacity, managed/serverless alternative; control-plane/platform cost exceeds benefit.
