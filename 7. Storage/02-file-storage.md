# File Storage

## 1. What File Storage Is

File storage exposes data through a hierarchical namespace of directories and files.

```text
/
|-- shared
|   |-- invoices
|   |   `-- invoice-42.pdf
|   `-- images
|       `-- product-10.jpg
`-- users
    `-- user-7
        `-- profile.json
```

Applications use familiar operations such as open, read, write, seek, rename, list, and delete.

## 2. Problem It Solves

A block volume normally belongs to one host/file-system owner. If multiple application servers need the same files, copying local disks among them creates inconsistency:

```mermaid
flowchart LR
    A["App server A local files"] -. "manual sync" .-> B["App server B local files"]
    B -. "conflicts" .-> A
```

Shared file storage provides one network namespace:

```mermaid
flowchart LR
    A["App server A"] --> F["Shared file system"]
    B["App server B"] --> F
    C["Worker C"] --> F
```

All clients can refer to the same path and observe file-system-defined consistency and locking semantics.

## 3. File-System Abstraction

A file system manages:

- Paths and directory hierarchy
- File metadata
- Ownership and permissions
- File size and timestamps
- Mapping files to storage blocks
- Free space
- Concurrent access and locks
- Crash recovery/journaling

Unlike object storage, it normally supports small reads/writes at offsets within a file.

## 4. Local Versus Network File System

### Local file system

Runs over a block device attached to one machine.

Examples: ext4, XFS, NTFS, APFS.

### Network/distributed file system

Clients access files over a network protocol while storage servers coordinate metadata and data.

Examples/protocols:

- NFS
- SMB
- Lustre
- CephFS
- HDFS (specialized distributed data-processing semantics)

AWS managed examples: EFS and FSx variants.

## 5. File Path and Namespace

A path resolves through directory metadata:

```text
/projects/video/scene-7.mov
```

The system may traverse `/`, `projects`, `video`, then locate the file record.

Consequences:

- Directory metadata can be a scaling hotspot.
- Renaming inside one file system may be a metadata operation.
- Huge flat directories can hurt some implementations.
- Path permissions must be checked.

Object-storage prefixes look like folders but do not necessarily have these directory semantics.

## 6. File Metadata

Typical metadata includes:

- File type
- Size
- Owner/group
- Permission bits or ACL
- Creation/modification/access time
- Link count
- Extended attributes
- Storage location pointers

Metadata-heavy workloads can bottleneck before raw data throughput does, especially with millions of tiny files and frequent directory scans.

## 7. Common File Operations

```text
open(path, mode)
read(handle, offset, length)
write(handle, offset, bytes)
fsync(handle)
rename(oldPath, newPath)
stat(path)
list(directory)
unlink(path)
close(handle)
```

Applications that expect these semantics cannot simply switch to object storage without redesign or an adapter with limitations.

## 8. POSIX-Like Semantics

POSIX-style applications may assume:

- Hierarchical paths
- Byte-range reads/writes
- Atomic rename under certain boundaries
- Permission model
- File descriptors
- Advisory locks
- Consistent metadata behavior

Distributed file systems may implement a subset or add caveats. Always verify the exact consistency, lock, rename, and failure behavior rather than relying only on the word "POSIX."

## 9. NFS

Network File System is widely used by Linux/Unix clients.

```mermaid
flowchart LR
    L1["Linux client 1"] -->|"NFS"| F["Network file service"]
    L2["Linux client 2"] -->|"NFS"| F
```

Good fits:

- Shared application content
- Home directories
- CMS files
- Build artifacts
- Lift-and-shift Linux applications

Client caching, mount options, versions, identity mapping, and lock behavior influence correctness/performance.

## 10. SMB

Server Message Block is common for Windows file shares and enterprise applications.

Features may include:

- Windows ACL integration
- Active Directory identity
- File shares and drive mapping
- File locking
- Microsoft workload compatibility

AWS example: FSx for Windows File Server.

## 11. Distributed File-System Architecture

A simplified architecture separates metadata from file data:

```mermaid
flowchart TB
    C1["Client 1"] --> M["Metadata service"]
    C2["Client 2"] --> M
    M --> D1["Data/storage server 1"]
    M --> D2["Data/storage server 2"]
    M --> D3["Data/storage server 3"]
    C1 --> D1
    C2 --> D2
```

Real implementations vary. Some distribute metadata, replicate blocks, stripe large files, use caches, or integrate object storage.

## 12. Metadata Scaling

Metadata operations include:

- Create/delete file
- Open/stat
- Directory list
- Rename
- Permission check
- Lock acquisition

One 100 GB sequential file and 100 million 1 KB files have similar raw byte volume but radically different metadata overhead.

Small-file workloads need metadata IOPS, inode capacity, directory layout, and backup-listing performance analysis.

## 13. Data Striping

High-performance file systems can stripe one large file across storage servers:

```mermaid
flowchart LR
    F["Large training file"] --> S1["Stripe 1"]
    F --> S2["Stripe 2"]
    F --> S3["Stripe 3"]
    F --> S4["Stripe 4"]
```

Parallel clients can obtain high aggregate throughput. Striping helps large sequential workloads but can add coordination and may not help tiny random operations.

## 14. Client Caching

Clients cache file data and metadata to reduce network calls.

Benefits:

- Lower latency
- Less server/network load

New problems:

- One client may see stale metadata/data.
- Concurrent writes require cache invalidation/coherence.
- Failure before flush may lose buffered writes.
- Mount/cache settings change semantics.

Understand close-to-open consistency, attribute-cache duration, writeback, and explicit flush behavior for the chosen system.

## 15. File Locking

Locks coordinate concurrent access:

- Whole-file lock
- Byte-range lock
- Advisory lock
- Mandatory lock in some systems
- Lease/oplock

Locks do not automatically make an application correct:

- Clients can crash while holding state.
- Network partitions can create stale owners.
- Every writer must honor advisory locks.
- A lease needs expiry and sometimes fencing.

Databases generally require a file system explicitly supported for their clustering model.

## 16. Concurrent Writes

Two clients writing the same file can produce:

- Last-writer-wins overwrite
- Interleaved byte ranges
- Lock serialization
- Conflict/error
- Application-defined merge

The answer depends on protocol, client caching, open flags, and application coordination.

Safer patterns include:

- One logical writer per file
- Write temporary file, flush, then atomic rename
- Immutable/versioned filenames
- External transaction/lock service where justified

## 17. Atomic Rename Pattern

Common publication approach:

```text
write /tmp/report-42.partial
fsync file
rename to /reports/report-42.csv
```

Readers see either old or new complete file when the file system guarantees atomic rename within the relevant namespace.

Cross-file-system rename or object-storage copy/delete may not provide the same atomicity.

## 18. Availability and Failure Domains

Ask:

- Are data/metadata replicated across disks, servers, or zones?
- What happens if a mount target/server fails?
- Can clients reconnect transparently?
- Is there a regional or one-zone deployment option?
- Does failover preserve locks?
- How long do I/O operations block during recovery?

A shared file system removes local copies but also becomes a shared dependency. Design its availability to match every application that mounts it.

## 19. Scaling

File storage can scale through:

- More storage servers
- Data striping
- Distributed metadata
- Client-side caching
- Multiple independent file systems/namespaces
- Provisioned or elastic throughput
- Workload partitioning by tenant/project

Eventually, one namespace can become a contention and blast-radius boundary. Splitting independent workloads may improve performance and isolation.

## 20. Throughput, IOPS, and Latency

Measure:

- Data read/write throughput
- Data IOPS
- Metadata operations/second
- Per-operation latency
- Open/close/stat/list latency
- Client network bandwidth
- Server queue/saturation

Many tiny files are metadata/IOPS-bound. Large ML/video files are throughput-bound. Shared databases may be latency and lock-bound.

## 21. Small-File Problem

Millions of tiny files cause:

- High metadata cost
- Many network round trips
- Poor sequential throughput
- Expensive listing and backup
- Inode/metadata exhaustion
- Slow recovery

Possible solutions:

- Bundle records into larger files where access permits.
- Partition directories predictably.
- Use a database/key-value store for tiny records.
- Use object storage with inventory/catalog rather than recursive listing.
- Compact analytical data into Parquet/ORC files.

## 22. Hot Directory and Hot File

A single directory or file can concentrate metadata/lock traffic.

Examples:

- Every worker appends to one log file.
- Millions of uploads enter one directory.
- Shared counter/state file is rewritten constantly.

Use partitioned paths, per-writer files, immutable segments, or a database/message service for coordinated state.

## 23. Security

File storage commonly combines:

- Network/security-group/firewall controls
- Mount-target access
- OS users/groups and permission bits
- ACL or Active Directory identity
- Encryption in transit
- Encryption at rest and key policy
- Root-squash or access-point isolation
- Audit logging

Mount access is not equivalent to file authorization. A client with root-like access may bypass application assumptions unless identity and export policies are designed carefully.

## 24. Backup and Restore

File-system protection can use:

- Point-in-time snapshots
- File-level backup/copy
- Replication
- Managed backup plans
- Immutable/off-account copies

Test both:

- Whole-file-system restore
- Single-file/directory recovery

For open application files, coordinate consistency or use application-native backup. A file-level copy can capture mutually inconsistent files.

## 25. Shared Application Uploads

Legacy pattern:

```mermaid
flowchart LR
    LB["Load balancer"] --> A1["App server 1"]
    LB --> A2["App server 2"]
    A1 --> F["Shared file system"]
    A2 --> F
```

This solves the problem where an upload to server 1 is missing on server 2.

At larger internet scale, object storage plus direct upload/CDN often reduces app-server I/O and improves durability/distribution. File storage remains useful when application code requires mounted paths and in-place file behavior.

## 26. Containers and Shared File Storage

Containers are ephemeral and can move among hosts. Shared file storage can provide persistent mounted data.

Questions:

- Does every replica need read/write access?
- Is `ReadWriteMany` behavior required?
- Are file permissions/UIDs consistent across containers?
- Can the application handle network-file latency?
- Should state instead live in a database/object store?

Do not mount shared storage merely to make a stateless service stateful accidentally.

## 27. File Storage for Machine Learning and HPC

Training/HPC workloads often expect POSIX paths and parallel reads of large datasets.

Useful capabilities:

- High aggregate throughput
- Parallel striping
- Low-latency metadata
- Burst loading from object storage
- Temporary high-performance file system near compute
- Export results back to durable object storage

AWS example: FSx for Lustre can integrate high-performance file access with S3-backed datasets.

## 28. File Storage for Databases

Some applications/databases support shared file systems; many do not support arbitrary NFS/SMB for database files.

Risks:

- Latency variance
- Lock semantics
- Flush/durability behavior
- Client cache coherence
- Shared failure domain

Use only configurations explicitly supported by the database/vendor. Often block storage per database node plus database replication is safer.

## 29. File Versus Block Storage

| File storage | Block storage |
|---|---|
| Shared files/directories | Raw device blocks |
| Network service manages namespace | Host manages file system |
| Multiple clients common | One host/writer common |
| Protocol overhead and metadata service | Lower-level control and latency |
| Shared content/home directories | Database/boot volume |

## 30. File Versus Object Storage

| File storage | Object storage |
|---|---|
| Mount and path operations | API and object key |
| Partial overwrite/append possible | Whole-object PUT/GET common |
| Rename, locks, directories | Flat namespace with prefix convention |
| Multiple network clients | Massive API-scale clients/services |
| Capacity often file-system scoped | Practically elastic namespace |
| Legacy/POSIX/SMB applications | Media, backups, logs, data lakes |

## 31. Hybrid Pattern

Use object storage as durable source and high-performance file storage as an active working set:

```mermaid
flowchart LR
    S3["Object storage: durable dataset"] --> F["Parallel file system: active training data"]
    F --> C["Compute cluster"]
    C --> F
    F --> S3
```

This combines low-cost scale/durability with file APIs/performance. It introduces synchronization, lifecycle, and source-of-truth decisions.

## 32. Advantages

- Familiar file APIs and paths
- Shared namespace across clients
- Partial reads/writes and appends
- File locks and permissions where supported
- Easier migration for existing applications
- High-performance parallel variants exist

## 33. Limitations and New Problems

- Metadata and small-file bottlenecks
- Network latency and mount dependency
- Cache-coherence/concurrent-write complexity
- Shared blast radius
- More expensive than object storage for large archives
- Namespace/capacity scaling can require planning
- Regional/global HTTP distribution is not native like object + CDN

## 34. Failure Scenarios

### File server or mount target fails

Clients may pause, retry, reconnect, or receive errors based on architecture and mount options. Test recovery behavior.

### Network partition

Clients can hang or operate on cached state; stale locks/leases may require fencing/recovery.

### Two writers corrupt a file

Use one writer, locks/versions, atomic publication, or a database designed for concurrency.

### File system is full

Writes and metadata operations fail. Monitor bytes and inodes/metadata capacity.

### Recursive delete or ransomware

Replication can copy deletion. Use least privilege, snapshots, immutable/isolation backup, and tested restore.

### Millions of small files slow everything

Compact/bundle data, partition namespace, or choose a store better suited to record-level access.

## 35. Monitoring

Track:

- Capacity and inode/metadata utilization
- Data and metadata IOPS
- Read/write throughput
- Operation latency
- Client connections and mount failures
- Lock contention
- Throttling/credit balance
- Hot files/directories/clients
- Error and reconnect rate
- Backup/snapshot age and restore time

## 36. Common Misconceptions

### "File storage is just block storage shared over network"

It may use blocks internally, but the key service is coordinated namespace, caching, locks, and multi-client file semantics.

### "NFS makes any application horizontally scalable"

Shared files can become lock, metadata, throughput, and availability bottlenecks.

### "A mounted file system is as fast as local disk"

Network/protocol/cache behavior changes latency and throughput.

### "Folders in S3 are normal directories"

They are usually key-prefix conventions, not file-system directory objects/rename semantics.

### "Shared storage means concurrent writes are safe"

The application must understand locking and update semantics.

## 37. Design Checklist

- Which exact file operations/semantics are required?
- NFS, SMB, or specialized parallel file protocol?
- How many clients and concurrent writers?
- One writer per file or lock/version strategy?
- Data size, file count, average file size, directory distribution?
- Metadata IOPS versus data throughput requirements?
- Required latency and client network capacity?
- Regional/multi-zone or one-zone deployment?
- What happens during mount/server/network failure?
- How are permissions, identities, and encryption enforced?
- What is source of truth in hybrid object/file design?
- How are snapshots/backups made application-consistent?
- How are bytes, inodes, throttling, and hot paths monitored?
- Can the application use object storage instead and remove shared state?

## 38. AWS Examples Without Product Dependence

- Amazon EFS provides elastic NFS file storage for Linux-style shared workloads.
- Amazon FSx provides managed file systems for Windows File Server, Lustre, NetApp ONTAP, and OpenZFS.

The product choice follows protocol and workload:

- General shared NFS: EFS.
- Windows/SMB and AD integration: FSx for Windows.
- HPC/ML high-throughput POSIX: FSx for Lustre.
- ONTAP enterprise data management/multiprotocol: FSx for NetApp ONTAP.
- ZFS/NFS semantics and migration: FSx for OpenZFS.

See [Amazon EFS and FSx](./06-amazon-efs-and-fsx.md).

## 39. Official References

- [Amazon EFS performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [Amazon FSx documentation](https://docs.aws.amazon.com/fsx/)
- [FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)

## 40. Interview Summary

File storage exposes a shared hierarchical namespace with open/read/write/seek/rename and metadata semantics. It solves the problem of many servers needing the same mounted files, but introduces network latency, metadata scaling, client caching, lock/coherence, and shared availability concerns. Analyze data throughput and metadata operations separately, especially for tiny files and hot directories. Use NFS for Linux-style sharing, SMB for Windows applications, and specialized parallel systems for HPC. Prefer object storage when whole-object API access, massive scale, archive economics, or CDN delivery matters more than file-system semantics.

## 41. Popular Interview Questions

### 1. What is file storage?

Expected answer points:

- Hierarchical files/directories accessed through file protocol/API.
- Storage system manages shared namespace and metadata.

### 2. Why not share one normal block volume across servers?

Expected answer points:

- Local file system assumes one coordinating kernel/cache.
- Shared file system provides multi-client metadata/lock/coherence semantics.

### 3. NFS versus SMB?

Expected answer points:

- NFS common for Linux/Unix; SMB common for Windows/AD ecosystems.
- Choose from application protocol, identity, lock, and feature requirements.

### 4. What is the small-file problem?

Expected answer points:

- Metadata/network operations dominate bytes.
- Slow listing/backup, inode pressure; bundle/compact or use suitable database/object design.

### 5. How do concurrent file writes work?

Expected answer points:

- Depends on protocol/cache/lock and byte ranges.
- Prefer one writer, locks/versions, temp+atomic rename, or immutable files.

### 6. Why is client caching difficult?

Expected answer points:

- Improves latency/load but creates stale state and coherence/flush issues.
- Exact consistency and mount options matter.

### 7. File storage versus object storage?

Expected answer points:

- File offers mount, partial update, paths, locks.
- Object offers API, whole objects, massive scale, archive/CDN/data-lake fit.

### 8. How do you scale a distributed file system?

Expected answer points:

- Distribute metadata/data, stripe files, cache, add servers, partition namespaces.
- Watch hot directories/files and shared dependency limits.

### 9. Can a database run on network file storage?

Expected answer points:

- Only when database/vendor supports exact durability/lock semantics.
- Often block per node plus database replication is preferred.

### 10. How do you make shared file storage highly available?

Expected answer points:

- Replicated metadata/data across failure domains and client reconnect/failover.
- Snapshots/backups for corruption/deletion; test lock and mount recovery.

