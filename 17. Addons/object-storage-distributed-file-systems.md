# Object Storage and Distributed File Systems

This document explains object storage and distributed file systems for high level design interviews, using AWS services as examples.

The goal is to understand:

- What object storage is.
- What distributed file systems are.
- Why they exist.
- How they scale.
- How AWS S3, EFS, and FSx fit into system design.
- When to choose object storage vs block storage vs file storage.
- How uploads, downloads, logs, media, backups, lifecycle policies, and metadata work.

---

## Table of Contents

1. [Storage Types](#1-storage-types)
2. [Object Storage Mental Model](#2-object-storage-mental-model)
3. [AWS S3 Basics](#3-aws-s3-basics)
4. [Object Storage Architecture](#4-object-storage-architecture)
5. [Upload and Download Flows](#5-upload-and-download-flows)
6. [Multipart Upload](#6-multipart-upload)
7. [Metadata in Object Storage](#7-metadata-in-object-storage)
8. [Consistency and Durability](#8-consistency-and-durability)
9. [Lifecycle, Tiering, and Archival](#9-lifecycle-tiering-and-archival)
10. [Security](#10-security)
11. [Serving Files at Scale](#11-serving-files-at-scale)
12. [Logs on S3](#12-logs-on-s3)
13. [Media Storage](#13-media-storage)
14. [Backup and Disaster Recovery](#14-backup-and-disaster-recovery)
15. [Distributed File Systems](#15-distributed-file-systems)
16. [AWS EFS](#16-aws-efs)
17. [AWS FSx](#17-aws-fsx)
18. [Object Storage vs File System](#18-object-storage-vs-file-system)
19. [Common Interview Architectures](#19-common-interview-architectures)
20. [Storage Scaling Journey](#20-storage-scaling-journey)
21. [Decision Framework](#21-decision-framework)
22. [Common Interview Questions](#22-common-interview-questions)
23. [Final Mental Model](#23-final-mental-model)

---

## 1. Storage Types

In system design, storage is usually divided into three categories:

```text
Block storage
File storage
Object storage
```

### Block Storage

Block storage exposes raw blocks to a machine. The operating system puts a file system on top of those blocks.

AWS example:

- Amazon EBS.

Typical use:

- Database disk.
- Boot volume.
- Low-latency storage attached to one EC2 instance.

Mental model:

```text
EC2 instance -> EBS volume -> blocks
```

Good for:

- Databases.
- Transactional workloads.
- Low-latency random reads/writes.

Not ideal for:

- Sharing files across many servers.
- Storing huge amounts of unstructured data directly.

### File Storage

File storage exposes directories and files using file system semantics.

AWS examples:

- Amazon EFS.
- Amazon FSx for Windows File Server.
- Amazon FSx for Lustre.
- Amazon FSx for NetApp ONTAP.
- Amazon FSx for OpenZFS.

Mental model:

```text
Multiple servers -> shared mounted file system -> /data/images/file.jpg
```

Good for:

- Shared application files.
- Content management systems.
- ML training file access.
- Home directories.
- Lift-and-shift applications that expect POSIX or Windows file APIs.

### Object Storage

Object storage stores data as objects inside buckets.

AWS example:

- Amazon S3.

Mental model:

```text
bucket + key -> object bytes + metadata
```

Example:

```text
Bucket: user-uploads
Key: users/123/profile/photo.png
Object: binary file data
Metadata: content-type=image/png, size=842KB, created_at=...
```

Good for:

- Images.
- Videos.
- Logs.
- Backups.
- Data lakes.
- Static assets.
- Documents.
- ML datasets.
- Large immutable files.

Not ideal for:

- Low-latency random writes inside a file.
- File locking.
- Frequent small appends.
- POSIX file-system semantics.

---

## 2. Object Storage Mental Model

Object storage is not a traditional file system.

It does not mainly think in terms of:

```text
folders, inodes, file handles, append writes
```

It thinks in terms of:

```text
bucket, object key, object bytes, metadata, API operations
```

### Object

An object contains:

- Data bytes.
- Key/name.
- Metadata.
- Version ID if versioning is enabled.
- Storage class.
- Access permissions.
- Encryption information.

### Bucket

A bucket is a top-level namespace for objects.

Example:

```text
s3://my-company-prod-uploads/users/123/avatar.jpg
```

Here:

```text
bucket = my-company-prod-uploads
key = users/123/avatar.jpg
```

### Key

The key is the object name.

S3 keys can look like paths:

```text
users/123/avatar.jpg
logs/app=payment/year=2026/month=07/day=12/hour=10/part-0001.gz
```

But object storage does not need to store real folders like a normal file system. The slash is part of the key name and is used as a prefix convention.

### Important Difference From File System

File system:

```text
open file -> seek -> write bytes at offset -> close
```

Object storage:

```text
PUT object -> GET object -> DELETE object
```

Object storage is usually optimized for whole-object operations, not tiny random updates inside a file.

---

## 3. AWS S3 Basics

Amazon S3 is AWS object storage.

Use S3 when you need:

- Massive scale.
- High durability.
- Low operational overhead.
- HTTP-based access.
- Cheap long-term storage.
- Integration with CDN, analytics, event processing, and archival.

### Core Operations

Common S3 operations:

```text
PUT Object
GET Object
DELETE Object
LIST Objects
HEAD Object
COPY Object
Multipart Upload
```

### Example S3 Naming

```text
s3://ecommerce-prod-media/products/2026/07/sku-123/main.jpg
s3://video-platform-raw-uploads/user-99/video-abc/raw.mp4
s3://company-logs/app=orders/year=2026/month=07/day=12/hour=09/part-0001.gz
s3://backups/mysql/orders/year=2026/month=07/day=12/snapshot.gz
```

### Storage Classes

S3 supports different storage classes for cost and access patterns:

| Storage Class | Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Unknown or changing access patterns |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequently accessed, lower resilience requirement |
| S3 Glacier Instant Retrieval | Archive data needing millisecond retrieval |
| S3 Glacier Flexible Retrieval | Archive data with minutes-to-hours retrieval |
| S3 Glacier Deep Archive | Lowest-cost long-term archive |

Interview point:

```text
Hot data goes to S3 Standard.
Unknown pattern can go to Intelligent-Tiering.
Cold archive can move to Glacier classes using lifecycle policies.
```

---

## 4. Object Storage Architecture

At a high level, object storage separates:

- API layer.
- Metadata layer.
- Storage layer.
- Replication/durability layer.
- Background repair/lifecycle layer.

```mermaid
flowchart LR
    Client["Client / Application"] --> API["Object Storage API"]
    API --> Auth["Auth + Policy Check"]
    API --> Meta["Metadata Service"]
    API --> Store["Distributed Storage Nodes"]
    Store --> Rep["Replication / Erasure Coding"]
    Store --> Repair["Background Repair"]
```

### API Layer

Handles:

- PUT/GET/DELETE requests.
- Authentication.
- Authorization.
- Request validation.
- Routing.
- Rate limits.
- Request logging.

### Metadata Layer

Tracks:

- Bucket.
- Object key.
- Object size.
- Storage class.
- Version.
- Encryption status.
- Object location.
- Timestamps.
- ETag/checksum.

Metadata is critical. If object bytes exist but metadata is lost, the object may become unreachable.

### Storage Layer

Stores actual object bytes across many storage nodes.

Durability is achieved using:

- Replication.
- Erasure coding.
- Checksums.
- Background repair.
- Multi-AZ storage.

### Replication vs Erasure Coding

Replication:

```text
Store 3 full copies of data
```

Pros:

- Simple.
- Fast recovery.

Cons:

- High storage cost.

Erasure coding:

```text
Split data into chunks + parity
Can reconstruct data even if some chunks are lost
```

Pros:

- More storage efficient.

Cons:

- More CPU and complexity.
- Reconstruction can be slower.

Interview answer:

> Object stores often use replication and/or erasure coding internally to provide high durability at massive scale.

---

## 5. Upload and Download Flows

### Bad Upload Flow: App Server Proxies File

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant S3

    Client->>App: Upload large file
    App->>S3: Upload file to S3
    App-->>Client: Success
```

Problem:

- App server handles huge file traffic.
- Wastes CPU, memory, and bandwidth.
- Large uploads can timeout.
- Scaling app servers becomes expensive.

### Better Upload Flow: Presigned URL

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant S3
    participant DB

    Client->>App: Request upload URL
    App->>App: Authenticate user and validate file intent
    App->>S3: Generate presigned PUT URL
    App-->>Client: Presigned URL + object key
    Client->>S3: Upload file directly
    Client->>App: Confirm upload
    App->>DB: Save file metadata
```

Why this is better:

- Client uploads directly to S3.
- App server only authorizes and stores metadata.
- S3 handles large file traffic.
- Easier to scale.

### Download Flow

For public/static files:

```text
Client -> CloudFront CDN -> S3
```

For private files:

```text
Client -> App -> authorization check -> presigned GET URL -> Client downloads from S3
```

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant S3

    Client->>App: Request private file
    App->>App: Check user permission
    App->>S3: Generate presigned GET URL
    App-->>Client: Temporary URL
    Client->>S3: Download file
```

### Metadata Database

S3 stores objects, but the application usually stores business metadata in a database.

Example:

```text
files table:
id
owner_user_id
bucket
object_key
original_filename
content_type
size_bytes
status
created_at
```

Why DB metadata is needed:

- Search user files.
- Check permissions.
- Track upload status.
- Link file to product/order/profile.
- Store application-specific state.

S3 is not your full business database.

---

## 6. Multipart Upload

### Problem

Large files are difficult to upload in one request.

Problems:

- Network interruption.
- Timeout.
- Retry requires uploading entire file again.
- Large single request is unreliable.

### Solution: Multipart Upload

Multipart upload splits a large object into parts.

```text
File -> Part 1 + Part 2 + Part 3 + ... + Part N
```

Flow:

```mermaid
sequenceDiagram
    participant Client
    participant App
    participant S3

    Client->>App: Start upload
    App->>S3: Create multipart upload
    App-->>Client: Upload ID + signed part URLs
    Client->>S3: Upload part 1
    Client->>S3: Upload part 2
    Client->>S3: Upload part N
    Client->>App: Complete upload
    App->>S3: Complete multipart upload
```

Benefits:

- Parts can upload in parallel.
- Failed part can be retried independently.
- Better for large videos, backups, datasets.
- Improves reliability.

Interview point:

> For large files, use S3 multipart upload with presigned part URLs. Store upload state in DB and complete only after all parts succeed.

### Incomplete Multipart Uploads

Problem:

- User starts upload but never completes.
- Parts remain stored and cost money.

Solution:

- Use lifecycle rule to abort incomplete multipart uploads.
- Track pending uploads in DB.
- Run cleanup jobs if needed.

---

## 7. Metadata in Object Storage

There are two types of metadata:

```text
Object metadata
Application metadata
```

### Object Metadata

Stored with the object.

Examples:

```text
Content-Type: image/jpeg
Content-Length: 928344
ETag: "..."
Storage-Class: STANDARD
Server-Side-Encryption: AES256
```

Useful for:

- HTTP response headers.
- Object validation.
- Storage management.

### Application Metadata

Stored in an application database.

Examples:

```text
File belongs to user 123.
File is profile photo.
File has moderation status APPROVED.
File is attached to order 999.
File is private.
```

### Why Not Only S3 Metadata?

Because business queries are not efficient in S3.

Bad idea:

```text
List all S3 objects and find files where user_id = 123
```

Better:

```sql
SELECT *
FROM files
WHERE owner_user_id = 123
ORDER BY created_at DESC;
```

Then use `bucket + object_key` to fetch the actual object.

### Metadata Architecture

```mermaid
flowchart LR
    App["Application"] --> DB["Metadata DB"]
    App --> S3["S3 Object Storage"]
    DB --> Key["bucket + object_key"]
    Key --> S3
```

---

## 8. Consistency and Durability

### Durability

Durability means:

```text
Once data is written successfully, it should not be lost.
```

S3 is designed for extremely high durability by storing data redundantly across multiple Availability Zones.

Interview explanation:

> S3 is used when we care about storing huge amounts of data durably without managing disks or replication ourselves.

### Availability

Availability means:

```text
Can I access the data when I need it?
```

Availability depends on:

- Storage class.
- Region.
- Network.
- IAM/policy correctness.
- Service health.

### Consistency

Modern S3 provides strong read-after-write consistency for object PUTs and DELETEs.

Interview point:

> After a successful write, a subsequent read can see the object. But application-level workflows may still be eventually consistent because metadata DB updates, event processing, CDN caches, and search indexes may lag.

### Example: App-Level Inconsistency

```text
1. Client uploads file to S3.
2. DB metadata write fails.
3. Object exists in S3 but app does not know about it.
```

Solution:

- Use upload status.
- Confirm upload before marking file active.
- Run cleanup job for orphan objects.
- Use S3 events to reconcile.

### Orphan Object

An orphan object is an object in S3 without a valid DB record.

Causes:

- Upload succeeded but DB save failed.
- User abandoned upload.
- Retry created duplicate object.

Solutions:

- Store objects under temporary prefix first.
- Move/copy to final prefix after DB commit.
- Cleanup temporary prefixes with lifecycle rules.
- Reconciliation job compares DB and S3.

---

## 9. Lifecycle, Tiering, and Archival

### Problem

Not all objects need expensive hot storage forever.

Examples:

- Logs are hot for a few days.
- Backups are rarely restored.
- Old videos may be watched rarely.
- Compliance archives may be retained for years.

### Solution: Lifecycle Policy

S3 lifecycle rules can transition objects to cheaper storage classes or expire/delete them.

Example:

```text
Day 0-30: S3 Standard
Day 31-90: S3 Standard-IA
Day 91-365: S3 Glacier Instant Retrieval
After 365 days: S3 Glacier Deep Archive
After 7 years: delete if allowed
```

### Architecture

```mermaid
flowchart LR
    S3Std["S3 Standard"] --> IA["S3 Standard-IA"]
    IA --> Glacier["S3 Glacier"]
    Glacier --> Deep["S3 Glacier Deep Archive"]
```

### Intelligent-Tiering

S3 Intelligent-Tiering is useful when access patterns are unknown or changing. It automatically moves objects between access tiers.

Use it when:

- You do not know which objects will be hot or cold.
- Access patterns vary.
- You want cost optimization without writing custom jobs.

### Lifecycle vs Custom Archive Job

Use S3 lifecycle policy when:

- Rule is based on object age/prefix/tag.
- Action is transition or delete.
- No business approval is needed.

Use custom archive job when:

- You must update application DB state.
- You need business rules.
- You need validation before deletion.
- You need to move metadata too.

Example:

```text
Lifecycle rule:
Move logs older than 30 days to Glacier.

Custom job:
Archive user documents only after account closure and legal hold check.
```

---

## 10. Security

Object storage security is a frequent interview topic.

### Access Control Layers

For S3:

- IAM policies.
- Bucket policies.
- Access points.
- Object ACLs, usually avoided in modern designs.
- VPC endpoints.
- KMS encryption keys.
- Presigned URLs.

### Public vs Private Buckets

Default recommendation:

```text
Keep buckets private.
Expose files through CloudFront or presigned URLs.
```

### Presigned URL

A presigned URL gives temporary access to upload or download one object.

Use for:

- Private file download.
- Direct browser upload.
- Mobile upload.

Example:

```text
User asks for file -> app checks permission -> app returns URL valid for 5 minutes
```

### Encryption

Encryption options:

- Server-side encryption with S3-managed keys.
- Server-side encryption with AWS KMS keys.
- Client-side encryption before upload.

Use KMS when:

- You need key rotation.
- You need audit logs for key usage.
- You need stricter control over access.

### Security Best Practices

- Keep buckets private.
- Block public access unless intentionally hosting public assets.
- Use least-privilege IAM.
- Use presigned URLs for private direct access.
- Use CloudFront signed URLs/cookies for protected CDN content.
- Encrypt sensitive data.
- Log access.
- Use bucket policies to restrict access paths.
- Avoid storing secrets in object metadata.

---

## 11. Serving Files at Scale

### Problem

S3 can serve files directly, but for global users and high traffic, latency and cost can be improved.

### Solution: CDN in Front of S3

AWS example:

- Amazon CloudFront in front of S3.

Architecture:

```mermaid
flowchart LR
    User["User"] --> CF["CloudFront CDN"]
    CF --> S3["S3 Bucket"]
```

### Why CDN Helps

- Caches objects near users.
- Reduces latency.
- Reduces repeated S3 GETs.
- Absorbs traffic spikes.
- Supports signed URLs/cookies.

### Cache Invalidation

Problem:

```text
Object changes in S3, but CDN still serves old version.
```

Solutions:

- Use versioned object keys.
- Use cache-control headers.
- Invalidate CDN path.

Best practice:

```text
/images/avatar-v1.jpg
/images/avatar-v2.jpg
```

Instead of overwriting:

```text
/images/avatar.jpg
```

### Static Website Hosting

S3 can store static website assets:

```text
index.html
app.js
styles.css
images/logo.png
```

Common architecture:

```text
User -> CloudFront -> S3 static website bucket
```

---

## 12. Logs on S3

### Why S3 Is Used for Logs

S3 is commonly used as a durable and cheap log archive.

Logs are usually:

- High volume.
- Append-only.
- Queried later.
- Retained for compliance/debugging.
- Too expensive to keep forever in hot search systems.

### Log Pipeline

```mermaid
flowchart LR
    App["Applications"] --> Agent["Log Agent<br/>Fluent Bit / Filebeat"]
    Agent --> Stream["Kinesis / Kafka"]
    Stream --> Writer["Firehose / Consumer"]
    Writer --> S3["S3 Log Bucket"]
    S3 --> Athena["Athena / Glue / Spark"]
```

AWS example:

```text
EC2/ECS/EKS app logs
-> CloudWatch Logs or Fluent Bit
-> Kinesis Data Firehose
-> S3
-> Athena for query
```

### S3 Log Layout

Good layout:

```text
s3://company-logs/app=payment/year=2026/month=07/day=12/hour=10/part-0001.gz
s3://company-logs/app=payment/year=2026/month=07/day=12/hour=10/part-0002.gz
```

Why partition by date/service?

- Faster analytics queries.
- Easier lifecycle policies.
- Easier deletion by time.
- Better organization.

### Log Format

Common formats:

- JSON lines.
- Gzip compressed text.
- Parquet.
- ORC.

For analytics, Parquet is usually better because:

- Columnar.
- Compressed.
- Efficient for Athena/Spark queries.

### Hot Logs vs Cold Logs

```text
Hot logs:
CloudWatch / OpenSearch / Datadog
Fast search, short retention, expensive.

Cold logs:
S3
Cheap storage, long retention, slower query.
```

### Important Interview Point

S3 is not usually the live log search engine.

Better answer:

> I would store hot searchable logs in CloudWatch/OpenSearch for recent debugging and archive all logs to S3 for long-term retention and Athena/Spark analytics.

---

## 13. Media Storage

Object storage is heavily used for media systems.

Examples:

- Instagram-like photo app.
- YouTube-like video platform.
- Document upload system.
- Profile image service.

### Image Upload Architecture

```mermaid
flowchart LR
    Client["Client"] --> App["App API"]
    App --> S3Raw["S3 Raw Uploads"]
    S3Raw --> Event["S3 Event"]
    Event --> Lambda["Lambda / Worker"]
    Lambda --> S3Processed["S3 Processed Images"]
    S3Processed --> CF["CloudFront"]
```

Flow:

```text
1. App generates presigned upload URL.
2. Client uploads image to S3 raw prefix.
3. S3 event triggers worker.
4. Worker validates image, resizes, compresses, scans/moderates.
5. Processed images are stored in S3.
6. CloudFront serves processed images.
```

### Video Upload Architecture

```mermaid
flowchart LR
    Client["Uploader"] --> S3Raw["S3 Raw Video"]
    S3Raw --> Queue["SQS / EventBridge"]
    Queue --> Transcoder["MediaConvert / Worker Fleet"]
    Transcoder --> S3Segments["S3 HLS/DASH Segments"]
    S3Segments --> CF["CloudFront"]
    Viewer["Viewer"] --> CF
```

AWS examples:

- S3 for raw uploads and encoded segments.
- AWS Elemental MediaConvert for transcoding.
- SQS/EventBridge for async processing trigger.
- CloudFront for video delivery.

### Why Store Media in S3 Instead of DB?

Because media files are:

- Large.
- Binary.
- Mostly immutable.
- Better served through CDN.
- Expensive to store in database rows.
- Not suitable for relational query execution.

Database should store metadata:

```text
video_id
owner_user_id
s3_raw_key
s3_hls_manifest_key
duration
status
created_at
visibility
```

---

## 14. Backup and Disaster Recovery

Object storage is commonly used for backups.

Examples:

- Database snapshots.
- WAL/binlog archives.
- VM images.
- Application exports.
- User data archives.

### Backup Architecture

```mermaid
flowchart LR
    DB["Database"] --> Snapshot["Backup Job"]
    Snapshot --> S3["S3 Backup Bucket"]
    S3 --> Glacier["Glacier / Deep Archive"]
```

### Backup Best Practices

- Encrypt backups.
- Use separate backup account/bucket for isolation.
- Enable versioning for critical backup buckets.
- Use lifecycle policies for old backups.
- Test restore regularly.
- Use object lock for ransomware/compliance protection when required.
- Monitor backup success.

### RPO and RTO

RPO:

```text
How much data can we afford to lose?
```

RTO:

```text
How long can restore take?
```

Example:

```text
RPO = 15 minutes
RTO = 1 hour
```

This means backups/log shipping must allow losing at most 15 minutes of data and recovery must complete within 1 hour.

---

## 15. Distributed File Systems

Distributed file systems provide file-system-like access across multiple servers.

They usually support:

- Directories.
- Files.
- File permissions.
- File locking.
- Shared mounts.
- POSIX-like semantics or Windows SMB semantics.

### Basic Architecture

```mermaid
flowchart LR
    EC2A["EC2 Instance A"] --> FS["Distributed File System"]
    EC2B["EC2 Instance B"] --> FS
    EC2C["EC2 Instance C"] --> FS
    FS --> Storage["Distributed Storage Backend"]
```

### Why Distributed File Systems Exist

Some applications expect a normal file system:

```text
/shared/uploads/file.pdf
/mnt/data/model.bin
/home/user/report.csv
```

They may not be written to use object APIs like:

```text
PUT /bucket/key
GET /bucket/key
```

### File System Semantics

File systems support operations like:

- Open file.
- Read bytes.
- Write bytes.
- Append.
- Rename.
- Move directory.
- File locks.
- Permissions.

These are harder to scale than object APIs because many operations require coordination.

### Common Challenges

- Metadata bottleneck.
- Small file overhead.
- Lock coordination.
- Consistency.
- Network latency.
- Hot directories.
- Concurrent writes.
- Throughput limits.

---

## 16. AWS EFS

Amazon EFS is a managed elastic NFS file system.

Use EFS when:

- Linux applications need shared file storage.
- Multiple EC2/ECS/EKS instances need to mount the same file system.
- You want storage to grow/shrink automatically.
- You need multi-AZ file availability.

### EFS Architecture

```mermaid
flowchart LR
    EC2A["EC2 A"] --> MountA["EFS Mount Target AZ A"]
    EC2B["EC2 B"] --> MountB["EFS Mount Target AZ B"]
    EC2C["EC2 C"] --> MountC["EFS Mount Target AZ C"]
    MountA --> EFS["Amazon EFS"]
    MountB --> EFS
    MountC --> EFS
```

### Good Use Cases

- Shared web content.
- User-uploaded files for legacy apps.
- Home directories.
- Container persistent shared storage.
- Content management systems.
- Shared config or scripts.

### Not Always Good For

- Very high-performance database storage.
- Workloads with millions of tiny files and heavy metadata operations.
- Ultra-low-latency local disk workloads.

### EFS vs S3

EFS:

```text
Application uses normal file paths.
Multiple servers mount same file system.
```

S3:

```text
Application uses object API.
Better for massive unstructured object storage.
```

---

## 17. AWS FSx

Amazon FSx provides managed file systems for specific workload types.

AWS FSx options include:

- FSx for Windows File Server.
- FSx for Lustre.
- FSx for NetApp ONTAP.
- FSx for OpenZFS.

### FSx for Windows File Server

Use when:

- Application requires Windows file shares.
- SMB protocol is needed.
- Active Directory integration is needed.
- Windows permissions are needed.

Example:

```text
Enterprise Windows application -> SMB share -> FSx for Windows File Server
```

### FSx for Lustre

Use when:

- High-performance computing.
- Machine learning training.
- Large-scale analytics.
- Very high throughput file access.

Common with S3:

```mermaid
flowchart LR
    S3["S3 Dataset"] --> FSxL["FSx for Lustre"]
    FSxL --> Compute["HPC / ML Compute Cluster"]
    Compute --> FSxL
    FSxL --> S3Out["S3 Output"]
```

Mental model:

```text
S3 stores durable dataset.
FSx for Lustre provides high-performance file access for compute jobs.
```

### FSx for NetApp ONTAP / OpenZFS

Use when:

- Enterprise file system features are needed.
- Snapshots, cloning, replication, or advanced data management matter.
- Existing workloads depend on those file system capabilities.

### Interview Point

FSx is not one generic service. It is a family of managed file systems optimized for different use cases.

---

## 18. Object Storage vs File System

### Comparison

| Area | Object Storage: S3 | File Storage: EFS/FSx |
|---|---|---|
| Access style | HTTP API | File system mount |
| Data unit | Object | File/directory |
| Best for | Large unstructured data | Shared file access |
| Updates | Whole object | Read/write file operations |
| Metadata | Object metadata + app DB | File system metadata |
| Scale | Massive object scale | File-system workload scale |
| CDN integration | Excellent | Usually indirect |
| App compatibility | Requires object API | Works with file-based apps |
| Cost | Very cost-effective | Usually more expensive for active file workloads |
| Common AWS service | S3 | EFS, FSx |

### Choose S3 When

- Files are mostly uploaded/downloaded as whole objects.
- You need massive scale.
- You need cheap long-term storage.
- You need CDN delivery.
- You need data lake/log/archive storage.
- Application can use object APIs.

### Choose EFS/FSx When

- Application expects file paths.
- Multiple servers need shared mounted storage.
- File locking or file semantics matter.
- You are migrating a legacy file-based app.
- High-performance file workloads require FSx.

### Choose EBS When

- One server needs low-latency block storage.
- Database needs a local disk volume.
- Shared access is not needed.

---

## 19. Common Interview Architectures

### Architecture 1: User File Upload System

```mermaid
flowchart LR
    Client["Client"] --> API["App API"]
    API --> DB["Metadata DB"]
    API --> S3["S3"]
    S3 --> Event["S3 Event"]
    Event --> Worker["Processing Worker"]
    Worker --> DB
```

Key points:

- App generates presigned URL.
- Client uploads directly to S3.
- DB stores file metadata.
- Worker scans/processes file.
- File becomes active only after validation.

### Architecture 2: Image CDN

```mermaid
flowchart LR
    Uploader["Uploader"] --> S3["S3 Original Images"]
    S3 --> Worker["Resize Worker"]
    Worker --> S3Deriv["S3 Thumbnails"]
    User["User"] --> CF["CloudFront"]
    CF --> S3Deriv
```

Key points:

- Original images are stored separately.
- Thumbnails are generated asynchronously.
- CloudFront serves thumbnails.
- Use versioned keys for cache correctness.

### Architecture 3: Log Lake

```mermaid
flowchart LR
    Apps["Apps"] --> Logs["CloudWatch / Fluent Bit"]
    Logs --> Firehose["Kinesis Firehose"]
    Firehose --> S3["S3 Partitioned Logs"]
    S3 --> Athena["Athena"]
    S3 --> Glue["Glue Catalog"]
```

Key points:

- S3 stores long-term logs.
- Hot logs may remain in CloudWatch/OpenSearch.
- Athena queries partitioned logs.
- Lifecycle transitions old logs to Glacier.

### Architecture 4: ML Training Dataset

```mermaid
flowchart LR
    S3["S3 Dataset"] --> FSx["FSx for Lustre"]
    FSx --> GPU["GPU Training Cluster"]
    GPU --> FSx
    FSx --> S3Out["S3 Model Artifacts"]
```

Key points:

- S3 is durable source of truth.
- FSx gives high-performance file access.
- Output artifacts go back to S3.

### Architecture 5: Legacy Shared File App

```mermaid
flowchart LR
    EC2A["App Server A"] --> EFS["EFS Shared File System"]
    EC2B["App Server B"] --> EFS
    EC2C["App Server C"] --> EFS
```

Key points:

- Use EFS when app expects shared directories.
- Easier migration than rewriting app for S3.
- Watch file locking, metadata operations, and latency.

---

## 20. Storage Scaling Journey

Interviewers often expect you to explain how a storage design evolves.

### Level 1: Store Files on App Server Disk

```mermaid
flowchart LR
    User["User"] --> App["App Server"]
    App --> Disk["Local Disk"]
```

Works for:

- Prototype.
- Single server.
- Very small traffic.

Problem:

- If server dies, files may be lost.
- Multiple app servers cannot see same files.
- Disk fills up.
- Deployment can accidentally remove files.
- Scaling app servers becomes difficult.

Next solution:

```text
Move files out of app server disk.
```

### Level 2: Shared File System

```mermaid
flowchart LR
    App1["App Server 1"] --> EFS["Shared File System<br/>EFS"]
    App2["App Server 2"] --> EFS
    App3["App Server 3"] --> EFS
```

Solves:

- Multiple app servers can access same files.
- App servers become stateless.
- Easier horizontal scaling.

New problems:

- Shared file system can become performance bottleneck.
- File locking and metadata operations can be expensive.
- Not always cost-effective for massive media/log/archive storage.
- Global delivery still needs CDN or replication.

Next solution:

```text
Use object storage for large unstructured files.
```

### Level 3: Object Storage

```mermaid
flowchart LR
    App["App API"] --> S3["S3 Object Storage"]
    App --> DB["Metadata DB"]
```

Solves:

- Massive durable storage.
- App servers do not manage disks.
- Better cost for large objects.
- Good integration with CDN, analytics, events, lifecycle.

New problems:

- App must use object API.
- No normal file-system semantics.
- Business metadata must be stored separately.
- Direct upload through app server is inefficient.

Next solution:

```text
Use presigned URLs so clients upload directly to S3.
```

### Level 4: Direct Upload With Presigned URLs

```mermaid
flowchart LR
    Client["Client"] --> API["App API"]
    API --> DB["Metadata DB"]
    Client --> S3["S3 Direct Upload"]
```

Solves:

- App server does not proxy large files.
- Upload bandwidth scales through S3.
- Better for mobile/web uploads.

New problems:

- Upload can succeed while metadata update fails.
- User can abandon upload.
- File may need virus scan, validation, moderation, or resizing.

Next solution:

```text
Use temporary upload state and async processing.
```

### Level 5: Async Processing Pipeline

```mermaid
flowchart LR
    Client["Client"] --> S3Raw["S3 Raw Upload"]
    S3Raw --> Event["S3 Event"]
    Event --> Worker["Worker / Lambda"]
    Worker --> S3Final["S3 Final Objects"]
    Worker --> DB["Metadata DB"]
```

Solves:

- Image resizing.
- Video transcoding.
- Virus scan.
- Content moderation.
- Metadata extraction.

New problems:

- Processing is eventually consistent.
- Need status tracking.
- Need retries and dead letter queues.
- Need cleanup for failed uploads.

Next solution:

```text
Add CDN and lifecycle management for scale and cost.
```

### Level 6: CDN + Lifecycle + Archive

```mermaid
flowchart LR
    User["User"] --> CF["CloudFront"]
    CF --> S3Hot["S3 Hot Objects"]
    S3Hot --> S3Cold["Glacier / Archive via Lifecycle"]
```

Solves:

- Global low-latency delivery.
- Fewer repeated S3 reads.
- Lower long-term storage cost.

New problems:

- CDN cache invalidation.
- Versioned object keys.
- Restore delay for archived objects.
- Cost monitoring.

Final interview summary:

```text
Local disk is simple but not scalable.
Shared file system helps app-server scaling.
Object storage gives massive durable storage.
Presigned URLs remove app-server upload bottleneck.
Async processing handles validation/transformation.
CDN handles global delivery.
Lifecycle policies handle cost and archival.
```

---

## 21. Decision Framework

### Interview Decision Tree

```text
Need to store large files, images, videos, logs, backups?
  -> Use S3.

Need to serve files globally?
  -> Put CloudFront in front of S3.

Need private upload/download?
  -> Use presigned URLs.

Need large file upload?
  -> Use multipart upload.

Need app-specific search/permissions/status?
  -> Store metadata in DB.

Need shared mounted file system for Linux apps?
  -> Use EFS.

Need Windows SMB shares?
  -> Use FSx for Windows File Server.

Need high-performance ML/HPC file access?
  -> Use FSx for Lustre, often with S3.

Need database disk?
  -> Use EBS, not S3/EFS as primary DB storage.

Need long-term archival?
  -> Use S3 lifecycle to Glacier/Deep Archive.
```

### Common Mistakes

- Storing large files inside SQL database rows.
- Sending large uploads through app servers unnecessarily.
- Treating S3 as a normal file system.
- Forgetting metadata DB.
- Forgetting orphan upload cleanup.
- Making S3 bucket public without need.
- Not using CDN for global media delivery.
- Keeping all logs forever in expensive hot search storage.
- Using EFS when object storage would be simpler and cheaper.
- Using S3 when the application needs file locking and POSIX semantics.

---

## 22. Common Interview Questions

### Q1. Why use S3 instead of storing files in a database?

Because large binary files make databases expensive and slow to backup, replicate, and query. S3 is designed for massive durable object storage. The database should store metadata and references to S3 object keys.

### Q2. How do you upload a large file?

Use multipart upload. The app authorizes the upload and generates presigned part URLs. The client uploads parts directly to S3. After all parts complete, the app or client completes the multipart upload and stores metadata.

### Q3. How do you protect private files?

Keep the bucket private. Store permissions in DB. When a user requests a file, the app checks authorization and returns a short-lived presigned URL or CloudFront signed URL.

### Q4. How do you serve images globally?

Store images in S3 and put CloudFront in front. Generate thumbnails asynchronously and use versioned keys or CDN invalidation to handle updates.

### Q5. How do you store logs cheaply?

Send logs through agents/streams to S3 using partitioned prefixes by service and time. Keep recent searchable logs in CloudWatch/OpenSearch and long-term logs in S3. Query with Athena/Spark and use lifecycle policies for archival.

### Q6. What is the difference between S3 and EFS?

S3 is object storage accessed through APIs. EFS is a managed NFS file system mounted by servers. Use S3 for object storage at massive scale. Use EFS when applications need shared file paths and file-system semantics.

### Q7. What is FSx for Lustre used for?

High-performance file workloads such as ML training, HPC, and analytics. Often S3 stores the durable dataset, and FSx for Lustre provides fast file-system access for compute jobs.

### Q8. What happens if upload to S3 succeeds but DB metadata write fails?

The object becomes orphaned. Use temporary prefixes, upload status, cleanup lifecycle rules, and reconciliation jobs to find and delete or repair orphan objects.

### Q9. How do lifecycle policies help?

They automatically transition objects to cheaper storage classes or delete them based on age, prefix, or tags. This reduces storage cost without manual jobs for simple rules.

### Q10. Is S3 good for appending small logs one line at a time?

No. S3 is object storage, not an append-oriented file system. Usually logs are buffered by agents/streams and written to S3 in batches as compressed files.

---

## 23. Final Mental Model

Use this in interviews:

```text
S3/object storage:
Best for massive durable storage of whole objects such as images, videos, logs, backups, and data lake files.

EFS/FSx/file systems:
Best when applications need mounted shared directories, file paths, file permissions, or file-system semantics.

EBS/block storage:
Best when one server or database needs low-latency disk.
```

The most common scalable file architecture is:

```text
Client -> App API -> presigned URL -> S3
S3 event -> processing worker
Metadata -> SQL/NoSQL DB
Delivery -> CloudFront
Archive -> S3 lifecycle to Glacier
```

If you can clearly explain this architecture, plus the difference between S3, EFS, FSx, and EBS, you are interview-ready for most MNC-level system design discussions on storage.
