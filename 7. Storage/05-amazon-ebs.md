# Amazon EBS

## 1. What Amazon EBS Is

Amazon Elastic Block Store (EBS) provides persistent block-level volumes for Amazon EC2.

After attachment, an EBS volume appears to the instance as a block device. The operating system can format and mount it, or a database can use it as supported storage.

Common uses:

- EC2 boot/root volumes
- Database data and transaction logs
- Application file systems dedicated to an instance
- Low-latency random I/O workloads
- Persistent state that must survive instance replacement

## 2. Problem It Solves

EC2 instance-store disks are tied to the host/instance lifecycle. EBS separates persistent disk from compute:

```mermaid
flowchart LR
    EC2A["EC2 instance A"] --> EBS["EBS volume in AZ A"]
    EC2A -. "terminate/fail" .-> X["Gone"]
    EC2B["Replacement EC2 in AZ A"] --> EBS
```

The volume can persist independently, be detached/reattached where supported, resized, snapshotted, and restored.

## 3. Zonal Scope

An EBS volume is created in an Availability Zone and attaches to EC2 instances in that same Availability Zone.

Consequences:

- A volume in `ap-south-1a` cannot be directly attached to an instance in `ap-south-1b`.
- Moving data to another zone normally uses a snapshot/volume creation, copy, or application replication workflow.
- EBS internal durability does not turn a single database node into multi-AZ architecture.

This is one of the most important interview facts about EBS.

## 4. Architecture Mental Model

```mermaid
flowchart TB
    A["Application"] --> OS["OS / database"]
    OS --> NV["EC2 EBS interface"]
    NV --> V["EBS volume"]
    V --> R1["Replicated storage within AZ"]
    V --> R2["Replicated storage within AZ"]
```

AWS manages storage-device redundancy in the Availability Zone. The application still manages file system, database consistency, multi-AZ replication, and backups.

## 5. Volume Lifecycle

Conceptually:

1. Create empty volume or from snapshot.
2. Attach to instance in same AZ.
3. Partition/format/mount if new.
4. Store data.
5. Modify size/performance when supported.
6. Snapshot for recovery.
7. Detach safely or delete according to lifecycle.

Root volumes can be configured to delete on instance termination. Data volumes have independent delete-on-termination settings that must be reviewed.

## 6. EBS Volume Types

AWS provides SSD and HDD families designed for different patterns.

### General-purpose SSD

Common balanced choice for boot, applications, development, and many databases. Performance/cost configuration varies by generation.

### Provisioned-IOPS SSD

For latency-sensitive/high-IOPS workloads needing stronger performance provisioning, commonly critical databases.

### Throughput-optimized HDD

For large sequential throughput workloads, not small random database I/O.

### Cold HDD

For less-frequently accessed sequential workloads with lower cost and lower performance.

Always check current AWS limits/features rather than memorizing numbers.

## 7. Choosing a Volume Type

Ask:

- Random or sequential access?
- Average/peak IOPS?
- Average I/O size?
- Required throughput?
- p99 write/fsync latency?
- Read/write ratio?
- Database/vendor requirements?
- Cost and burst behavior?

SSD suits small random I/O; HDD suits large sequential throughput. HDD is generally unsuitable for boot volumes and random OLTP patterns.

## 8. Capacity, IOPS, and Throughput Are Separate

A workload can hit:

- Capacity limit: no free blocks
- IOPS limit: too many operations
- Throughput limit: too many bytes/sec
- Instance EBS bandwidth/IOPS limit
- Latency/queueing limit

Provisioning a larger volume may change performance for some types, while others allow IOPS/throughput settings independently. Validate the exact current volume type.

## 9. Performance Example

Database workload:

```text
peak reads          = 8,000 IOPS at 16 KB
peak writes         = 4,000 IOPS at 16 KB
total               = 12,000 IOPS
raw throughput      = about 187.5 MiB/s
target headroom     = 40%
```

Then check:

- Volume IOPS/throughput configuration
- EC2 instance EBS limit
- WAL/checkpoint bursts
- Queue depth and p99 latency
- Read replicas/backups sharing capacity

## 10. EC2 Instance Limit

The EC2 instance has its own EBS bandwidth and IOPS capabilities. A high-performance volume attached to a smaller instance may be capped by the instance.

When scaling storage performance:

1. Check application demand.
2. Check file system/database.
3. Check EBS volume metrics/config.
4. Check instance EBS limits.
5. Check network/CPU/queue.

## 11. Bursting and Sustained Performance

Some volume/instance configurations can burst above baseline using credits or documented behavior.

A benchmark lasting five minutes may pass, while a one-hour production backup depletes burst capacity and slows down.

Capacity planning must separate:

- Baseline sustainable performance
- Burst performance
- Burst duration/credit recovery
- Peak business duration

## 12. File System and Mounting

For a new data volume:

- Identify the device safely.
- Create partition if desired.
- Format with supported file system.
- Mount by stable UUID/device mapping.
- Configure ownership/permissions.
- Set controlled boot-time mount behavior.

Never format a restored or existing volume accidentally. Automation must distinguish blank devices from devices containing data.

## 13. Flush and Durability

Databases depend on the complete chain honoring flush/barrier semantics:

```text
database WAL -> OS/file system -> EBS -> durable acknowledgement
```

Use supported file-system and database settings. Benchmark modes that disable synchronization can produce misleading performance and data-loss risk.

## 14. Resizing a Volume

For supported current volumes, EBS can often modify size/type/IOPS/throughput while in use.

But two steps remain:

1. Modify EBS volume.
2. Extend partition/file system or database allocation.

Monitor modification progress/performance. Test application/file-system support and keep a backup before risky changes.

Shrinking generally requires migration to a smaller new volume/file system.

## 15. EBS Snapshots

An EBS snapshot is a point-in-time block-level copy used to restore volumes.

AWS stores snapshot data in S3-managed infrastructure, but users do not access it as a normal S3 object/bucket.

Snapshots are incremental internally: after the first, only changed blocks need additional storage. Each snapshot still represents enough information to restore the logical volume at that recovery point.

## 16. Snapshot Chain Behavior

Conceptual changed-block storage:

```mermaid
flowchart LR
    V0["Volume blocks at T0"] --> S1["Snapshot S1"]
    S1 -->|"changed blocks"| S2["Snapshot S2"]
    S2 -->|"changed blocks"| S3["Snapshot S3"]
    S2 --> R["Restore complete volume at T2"]
```

Deleting S1 does not make S2 unusable; AWS preserves blocks referenced by remaining snapshots. Cost reduction depends on which blocks remain referenced.

## 17. Crash-Consistent Snapshot

An online snapshot without application coordination captures blocks at a point-in-time process managed by EBS, but open application state may resemble abrupt power loss.

File-system journal and database WAL may recover it, provided all required data/log volumes and write-order assumptions are valid.

Validate with the database's supported backup guidance.

## 18. Application-Consistent EBS Backup

For a database:

1. Use database backup/snapshot mode or quiesce.
2. Flush buffers/checkpoint as required.
3. Coordinate snapshots for all volumes.
4. Resume writes quickly.
5. Retain transaction logs needed for point-in-time recovery.
6. Restore and run database integrity/application checks.

AWS Backup or automation can coordinate snapshot scheduling, but application correctness still depends on workload-specific integration.

## 19. Restoring From Snapshot

Restore creates a new EBS volume in a chosen Availability Zone in the snapshot's Region.

Workflow:

```mermaid
flowchart LR
    S["Snapshot"] --> V["New EBS volume in target AZ"]
    V --> I["Attach to EC2"]
    I --> M["Mount/recover application"]
    M --> T["Validate then switch traffic"]
```

Restored blocks may have first-read initialization behavior depending on chosen options. For strict RTO/performance, test initialization or current fast/provisioned restore features.

## 20. Cross-Region and Cross-Account Copy

Copy snapshots to another Region/account for:

- Regional disaster recovery
- Security/backup isolation
- Compliance

Design:

- Schedule and copy lag/RPO
- Destination KMS key and permissions
- Retention in both locations
- Protection from source-account compromise
- Restore infrastructure/configuration, not only data
- Regular restore tests in destination

## 21. Snapshot Encryption

Snapshots created from encrypted volumes are encrypted. Copy/restore encryption behavior and key selection depend on configuration.

Critical risk:

- Data backup exists, but KMS key is disabled/deleted or destination lacks access.

Back up/recover key policy and ensure DR principals can use destination keys. Encryption without recoverable keys turns durable data into unavailable bytes.

## 22. Fast Snapshot Restore and Initialization

New volumes from snapshots can experience first-access latency while blocks are initialized from snapshot storage.

Options may include:

- Read all blocks before production
- Fast Snapshot Restore for selected AZs/snapshots
- Provisioned volume initialization rate where currently supported

These improve RTO/performance but add cost/planning. Measure with the actual volume size and workload.

## 23. Multi-Attach

EBS Multi-Attach supports specific Provisioned IOPS SSD volume types and compatible EC2 instances in the same Availability Zone, subject to current limits.

It provides multiple hosts access to the same blocks.

It does not provide:

- NFS/SMB semantics
- Automatic write coordination
- Safe ext4/XFS multi-writer mount
- Distributed locking/fencing

Use a cluster-aware application/file system and understand device reservations/failure behavior.

## 24. EBS Versus EFS

| EBS | EFS |
|---|---|
| Block device | Managed NFS file system |
| Zonal volume | Regional or one-zone file options |
| One host normally | Many clients share files |
| Host formats/manages file system | Service manages namespace |
| Database/boot disk | Shared app files/home directories |
| IOPS/throughput volume sizing | File-system throughput modes |

## 25. EBS Versus Instance Store

| EBS | Instance store |
|---|---|
| Persists independently from instance | Data tied to instance/host lifecycle |
| Network-attached managed volume | Physically attached local device |
| Snapshot and detach/attach workflows | Application must replicate/rebuild |
| Generally higher latency than local NVMe | Very low latency/high throughput |

Use instance store for caches, scratch, and replicated/rebuildable shards. Use EBS when the volume itself must persist.

## 26. Database High Availability

Single EC2 + EBS:

```mermaid
flowchart LR
    A["Application"] --> DB["Database EC2 in AZ A"]
    DB --> V["EBS in AZ A"]
```

This survives some device/instance failures but not a complete AZ failure with fast automatic recovery.

Multi-AZ database pattern:

```mermaid
flowchart LR
    P["Primary DB AZ A + EBS"] -->|"database replication"| R["Standby DB AZ B + EBS"]
```

The database replicates logical/physical changes across independently zoned volumes. Snapshots provide historical recovery.

## 27. RAID With EBS

Striping multiple EBS volumes can exceed one-volume limits or create a larger logical device.

Trade-offs:

- More aggregate performance/capacity
- More volumes/metrics/backup coordination
- RAID 0 set depends on every member
- Snapshot set must be crash/application consistent
- EC2 instance limit can still cap aggregate performance

Use only after one-volume and instance options are understood.

## 28. Delete on Termination

Block-device mappings determine whether attached volumes are deleted when an instance terminates.

Risks:

- Root volume unexpectedly deleted.
- Data volume accidentally persists and leaks/costs money.
- Infrastructure-as-code replacement deletes state.

Explicitly configure lifecycle, tags, backups, and deletion protection/permissions. Never rely on defaults for critical data.

## 29. Backup Automation

Options include:

- EBS Data Lifecycle Manager
- AWS Backup plans
- Custom automation
- Database-native backup plus EBS snapshot

A plan should define:

- Frequency/RPO
- Retention
- Tags/resource selection
- Cross-account/region copies
- Immutability/vault policy
- Application consistency
- Restore testing/RTO
- Alerting on missed jobs

## 30. Monitoring

Monitor both EBS and OS/database:

- Read/write operations and bytes
- Operation latency
- Queue length
- Throughput/IOPS percentage or caps
- Burst balance where applicable
- Volume status checks
- EC2 EBS bandwidth saturation
- File-system free bytes/inodes
- Database fsync/checkpoint/WAL latency
- Snapshot age, job failure, copy lag
- Restore duration and validation

## 31. Failure Scenarios

### EC2 fails but AZ is healthy

Launch replacement, attach volume, mount, and recover application. Automate carefully to prevent double attachment/stale primary.

### AZ fails

Single EBS volume is unavailable. Fail over to database/application replica in another AZ or restore later from snapshot.

### Volume reaches 100% capacity

Application/database writes fail. Alert on projected exhaustion; resize file system after volume expansion.

### Snapshot is recent but database cannot start

Backup was not application-consistent or logs/volumes are missing. Use engine-supported backup and restore tests.

### KMS key disabled

Encrypted volume/snapshot cannot be used. Restore key access under controlled runbook.

### Multi-Attach writers corrupt file system

Shared blocks lacked cluster-aware coordination. Restore and redesign with file service or supported cluster file system.

## 32. Cost Optimization

Review:

- Provisioned GB
- Volume type
- Provisioned IOPS/throughput
- Unattached/orphan volumes
- Snapshot changed blocks and stale recovery points
- Cross-region copy/storage
- Fast restore/initialization features
- Overprovisioned test environments

Do not optimize cost by removing recovery copies without validating RPO/RTO and threat model.

## 33. Common Misconceptions

### "EBS is regional"

The volume is zonal; snapshots are regional recovery resources according to AWS design.

### "EBS snapshot is visible in my S3 bucket"

AWS stores/manages snapshot data using S3 infrastructure, but it is not a normal user-accessible S3 object.

### "Incremental snapshot means restore needs every old snapshot"

Each retained snapshot can restore its logical point; AWS maintains referenced blocks internally.

### "EBS Multi-Attach is EFS"

No. It shares raw blocks and requires application/cluster coordination.

### "EBS internal replication protects from AZ failure"

It protects against underlying component failures within the service's zone design, not complete multi-AZ application availability.

## 34. Design Checklist

- Which AZ and EC2 instance type?
- Random/sequential access, I/O size, read/write ratio?
- Peak/sustained IOPS, throughput, and p99 latency?
- Volume and instance performance caps?
- SSD/HDD and exact volume type?
- File system/database and flush semantics?
- One writer or supported cluster-aware Multi-Attach?
- Capacity growth and online expansion plan?
- Delete-on-termination behavior?
- Database multi-AZ replication and failover fencing?
- Snapshot frequency/retention/application consistency?
- Cross-account/region copy and KMS key recovery?
- Snapshot restore initialization and RTO?
- Metrics/alerts for queue, throttle, free space, snapshot jobs?
- Periodic restore and integrity test?

## 35. Official References

- [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Create a volume from a snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-volume.html)
- [EBS Multi-Attach](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)

## 36. Interview Summary

EBS is persistent block storage for EC2. Volumes are zonal and attach to instances in the same Availability Zone, so a single EBS-backed database is not multi-AZ. Select SSD/HDD and provision capacity, IOPS, and throughput from the workload while checking the EC2 instance cap. EBS snapshots are incremental regional recovery points that restore complete logical volumes, but application consistency, cross-volume coordination, retention, key access, and restore testing remain your responsibility. Multi-Attach exposes shared blocks only and requires cluster-aware coordination. Use database replication across AZs for availability and snapshots/backups for historical recovery.

## 37. Popular Interview Questions

### 1. What is EBS?

Expected answer points:

- Persistent block volume attached to EC2 like a disk.
- Common for boot volumes and databases; host supplies file system.

### 2. Is EBS zonal or regional?

Expected answer points:

- Volume is in one AZ and attaches in same AZ.
- Snapshots are regional and can create volumes in AZs within that Region.

### 3. How do you choose EBS volume type?

Expected answer points:

- Random versus sequential, IOPS, throughput, latency, duration, cost.
- SSD for random/latency; HDD for suitable sequential throughput.

### 4. How do EBS snapshots work?

Expected answer points:

- Point-in-time, incremental changed-block storage internally.
- Each snapshot restores a full logical volume; deleting one preserves blocks needed by others.

### 5. How do you make an EBS snapshot application-consistent?

Expected answer points:

- Database backup/quiesce/checkpoint/flush; coordinate all volumes/logs.
- Restore and validate regularly.

### 6. Does EBS protect a database from AZ failure?

Expected answer points:

- Single volume does not provide cross-AZ availability.
- Database/application replica on separate AZ/EBS plus failover; snapshots for recovery.

### 7. EBS versus EFS?

Expected answer points:

- EBS is zonal block device normally one host; EFS is shared NFS file service.
- Database/boot versus shared files.

### 8. EBS versus instance store?

Expected answer points:

- EBS persists/moves/snapshots; instance store is host-lifecycle local high performance.
- Use local only for rebuildable/replicated/scratch data.

### 9. What is EBS Multi-Attach?

Expected answer points:

- Supported provisioned-IOPS volume can attach to multiple compatible instances in same AZ.
- Needs cluster-aware file system/application; not a normal shared file service.

### 10. Why can restored EBS volume be initially slow?

Expected answer points:

- Blocks may initialize on first access from snapshot storage.
- Pre-initialize or use current fast/provisioned restore options and test RTO.

