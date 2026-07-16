# Data Lake Basics

## 1. The Analytics Data Problem

An organization has data in:

- SQL databases
- NoSQL stores
- Application events
- Logs
- SaaS systems
- CSV/Excel files
- Images/documents
- IoT streams

Copying every source directly into one relational warehouse can be expensive, rigid, and slow to onboard. Keeping data only in source systems prevents cross-domain analytics and can overload production.

## 2. What a Data Lake Is

A data lake is a durable scalable repository that stores structured, semi-structured, and unstructured data, often in object storage, while independent compute engines process/query it.

```mermaid
flowchart LR
    S["Databases / events / logs / files"] --> I["Batch + streaming ingestion"]
    I --> L["Object-storage data lake"]
    L --> C["Catalog + governance"]
    L --> Q1["SQL query engine"]
    L --> Q2["Spark/ETL"]
    L --> Q3["ML training"]
```

AWS example: Amazon S3 for data, AWS Glue Data Catalog for metadata, Lake Formation/IAM for governance, and Athena/EMR/Glue/Redshift Spectrum/SageMaker as consumers.

## 3. Problem It Solves

- Central durable history across sources
- Storage independent from compute
- Multiple analytics/ML engines over the same data
- Raw data retained for reprocessing
- Lower-cost scale than keeping all history in transactional databases
- Batch and streaming ingestion
- Cross-domain analysis

It introduces governance, quality, schema, partition, small-file, privacy, and consistency complexity.

## 4. Data Lake Is Not a Database Dump Folder

An unmanaged bucket of random files becomes a data swamp:

- Nobody knows ownership/meaning.
- Schemas conflict.
- Data cannot be found.
- Access is overbroad.
- Duplicate copies disagree.
- Queries scan too much and cost heavily.
- Sensitive data spreads without retention/deletion.

A usable lake needs contracts, catalog, zones, data quality, lineage, access control, and operations.

## 5. Data Lake Versus Data Warehouse

| Data lake | Data warehouse |
|---|---|
| Object/file storage, broad formats | Managed relational analytical tables |
| Schema often applied/read through catalog | Strong modeled schema on load/use |
| Raw + curated + unstructured | Mainly structured curated data |
| Multiple independent engines | Warehouse compute/query engine |
| Low-cost large history | Optimized governed BI performance |
| More engineering/governance responsibility | More managed performance/concurrency semantics |

They are complementary: lake stores broad history; warehouse serves highly curated BI workloads.

## 6. Data Lakehouse

A lakehouse adds table-management features over object storage, such as:

- ACID-like table commits
- Snapshot/time travel
- Schema evolution/enforcement
- Partition evolution
- Upserts/deletes
- Concurrent writers/readers
- Compaction and metadata indexes

Open table formats include Apache Iceberg, Delta Lake, and Apache Hudi. They store data files plus transactional metadata/manifests.

## 7. Storage and Compute Separation

```mermaid
flowchart TB
    S3["Durable object data"]
    S3 --> A["SQL engine"]
    S3 --> E["Spark ETL"]
    S3 --> M["ML training"]
    S3 --> W["Warehouse external query"]
```

Benefits:

- Compute clusters start/stop independently.
- Different engines use one governed dataset.
- Storage scales without keeping compute running.

New problem: many engines must agree on schema/table commit and not corrupt shared data.

## 8. Data Zones

A common layout:

```text
raw/bronze
validated/cleaned/silver
curated/business/gold
quarantine
sandbox (controlled)
```

Names differ; responsibilities matter more than labels.

## 9. Raw Zone

Stores source-aligned immutable data with minimal transformation.

Goals:

- Preserve replay/audit fidelity
- Allow reprocessing after code/schema fixes
- Capture ingestion metadata and source position
- Restrict access because raw data may contain sensitive fields

Do not silently modify old raw files. New corrections are new versions/events with lineage.

## 10. Validated/Cleaned Zone

Data has:

- Parsed schema
- Type normalization
- Basic deduplication
- Invalid records separated
- Standard timestamps/identifiers
- Quality checks
- Efficient format/compression

It should remain close enough to source semantics for multiple downstream uses.

## 11. Curated/Business Zone

Contains modeled datasets for specific business consumption:

- Customer 360 view
- Daily revenue
- Product funnel
- Fraud features
- Finance-approved facts/dimensions

Curated data has clear owner, definitions, freshness SLO, quality rules, and consumer contract.

## 12. Quarantine Zone

Invalid/unparseable records go to a restricted quarantine with:

- Original payload/reference
- Failure reason
- Source and ingestion time
- Schema/version
- Repair status

Do not drop malformed data silently or mix it into trusted tables. Quarantine requires an owner and retention/repair process.

## 13. Batch Ingestion

Sources deliver periodic files/exports:

```mermaid
flowchart LR
    D[("Operational DB")] -->|"daily snapshot/export"| R["Raw S3"]
    F["Partner files"] --> R
    R --> T["Scheduled transform"]
    T --> C["Curated tables"]
```

Design:

- Stable batch/run ID
- Manifest and checksums
- Idempotent rerun
- Watermark/date range
- Completeness validation
- Late/missing batch detection

## 14. Streaming Ingestion

Events/logs arrive continuously through Kafka/Kinesis/Firehose or equivalent.

```mermaid
flowchart LR
    P["Event producers"] --> K["Stream"]
    K --> S["S3 raw micro-batches"]
    K --> RT["Real-time processor"]
    S --> BT["Batch/table compaction"]
```

Use checkpointing, duplicate handling, event-time/watermarks, bounded file size/latency, and replay.

## 15. Change Data Capture

CDC reads database change logs and writes inserts/updates/deletes to the lake/stream.

Benefits:

- Lower source query load than repeated full scans
- Near-real-time changes
- Ordered positions within source log/partition

Challenges:

- Initial snapshot + change-log handoff
- Schema changes
- Deletes/tombstones
- Transaction boundaries
- Duplicate/replayed changes
- Source log retention/connector lag

Raw CDC is not automatically a business event contract.

## 16. Ingestion Idempotency

Batch/stream jobs retry.

Use:

- Source event/file ID
- Batch/run ID
- Source offset/log sequence
- Deterministic output partition/file names or transactional table commits
- Processed-manifest/inbox
- Atomic publish of completed table snapshot

Writing random duplicate files on retry produces double-counted queries.

## 17. Atomic Data Publication

Object stores do not give a transaction across many data files by default.

Unsafe:

```text
query reads partition while ETL writes half its files
```

Patterns:

- Write to staging prefix, validate, publish manifest/current pointer.
- Create new immutable partition/version then atomically update catalog/table metadata.
- Use an open table format with transactional snapshot commit.

Readers consume only committed snapshots.

## 18. Row-Oriented Formats

JSON/CSV/Avro-like row records are useful for:

- Raw ingestion
- Streaming records
- Reading most fields of one record
- Schema evolution with a suitable encoded format

JSON/CSV are human-friendly but verbose and weakly typed. Avro/other binary row formats can carry stronger schemas and compression.

## 19. Columnar Formats

Parquet and ORC organize values by column and include metadata/statistics.

Good for analytics:

```sql
SELECT region, SUM(amount)
FROM orders
WHERE event_date = DATE '2026-07-14'
GROUP BY region;
```

The engine reads selected columns and prunes row groups/files using statistics, reducing I/O and cost.

Poor fit for one-record-at-a-time app updates; tables use new files/metadata commits rather than in-place row writes.

## 20. Compression

Columnar encodings plus codecs such as Snappy/ZSTD/Gzip alternatives reduce storage and scanned bytes.

Choose from:

- Compression ratio
- CPU cost
- Splittability/parallelism
- Engine support
- Latency

Benchmark typical query and ETL, not only file size.

## 21. Partitioning

Partitioning organizes data by commonly filtered values:

```text
orders/event_date=2026-07-14/region=IN/part-0001.parquet
```

Query with date/region filter scans fewer objects.

Good partition columns:

- Common filters
- Moderate bounded cardinality
- Reasonably balanced data
- Stable business semantics

## 22. Over-Partitioning

Bad:

```text
partition by user_id
```

with millions of users.

Problems:

- Millions of directories/metadata entries
- Tiny files
- Slow planning/catalog
- Uneven hot partitions

Use time/business region/tenant tier, bucketing/hash within files, clustering/sorting, or table-format data skipping instead.

## 23. Partition Pruning

A query engine skips partitions only when filters can be mapped to partition metadata.

Good:

```sql
WHERE event_date BETWEEN DATE '2026-07-01' AND DATE '2026-07-14'
```

Risky:

```sql
WHERE function(event_timestamp) = ...
```

depending on optimizer. Expose explicit partition columns and teach consumers to filter them.

## 24. Small-File Problem

Streaming jobs can create thousands of tiny files per hour.

Effects:

- Many object requests
- Slow query planning/listing
- Poor scan throughput
- Catalog overhead
- Higher cost

Run compaction to combine small files into healthy target sizes while preserving table snapshots/partition semantics.

## 25. Compaction

Compaction reads many small files and writes fewer larger files.

```mermaid
flowchart LR
    S["1,000 tiny files"] --> C["Compaction job"]
    C --> L["10 larger columnar files"]
    L --> M["Commit new table snapshot"]
    M --> X["Expire old files after safety window"]
```

Do not delete old files before readers stop referencing them. Table formats manage snapshot references/expiration; manual systems need manifests and grace periods.

## 26. File Size Trade-Off

Too small:

- Metadata/request overhead
- Poor throughput

Too large:

- Less parallelism
- Bigger retry/rewrite cost
- Slow selective updates
- Skewed tasks

Target depends on engine, query, compression, partition volume, and object-store behavior. Measure rather than memorize one universal size.

## 27. Data Catalog

A catalog stores metadata:

- Dataset/table name and owner
- Location
- Schema and partition columns
- File/table format
- Classification/tags
- Statistics
- Version/freshness
- Documentation and lineage links

AWS Glue Data Catalog is the AWS example and integrates with Athena, EMR, Glue, and other analytics services.

## 28. Catalog Is Not the Data

The catalog points to underlying objects. Deleting catalog metadata may not delete objects; deleting objects can leave broken catalog tables.

Manage both through controlled table/lifecycle operations and reconciliation. Access to catalog metadata also does not necessarily grant storage/KMS access.

## 29. Schema-on-Read and Schema-on-Write

- **Schema-on-read:** store flexible raw data and interpret through query/processing schema.
- **Schema-on-write:** validate/transform into a defined schema before trusted use.

Mature lakes use both:

- Raw zone preserves source with flexible read.
- Validated/curated zones enforce schemas and quality before consumers depend on them.

## 30. Schema Evolution

Changes include:

- Add optional column
- Rename/remove column
- Change type/unit/meaning
- Split/merge fields
- Change nested structures

Safe practice:

- Version producer contract.
- Use stable column IDs/table-format support where possible.
- Add compatible columns first.
- Backfill/migrate explicitly.
- Keep readers able to handle old/new data.
- Never change semantic units under same field silently.

## 31. Data Quality

Quality dimensions:

- Completeness
- Uniqueness
- Validity
- Consistency
- Accuracy
- Timeliness/freshness
- Referential integrity

Examples:

```text
order_id not null
amount >= 0
currency in supported set
event_date within expected range
duplicate event_id rate < threshold
row count within expected bounds
```

Block/quarantine bad data according to severity and publish quality status with the table.

## 32. Data Contracts

A producer-consumer contract defines:

- Dataset/event meaning
- Schema and compatibility
- Owner/contact
- Freshness and availability SLO
- Quality expectations
- Sensitive classifications
- Retention
- Change/deprecation process

Without contracts, downstream pipelines discover breaking changes after dashboards fail.

## 33. Lineage

Lineage records:

- Source systems/files/tables
- Transform/job/version
- Input/output snapshots
- Business derivation
- Downstream consumers

It helps answer:

- Which dashboards are affected by a bad source?
- Where did this field come from?
- Can this table be safely deleted?
- Which data must be reprocessed after a bug fix?

## 34. Governance and Ownership

Every dataset needs:

- Domain/business owner
- Technical steward
- Classification
- Access approval process
- Retention/deletion policy
- Quality/freshness SLO
- Cost attribution
- Incident/runbook

A central platform can enforce standards while domains own meaning and quality.

## 35. Security Layers

On AWS, access can involve:

- IAM principal/policy
- S3 bucket/access-point policy
- Lake Formation permissions
- Glue catalog permissions
- KMS key policy
- Analytics service workgroup/role
- Network endpoint controls

Use least privilege, separate producer/consumer/admin roles, and deny direct raw-bucket access when governed table access is required.

## 36. AWS Lake Formation

Lake Formation provides centralized governance for data lakes and integrates with the AWS Glue Data Catalog.

Current capabilities include fine-grained controls at database/table/column and, for supported integrations, row/cell levels; tag-based permission management; cross-account sharing; and audit integration.

Lake Formation augments IAM rather than making all S3/KMS/network policy irrelevant. Understand the permission path used by each query engine.

## 37. Data Classification

Classify fields/datasets:

- Public
- Internal
- Confidential
- PII/sensitive personal data
- Financial/payment
- Health/regulatory
- Secrets (should generally not enter lake)

Use tags to drive masking, column access, retention, encryption, and monitoring. Discovery/classification tools assist but need human ownership and validation.

## 38. Row/Column Security and Masking

Examples:

- Finance sees full revenue table.
- Regional analyst sees only their region's rows.
- Support sees masked email/phone.
- Data science receives tokenized customer ID.

Prefer centralized governed views/filters/table permissions rather than copying separate uncontrolled datasets for every audience.

## 39. Privacy and Deletion

Object data is immutable/versioned and copied across zones, tables, snapshots, and backups, making deletion complex.

Design early:

- Minimize personal data.
- Tokenize/pseudonymize stable identifiers.
- Track subject-to-object/table lineage.
- Use table formats supporting row-level delete/rewrite where needed.
- Expire old snapshots/data files.
- Propagate deletion/tombstone through derived tables.
- Handle backups according to legal policy and reapply deletion after restore.

## 40. Encryption

- Encrypt S3 objects and query results.
- Control KMS key policies and grants.
- Use TLS/private endpoints as needed.
- Separate keys by environment/data class/account when justified.
- Plan cross-account/region access and key recovery.

Encryption does not replace row/column authorization or prevent authorized data exfiltration.

## 41. Query Engines on AWS

Examples:

- Athena: serverless SQL over cataloged S3 data.
- EMR/Spark: distributed processing/ETL/ML.
- AWS Glue: managed ETL/catalog/crawlers.
- Redshift Spectrum/external access: warehouse queries over S3 data.
- SageMaker and ML services: training/feature workflows.

Choose based on query latency, concurrency, transformation complexity, ecosystem, cost, and governance support.

## 42. Query Cost Optimization

For scan-priced/serverless queries:

- Use columnar compression.
- Select only needed columns.
- Filter partition columns.
- Compact tiny files.
- Maintain statistics/manifests.
- Pre-aggregate common dashboards.
- Set workgroup budgets/limits.
- Lifecycle query results.
- Avoid repeated full raw scans.

Cost and performance often improve together because both depend on bytes/files scanned.

## 43. Table Formats

Apache Iceberg, Delta Lake, and Apache Hudi provide metadata/transaction layers over object files.

They can support varying combinations of:

- Atomic snapshot commits
- Concurrent readers/writers
- Upsert/delete
- Schema/partition evolution
- Time travel
- Compaction

Choose based on engine interoperability, operational ecosystem, update pattern, governance, and team experience. Do not casually mix writers that do not share the same commit protocol.

## 44. Snapshot and Time Travel

Table snapshot points to a consistent set of data files/manifests.

Benefits:

- Queries see committed state
- Rollback/reproduce old result
- Safe compaction

Costs:

- Old snapshots/files consume storage
- Expiration must respect readers/audit/recovery
- Time travel is not an independent backup if same account/catalog can be destroyed

## 45. Late and Out-of-Order Data

An event for yesterday may arrive today.

Options:

- Reopen/update affected partition/table snapshot.
- Use event-time windows with allowed lateness.
- Maintain correction/upsert table.
- Recompute downstream aggregates.
- Publish freshness/completeness status.

Never assume ingestion date equals business event date.

## 46. Deduplication

Duplicates come from producer retry, stream redelivery, batch rerun, and CDC replay.

Use:

- Stable event/business ID
- Source offset/version
- Windowed dedup for streams
- Merge/upsert in table format
- Batch manifest uniqueness
- Idempotent partition replacement/snapshot commit

Define whether two similar events are true duplicates or separate legitimate actions.

## 47. Data Lake Backup and DR

S3 durability is not enough for every threat.

Protect:

- Objects/data files
- Table metadata/manifests
- Glue catalog definitions
- Lake Formation permissions/tags
- KMS keys
- ETL code/configuration
- Orchestration/checkpoints

Use versioning/replication/backup/Object Lock according to RPO/threat, and test rebuilding catalog/query access in another account/region.

## 48. Observability

Monitor:

- Ingestion lag and missing batches
- Source-to-raw count/bytes/checksum
- Stream/CDC checkpoint lag
- Invalid/quarantine records
- Data freshness per table/partition
- Quality-rule failures
- File count/average size
- Compaction backlog
- Schema changes
- Query bytes/cost/latency/failures
- Access-denied and unusual exports
- Storage growth/lifecycle
- Lineage/job failures

Technical job success does not prove business data correctness.

## 49. Common Architecture Example

```mermaid
flowchart TB
    DB[("Operational DB")] --> CDC["CDC stream"]
    APP["Application events"] --> K["Kinesis/Kafka"]
    LOG["Logs"] --> FH["Firehose"]
    FILE["Partner files"] --> RAW["S3 raw zone"]
    CDC --> RAW
    K --> RAW
    FH --> RAW
    RAW --> GLUE["Glue/Spark validation + transform"]
    GLUE --> VAL["S3 validated Parquet/Iceberg"]
    VAL --> CUR["Curated business tables"]
    CAT["Glue Data Catalog"] --> VAL
    CAT --> CUR
    LF["Lake Formation governance"] --> CAT
    CUR --> ATH["Athena / BI"]
    VAL --> ML["ML / EMR"]
```

## 50. Failure Scenarios

### ETL writes half a partition and fails

Readers see partial data in naive layout. Write staging + validate + atomic manifest/table snapshot commit.

### Batch rerun doubles revenue

Output was append-only without batch/event idempotency. Use run manifest, deterministic partition replacement, dedup/upsert.

### Query scans entire lake

Missing partition filter/columnar format/compaction. Enforce workgroup limits and optimize layout.

### Schema type changes silently

Contract/compatibility failed. Quarantine, version schema, migrate readers and backfill.

### Millions of tiny files slow queries

Buffer ingestion and compact; tune partition cardinality and table maintenance.

### Data is deleted from catalog but still exposed

Catalog and S3 lifecycle/access were inconsistent. Reconcile underlying data and permission layers.

### Personal data remains in old snapshots

Deletion workflow omitted table snapshots/data files/derived tables. Track lineage and expire/rewrite according to policy.

## 51. Advantages

- Massive low-cost durable storage
- Structured, semi-structured, unstructured data
- Storage/compute separation
- Multiple engines and use cases
- Raw history for replay/reprocessing
- Open formats and scalable analytics

## 52. Limitations and New Problems

- Governance and ownership complexity
- Eventual freshness and quality uncertainty
- Schema evolution and duplicates
- Small files/partitioning/query-cost tuning
- Multi-file transactional publication
- Privacy deletion across copies/snapshots
- Catalog/permission/lineage operations
- Not suited for low-latency transactional application queries

## 53. Common Misconceptions

### "A data lake is just an S3 bucket"

No. It also needs catalog, governance, quality, lineage, contracts, table layout, and operations.

### "Schema-on-read means no schema"

Readers still need schema; trusted zones enforce it deliberately.

### "Partition by every query field"

Over-partitioning creates tiny files and metadata overhead.

### "Parquet makes every query fast"

Partition pruning, file size, sorting/statistics, selected columns, and query design still matter.

### "Table time travel is a backup"

It helps logical recovery but shares storage/catalog/control plane; independent backup may still be required.

## 54. Design Checklist

- Business use cases and consumers?
- Sources, ownership, batch/stream/CDC and volumes?
- Raw/validated/curated/quarantine responsibilities?
- Immutable source positions, IDs, manifests, checksums?
- Idempotent rerun/dedup/late-data behavior?
- File format/compression by zone and query?
- Partition columns/cardinality/skew and file target size?
- Atomic publication/transactional table format?
- Catalog, schema evolution, data contract, owner?
- Quality rules, freshness SLO, quarantine workflow?
- Lineage and downstream impact discovery?
- IAM/S3/Lake Formation/KMS permission path?
- PII classification, row/column controls, deletion propagation?
- Compaction/snapshot expiration/table maintenance?
- Query budgets, bytes scanned, performance monitoring?
- Data/catalog/permissions/keys/code backup and DR test?

## 55. Official References

- [AWS Lake Formation documentation](https://docs.aws.amazon.com/lake-formation/)
- [What is AWS Lake Formation?](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [Lake Formation terminology and Glue Data Catalog](https://docs.aws.amazon.com/lake-formation/latest/dg/how-it-works-terminology.html)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)

## 56. Interview Summary

A data lake stores broad raw and curated datasets in scalable object storage while compute engines run independently. A production lake is not a bucket of files: it needs raw/validated/curated/quarantine zones, idempotent batch/stream/CDC ingestion, columnar formats, sensible partitioning, small-file compaction, catalog, transactional table commits, schema contracts, quality, lineage, governance, privacy deletion, and DR. S3 stores the bytes; Glue catalogs schemas/locations; Lake Formation/IAM/KMS govern access; Athena/EMR/Glue/Redshift/SageMaker consume data. Use a warehouse for highly curated BI where its managed performance/concurrency is a better fit.

## 57. Popular Interview Questions

### 1. What is a data lake?

Expected answer points:

- Scalable repository for structured/semi/unstructured data, commonly object storage.
- Independent compute, catalog/governance, raw and curated use.

### 2. Data lake versus data warehouse?

Expected answer points:

- Lake holds broad raw/history/open formats/multiple engines.
- Warehouse serves modeled structured BI with managed performance; often complementary.

### 3. What is a lakehouse?

Expected answer points:

- Table transaction/metadata layer over object storage adding snapshots, ACID-like commits, evolution, updates/deletes.
- Iceberg/Delta/Hudi examples.

### 4. What are raw, validated, and curated zones?

Expected answer points:

- Raw preserves source; validated enforces parse/quality/efficient format; curated models business consumption.
- Quarantine invalid records.

### 5. Why use Parquet?

Expected answer points:

- Columnar compression and selective-column/statistics pruning for analytics.
- Not transactional row-update storage by itself.

### 6. How do you choose partitions?

Expected answer points:

- Common filters, moderate cardinality, balanced volume, stable semantics.
- Avoid user-ID/high-cardinality over-partitioning and tiny files.

### 7. What is the small-file problem?

Expected answer points:

- Object requests/metadata/planning dominate scan and cost.
- Buffer and compact into larger files, tune partitions/table maintenance.

### 8. How do you make ingestion idempotent?

Expected answer points:

- Event/source offset/batch ID, manifests, deterministic output, dedup/upsert.
- Atomic table snapshot/pointer; rerun cannot double count.

### 9. What does a data catalog do?

Expected answer points:

- Stores table location, schema, partitions, format, owner/stats/classification.
- It is metadata, not underlying data; both access paths matter.

### 10. How do you govern an S3 data lake?

Expected answer points:

- IAM/S3/KMS plus Lake Formation/catalog fine-grained controls, classification/tags, audit.
- Owners, contracts, quality, lineage, retention/deletion.

### 11. How do you handle concurrent ETL readers/writers?

Expected answer points:

- Staging + manifest/current pointer or transactional table format snapshot commit.
- Readers see only committed snapshot; retain old files until safe.

### 12. How do you optimize data-lake query cost?

Expected answer points:

- Partition pruning, columnar compression, compact files, select columns, statistics/pre-aggregation.
- Workgroup budgets and query monitoring.
