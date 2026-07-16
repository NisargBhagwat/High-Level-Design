# Block Storage

## 1. Why Storage Abstractions Exist

Applications need durable bytes, but they do not all access those bytes in the same way.

A database may overwrite 8 KB pages at arbitrary offsets. A shared content system may open files by path. A media platform may store complete videos through an HTTP API.

Storage systems therefore expose different abstractions:

- Block storage exposes numbered blocks.
- File storage exposes files and directories.
- Object storage exposes complete objects by key.

Block storage is the lowest-level of these three common abstractions.

## 2. What Block Storage Is

Block storage presents a device as a sequence of fixed-size addressable blocks.

```text
block 0
block 1
block 2
...
block N
```

The storage system reads and writes bytes at block addresses. It does not inherently understand that the bytes represent `orders.db`, `/var/log/app.log`, or a database table.

## 3. Mental Model

Think of a newly attached block volume as an empty physical disk:

```mermaid
flowchart LR
    A["Application"] --> OS["Operating system"]
    OS --> FS["Local file system"]
    FS --> V["Block volume"]
    V --> B["Addressable blocks"]
```

The operating system usually:

1. Partitions the device if needed.
2. Creates a file system such as ext4, XFS, or NTFS.
3. Mounts it at a path.
4. Uses the file system to map files to blocks.

A database can also manage files or raw block devices with its own page/cache logic.

## 4. Problem It Solves

Local disks are physically tied to one server. If the server fails, moving or recovering the storage can be difficult.

Network-attached block storage separates compute lifecycle from disk lifecycle:

```mermaid
flowchart LR
    C1["Compute instance A"] --> V["Persistent block volume"]
    C1 -. "fails" .-> X["Stopped"]
    C2["Replacement instance B"] --> V
```

This allows a persistent volume to survive instance replacement, be snapshotted, and often be resized or moved through restore workflows.

## 5. Core Operations

A block device conceptually supports:

- Read blocks at an offset
- Write blocks at an offset
- Flush buffered writes
- Discard/TRIM unused blocks
- Report capacity and device health

Higher-level operations such as rename, directory listing, and file locking come from the file system or database above the device.

## 6. Block Size and I/O Size

The underlying device has a logical/physical block size, while applications issue I/O in different sizes.

Examples:

- Database page: 8 KB or 16 KB
- File-system metadata update: small random I/O
- Backup scan: large sequential I/O
- Video processing scratch: large streaming I/O

Performance depends on operation count, bytes per operation, access pattern, queue depth, and latency, not only total disk size.

## 7. Random Versus Sequential I/O

### Random I/O

Reads/writes jump among unrelated offsets.

Typical workloads:

- OLTP databases
- Virtual machine boot/system volumes
- Key-value stores

These usually care strongly about latency and IOPS.

### Sequential I/O

Reads/writes large neighboring ranges.

Typical workloads:

- Log scans
- Backups
- Data processing
- Video transcoding scratch

These usually care strongly about throughput.

## 8. IOPS, Throughput, and Latency

- **IOPS:** number of I/O operations completed per second.
- **Throughput:** bytes transferred per second.
- **Latency:** time for one operation to complete.

Approximate relationship:

```text
throughput = IOPS * average I/O size
```

Example:

```text
10,000 IOPS * 16 KB = about 156 MiB/s
```

This is only an upper-level estimate. Device and network throughput caps, queueing, reads/writes, and workload behavior also apply.

## 9. Queue Depth

Queue depth is the number of I/O requests waiting or in flight.

- Too little concurrency may underuse a high-performance device.
- More concurrency can improve throughput until saturation.
- Beyond saturation, queueing raises latency without useful throughput gain.

For databases, observe both storage latency and application query latency. A device can report high IOPS while users wait because the queue is overloaded.

## 10. Local Block Storage

Local NVMe/SSD is physically attached to a host.

Advantages:

- Very low latency
- High IOPS and throughput
- No network storage hop

Limitations:

- Data may disappear when the host fails or is replaced.
- Capacity is tied to instance type/host.
- Moving data requires replication or copy.

Good uses:

- Cache
- Rebuildable search shard
- Temporary processing/sort space
- Database replica with independent durable copies

Never assume local speed implies durability.

## 11. Network Block Storage

Network block storage exposes a remote volume as a local-looking device.

Advantages:

- Compute and storage lifecycle are separated.
- Centralized durability and snapshots are easier.
- Capacity/performance can often be changed independently.

New costs:

- Network latency and bandwidth limits
- Availability-zone or attachment constraints
- Dependency on storage control/data plane
- Additional cost per provisioned capacity/performance

AWS example: Amazon EBS. See [Amazon EBS](./05-amazon-ebs.md).

## 12. File System Above Block Storage

Formatting a volume creates structures such as:

- Superblock/volume metadata
- Inodes or file records
- Directory entries
- Free-space map
- Journal or copy-on-write metadata

The file system translates:

```text
/var/lib/database/datafile -> physical block ranges
```

Corruption or incorrect concurrent mounting can damage these structures even if the underlying blocks are durable.

## 13. One Writer Is the Normal Model

A normal local file system assumes one operating-system kernel coordinates its metadata and cache.

Attaching the same block device read/write to several servers is unsafe unless:

- The storage supports multi-attachment.
- The operating systems/applications use a cluster-aware file system or coordinate raw-device access.
- Writers implement fencing and failure recovery.

Multi-attach is not equivalent to a shared file system. It exposes shared blocks, not safe shared-file semantics.

## 14. Block Storage for Databases

Block storage is a common database foundation because databases need:

- Low-latency random reads/writes
- In-place page updates
- Write-ahead log durability
- File-system or direct-I/O control
- Predictable IOPS/throughput

```mermaid
flowchart LR
    Q["SQL queries"] --> DB["Database engine"]
    DB --> BP["Buffer pool"]
    DB --> WAL["Write-ahead log"]
    BP --> V["Block volume"]
    WAL --> V
```

The database still requires replication, backups, corruption protection, and tested recovery. A durable volume is not a complete database availability design.

## 15. Write Caches and Flush Semantics

Writes may pass through:

- Application buffers
- Operating-system page cache
- File-system journal
- Device/controller cache
- Distributed storage replicas

A successful application write call does not always mean bytes are on durable media. Databases use `fsync`/flush semantics and write-ahead logging to establish durability ordering.

Incorrectly disabling flushes can make benchmarks look fast while risking committed-data loss after power or host failure.

## 16. Crash Consistency

A crash-consistent volume represents a point in time as if power was suddenly removed.

The file system journal may recover its structure, but the application can still need transaction-log recovery.

A snapshot taken without coordinating the application is often crash-consistent, not necessarily application-consistent.

## 17. Application-Consistent Snapshot

For stronger recovery:

1. Pause/quiesce writes or use database backup API.
2. Flush application and file-system buffers.
3. Record a transaction-log checkpoint.
4. Create snapshots of all required volumes consistently.
5. Resume writes.

For multi-volume databases, independent snapshots at different moments can produce an unrecoverable set unless the engine supports log-based recovery across them.

## 18. Snapshot Mental Model

A snapshot is a point-in-time recovery representation of volume blocks.

```mermaid
flowchart LR
    V["Live volume"] --> S1["Snapshot at T1"]
    V --> S2["Snapshot at T2"]
    S1 --> R1["Restored volume"]
    S2 --> R2["Restored volume"]
```

Cloud snapshots are commonly incremental internally, but each recovery point can restore a complete logical volume. Deleting one snapshot does not necessarily delete blocks still referenced by another.

## 19. Snapshot Is Not Replication

- Replication provides another current or near-current copy for availability/failover.
- Snapshot preserves an older point for recovery.

Replication can copy corruption or accidental deletion immediately. Snapshots can preserve a clean earlier version but require restore time.

High-value systems commonly need both.

## 20. Snapshot Is Not Automatically a Backup

A snapshot becomes part of a backup strategy only when it has:

- Defined schedule and retention
- Independent access boundary/account where appropriate
- Encryption and key recovery
- Protection from deletion/tampering
- Cross-region/cross-failure-domain copy when required
- Catalog and ownership
- Restore procedure and testing
- RPO/RTO validation

An untested snapshot in the same compromised account can fail as a recovery plan.

## 21. Replication and Availability

A managed block service may replicate data within its failure domain to survive device failure. That does not automatically make the attached application multi-zone or multi-region.

Ask separately:

- What hardware failures does the service hide?
- Is the volume zonal or regional?
- Can it be attached after instance failure?
- What happens if the whole zone fails?
- How is a region restored?
- Does the database have synchronous replicas elsewhere?

## 22. RAID and Striping

Multiple volumes can be combined at the operating-system layer:

- RAID 0/striping: aggregate performance/capacity, but any member failure affects set.
- RAID 1/mirroring: duplicate blocks, higher write cost.
- Other RAID levels: capacity/performance/fault-tolerance trade-offs.

Managed cloud volumes may already replicate internally. OS-level RAID solves a different concern: aggregating volumes or application-visible redundancy. It does not replace snapshots or database replication.

## 23. Volume Resizing

Increasing a block volume often requires two layers:

1. Enlarge the underlying volume.
2. Extend the partition/file system or database allocation.

Shrinking is usually harder and riskier because live data must be moved away from truncated blocks. Migration to a smaller new volume may be safer.

Performance settings and file-system support should be validated during resize.

## 24. Encryption

Protect block storage with:

- Encryption at rest using managed or customer-controlled keys
- Encryption in transit for network path where service architecture applies
- Least-privilege snapshot/volume permissions
- Secure key rotation and recovery
- OS/file/database-level encryption for additional threat boundaries when needed

Encryption does not prevent an authorized application from corrupting or deleting data. Versioned backups and access separation address different threats.

## 25. Failure Scenarios

### Compute instance fails

Attach/recreate the volume on a replacement instance if the failure domain remains available. Application recovery may replay logs.

### Underlying disk fails

A managed replicated block service should recover according to its durability design. Monitor degraded/failed status.

### Availability Zone fails

A zonal volume may be unavailable. Use application replication to another zone and snapshots/copies for restore.

### File system is corrupted

Detach, inspect/repair carefully, restore from snapshot, or recover database using logs. Replication may already contain the corruption.

### Operator deletes volume

Recover only if protected snapshots/backups exist and permissions/retention prevented their deletion.

### Volume is full

Writes fail, databases may stop, and file-system metadata can suffer. Alert on free space and growth rate; resizing after 100% full may be too late for clean service.

## 26. Performance Bottlenecks

Possible bottlenecks include:

- Volume IOPS cap
- Volume throughput cap
- Compute instance storage/network cap
- Queue depth and latency
- File-system lock/journal behavior
- Small synchronous writes
- Database buffer/cache misses
- Snapshot initialization or background maintenance
- Noisy neighbors in non-provisioned environments

Measure end-to-end and layer by layer before buying more IOPS.

## 27. Monitoring

Track:

- Read/write IOPS
- Read/write bytes and throughput
- Average and percentile latency
- Queue length/wait time
- Burst balance/credits where relevant
- Throughput/IOPS throttling
- Free space and inode usage at file-system layer
- Error/degraded status
- Snapshot success, age, and restore duration
- Database fsync/WAL latency

Device utilization without application SLO can be misleading.

## 28. Capacity Planning Example

An OLTP database estimates:

```text
peak transactions       = 2,000/s
average storage I/O     = 6 operations/transaction
estimated IOPS          = 12,000
headroom                = 40%
target provisioned IOPS = about 17,000
```

Then validate:

- Read/write ratio
- I/O size
- WAL sync latency
- Cache hit rate
- Checkpoint/compaction bursts
- Instance bandwidth
- Replica and backup load

Benchmark with production-like data and concurrency, not only a sequential disk utility.

## 29. Block Versus File Storage

| Block storage | File storage |
|---|---|
| Exposes raw device blocks | Exposes files/directories |
| Host supplies file system | Storage service supplies shared file semantics |
| Commonly attached to one host | Commonly mounted by many clients |
| Low-level control, low latency | Easier shared namespace |
| Database/boot disk | Shared application/home/content files |

If many servers need safe concurrent file access, use file storage rather than mounting a normal local file system on shared blocks.

## 30. Block Versus Object Storage

| Block storage | Object storage |
|---|---|
| Read/write by offset | PUT/GET object by key |
| Supports in-place updates | Usually whole-object replacement |
| Mounted as device | Accessed through API |
| Fixed provisioned capacity common | Namespace/capacity scales massively |
| Low-latency database pages | Media, backups, logs, data lakes |

Storing large user media on database block volumes makes web-server scaling, durability, and distribution harder. Object storage is normally a better fit.

## 31. Advantages

- Low-latency random I/O
- In-place updates
- Works with normal file systems and databases
- Fine control over file-system/database layout
- Persistent volumes can outlive compute
- Snapshots and cloning can accelerate recovery/testing

## 32. Limitations and New Problems

- Capacity/performance provisioning and monitoring
- Commonly zonal and attached to limited hosts
- Shared writes require specialized coordination
- File-system administration remains
- Snapshots need application consistency and restore testing
- Scaling one volume eventually reaches IOPS/throughput limits
- Data access normally requires compute mounting the volume

## 33. When to Use Block Storage

Use it for:

- Database data and transaction logs
- VM/instance boot volumes
- Low-latency transactional applications
- File system dedicated to one server
- Rebuildable high-performance scratch with correct durability plan

Avoid it as the default for:

- Massive user-upload/media archive
- Global HTTP downloads
- Shared files mounted by many application instances
- Data lake/log archive

## 34. Common Misconceptions

### "Block storage is a database"

No. It stores blocks; the database supplies transactions, indexes, replication, and recovery semantics.

### "A volume is safe because it is persistent"

Persistence across instance termination is not protection from zone loss, corruption, deletion, or account compromise.

### "Multi-attach creates a shared file system"

No. Multiple hosts see the same blocks and must use cluster-aware coordination.

### "A snapshot is always application-consistent"

No. Without quiescing/log coordination it is generally crash-consistent.

### "More IOPS always fixes database latency"

Not if the bottleneck is locks, queries, CPU, network, throughput, or poor cache behavior.

## 35. Design Checklist

- What access pattern: random/sequential, read/write ratio, I/O size?
- Required IOPS, throughput, and latency at peak?
- Which host/zone attaches the volume?
- One writer or cluster-aware multi-writer?
- What file system/database sits above the blocks?
- How are flush and write ordering validated?
- What hardware failures are hidden by the service?
- What handles instance, zone, and region failure?
- What replication is required for availability?
- What snapshots/backups meet RPO and retention?
- Are snapshots application-consistent across all volumes?
- How are encryption keys and access protected?
- How are free space, queue, throttling, and errors monitored?
- Has restore performance been tested against RTO?

## 36. AWS Example Without Product Dependence

Amazon EBS is the AWS example of network-attached block storage for EC2. A volume belongs to an Availability Zone and normally attaches to an instance in that zone. EBS snapshots provide incremental point-in-time recovery data and can restore new volumes.

The general lessons remain cloud-neutral:

- Separate compute lifecycle from volume lifecycle.
- Treat zonal attachment as a failure-domain constraint.
- Size IOPS/throughput from workload.
- Coordinate application-consistent backups.
- Use database/application replication for multi-zone availability.

## 37. Official References

- [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [EBS Multi-Attach](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)

## 38. Interview Summary

Block storage exposes addressable blocks like a disk. The operating system or database adds file, transaction, and locking semantics. It is suited to low-latency random I/O, boot disks, and databases because it supports in-place updates and predictable IOPS/throughput. Network block storage separates compute and disk lifecycle, but is commonly limited by attachment and failure-domain boundaries. One ordinary file system should not be mounted read/write by several hosts without cluster-aware coordination. Replication provides availability; snapshots preserve recovery points; application-consistent backups require flush/log coordination and restore testing.

## 39. Popular Interview Questions

### 1. What is block storage?

Expected answer points:

- Addressable fixed-size blocks exposed like a disk.
- File system or database above it provides higher semantics.

### 2. Why is block storage used for databases?

Expected answer points:

- Low-latency random I/O and in-place page/WAL updates.
- Engine controls cache, flush, transactions, and recovery.

### 3. IOPS versus throughput versus latency?

Expected answer points:

- Operations/second, bytes/second, and time/operation.
- Workload I/O size and queueing connect them.

### 4. Can multiple servers mount the same block volume?

Expected answer points:

- Only with supported multi-attach and cluster-aware file system/application.
- Shared blocks alone do not coordinate cache, metadata, or writers.

### 5. Snapshot versus replication?

Expected answer points:

- Replication supports current availability/failover.
- Snapshot preserves a point in time for recovery; both may be needed.

### 6. Crash-consistent versus application-consistent snapshot?

Expected answer points:

- Crash-consistent resembles sudden power loss.
- Application-consistent coordinates flush/checkpoint/quiesce and multi-volume state.

### 7. Local SSD versus network block storage?

Expected answer points:

- Local has lower latency/high performance but is host-lifecycle bound.
- Network volume is persistent/movable but adds network and failure-domain constraints.

### 8. Why can a database be slow even when volume IOPS is high?

Expected answer points:

- Queue/latency, throughput or instance cap, locks/queries/CPU, cache misses, fsync pattern.
- Measure application and every storage layer.

### 9. Is a volume snapshot a complete backup strategy?

Expected answer points:

- No; needs schedule, retention, isolation, encryption, restore runbook/testing, RPO/RTO.
- Protect against deletion/account/region failure as required.

### 10. When choose block, file, or object storage?

Expected answer points:

- Block for database/device semantics and in-place updates.
- File for shared hierarchical file APIs; object for API-accessed scalable blobs/archive.

