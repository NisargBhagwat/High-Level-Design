# Containers

## 1. What a Container Is

A container is an isolated process, or group of processes, that runs from a packaged filesystem image with explicit runtime configuration and resource controls.

It is not a small virtual machine. Containers normally share the host operating-system kernel while receiving isolated views of processes, networking, filesystems, users, and other resources.

~~~text
image + command + configuration + resource/security policy
                         |
                         v
                  running container
~~~

## 2. The Problem Before Containers

Applications deployed directly to servers often depend on:

- A particular language/runtime version
- Operating-system packages
- Native libraries
- Files at known paths
- Environment variables
- Startup commands and users

Several applications on one host can require conflicting versions. A release may work on a developer laptop but fail on a server whose configuration drifted.

Virtual machines improve isolation but package a complete guest operating system, making them heavier to build, start, distribute, and densely schedule.

Containers package application dependencies into a standard artifact while using the host kernel efficiently.

## 3. Container Image vs Container

### Image

An immutable, layered package containing application code, runtime, libraries, filesystem content, and default metadata.

### Container

A running instance of an image with:

- Writable container layer
- Process ID and lifecycle
- Network identity
- Mounted storage
- Runtime configuration
- Resource limits
- Security policy

One image can create many containers. Changing a running container does not change the original image.

## 4. Isolation Mechanisms

On Linux, common building blocks include:

- **Namespaces:** isolate process IDs, mounts, networking, hostnames, users, and IPC.
- **Control groups (cgroups):** account for and limit CPU, memory, process, and I/O resources.
- **Capabilities:** divide root privileges into smaller privileges.
- **Seccomp:** restrict available system calls.
- **Mandatory access controls:** policies such as SELinux or AppArmor.
- **Layered filesystems:** reuse read-only image layers with a writable container layer.

The container engine and runtime configure these mechanisms. Isolation strength depends on kernel, runtime, configuration, and workload behavior.

## 5. Containers vs Virtual Machines

~~~mermaid
flowchart TB
    subgraph VM["Virtual machines"]
      HV["Hypervisor"] --> G1["Guest OS + App A"]
      HV --> G2["Guest OS + App B"]
    end
    subgraph CT["Containers"]
      H["Host OS kernel"] --> R["Container runtime"]
      R --> C1["Container A"]
      R --> C2["Container B"]
    end
~~~

| Property | Container | Virtual machine |
|---|---|---|
| Kernel | Usually shares host kernel | Own guest kernel |
| Startup | Usually seconds or less | Usually slower |
| Artifact size | Usually smaller | Usually larger |
| Density | Higher | Lower |
| Isolation boundary | Process/kernel mechanisms | Hypervisor/guest boundary |
| OS flexibility | Must match compatible kernel family | Can run different guest OS |
| Operational unit | Image and container | Machine image and VM |

Containers and VMs are commonly combined: containers run inside VMs, gaining VM-level tenant/host isolation plus container packaging and scheduling.

## 6. Core Runtime Architecture

~~~mermaid
flowchart LR
    D["Developer / CI"] -->|"build and push"| REG[("Image registry")]
    ORCH["Scheduler / operator"] -->|"desired workload"| N["Node"]
    N -->|"pull by digest"| REG
    N --> CR["Container runtime"]
    CR --> C["Container process"]
    C --> V[("Volume / external data")]
    C --> NET["Service network"]
~~~

Components:

- Image builder
- Registry
- Scheduler/orchestrator
- Host/node operating system
- Container runtime
- Network and storage integrations
- Observability and security controls

Docker can provide a local build/run workflow. Kubernetes, ECS, and similar platforms orchestrate many containers.

## 7. Benefits

- Consistent application and dependency packaging
- Faster startup and higher density than many VM-only designs
- Immutable, versioned deployment artifacts
- Process and resource isolation
- Easier horizontal replacement and scaling
- Portability across compatible runtimes
- Reproducible CI/test/production environments
- Clear unit for scanning, signing, promotion, and rollback

These benefits are conditional. Host kernel, CPU architecture, external services, storage, network, and platform configuration still affect behavior.

## 8. Limitations and New Problems

- Shared-kernel risk and weaker isolation than a VM in many threat models
- Image vulnerabilities and software supply-chain risk
- Ephemeral writable filesystem
- Networking and persistent-storage complexity
- Resource throttling and out-of-memory termination
- More short-lived instances to observe
- Image/registry availability becomes part of startup
- Stateful workloads need careful identity and storage design
- Orchestration adds control-plane complexity

Containers solve packaging and process isolation. They do not solve application architecture, data consistency, deployment safety, or service ownership automatically.

## 9. Immutable Artifact Principle

Build once and promote the same image digest:

~~~text
commit -> image digest sha256:abc...
              |-> test
              |-> staging
              `-> production
~~~

Do not rebuild separately for each environment. Separate:

- **Artifact:** code and runtime dependencies
- **Configuration:** non-secret environment behavior
- **Secrets:** confidential credentials and keys

Using a digest guarantees the artifact bytes. Tags are useful labels but can be moved unless registry policy prevents it.

## 10. Container Lifecycle

Typical lifecycle:

1. Runtime pulls image layers.
2. Creates namespaces, resource controls, mounts, and networking.
3. Starts configured entry process.
4. Platform checks startup and readiness.
5. Load balancer sends traffic.
6. Runtime monitors process exit and resource use.
7. During shutdown, platform removes new traffic and sends a termination signal.
8. Application drains, flushes bounded work, and exits before grace deadline.
9. Runtime force-kills if deadline expires.

Applications must treat termination as normal. Autoscaling, node maintenance, and deployments routinely replace containers.

## 11. PID 1 and Signal Handling

The configured entry process is commonly PID 1 inside the container. It must:

- Receive and handle termination signals
- Stop accepting new work
- Drain in-flight requests/jobs
- Reap orphaned child processes when applicable
- Exit with meaningful status

Shell wrappers can accidentally swallow signals. Use an execution-form command or an init process where required.

Shutdown sequence:

~~~text
mark unready -> stop new traffic -> SIGTERM -> drain -> exit
                                      |
                                      `-> deadline -> SIGKILL
~~~

## 12. Stateless and Stateful Containers

### Stateless application container

Stores durable state outside the container:

- Database
- Distributed cache
- Object storage
- Message broker
- Persistent volume when files are required

It can be replaced and horizontally scaled more easily.

### Stateful workload

May require:

- Stable identity
- Persistent volume
- Ordered startup/shutdown
- Replication/quorum
- Backup and restore
- Data-aware scheduling

Containers can run databases, but containerization does not make state disposable. Production teams often use managed databases unless they can operate stateful systems reliably.

## 13. Filesystem and Persistence

The writable container layer is normally ephemeral:

~~~text
container deleted -> writable layer deleted
~~~

Use:

- **Image layer:** immutable application files
- **Writable layer:** temporary runtime files only
- **Temporary memory/disk volume:** scratch data
- **Persistent volume:** files that must survive replacement
- **Object/database service:** durable shared application data

Do not store uploads, logs, or database data only in the writable layer.

## 14. Networking

A container receives a network namespace and interfaces according to the runtime/platform.

Concepts:

- Container port: process listens inside the container network.
- Published/host port: maps host traffic to a container.
- Service/virtual address: stable destination for changing containers.
- Network policy/firewall: controls permitted traffic.
- DNS/service discovery: maps logical names to endpoints.

`EXPOSE 8080` in an image is metadata; actual publishing/routing is runtime configuration.

## 15. Resource Requests and Limits

Containers share host resources. Define expected and maximum use.

### CPU

CPU is often compressible: a container over its quota is throttled rather than killed. Excessive throttling raises latency.

### Memory

Memory is generally incompressible. Exceeding the effective limit can trigger out-of-memory termination.

### Requests/reservations

Tell a scheduler what capacity must be available.

### Limits

Bound usage and blast radius.

Bad values cause:

- Request too high: poor density and unschedulable workloads.
- Request too low: overpacked nodes and noisy-neighbor failures.
- CPU limit too low: throttling and tail latency.
- Memory limit too low: repeated termination.
- No limit: one process can affect neighbors.

Base values on load tests and production percentiles, then monitor throttling, working set, termination, and node pressure.

## 16. Health and Readiness

Distinct checks:

- **Startup:** initialization completed.
- **Liveness:** process is stuck and should be restarted.
- **Readiness:** instance can receive new work.

A restart does not repair an unavailable shared database. Making liveness depend on every dependency can restart an entire fleet during a dependency outage.

Health checks need bounded execution, thresholds, and separate metrics. Readiness should become false before shutdown draining.

## 17. Logging and Observability

Application containers usually write structured logs to standard output/error. A node/platform agent collects and ships them.

Include:

- Service and version
- Environment, region, zone
- Container/workload identity
- Request/trace/correlation IDs
- Structured severity and event

Collect:

- CPU usage/throttling
- Memory working set and OOM termination
- Restarts and exit codes
- Filesystem/network I/O
- Startup/readiness time
- Image pull time/failure
- Application golden signals

Do not rely on entering a short-lived container and reading local files after an incident.

## 18. Image Layers and Size

Images contain content-addressed layers. Nodes can reuse common layers, improving transfer and storage efficiency.

Smaller images generally:

- Pull faster
- Consume less registry/node storage
- Reduce included attack surface

But "smallest possible" is not the only goal. The image still needs:

- Required CA certificates/timezone/runtime data
- Debugging approach that does not modify production image casually
- Supported, patched base
- Correct user and permissions

Use multi-stage builds to keep compilers and build dependencies out of the runtime image.

## 19. Image Supply-Chain Security

Production controls may include:

- Minimal trusted base images
- Pinned versions/digests
- Dependency and image vulnerability scanning
- Software bill of materials (SBOM)
- Provenance/attestation
- Image signing and admission verification
- Registry access control and immutability
- Patch/rebuild automation
- Secret scanning

Scanning at build time is not enough: a previously clean image can become vulnerable when a new CVE is disclosed. Continuously inventory deployed digests and rebuild patched images.

## 20. Runtime Security

- Run as non-root when possible.
- Drop unnecessary Linux capabilities.
- Use read-only root filesystem where practical.
- Restrict writable mounts.
- Apply seccomp/MAC profiles.
- Avoid privileged mode and host namespace/mount access.
- Use workload identity instead of embedded cloud keys.
- Restrict outbound and inbound network paths.
- Keep host kernel/runtime patched.
- Separate untrusted workloads with stronger isolation where required.

Anyone able to start a privileged container or mount host paths may effectively control the host.

## 21. One Process, Sidecars, and Init Containers

"One process per container" is a guideline for lifecycle clarity, not a kernel rule.

### Main container

Owns the workload's primary lifecycle.

### Init container

Runs to completion before the main workload, for bounded setup such as fetching generated configuration or performing a precondition check.

### Sidecar

Runs beside the application for a closely coupled concern such as a local proxy or agent.

Costs of sidecars:

- Extra CPU/memory and startup ordering
- Shared failure/readiness questions
- More upgrades and vulnerabilities
- Hidden per-instance cost

Do not add a sidecar when a node-level agent or shared service is more appropriate.

## 22. Multi-Architecture Images

CPU architectures such as `amd64` and `arm64` require compatible binaries.

An image index can map one logical image reference to architecture-specific manifests. Test every supported architecture; native dependencies and build scripts may differ.

Pinning a digest may pin the index or an architecture-specific manifest depending on tooling. Record what the deployment actually resolves.

## 23. Failure Modes

| Failure | Typical cause | Response |
|---|---|---|
| Image pull failure | Bad reference, registry/auth/network | Immutable reference, replicated/available registry, alert |
| Crash loop | Bad command/config/dependency/startup | Backoff, logs/events, validate before rollout |
| OOM killed | Leak, burst, low limit | Profile, correct limit/request, load protection |
| CPU throttling | Low quota or overload | Measure throttling, right-size/scale |
| Readiness flap | Expensive/fragile check | Simplify check, thresholds, dependency policy |
| Data loss | State in writable layer | External durable store/volume and backup |
| Stuck termination | Signal not handled/long work | Drain protocol, bounded work, sufficient grace |
| Node compromise | Privilege/runtime/kernel weakness | Least privilege, patching, isolation, detection |

## 24. When Containers Are Not Necessary

Containers may add little value for:

- A simple function/serverless workload already packaged by the platform
- A legacy application tightly bound to a specific machine/driver
- Small systems with a stable VM deployment and no packaging conflict
- Workloads needing a different kernel or strong VM boundary

Choose based on packaging, scheduling, isolation, and operations, not fashion.

## 25. AWS Example

Cloud-neutral concepts map to:

- Amazon ECR: image registry
- Amazon ECS: container orchestration
- Amazon EKS: managed Kubernetes control plane
- AWS Fargate: serverless container compute for ECS/EKS use cases
- EC2: container hosts when node control is required
- EBS/EFS/S3/RDS: persistent data outside ephemeral container filesystems
- CloudWatch/OpenTelemetry: logs, metrics, and traces

One possible path:

~~~text
CI builds/scans/signs image -> ECR digest
ECS/EKS deploys digest -> load balancer health/readiness
workload identity -> RDS/S3/queue
logs/metrics/traces -> observability backend
~~~

## 26. Container Design Checklist

- Image is immutable, versioned, and promoted by digest.
- Build does not contain secrets.
- Runtime user and filesystem permissions are minimal.
- CPU/memory requests and limits are evidence-based.
- Durable state is outside the writable container layer.
- Startup, readiness, and liveness have distinct purposes.
- Termination signals and graceful draining are tested.
- Logs go to platform collection and include version/context.
- Image has SBOM, scanning, provenance/signing policy.
- Registry and image pull failure are capacity/recovery planned.
- Network and workload identity follow least privilege.
- Multi-architecture and stateful behavior are explicit where applicable.

## 27. Popular Interview Questions

1. **What is a container?**  
   Expected answer points: isolated process using host kernel, packaged image, namespaces/cgroups, runtime config and resource/security policy.
2. **Container versus image?**  
   Expected answer points: immutable layered package versus running instance with process, writable layer, mounts, network, and limits.
3. **Container versus virtual machine?**  
   Expected answer points: shared host kernel and higher density/startup versus guest OS and generally stronger/separate kernel boundary.
4. **What problems do containers solve?**  
   Expected answer points: consistent dependency packaging, immutable artifact, isolation, portability across compatible runtimes, scheduling/scaling.
5. **Are containers secure by default?**  
   Expected answer points: no; shared-kernel/runtime configuration matters; non-root, capabilities, seccomp, read-only, patching, stronger isolation when needed.
6. **Why should containers be stateless?**  
   Expected answer points: replacement/autoscaling are normal; durable state must survive instance deletion in external stores/volumes.
7. **What happens when a container exceeds memory or CPU limits?**  
   Expected answer points: memory may cause OOM termination; CPU generally throttles; both affect availability/latency.
8. **Why is PID 1 behavior important?**  
   Expected answer points: receives signals, drains gracefully, reaps children; wrappers can swallow signals and force termination.
9. **Why deploy by image digest rather than `latest`?**  
   Expected answer points: immutable exact bytes, reproducible rollout/rollback, avoids tag mutation and mixed versions.
10. **What are startup, readiness, and liveness checks?**  
    Expected answer points: initialization complete, accept new traffic, restart stuck process; avoid dependency-driven restart storms.
11. **What is a sidecar and what does it cost?**  
    Expected answer points: co-scheduled supporting container; local proxy/agent benefit with resource, lifecycle, failure, and upgrade complexity.
12. **How do you secure the image supply chain?**  
    Expected answer points: trusted minimal base, pin, scan continuously, SBOM, provenance/signing, registry policy, patch/rebuild deployed digests.
