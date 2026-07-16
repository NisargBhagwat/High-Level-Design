# Time-Series Databases

## 1. What Time-Series Data Is

**Time-series data** is a sequence of observations associated with timestamps, usually generated continuously and queried over time ranges.

Examples:

- CPU utilization every 10 seconds
- Temperature from an IoT sensor
- Stock trade prices
- API request latency
- Energy consumption
- Vehicle location
- Application business metrics

A **time-series database (TSDB)** is optimized for high-rate timestamped ingestion, time-range queries, aggregation, compression, retention, and downsampling.

## 2. The Problem with a General-Purpose Model

A traditional table can store measurements:

```sql
CREATE TABLE measurements (
    device_id   BIGINT,
    measured_at TIMESTAMP,
    temperature DOUBLE PRECISION
);
```

At small scale this works well. At millions of points per second and long retention:

- Indexes become huge.
- Inserts compete on current index pages.
- Time-window aggregation scans massive data.
- Deleting old rows is expensive.
- Repeated tag values waste storage.
- Compression opportunities are missed.
- Raw data is retained even when only summaries are needed.

TSDBs organize storage and execution around these workload characteristics.

## 3. Time-Series Data Model

A common model has:

- **Timestamp:** when measurement/event occurred
- **Measurement/metric name:** what is measured
- **Tags/labels/dimensions:** indexed attributes used for filtering/grouping
- **Fields/values:** measured numeric or textual values

Example:

```text
metric: cpu_usage
timestamp: 2026-07-14T12:00:00Z
tags: host=api-7, region=india, service=checkout
fields: user_percent=62.1, system_percent=8.4
```

## 4. Series Identity

A time series is often identified by metric name plus complete tag set:

```text
cpu_usage{host="api-7",region="india",service="checkout"}
```

Each distinct tag combination creates a series.

This supports fast filtering but creates the **cardinality problem** when labels have too many distinct values.

## 5. High Cardinality

Bad metric label:

```text
request_latency{user_id="...",request_id="..."}
```

Every request can create a unique series. This consumes:

- Index memory
- Metadata storage
- Compaction work
- Query planning
- Cache

Good labels are bounded dimensions such as service, region, endpoint template, status class, and deployment.

Store request/user identifiers in logs or event systems, not usually metric labels.

## 6. Metrics vs Logs vs Events

### Metrics

Numeric observations optimized for aggregation and alerting.

### Logs

Detailed textual/structured records for individual events.

### Traces

Request spans and causal timing across services.

### Business events

Durable facts such as order created.

These can all include timestamps, but their query, retention, and correctness needs differ. A TSDB is not automatically the best store for full logs or transactional events.

## 7. Common Metric Types

### Counter

Monotonically increases except reset.

Example: total requests.

Queries compute rate of change, not usually raw total.

### Gauge

Can increase and decrease.

Example: queue depth or temperature.

### Histogram

Counts observations in buckets and tracks count/sum.

Example: request latency distribution.

### Summary/quantile sketch

Represents distribution approximations with trade-offs in aggregation.

Model type affects valid aggregation. Adding gauge values across time may be meaningless.

## 8. Write Characteristics

Time-series writes are commonly:

- Append-heavy
- Ordered mostly by recent time
- Batched
- High volume
- Rarely updated after a time window
- Associated with repeated tags

TSDBs exploit this through:

- Sequential logs
- Time-partitioned files
- Columnar compression
- In-memory recent blocks
- Background compaction
- Batch ingestion

## 9. Ingestion Architecture

```mermaid
flowchart LR
    A["Agents/devices/services"] --> I["Ingestion endpoints"]
    I --> Q["Buffer/stream"]
    Q --> W["TSDB writers"]
    W --> H[("Hot time-series storage")]
    H --> C[("Compressed/warm storage")]
    C --> O[("Object/cold storage")]
```

A buffer absorbs bursts and decouples producers. It does not solve sustained ingestion beyond storage capacity; monitor backlog age and apply backpressure/sampling.

## 10. Time Partitioning

Data is divided into time blocks:

```text
2026-07-14 12:00-13:00
2026-07-14 13:00-14:00
```

Benefits:

- Time-range pruning
- Efficient retention deletion
- Immutable older blocks
- Compression after block closes
- Parallel queries

Current blocks receive all writes and can become hot. Distribute further by series hash or tenant.

## 11. Partitioning by Time and Series

Common placement:

```text
partition = time_bucket + hash(series_id)
```

Time supports pruning and lifecycle. Series hash spreads current writes.

Trade-offs:

- Query for one series across long time contacts many time partitions.
- Query across all series in one interval contacts many hash partitions.
- Bucket count must balance metadata and load.

## 12. Compression

Time-series data compresses well because:

- Timestamps often have regular deltas.
- Values change gradually.
- Tags repeat.
- Columns have similar types.
- Older blocks become immutable.

Techniques conceptually include:

- Delta/delta-of-delta timestamp encoding
- Run-length encoding
- Dictionary encoding for tags
- Bit packing
- Floating-value compression
- Columnar blocks

Compression reduces storage and I/O, often improving queries, at CPU cost.

## 13. Retention Policy

Not all raw points need permanent storage.

Example:

```text
Raw 10-second data: 14 days
1-minute rollups: 90 days
1-hour rollups: 3 years
```

Retention should reflect:

- Operational troubleshooting window
- Legal/business requirements
- Query resolution
- Cost
- Recovery needs

Dropping time partitions is more efficient than row-by-row deletion.

## 14. Downsampling

Convert fine-grained points into coarser summaries.

For each minute:

- Count
- Sum
- Minimum
- Maximum
- Average components
- Histogram/sketch

Do not store only averages when later aggregation is required. Average of averages is wrong when groups have different counts.

Store sum and count, or a mergeable distribution representation.

## 15. Continuous Aggregation

Materialize rolling/time-bucket aggregates as data arrives.

```text
Raw events -> 1-minute view -> 1-hour view -> dashboard
```

Benefits:

- Fast dashboards
- Lower long-range scan cost

Problems:

- Late data modifies closed buckets.
- Duplicate data can inflate totals.
- Rebuild/reconciliation needed.

Use event IDs or source sequence and bounded late-update windows.

## 16. Event Time vs Processing Time

### Event time

When the observation occurred at source.

### Processing time

When the database received/processed it.

Networks and offline devices create late data. Choose:

- Accept lateness for a defined window.
- Update historical buckets.
- Mark data estimated/final.
- Reject data beyond retention.

Clock synchronization and source timestamp trust matter.

## 17. Out-of-Order Writes

Late points break pure append order and may require reopening or patching older blocks.

Costs:

- Random writes
- More compaction
- Query merge complexity

Controls:

- Buffer/reorder within window
- Separate late-data segment
- Source sequence number
- Limit maximum lateness
- Periodic compaction

## 18. Duplicate Points

Retries can send the same observation twice.

Possible identity:

```text
(series_id, timestamp, source_sequence)
```

Deduplication choices:

- Last value wins for same timestamp
- Reject duplicate key
- Preserve all events
- Aggregate idempotently by source ID

The correct choice depends on whether points are measurements, events, or counters.

## 19. Query Patterns

Common queries:

- One series over time
- Aggregate many series by tag
- Latest value per device
- Rate over window
- Percentile by endpoint
- Compare current vs previous period
- Detect gaps/anomalies

Example:

```text
p95 request latency by service and region over last 30 minutes
```

Query cost depends on time range, series cardinality, tag selectivity, and aggregation resolution.

## 20. Tag Indexes

TSDBs maintain indexes from tags/labels to series IDs.

```text
service=checkout -> series 1, 7, 20, ...
region=india     -> series 1, 3, 9, ...
```

The query intersects series sets, then reads time blocks.

High-cardinality or frequently changing tags enlarge the index. Fields not used for selection should not automatically become tags.

## 21. Latest-Value Queries

Scanning a full series to find the last point is wasteful.

Systems may maintain:

- Latest-value index/table
- Recent in-memory block
- Device state store

For current device state, a key-value latest-state table plus historical TSDB is often effective.

## 22. Rate Calculation

For a counter:

```text
rate = increase over time / elapsed time
```

Handle:

- Counter reset after restart
- Missing samples
- Irregular intervals
- Wraparound
- Duplicate samples

Raw subtraction can produce negative or misleading rates without reset logic.

## 23. Histograms and Percentiles

You cannot reliably average p95 values from separate machines to obtain a global p95.

Use mergeable histograms/sketches or aggregate raw observations where affordable.

Bucket design trade-off:

- More buckets improve resolution but increase storage/cardinality.
- Fixed buckets must cover expected values.

## 24. High-Availability Replication

Time-series partitions may be replicated across nodes/zones.

Trade-offs:

- Synchronous replication increases ingestion latency.
- Asynchronous replication risks recent loss.
- Duplicate ingestion during failover needs idempotency.
- Repair of large blocks consumes bandwidth.

Telemetry may accept small loss; financial market records may require stronger durability. Configure by data value.

## 25. Sharding

Shard by:

- Tenant
- Series hash
- Metric group
- Time bucket
- Region

Problems:

- One tenant/metric can dominate.
- Global aggregation fans out.
- Rebalancing current data is expensive.
- Long queries touch many shards.

Use virtual partitions and workload-aware placement; isolate large tenants when necessary.

## 26. Hot Series

One series receives excessive writes, such as a globally shared counter.

Mitigations:

- Batch at source
- Shard the logical metric into producer components
- Stream aggregate
- Rate limit/sampling
- Use per-instance series then aggregate

Metrics should usually have one series per instance/partition rather than every producer contending on one key.

## 27. Cardinality Controls

- Allowlist labels.
- Limit distinct series per tenant.
- Reject or drop dangerous labels.
- Template URL paths instead of raw IDs.
- Separate logs from metrics.
- Expire inactive series metadata.
- Monitor series creation rate.

Cardinality limits are reliability controls, not only cost controls.

## 28. Sampling

When full telemetry exceeds value/capacity:

- Fixed-rate sampling
- Adaptive sampling
- Tail/error-biased sampling
- Aggregation at source
- Drop low-value dimensions

Sampling reduces cost but affects rare-event detection and statistical accuracy. Record sampling rate for correct estimates.

## 29. Hot, Warm, and Cold Storage

### Hot

Recent, frequently queried, low-latency data.

### Warm

Compressed, less frequently queried data.

### Cold

Low-cost object/archive storage with slower query or restore.

Moving tiers introduces separate query engines, formats, and latency expectations. A query across hot and cold data may need federation or asynchronous report generation.

## 30. Time-Series Database vs Relational Database

Use relational when:

- Scale is moderate.
- Transactions/relationships dominate.
- Existing SQL engine partitioning meets requirements.
- Operational simplicity matters.

Use specialized TSDB when:

- Ingestion/cardinality is very high.
- Retention/downsampling/compression dominate.
- Time-window functions and metrics are core.
- Horizontal series partitioning is needed.

SQL-based time-series extensions can offer a middle ground.

## 31. Time-Series vs Search/Logs

TSDB:

- Numeric aggregation over time and dimensions

Search/log engine:

- Full-text and detailed event filtering

Object/data lake:

- Cheap long-term raw retention and batch analytics

Large observability systems often use all three with different retention.

## 32. Real-World Example: API Monitoring

Metrics:

```text
request_count{service,route_template,status_class,region}
request_duration_histogram{service,route_template,region}
active_requests{service,instance}
```

Avoid labels:

```text
user_id, request_id, raw_url
```

Architecture:

- Services aggregate metrics in memory.
- Agents batch and send.
- Queue buffers brief bursts.
- TSDB stores raw recent points.
- Continuous rollups store long-term summaries.
- Alerts query recent hot data.
- Object storage retains selected long-term exports.

Amazon Timestream is one managed TSDB example; Prometheus-compatible and SQL time-series systems are other approaches.

## 33. Security and Multi-Tenancy

- Authenticate ingestion and query clients.
- Enforce tenant labels server-side.
- Prevent tenant from querying another tenant's series.
- Apply per-tenant cardinality and ingestion quotas.
- Encrypt transport/storage.
- Avoid sensitive values in labels.
- Audit administrative exports and retention changes.
- Validate timestamps to prevent malicious ancient/future writes.

## 34. Backup and Recovery

Depending on value:

- Replicate recent blocks.
- Snapshot metadata and indexes.
- Export immutable blocks to object storage.
- Retain source streams for replay.
- Test restore of both data and label index.

Metrics may be reproducible and tolerate loss; billing measurements may not. Do not apply one durability policy to all time-series data.

## 35. Monitoring the TSDB

- Ingestion points/bytes per second
- Rejected/dropped points
- Series count and creation rate
- Cardinality by label/tenant
- Out-of-order/late points
- Duplicate rate
- Queue backlog age
- Compaction backlog
- Query latency and scanned series/blocks
- Storage by tier
- Replication lag
- Downsampling/retention job success
- Hot shard/series load

## 36. Advantages

- High timestamped write throughput
- Efficient time-range scans
- Strong compression
- Built-in retention/downsampling patterns
- Tag-based aggregation
- Hot/warm/cold lifecycle
- Time-oriented functions
- Scalable monitoring and IoT workloads

## 37. Disadvantages and New Problems

- High-cardinality labels can overwhelm system
- Limited relational transactions/joins
- Late/out-of-order data complexity
- Aggregate correctness and deduplication
- Hot current partitions and series
- Long-range queries still expensive
- Specialized operations and query language
- Raw retention cost grows rapidly

## 38. When to Use a TSDB

Use when:

- Data is mostly timestamped append observations.
- Queries are time-window aggregations.
- Ingestion and retention are large.
- Compression/downsampling are important.
- Series/tag model fits.

Avoid when:

- Multi-row business transactions dominate.
- Rich joins and mutable entities dominate.
- Dataset is small enough for a relational table.
- Full-text event investigation dominates.

## 39. Design Guidelines

- Distinguish metrics, logs, traces, and events.
- Use bounded low-cardinality labels.
- Partition by time plus series/tenant distribution.
- Define event time and allowed lateness.
- Make retries/deduplication semantics explicit.
- Store mergeable aggregate components.
- Downsample before raw data becomes too expensive.
- Define retention by business value.
- Isolate hot tenants/series.
- Apply quotas at ingestion.
- Monitor series cardinality and backlog age.
- Match durability to data value.

## 40. Common Misconceptions

### "Any data with a timestamp belongs in a TSDB"

Operational entities and logs may fit relational or search systems better. Query shape matters.

### "Tags and fields are interchangeable"

Tags are indexed grouping dimensions and create series cardinality; fields are measured values.

### "Average of averages is the overall average"

Only when groups have equal counts. Store sum and count for correct aggregation.

### "Average p95 gives global p95"

Percentiles are not directly mergeable; use histograms or sketches.

### "Retention means row-by-row deletion"

Time-partition drop/expiry is usually far more efficient.

### "Compression means storage is unlimited"

High ingest and cardinality still create large cost; retention and downsampling remain essential.

## 41. Interview-Ready Summary

Time-series databases optimize append-heavy timestamped observations through time/series partitioning, tag indexes, block storage, compression, downsampling, and retention. A series is identified by metric plus labels, so unbounded labels create cardinality failure. Correct design distinguishes event time from processing time, handles late/duplicate points, stores mergeable aggregates, distributes hot current writes, and tiers old data. Use a TSDB for time-window aggregation at high volume, not merely because records contain timestamps.

## 42. Popular Interview Questions

### 1. What is a time-series database?

Expected answer: A database optimized for high-volume timestamped ingestion, time-range queries, aggregation, compression, retention, and downsampling.

### 2. What is a time series?

Expected answer: A metric/measurement plus a unique tag set associated with timestamped values.

### 3. What is high cardinality?

Expected answer: Too many distinct series/tag combinations, often caused by user/request IDs, consuming index memory and query/ingestion resources.

### 4. Tags vs fields?

Expected answer: Tags are indexed dimensions used for filtering/grouping and define series identity; fields are measured values.

### 5. How do you partition time-series data?

Expected answer: Time buckets for pruning/retention plus series/tenant hash buckets to spread current writes and bound partitions.

### 6. Why does time-series data compress well?

Expected answer: Ordered timestamps, small deltas, repeated tags, similar values, columnar types, and immutable old blocks.

### 7. What is downsampling?

Expected answer: Replacing fine-grained points with coarser time-bucket summaries for longer retention and faster queries.

### 8. Why is average of averages dangerous?

Expected answer: Unequal sample counts bias it. Store mergeable sum/count or a suitable sketch/histogram.

### 9. How do you handle late data?

Expected answer: Define allowed lateness/watermarks, patch historical buckets or recompute windows, and distinguish event time from processing time.

### 10. How do you handle duplicate samples?

Expected answer: Define point identity and use replace, reject, preserve, or idempotent aggregation according to measurement semantics.

### 11. What are hot-series mitigations?

Expected answer: Batch at source, use per-producer series, shard logical counters, stream aggregate, sample, and rate limit.

### 12. TSDB vs relational database?

Expected answer: Relational fits moderate scale and transactional relationships; TSDB fits massive append/time-window workloads with retention/compression.

### 13. TSDB vs log search?

Expected answer: TSDB optimizes numeric time aggregation; log search optimizes detailed text/structured event retrieval.

### 14. What storage tiers would you use?

Expected answer: Hot recent data for low latency, warm compressed rollups, cold object/archive storage with slower/federated access.

### 15. Which TSDB metrics matter?

Expected answer: Ingestion/drops, series count/cardinality, backlog age, out-of-order rate, compaction, query scan/latency, storage, replication, and retention jobs.
