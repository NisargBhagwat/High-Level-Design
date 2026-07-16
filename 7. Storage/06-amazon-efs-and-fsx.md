# Amazon EFS and Amazon FSx

## 1. Why AWS Has Multiple File Services

"We need shared files" is incomplete. Applications can require very different file systems:

- Linux NFS with elastic capacity
- Windows SMB and Active Directory
- HPC/ML parallel throughput
- NetApp ONTAP features and multiprotocol access
- OpenZFS snapshots/clones and NFS semantics

Amazon EFS provides AWS-native elastic NFS file storage. Amazon FSx provides managed implementations of specific widely used file systems.

## 2. Problem Before Managed File Storage

With local EC2 disks:

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["App 1 + local files"]
    LB --> A2["App 2 + local files"]
```

Users see inconsistent files, instance replacement loses state, and manual synchronization conflicts.

Shared managed file storage:

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["App 1"]
    LB --> A2["App 2"]
    A1 --> F["Managed file system"]
    A2 --> F
```

The service manages the storage servers, namespace availability, and durability according to its deployment type.

## 3. Amazon EFS Overview

Amazon Elastic File System (EFS) provides managed elastic file storage using the NFS protocol for Linux-oriented workloads.

Common uses:

- Shared web/CMS content
- Container persistent shared volumes
- User home directories
- Build/development files
- Shared application configuration/content
- Serverless/compute workloads needing a mounted NFS path

Capacity grows/shrinks with files rather than requiring a fixed block-volume size.

## 4. EFS Architecture

```mermaid
flowchart TB
    C1["EC2/ECS/EKS client in AZ A"] --> M1["EFS mount target AZ A"]
    C2["Client in AZ B"] --> M2["EFS mount target AZ B"]
    M1 --> E["EFS regional file system"]
    M2 --> E
```

Clients normally mount through an EFS mount target reachable in their VPC/AZ. DNS and security groups control network paths; NFS permissions/access points control file identity and paths.

## 5. EFS Regional Versus One Zone

EFS offers deployment/storage choices with different failure-domain and cost behavior:

- Regional file systems store data across multiple Availability Zones according to service design.
- One Zone file systems store data within one Availability Zone and cost less, with lower resilience to complete AZ loss.

Choose One Zone only when data is reproducible, separately protected, or the lower availability/durability boundary meets the requirement.

## 6. EFS Mount Targets

A mount target is a network endpoint in a subnet/AZ used by NFS clients.

Design:

- Create mount targets in relevant Availability Zones.
- Allow NFS traffic from exact client security groups.
- Prefer clients mounting through the local-AZ target to avoid unnecessary cross-AZ paths/cost/latency.
- Configure DNS/resolution and routing.
- Monitor connection/mount failures.

A mount target is not a copy of the files; it is an access endpoint to the file system.

## 7. NFS Semantics

EFS uses NFS and exposes normal file paths, permissions, and file operations supported by the service/protocol.

Applications must still handle:

- Network latency
- Client caching
- Concurrent file writers
- NFS UID/GID identity
- Advisory locks
- Reconnect/retry behavior

Do not assume every local-file workload performs identically over EFS.

## 8. EFS Access Points

An EFS access point provides an application-specific entry into a file system.

It can enforce/configure:

- Root directory for an application
- POSIX user/group identity
- Directory ownership/permissions at creation

```mermaid
flowchart LR
    A["Service A"] --> AP1["Access point /apps/a"]
    B["Service B"] --> AP2["Access point /apps/b"]
    AP1 --> E["One EFS file system"]
    AP2 --> E
```

Access points improve isolation and identity consistency, but IAM/network/file permissions must all be designed.

## 9. EFS Storage Classes

EFS provides classes for frequent and less-frequent access, including Standard, Infrequent Access, and Archive options according to file-system type/current service support.

Lifecycle management can move files based on access behavior.

Evaluate:

- First-byte latency
- Access charges
- File size/access distribution
- Required availability
- Whether frequent metadata access triggers costs/behavior
- Transition-back policy

Keep hot application binaries/configuration in the low-latency class when needed.

## 10. EFS Performance Mode

Current EFS documentation distinguishes:

- General Purpose: default/lowest per-operation latency and recommended for most workloads.
- Max I/O: previous-generation mode for certain highly parallel workloads, with higher per-operation latency and compatibility limitations.

Choose based on current AWS guidance and test the actual metadata/data access pattern. Do not select a high-parallelism label while ignoring latency.

## 11. EFS Throughput Modes

Current EFS throughput modes include:

- Elastic: automatically adjusts for spiky/unpredictable workloads.
- Provisioned: specify throughput for predictable requirements independent of stored size.
- Bursting: throughput baseline/credits relate to stored data and service behavior.

The best mode depends on average-to-peak ratio, workload predictability, duration, and cost.

## 12. EFS Performance Characteristics

EFS performance depends on:

- File-system type
- Performance/throughput mode
- File size and operation type
- Number of clients/concurrency
- Client network and NFS behavior
- Metadata versus sequential data workload
- Storage class
- Cross-AZ network path

Opening one tiny file at a time serially can be slow even if aggregate throughput capacity is high.

## 13. EFS Small-File and Metadata Workloads

Symptoms:

- Slow recursive listing
- Slow package extraction/builds
- High metadata-operation latency
- Low MB/s despite many calls

Mitigations:

- Parallelize safely
- Reduce repeated `stat`/open/close
- Bundle immutable tiny files
- Cache dependencies locally
- Partition directories
- Choose a database/object design for tiny records
- Benchmark exact workload and current throughput mode

## 14. EFS Security

Layers include:

- VPC/subnet routing
- Mount-target security groups
- IAM authorization through supported mount mechanisms
- EFS file-system policy
- Access points
- POSIX UID/GID and file mode
- Encryption in transit
- Encryption at rest/KMS

Do not allow NFS from an entire VPC merely for convenience. Restrict client security groups and application paths/identity.

## 15. EFS Backup and Replication

Protect EFS using supported mechanisms such as:

- AWS Backup
- EFS replication for applicable regional/one-zone use cases
- Application/file copy for specific workflows

Replication supports availability/DR copies, while backups preserve time-separated recovery points. Recursive deletion can propagate to a replica, so isolated retained backups remain valuable.

Test permissions, access-point paths, and application behavior after restore.

## 16. EFS Failure Scenarios

### EC2 client fails

Replacement client mounts the same file system; application locks/temporary files may require recovery.

### Mount target/network path fails

Clients may hang/retry/error based on NFS mount settings. Multi-AZ network design and testing matter.

### Regional EFS workload loses one AZ

Clients in healthy AZs can continue according to regional service architecture; replace compute/mount path and validate application.

### One Zone AZ fails

File system can be unavailable/lost according to failure boundary; restore/replica strategy must meet requirement.

### Recursive delete/ransomware

Use least privilege, replication understanding, backups, retention isolation, and restore testing.

## 17. When EFS Is a Good Fit

- Linux applications require shared NFS paths.
- Capacity is unpredictable and should scale automatically.
- Many compute instances/containers need shared files.
- Regional multi-AZ file availability is desired.
- Workload tolerates network-file latency.

## 18. When EFS Is Not a Good Fit

- Lowest-latency database block storage is required.
- Windows SMB/AD semantics are required.
- HPC needs extreme parallel scratch throughput and Lustre semantics.
- Data is immutable media/log/archive better suited to S3.
- Application can become stateless using object storage/database.

## 19. Amazon FSx Overview

Amazon FSx provides managed file systems based on specific established technologies:

- FSx for Windows File Server
- FSx for Lustre
- FSx for NetApp ONTAP
- FSx for OpenZFS

Each has different protocols, features, deployment choices, and workload fit. "Use FSx" is not a complete decision.

## 20. FSx for Windows File Server

Designed for Windows file workloads with SMB and Windows ecosystem integration.

Typical capabilities/use cases:

- SMB file shares
- Microsoft Active Directory integration
- Windows ACLs
- User shares/home directories
- Windows application migration
- Microsoft SQL Server shared-file use cases only where supported

Choose deployment/throughput/storage from availability and workload. Validate AD/DNS dependencies as part of DR.

## 21. FSx for Lustre

Lustre is a high-performance parallel file system for workloads such as:

- Machine learning training
- HPC and simulation
- Financial modeling
- Media processing
- Large-scale analytics

```mermaid
flowchart LR
    S["S3 dataset"] <--> L["FSx for Lustre"]
    L --> C1["Compute node 1"]
    L --> C2["Compute node 2"]
    L --> C3["Compute node 3"]
```

It provides a POSIX-style file interface and high aggregate throughput. S3 data-repository integration can connect durable object datasets with a high-performance active file system.

## 22. Lustre Scratch Versus Persistent Thinking

HPC file systems may be used as:

- Temporary scratch/processing layer that can be recreated from S3.
- Persistent file system requiring backups/replication according to deployment.

Clarify source of truth:

- If S3 is source, losing temporary Lustre means rebuild time, not data loss.
- If Lustre contains unique results, export/checkpoint them durably.

Performance without lifecycle design can lose expensive computation.

## 23. FSx for NetApp ONTAP

Managed ONTAP is suited to organizations/applications needing NetApp ecosystem capabilities, which can include multiprotocol access and enterprise data-management features according to selected configuration.

Use cases:

- Migrating ONTAP workloads
- NFS/SMB/iSCSI requirements
- Snapshots/clones/tiering/deduplication features
- Enterprise application/file shares
- Hybrid/on-premises integration

The richer feature set adds design and cost dimensions; use it when those semantics are requirements.

## 24. FSx for OpenZFS

Managed OpenZFS is suited to NFS applications and ZFS-oriented migrations/features.

Use cases:

- Linux/Unix NFS workloads
- Low-latency file operations
- ZFS snapshots/clones/data-management behavior
- On-premises ZFS migration
- Development/test clones

Current AWS documentation describes NFS protocol support across Linux, Windows, and macOS clients. Validate workload-specific protocol and deployment details.

## 25. Protocol Decision

| Requirement | Starting choice |
|---|---|
| General elastic Linux NFS | EFS |
| Windows SMB + AD/ACL | FSx for Windows File Server |
| HPC/ML parallel POSIX throughput | FSx for Lustre |
| ONTAP feature/multiprotocol ecosystem | FSx for NetApp ONTAP |
| OpenZFS/NFS migration and ZFS features | FSx for OpenZFS |

Protocol is necessary but not sufficient. Also compare latency, throughput, HA, capacity, backup, and cost.

## 26. Workload Decision Matrix

| Workload | Likely AWS service | Why |
|---|---|---|
| WordPress fleet shared uploads | EFS or redesign to S3 | NFS compatibility; S3 better for immutable media after app change |
| Windows departmental share | FSx for Windows | SMB, AD, Windows ACLs |
| ML training over TB/PB dataset | FSx for Lustre + S3 | Parallel file throughput + durable object source |
| Existing NetApp enterprise app | FSx for ONTAP | Familiar data-management/protocol features |
| ZFS application migration | FSx for OpenZFS | Managed ZFS/NFS semantics |
| EC2 PostgreSQL data disk | EBS, not generic file share | Low-latency block + database replication |
| Static videos and logs | S3, not file share | Object scale/lifecycle/CDN/analytics |

## 27. EFS Versus FSx

### EFS

- AWS-native elastic NFS
- Simple capacity scaling
- General Linux shared-file workloads
- Throughput modes and lifecycle classes

### FSx

- Managed named file-system technologies
- Protocol/features tuned to Windows, Lustre, ONTAP, or OpenZFS
- Often chosen for compatibility or specialized performance/data management

Choose the simplest service that satisfies actual file semantics and SLOs.

## 28. EFS/FSx Versus S3

```mermaid
flowchart LR
    Q{"Need mount, partial writes, rename, locks?"}
    Q -->|"Yes"| F["EFS / suitable FSx"]
    Q -->|"No, whole immutable blobs"| S["S3"]
```

S3 generally wins for:

- Media/static assets
- Backups/archive
- Logs/data lake
- CDN origin
- Massive namespace/capacity

File services win when application file semantics are non-negotiable.

## 29. Migrating From Local File Server

Plan:

1. Inventory protocols, ACLs, file count/size, links, locks, change rate.
2. Measure throughput and metadata operations.
3. Select compatible managed file service.
4. Establish network, DNS, identity, encryption.
5. Bulk copy and checksum.
6. Incremental synchronization/change freeze.
7. Cut clients over.
8. Validate permissions, locks, latency, backup.
9. Keep rollback window.

Copying bytes alone does not migrate identity, ACL, open-file, and application semantics.

## 30. Hybrid On-Premises Access

Network file systems can be accessed over private connectivity when supported.

Analyze:

- WAN latency and packet loss
- Protocol chattiness
- Bandwidth
- Identity/DNS/AD dependencies
- Cache/offline behavior
- Data-transfer cost
- Failure when private link is down

For bulk datasets, staged copy/cache may outperform remote file operations over a long-distance WAN.

## 31. Containers and Kubernetes

Shared file services can back container volumes through supported CSI/integration drivers.

Use cases:

- Multiple pods need `ReadWriteMany` content.
- Existing application needs mounted NFS/SMB.

Watch:

- UID/GID and access-point mapping
- Mount lifecycle during node replacement
- Pod concurrency/lock semantics
- Throughput concentration
- Whether a stateless/object-store redesign is better

## 32. Performance Testing

Test production-like:

- File-size distribution
- Open/stat/list/create/delete rate
- Sequential/random reads/writes
- Number of clients
- Concurrent writers/locks
- NFS/SMB mount/client versions
- Cross-AZ or hybrid network path
- Cold versus cached reads
- Backup and scan workload

A single large-file throughput benchmark misses metadata-heavy behavior.

## 33. Availability Design

For any EFS/FSx deployment ask:

- Multi-AZ/regional or single-AZ?
- What metadata/data copies exist?
- Failover time and client behavior?
- Does DNS endpoint change?
- What happens to locks/open handles?
- Are AD/DNS/network dependencies redundant?
- What backup/replica handles regional corruption/outage?
- What is application behavior while the file system is unavailable?

## 34. Backup and Restore

Use AWS Backup or service-specific snapshots/backups/replication as supported.

Test:

- Whole file system restore
- Individual file restore where needed
- Permissions/ACL/UID/GID
- Access points/shares/exports
- Application consistency for open files
- Restore capacity/throughput and RTO
- Cross-account/region recovery

Back up configuration and identity dependencies, not only file bytes.

## 35. Cost Model

Potential cost dimensions:

- Stored capacity by tier/type
- Provisioned SSD/capacity
- Throughput capacity/mode
- Access charges for colder tiers
- Backups/snapshots
- Cross-AZ/data transfer
- Replication
- Licenses/features embedded in managed file systems
- Idle persistent HPC capacity

EFS elasticity does not mean every access pattern is cheapest. FSx may provision capacity/throughput differently. Model with real data and peak duration.

## 36. Monitoring

Monitor:

- Read/write bytes and operations
- Data and metadata latency
- Throughput/IOPS utilization
- Burst credit/balance where applicable
- Client connections/mount errors
- Capacity/file count
- Hot directories/files
- Storage-class access
- Replication lag/status
- Backup success/age/restore duration
- Network/AD/DNS dependencies

For EFS, current CloudWatch metrics such as throughput utilization and `PercentIOLimit` can help identify limits depending on mode.

## 37. Failure Scenarios

### Shared file system slows every app replica

One dependency/namespace is a blast radius. Identify metadata versus throughput issue; isolate workloads or scale/change mode.

### More clients reduce performance

Hot locks/files/directories or client-network caps can dominate. Parallelism only helps independent operations.

### Files are accessible but permissions changed after migration

UID/GID, ACL, AD, or access-point mapping was not preserved. Validate identity end to end.

### HPC job completes but result is lost

Result remained only on temporary scratch. Export/checkpoint to durable source such as S3.

### Backup restores bytes but application fails

Shares, access points, identity, DNS, configuration, or consistent application state were missing. Test full service recovery.

## 38. Common Misconceptions

### "EFS is S3 mounted as NFS"

No. EFS is a file system with NFS semantics; S3 is object storage with different APIs and behavior.

### "EFS capacity is elastic, so throughput is unlimited"

Throughput/IOPS modes, workload, clients, and service limits still matter.

### "FSx is one file system"

FSx is a family: Windows File Server, Lustre, ONTAP, and OpenZFS.

### "Lustre should store every application file"

It is specialized for parallel high-performance workloads, often paired with durable S3 datasets.

### "One shared file system always simplifies architecture"

It can centralize state, contention, security, and failure. Split or choose object/database storage when appropriate.

## 39. Design Checklist

- Exact protocol/semantics: NFS, SMB, Lustre, ONTAP, OpenZFS?
- Linux/Windows/HPC/enterprise migration requirements?
- File count, size distribution, directory structure?
- Data versus metadata IOPS and latency?
- Number of clients and concurrent writers?
- Regional/multi-AZ or single-zone boundary?
- Throughput/performance mode and sustained peak?
- Mount targets/network/cross-AZ paths?
- UID/GID, AD, ACL, access points, shares?
- Encryption in transit/at rest and key policies?
- Source of truth in S3-file hybrid workflow?
- Backup, replication, retention, and application consistency?
- Restore of bytes plus identity/configuration tested?
- Cost from capacity, throughput, tier access, transfer, backups?
- Can the app use object storage/database and become stateless?

## 40. Official References

- [Amazon EFS performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [Amazon FSx documentation](https://docs.aws.amazon.com/fsx/)
- [FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)
- [FSx for OpenZFS](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is-fsx.html)

## 41. Interview Summary

EFS is elastic managed NFS for general Linux shared-file workloads, with regional and one-zone choices, access points, storage classes, and throughput modes. FSx is a family of managed file systems: Windows File Server for SMB/AD, Lustre for parallel HPC/ML, NetApp ONTAP for its enterprise/multiprotocol ecosystem, and OpenZFS for ZFS/NFS workloads. Select from required protocol and semantics first, then file count/metadata load, throughput, latency, failure domain, identity, backup, and cost. Use S3 instead when data is immutable media/log/archive/lake content, and EBS for low-latency single-host block/database needs.

## 42. Popular Interview Questions

### 1. What is Amazon EFS?

Expected answer points:

- Managed elastic NFS file storage, commonly shared by Linux compute.
- Service manages namespace/capacity; clients mount through network targets.

### 2. EFS versus EBS?

Expected answer points:

- EFS is shared NFS file service; EBS is zonal block device normally one host.
- Shared files versus boot/database disk.

### 3. EFS versus S3?

Expected answer points:

- EFS offers mount, partial writes, rename/locks; S3 offers object API and massive immutable scale.
- Choose semantics, latency, distribution, and cost.

### 4. What are EFS throughput modes?

Expected answer points:

- Elastic, Provisioned, and Bursting in current service.
- Match unpredictability, sustained demand, stored size/credits, and cost.

### 5. What is an EFS access point?

Expected answer points:

- Application-specific root/identity entry to one file system.
- Helps path and POSIX identity isolation; network/IAM/file policy still applies.

### 6. What are the Amazon FSx variants?

Expected answer points:

- Windows File Server, Lustre, NetApp ONTAP, OpenZFS.
- Each serves different protocol, compatibility, and performance needs.

### 7. When use FSx for Lustre with S3?

Expected answer points:

- S3 as durable scalable dataset, Lustre as high-throughput POSIX working layer for HPC/ML.
- Export/checkpoint unique results and define source of truth.

### 8. How do you secure EFS?

Expected answer points:

- Mount-target SG/network, file-system/IAM policy, access points/POSIX identity.
- TLS mount, at-rest encryption/KMS, least privilege.

### 9. Why can a shared file system be slow with many small files?

Expected answer points:

- Metadata/open/stat/network round trips dominate data bytes.
- Bundle/cache/partition, reduce calls, choose different store or mode.

### 10. How do you make a managed file workload recoverable?

Expected answer points:

- Correct multi-AZ/deployment choice, service replication plus retained backups.
- Restore-test bytes, permissions, shares/access points, identity, network, and application consistency.

