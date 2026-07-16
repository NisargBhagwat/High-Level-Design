# Search Indexes

## 1. What a Search Index Is

A **search index** is a specialized data structure and retrieval system optimized for finding documents by text, fields, filters, and relevance rather than only exact primary keys.

Examples:

- Product search
- Document search
- Log investigation
- Autocomplete
- Faceted catalog navigation
- Knowledge-base retrieval

The foundational structure is an **inverted index**.

## 2. The Problem with Ordinary Database Lookup

A B-tree can efficiently answer:

```sql
WHERE product_id = 100
WHERE price BETWEEN 1000 AND 5000
```

It is not ideal for:

```text
Find products containing words related to "wireless mechanical keyboard"
Rank the best matches
Allow spelling variation
Filter by brand and price
Return category facets
```

`LIKE '%keyboard%'` often scans many values and lacks linguistic analysis and relevance ranking.

Search indexes transform text into terms and map terms back to documents.

## 3. Forward vs Inverted Index

### Forward representation

```text
Document 1 -> [wireless, keyboard, bluetooth]
Document 2 -> [mechanical, keyboard, switch]
```

### Inverted index

```text
wireless   -> [Document 1]
keyboard   -> [Document 1, Document 2]
mechanical -> [Document 2]
```

The engine finds postings for query terms, combines them, filters candidates, calculates scores, and retrieves stored fields.

## 4. Indexing Pipeline

```mermaid
flowchart LR
    D["Source document"] --> C["Character filtering"]
    C --> T["Tokenizer"]
    T --> F["Token filters"]
    F --> I[("Inverted index")]
```

Example input:

```text
"Wireless Keyboards"
```

Possible terms:

```text
wireless
keyboard
```

The analyzer used at query time must be compatible with the index analyzer.

## 5. Tokenization

A tokenizer divides text into terms.

Challenges:

- Punctuation
- Hyphens
- Email and URLs
- Languages without spaces
- Product codes
- Emoji
- Mixed scripts

One tokenizer does not fit every field. A product SKU should not be analyzed like a paragraph.

## 6. Normalization

Token filters may:

- Lowercase
- Remove accents
- Normalize Unicode forms
- Map synonyms
- Remove selected stop words
- Stem/lemmatize
- Create edge prefixes for autocomplete

Example:

```text
Running, runs, ran -> run
```

Aggressive normalization increases recall but can reduce precision and alter important names.

## 7. Stemming and Lemmatization

### Stemming

Rule-based reduction that may produce non-dictionary roots.

### Lemmatization

Language-aware mapping to a base word.

Trade-offs:

- Better matching across word forms
- Language and domain complexity
- Incorrect conflation of distinct terms

Use field-specific analyzers and test with real queries.

## 8. Stop Words

Common words may be removed to reduce noise.

But in some domains they matter:

```text
"The Who"
"to be or not to be"
product model "One"
```

Modern relevance systems do not always need aggressive stop-word removal. Test domain impact.

## 9. Synonyms

```text
tv <-> television
mobile <-> smartphone
```

Benefits:

- Improved recall

Problems:

- Direction matters.
- Multi-word phrases are complex.
- Domain meaning changes.
- Index-time synonyms require reindexing when changed.
- Query-time synonyms increase query complexity.

Manage synonyms as a versioned product/search asset.

## 10. Field Mapping

Each field has a type and indexing behavior:

- Analyzed text
- Exact keyword
- Numeric
- Date
- Boolean
- Geographic point
- Nested/object

Example product:

```json
{
  "name": "Wireless Keyboard",
  "brand": "ExampleCo",
  "priceMinor": 250000,
  "categories": ["keyboards", "electronics"]
}
```

`name` is analyzed text; `brand` and `categories` often need exact keyword facets; price is numeric.

Incorrect automatic mapping can create type conflicts, excessive fields, and inefficient indexes.

## 11. Postings

An inverted index posting can include:

- Document ID
- Term frequency
- Position
- Offsets
- Field information

Positions support phrase queries:

```text
"mechanical keyboard"
```

Offsets support highlighting.

Storing more information enables features but increases index size and write cost.

## 12. Relevance Ranking

Search is not only matching; it ranks candidates.

Signals can include:

- Term frequency
- Inverse document frequency
- Field importance
- Phrase/proximity
- Freshness
- Popularity
- Business rules
- Personalization
- Semantic/vector score

BM25 is a common lexical ranking family balancing term frequency and rarity. It is not a business-complete ranking by itself.

## 13. TF-IDF Intuition

- A term appearing many times in a document may be important to that document.
- A term appearing in every document carries less distinguishing value.

```text
score increases with term frequency
score decreases when term is common across corpus
```

BM25 improves this with saturation and document-length normalization.

## 14. Query Types

### Term query

Exact indexed term, suitable for keyword fields.

### Match query

Analyzes input and matches text terms.

### Phrase query

Terms occur in order/nearby.

### Boolean query

Must/should/must-not combinations.

### Range query

Numeric/date range.

### Prefix/wildcard/fuzzy query

Useful for autocomplete or typo tolerance but can be expensive.

Bound expensive query forms and avoid leading wildcard over large vocabularies without dedicated design.

## 15. Filtering vs Scoring

Filter:

```text
brand = X
price between A and B
in_stock = true
```

Scoring:

```text
How relevant is text to query?
```

Filters can often use efficient bitsets/caches and do not need relevance score. Separate mandatory constraints from score signals.

## 16. Facets and Aggregations

Facets show counts by category, brand, size, or price bucket.

```text
Brand A (120)
Brand B (87)
Under INR 2,000 (45)
```

Aggregations over large candidate sets can be expensive and memory-intensive.

Controls:

- Limit facet fields/buckets
- Use exact keyword/numeric mappings
- Precompute common facets
- Approximate when acceptable
- Apply query filters early

## 17. Autocomplete

Approaches:

- Edge n-gram prefixes
- Completion/prefix structure
- Search-as-you-type fields
- Popular query index
- Trie/FST-like structure

Example terms for `keyboard`:

```text
k, ke, key, keyb, keybo, ...
```

Costs:

- More index terms and storage
- Very short prefixes match too much
- Ranking must combine popularity and relevance

Use minimum prefix length, rate limits, and precomputed popular suggestions.

## 18. Fuzzy Search and Typo Tolerance

Fuzzy matching considers edit distance.

Benefits:

- Handles misspellings

Costs:

- Expands query into many candidate terms
- Expensive for short/common words
- Can reduce precision

Limit edit distance, prefix length, and expansion count. Apply domain dictionaries and popularity ranking.

## 19. Search Index as Derived Data

The transactional database is usually authoritative. Search is a denormalized projection.

```mermaid
flowchart LR
    DB[("Product database") ] --> O["Outbox/CDC"]
    O --> S["Indexer"]
    S --> I[("Search index")]
    Q["Search API"] --> I
    Q --> DB
```

Search returns candidates. Final product details, price, permissions, and inventory are verified from appropriate authoritative/read models.

## 20. Why Not Dual Write Directly

Unsafe:

```text
Update database
Update search index
```

One can fail.

Use:

- Transactional outbox
- CDC
- Durable event stream
- Idempotent versioned indexing
- Reconciliation

Search may lag; define and monitor freshness.

## 21. Near-Real-Time Visibility

Search engines often buffer writes and periodically refresh searchable segments.

Consequences:

- A successful index write may not be searchable immediately.
- Frequent refresh improves freshness but increases segment/merge overhead.
- Bulk indexing benefits from less frequent refresh.

Search freshness is distinct from durable ingestion acknowledgement.

## 22. Segments and Merging

Many search engines write immutable index segments.

```text
New documents -> memory/buffer -> new segment
Background merge -> larger segment
```

Benefits:

- Efficient sequential immutable structures
- Concurrent readers

Costs:

- Merge uses CPU, disk, and temporary space.
- Updates create new versions and mark old docs deleted.
- Heavy indexing can cause merge-induced latency.

Monitor merge backlog and disk headroom.

## 23. Updates and Deletes

In an immutable-segment model, update is conceptually:

```text
mark old document deleted
index new document
```

Deletes remain as tombstones until merges reclaim space.

High update rates create:

- Write amplification
- Tombstone growth
- Merge pressure

Search engines are often best for read-heavy documents rather than hot per-field transactional updates.

## 24. Sharding a Search Index

Documents are distributed among primary shards, commonly by hash of document/routing key.

Search flow:

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant S1 as Search shard 1
    participant S2 as Search shard 2
    participant S3 as Search shard 3

    C->>S1: Query
    C->>S2: Query
    C->>S3: Query
    S1-->>C: Local top results
    S2-->>C: Local top results
    S3-->>C: Local top results
    C->>C: Merge global top results/facets
```

Every-shard fanout means shard count affects latency and work.

## 25. Primary Shards and Replicas

- Primary shard accepts/indexes owned document changes.
- Replica shard copies data and can serve searches/failover.

Benefits:

- Read scale
- Availability

Costs:

- Indexing replicated to each copy
- More storage and merge work
- Relocation/recovery load

Replica count does not solve poor shard sizing or hot routing.

## 26. Choosing Shard Count

Too few:

- Large shards
- Slow recovery/movement
- Limited parallelism

Too many:

- Every query fans out more
- More metadata, files, memory, and merges
- Small shards waste resources

Shard count is difficult to change for some engines/layouts and often requires reindexing. Use growth estimates and operational recovery targets.

## 27. Routing

Default hash by document ID distributes documents.

Custom routing such as tenant ID:

- Makes tenant-scoped queries hit fewer shards.
- Keeps tenant data together.

Risk:

- Large tenant creates hot/oversized shard.
- Routing key must be supplied consistently for update/delete.

Use routing only with skew strategy.

## 28. Deep Pagination

Offset pagination such as result 1,000,000 requires every shard to collect many candidates before global merge.

Use stable cursor/search-after:

```text
sort by relevance/freshness plus unique document ID
return last sort tuple as cursor
```

For a stable multi-page snapshot, use engine-supported point-in-time/search context with expiry.

Avoid allowing arbitrary unbounded offsets.

## 29. Relevance Across Shards

Term statistics may be local or globally coordinated, affecting scores. Large balanced shards usually approximate well, but tiny or skewed shards can rank inconsistently.

Business ranking should be evaluated with labeled query sets and user outcomes, not only score formulas.

## 30. Search Quality Metrics

Offline:

- Precision
- Recall
- Mean reciprocal rank
- NDCG
- Zero-result rate

Online:

- Click-through rate
- Conversion
- Reformulation
- Abandonment
- Latency

Optimize relevance and system performance together. A perfect result delivered too slowly is not useful.

## 31. Hybrid Lexical and Semantic Search

Lexical search matches terms. Vector/semantic search retrieves items with similar embeddings.

Hybrid search can combine:

- Inverted-index score
- Vector similarity
- Filters
- Business rules
- Reranking model

New problems:

- Embedding generation/versioning
- Vector index memory/build
- Approximate recall
- Score normalization
- Model drift and cost

Keep retrieval stages bounded and measurable.

## 32. Security Filtering

Search must not return unauthorized documents.

Options:

- Index tenant/ACL fields and filter every query.
- Maintain audience-specific indexes.
- Retrieve candidates then authorize, while preventing result-count/existence leakage.

Risks:

- Stale ACL update exposes data.
- Missing tenant filter crosses tenants.
- Highlight/snippet leaks hidden fields.
- Aggregations reveal counts.

For high-risk data, use defense in depth and authoritative authorization after retrieval.

## 33. Multi-Tenancy

Options:

- Shared index with tenant field/routing
- Index per tenant
- Dedicated cluster for large tenants
- Hybrid

Shared index is efficient but needs strict filters and noisy-neighbor controls.

Index per tenant improves isolation but creates too many small indexes/shards at large tenant count.

## 34. Index Mapping Evolution

Some field/analyzer changes require reindexing.

Safe pattern:

```text
products_v1 -> current alias
build products_v2 from source + change replay
validate v2
switch alias to v2
retain v1 briefly for rollback
```

This versioned-index pattern avoids in-place incompatible mutation.

## 35. Reindexing

1. Create target mapping/analyzers.
2. Record change-stream position.
3. Bulk load source snapshot.
4. Replay later changes.
5. Compare counts and sample queries.
6. Run relevance regression tests.
7. Shift traffic gradually.
8. Delete old index after safety window.

Throttle source reads and index writes to avoid production impact.

## 36. Reconciliation

Check:

- Missing documents
- Extra/deleted documents
- Source/index version mismatch
- Tenant and ACL mismatch
- Field checksum mismatch

Repair by idempotent reindex from authoritative source.

Count equality alone does not prove the same documents or versions.

## 37. Failure Scenarios

### Indexer lag

Search shows stale data. Monitor oldest event/version lag.

### Cluster red/under-replicated state

Some shards unavailable. Degrade explicitly or fail rather than return misleading incomplete financial/legal results.

### Mapping explosion

Unbounded dynamic field names create huge metadata. Disable/limit dynamic mapping and validate fields.

### Merge backlog/disk pressure

Writes and queries slow. Maintain disk headroom and throttle indexing.

### Hot shard

One tenant/routing key dominates. Split/isolate/reroute with a reindex strategy.

### Bad relevance release

Analyzer/synonym change degrades results. Use versioned index, offline test set, canary, and rollback.

## 38. Search API Design

Expose controlled parameters:

- Query text
- Approved filters
- Sort options
- Cursor and bounded page size
- Facet list
- Locale

Do not expose unrestricted raw search DSL to untrusted users. It can create expensive queries, script execution risk, or data leakage.

## 39. Caching Search

Cache:

- Popular autocomplete suggestions
- Common anonymous queries
- Facet metadata
- Query plan/filter bitsets inside search engine

Challenges:

- High query variation
- Personalization
- Rapid inventory/price changes
- Cache-key complexity

Cache candidates or query results only when freshness and authorization permit.

## 40. Real-World Example: Product Search

Search document:

```json
{
  "productId": "100",
  "name": "Wireless Mechanical Keyboard",
  "description": "...",
  "brand": "ExampleCo",
  "categories": ["electronics", "keyboards"],
  "priceMinor": 250000,
  "rating": 4.6,
  "availabilityBand": "IN_STOCK",
  "sourceVersion": 44
}
```

Flow:

1. Product/pricing source commits updates.
2. Outbox/CDC emits versions.
3. Indexer upserts idempotently.
4. Search retrieves/ranks candidates.
5. Product service supplies authoritative detail.
6. Checkout verifies price and reserves inventory transactionally.

Amazon OpenSearch Service is one managed implementation example. Elasticsearch, Solr, and database-native full-text features are alternatives with different scaling needs.

## 41. Monitoring

- Indexing rate and failures
- Source-to-index lag
- Refresh latency
- Segment/merge count and backlog
- Disk usage and watermarks
- Search p50/p95/p99 latency
- Query timeout/rejection
- Shard fanout and hot shards
- Cache hit rate
- Zero-result/relevance metrics
- Mapping/field count
- Replica health and relocation
- Reconciliation mismatch
- Reindex progress

## 42. Advantages

- Fast full-text retrieval
- Relevance ranking
- Field filters and facets
- Phrase, prefix, fuzzy, and autocomplete features
- Distributed read scaling
- Near-real-time search
- Rich analytics over indexed fields

## 43. Disadvantages and New Problems

- Derived-data staleness
- High storage/write amplification
- Segment merge and disk pressure
- Complex mappings/analyzers
- Shard sizing and fanout
- Reindexing for schema/analyzer changes
- Authorization leakage risk
- Event ordering, duplicates, and deletes
- Search-quality evaluation
- Not a replacement for transactional source

## 44. When to Use a Search Index

Use when:

- Full-text relevance is core.
- Facets and flexible filters are needed.
- Autocomplete/typo tolerance matters.
- Log/document investigation requires inverted indexing.
- Database `LIKE`/basic full-text no longer meets scale/features.

Avoid or delay when:

- Exact key/range lookup is sufficient.
- Dataset is small and database-native search meets needs.
- Strong immediate consistency is mandatory for every result.
- Team cannot operate indexing/rebuild pipeline.

## 45. Design Guidelines

- Keep a clear authoritative source.
- Define mappings; avoid uncontrolled dynamic fields.
- Use field-specific analyzers.
- Separate text scoring from exact filters.
- Control cardinality, facets, fuzzy, and wildcard cost.
- Use outbox/CDC, idempotent versions, and tombstones.
- Define search freshness SLO.
- Size shards for growth and recovery, not only current data.
- Use cursor/search-after for deep pagination.
- Enforce tenant/ACL filters and authoritative authorization.
- Version indexes for incompatible changes.
- Build reconciliation and full reindex paths.
- Evaluate relevance with real query sets and online outcomes.

## 46. Common Misconceptions

### "A search index is the source of truth"

It is usually a derived projection optimized for retrieval and may lag or be rebuilt.

### "B-tree and inverted index solve the same problem"

B-tree organizes values for equality/range/order; inverted index maps analyzed terms to documents and supports relevance.

### "More shards always make search faster"

Every query may fan out to more shards, increasing coordination and metadata overhead.

### "Search is immediately consistent after indexing"

Many engines have near-real-time refresh before changes become visible.

### "Fuzzy search should be enabled everywhere"

It can be expensive and reduce precision, especially for short/common terms.

### "Filtering candidates later is enough for authorization"

It can leak existence, counts, snippets, or timing and may return too few authorized results. Apply secure filtering and defense in depth.

## 47. Interview-Ready Summary

Search systems use inverted indexes that map analyzed terms to document postings, enabling full-text matching, relevance, filters, facets, phrase search, autocomplete, and typo tolerance. They are typically derived from an authoritative database through outbox/CDC and become visible near-real-time. Search clusters use immutable segments, background merges, shards, and replicas, introducing refresh lag, write amplification, shard fanout, and reindexing. Correct design controls mappings, analyzers, query cost, authorization, pagination, source versions, reconciliation, and relevance quality.

## 48. Popular Interview Questions

### 1. What is an inverted index?

Expected answer: A mapping from analyzed terms to documents/positions containing those terms, enabling efficient full-text retrieval.

### 2. B-tree vs inverted index?

Expected answer: B-tree supports exact/range/order by values; inverted index supports text terms, positions, and relevance across documents.

### 3. What is an analyzer?

Expected answer: The character-filter, tokenizer, and token-filter pipeline that converts text into indexed/query terms.

### 4. What is tokenization?

Expected answer: Splitting text into terms according to language/domain rules.

### 5. What is BM25?

Expected answer: A common lexical relevance formula using term frequency saturation, inverse document frequency, and document-length normalization.

### 6. Filter vs scoring query?

Expected answer: Filter enforces exact conditions without relevance contribution; scoring query ranks text relevance.

### 7. How does search indexing stay synchronized with a database?

Expected answer: Transactional outbox/CDC, durable stream, idempotent versioned upserts/deletes, lag monitoring, reconciliation, and reindex.

### 8. Why is search near-real-time rather than immediate?

Expected answer: Writes are buffered and new immutable segments become searchable on refresh; more frequent refresh increases overhead.

### 9. How does search sharding work?

Expected answer: Documents route to primary shards; query fans out to relevant shards, each returns local top results/aggregates, coordinator merges globally.

### 10. Why not create too many search shards?

Expected answer: Query fanout, metadata, memory, small-segment overhead, merges, and operations increase.

### 11. How do you implement autocomplete?

Expected answer: Prefix/edge n-gram or specialized completion index, bounded by minimum prefix and ranked by popularity/relevance.

### 12. How do you handle deep pagination?

Expected answer: Use stable sort plus search-after/cursor and optional point-in-time context, not huge offsets requiring every shard to retain many candidates.

### 13. How do you change analyzers safely?

Expected answer: Build a versioned new index, backfill/replay, relevance-test, validate, switch alias, and retain rollback.

### 14. How do you secure multi-tenant search?

Expected answer: Mandatory tenant routing/filter, ACL fields or isolated indexes, restricted query DSL, no sensitive highlighting, and authoritative authorization.

### 15. Search engine vs database full-text search?

Expected answer: Database-native search is simpler for moderate needs; dedicated search adds advanced relevance, facets, scale, and autocomplete at operational/consistency cost.

### 16. What search metrics matter?

Expected answer: p95/p99 latency, timeout/rejection, index lag, merge/disk/shard health, zero results, precision/recall/NDCG, click/conversion, and reconciliation drift.
