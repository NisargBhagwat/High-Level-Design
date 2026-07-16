# Graph Databases

## 1. What a Graph Database Is

A **graph database** models data primarily as entities and relationships and is optimized for traversing those relationships.

Property graph example:

```text
(User 42)-[FOLLOWS {since: 2025-01-01}]->(User 91)
(User 42)-[WORKS_AT]->(Company 7)
(Company 7)-[LOCATED_IN]->(City 3)
```

Core elements:

- **Node/vertex:** entity
- **Edge/relationship:** connection
- **Label/type:** category of node or edge
- **Property:** key-value attributes

## 2. The Problem Graph Databases Solve

Relational databases represent relationships with foreign keys and junction tables. This works very well for known, bounded joins.

Problems arise when queries need:

- Variable-depth traversal
- Many relationship types
- Shortest paths
- Neighborhood exploration
- Pattern matching across several hops
- Relationship-centric recommendations
- Fraud-ring detection

Each additional relational hop adds self-joins and complex plans. A graph database stores adjacency as a first-class access path.

## 3. Relational Representation

```sql
CREATE TABLE users (id BIGINT PRIMARY KEY, name TEXT);

CREATE TABLE follows (
    follower_id BIGINT REFERENCES users(id),
    followed_id BIGINT REFERENCES users(id),
    since TIMESTAMP,
    PRIMARY KEY (follower_id, followed_id)
);
```

One-hop query is straightforward. Variable-depth traversal requires recursive SQL or repeated joins.

A relational database may still be the correct choice if traversal depth is small and operational data needs strong relational transactions.

## 4. Property Graph Model

Nodes and edges can have properties:

```text
Node: User{id:42, country:"IN"}
Edge: FOLLOWS{since:"2025-01-01", source:"suggestion"}
```

Advantages:

- Natural domain representation
- Relationship properties are first-class
- Flexible traversal patterns

Risks:

- Flexible labels/properties still require schema governance.
- Unbounded relationship types become confusing.
- Authorization over traversals is complex.

## 5. RDF Graph Model

RDF represents facts as triples:

```text
subject -> predicate -> object
```

Example:

```text
User42 -> worksAt -> Company7
Company7 -> locatedIn -> City3
```

RDF/semantic graphs emphasize globally identifiable concepts, ontologies, and inference. Property graphs emphasize attributed nodes/edges and operational traversal.

Choose based on query language, semantic interoperability, and domain needs.

## 6. Index-Free Adjacency Concept

Many graph databases store direct adjacency references so traversal from a known node follows nearby relationship structures rather than searching a global edge table for every hop.

```text
Start User42
-> outgoing FOLLOWS edges
-> neighboring users
-> their outgoing edges
```

This makes cost more proportional to the traversed subgraph than total graph size, assuming a selective starting point.

The term does not mean no indexes exist. Indexes are needed to find starting nodes by properties.

## 7. Starting-Point Indexes

Example:

```text
Find User where user_id = 42
Then traverse FOLLOWS edges
```

Index common entry properties:

- User ID
- Account number
- Device fingerprint
- Product ID

Without a selective start, graph pattern matching can scan large portions of the graph.

## 8. Traversal Queries

Common patterns:

- Neighbors within `N` hops
- Mutual friends
- Shortest path
- All paths matching relationship types
- Cycle detection
- Reachability
- Connected components
- Recommendations based on shared neighbors
- Fraud motifs

Example conceptual query:

```text
Find users followed by at least two people I follow,
excluding users I already follow.
```

## 9. Breadth-First and Depth-First Traversal

### Breadth-first search (BFS)

Explores level by level and supports unweighted shortest-hop paths.

### Depth-first search (DFS)

Explores one path deeply before backtracking and supports reachability/cycle patterns.

Database query planners use optimized variants; applications should avoid pulling the whole graph into memory to implement common traversals themselves.

## 10. Weighted Shortest Path

Edges can have costs:

```text
road distance
latency
risk score
transfer fee
```

Algorithms such as Dijkstra's work for nonnegative edge weights; other algorithms handle different constraints.

At HLD level, state:

- Graph size
- Weight semantics
- Direction
- Maximum depth
- Whether result must be exact
- Update frequency

## 11. Direction and Edge Semantics

Relationships may be:

- Directed: A follows B
- Undirected: A is connected to B
- Symmetric but stored as two directions

Model direction explicitly.

Examples:

- `FOLLOWS` is directed.
- `FRIEND_OF` may be logically symmetric.
- `TRANSFERRED_TO` is directed and timestamped.

Duplicating both directions speeds reverse traversal but creates write consistency work.

## 12. Edge as Entity

When a relationship has identity, lifecycle, or many attributes, model it as a node/entity.

Example employment:

```text
User -> Employment{role,start,end} -> Company
```

This supports multiple employment periods and audit. Do not overload a simple edge with unbounded history when an entity is clearer.

## 13. Supernodes

A **supernode** has extremely many edges.

Examples:

- Celebrity with 100 million followers
- Popular product connected to millions of purchases
- Country node connected to every citizen

Problems:

- Traversal fanout
- Hot partition
- Large adjacency lists
- Lock/update contention
- Query explosion

Mitigations:

- Relationship partitioning/bucketing
- Direction-specific storage
- Limit traversal and paginate
- Precomputed counts/summaries
- Separate high-degree relationship store
- Sample/approximate algorithms

## 14. Path Explosion

If average degree is `d`, a naive traversal to depth `k` can explore roughly `d^k` paths before deduplication.

Controls:

- Selective start node
- Maximum depth
- Relationship type filter
- Property/time filter
- Visited-node deduplication
- Result limit
- Query timeout and cost guard

"Find any connection" without a bound can be unsafe.

## 15. Transactions and Consistency

Graph databases may provide ACID transactions within one node/cluster or limited scopes.

Important invariants:

- Edge endpoints exist.
- Duplicate relationship is prevented.
- Symmetric edges update consistently.
- Fraud decisions use an acceptable snapshot.
- Path query sees a defined view.

Distributed graph partitions make cross-partition transactions and snapshots more expensive.

## 16. Graph Partitioning Challenge

Graphs are hard to partition because edges cross communities.

Strategies:

- Hash nodes by ID: balanced nodes, many cross-shard edges
- Community partitioning: fewer cross edges, expensive changing placement
- Geographic/tenant partitioning: business locality, uneven distribution
- Replicate boundary/high-degree nodes

Cross-shard traversal adds network round trips at every hop. This is why graph horizontal scaling is harder than simple key-value sharding.

## 17. Replication

Replicas improve availability/read capacity, but graph updates can touch node and edge structures.

Questions:

- Are reads on replicas stale?
- Is a traversal snapshot consistent?
- Can failover lose recent edges?
- How are index and adjacency updates recovered?
- Are graph algorithms executed on replicas?

Strong graph decisions such as fraud blocking may require primary/current reads.

## 18. Graph Algorithms vs Online Traversal

### Online traversal

Low-latency query around one starting node.

Example: mutual friends.

### Offline/global graph algorithm

Processes much/all of graph.

Examples:

- PageRank
- Connected components
- Community detection
- Centrality

Global algorithms often run in batch/distributed analytics systems, then write scores back for online lookup.

## 19. Graph Database vs Relational Database

| Concern | Graph database | Relational database |
|---|---|---|
| Primary strength | Multi-hop relationship traversal | Structured transactions, joins, constraints |
| Relationship | First-class adjacency | Foreign keys/junction tables |
| Variable depth | Natural | Recursive queries/repeated joins |
| Tabular reporting | Possible but not primary strength | Strong |
| Horizontal partitioning | Hard for connected graph | Also complex, often clearer by key |
| Ecosystem | Specialized | Broad and mature |

Use relational joins when relationship depth is bounded and other relational features dominate.

## 20. Graph Database vs Document Database

Document embedding works for owned tree-like data. Graph databases work when entities participate in many shared, traversed relationships.

```text
Order with bounded items -> document/relational aggregate
Users connected through follows, devices, payments -> graph
```

Embedding every neighbor duplicates data and makes reverse traversal difficult.

## 21. Graph Database vs Search Engine

Search finds documents by text, fields, and relevance. Graph finds relationship paths and patterns.

Example product discovery:

- Search: products matching "wireless keyboard"
- Graph: products purchased by similar users connected to this category

Systems can combine candidate generation from both.

## 22. Fraud Detection Example

Nodes:

- Account
- Card
- Device
- Phone
- Address
- Merchant

Edges:

- `USED_DEVICE`
- `PAID_WITH`
- `SHIPPED_TO`
- `LOGGED_IN_FROM`

Query:

```text
Find accounts within two hops of a known fraudulent device
that share cards or addresses in the last 30 days.
```

Graph traversal reveals rings that are difficult to express as fixed direct lookups.

Final decisions may combine graph features with rules/ML and authoritative transactional checks.

## 23. Recommendation Example

```text
User -> purchased -> Product
Product -> belongs_to -> Category
Other User -> purchased -> Product
```

Graph can produce candidates by shared paths. At scale:

- Precompute embeddings/scores offline.
- Store top recommendations in a key-value/read model.
- Use online graph for fresh or explainable relationships.

Do not execute an unbounded global traversal for every page request.

## 24. Temporal Graphs

Relationships change over time:

```text
edge valid_from, valid_to
event timestamp
```

Questions:

- Current graph or graph as of a time?
- Is deletion physical or end-dated?
- How are late events applied?
- Which timeline drives fraud analysis?

Temporal traversal significantly increases storage and query complexity. Model only if required.

## 25. Schema and Constraints

Flexible graph schemas still need:

- Allowed node labels
- Allowed edge directions/types
- Required properties
- Unique identifiers
- Property types
- Edge cardinality
- Versioning

Without governance, synonymous relationship types and inconsistent properties make queries unreliable.

## 26. Query Safety

Set:

- Maximum traversal depth
- Result limit
- Query timeout
- Memory/path limit
- Allowed relationship types
- Tenant scope
- Cost estimation

User-supplied graph queries can cause denial of service if unrestricted.

## 27. Authorization

A user may access a start node but not every connected node.

Challenges:

- Authorization at every traversed node/edge
- Existence leakage through path counts
- Tenant crossing
- Derived score leakage
- Query plans using hidden relationships

Apply tenant partition/filter at the graph model and enforce relationship-level policy. Precomputed views should contain only authorized data for their audience.

## 28. Ingestion and Source of Truth

A graph may be:

- Primary operational store
- Derived relationship index from SQL/events

For a derived fraud graph:

```mermaid
flowchart LR
    D[("Transactional sources")] --> C["CDC/events"]
    C --> G[("Graph projection")]
    G --> Q["Fraud queries"]
```

Define lag, idempotent edge updates, deletion, replay, and rebuild. Critical payment state remains authoritative in the ledger/database.

## 29. Bulk Loading and Rebuild

Large graph rebuild:

1. Export nodes with stable IDs.
2. Load nodes.
3. Load edges after endpoints.
4. Build property indexes.
5. Replay changes after snapshot.
6. Validate node/edge counts and samples.
7. Switch query traffic.

Order, deduplication, and referential validation matter.

## 30. Caching and Materialization

Cache bounded common results:

- Friend count
- Mutual friend IDs
- Top recommendations
- Risk score

Invalidation is difficult when many graph changes affect one result. Use short TTL, versioned score generation, or asynchronous recomputation according to freshness requirements.

## 31. Observability

- Query latency by pattern and depth
- Nodes/edges traversed
- Result size
- Supernode access
- Cache hit rate
- Cross-partition hops
- Index lookup latency
- Write/replication lag
- Deadlocks/transaction aborts
- Graph growth by label/edge type
- Derived ingestion lag
- Timeout/cost-limit rejections

Track work explored, not only results returned.

## 32. Real-World Architecture

```mermaid
flowchart LR
    T[("SQL transaction systems")] --> E["CDC/event stream"]
    E --> G[("Graph database")]
    G --> F["Fraud feature service"]
    F --> P["Payment decision service"]
    P --> T
    G --> B["Offline graph analytics"]
    B --> S[("Precomputed scores")]
```

Graph provides relationship features. Payment service combines them with authoritative state and applies idempotent decision rules.

Amazon Neptune is one managed graph implementation example. Neo4j and other property/RDF graph systems provide different query and scaling models.

## 33. Advantages

- Natural relationship modeling
- Efficient multi-hop traversal
- Flexible path and pattern queries
- First-class edge properties
- Useful for fraud, social, recommendation, knowledge, and dependency domains
- Explainable relationship paths

## 34. Disadvantages and New Problems

- Hard graph partitioning
- Supernodes and path explosion
- Specialized query/operations
- Global algorithms can be expensive
- Authorization across traversals
- Flexible schema can become inconsistent
- Less ideal for ordinary tabular transactions/reporting
- Derived graph freshness and rebuild

## 35. When to Use a Graph Database

Use when:

- Relationships are central to the domain.
- Variable-depth traversal is frequent.
- Path/pattern queries drive product value.
- Relational recursive joins are measured bottlenecks.

Avoid when:

- Access is direct key lookup.
- Relationship depth is fixed and small.
- Tabular transactions/reporting dominate.
- Graph is used only for one simple join.
- Team cannot operate another datastore.

## 36. Design Guidelines

- Start from traversal patterns and maximum depth.
- Define node/edge identity, direction, and cardinality.
- Index selective start properties.
- Bound every traversal.
- Treat supernodes explicitly.
- Separate online traversal from offline global algorithms.
- State transaction and replica consistency.
- Minimize cross-partition edges where possible.
- Enforce tenant and relationship authorization.
- If derived, build replay/reconciliation/rebuild.
- Cache/materialize only proven hot traversals.
- Measure nodes/edges explored per query.

## 37. Common Misconceptions

### "Graph databases do not use indexes"

They use indexes to find starting nodes; adjacency optimizes traversal after the start.

### "Every relationship belongs in a graph database"

Relational foreign keys are excellent for bounded structured joins. Use graph when traversal is central.

### "Graph traversal cost depends only on depth"

Degree, filters, cycles, supernodes, and path count matter; cost can grow exponentially.

### "Graph databases automatically scale horizontally"

Connected edges make partitioning and cross-node traversal difficult.

### "A graph fraud match is the authoritative payment result"

It is usually a feature/signal; final decisions use current transactional data and policy.

### "Flexible graph schema needs no governance"

Inconsistent labels, edges, and property types make queries unreliable.

## 38. Interview-Ready Summary

Graph databases represent nodes, edges, and properties and optimize multi-hop relationship traversal. They outperform repetitive joins when variable-depth paths, neighborhoods, and patterns are the core workload. Selective starting indexes and adjacency are essential, while supernodes, path explosion, cross-partition edges, and authorization require controls. Use graph databases for social, fraud, recommendation, dependency, and knowledge domains; keep bounded relational joins in SQL when they already meet requirements.

## 39. Popular Interview Questions

### 1. What is a graph database?

Expected answer: A database representing entities as nodes and relationships as edges, optimized for traversal and pattern/path queries.

### 2. Property graph vs RDF?

Expected answer: Property graph uses labeled nodes/edges with properties; RDF uses subject-predicate-object triples and semantic/ontology standards.

### 3. When choose graph over relational?

Expected answer: When variable-depth relationship traversal and patterns dominate and recursive joins become complex or slow.

### 4. What is index-free adjacency?

Expected answer: Direct relationship references allow traversal from a known node without a global edge lookup per hop; start-node property indexes still exist.

### 5. What is a supernode?

Expected answer: A node with extremely high degree, causing hot adjacency, fanout, storage, and traversal problems.

### 6. How do you handle supernodes?

Expected answer: Bucket/partition edges, filter direction/time, paginate, precompute counts, isolate storage, and limit traversal.

### 7. Why are graphs difficult to shard?

Expected answer: Edges cross partitions and each traversal hop may require network calls; communities and degrees change over time.

### 8. What is path explosion?

Expected answer: Number of candidate paths grows rapidly with degree and depth. Bound depth, relationship types, filters, results, and time.

### 9. How would you model social follows?

Expected answer: Directed `FOLLOWS` edges with stable user IDs and optional properties; plan reverse traversal and celebrity supernodes.

### 10. How would graph help fraud detection?

Expected answer: Connect accounts, devices, cards, addresses, and merchants, then query suspicious shared paths/rings and produce explainable features.

### 11. Graph database vs search engine?

Expected answer: Graph finds relationships/paths; search finds text/field matches and relevance. They can provide complementary candidates.

### 12. Online traversal vs graph analytics?

Expected answer: Online traversal explores a bounded neighborhood; global algorithms process much/all graph in batch or specialized distributed computation.

### 13. How do you secure graph queries?

Expected answer: Enforce tenant and node/edge authorization throughout traversal, cap query cost, and avoid existence leakage from hidden paths.

### 14. How do you keep a derived graph current?

Expected answer: Outbox/CDC, idempotent versioned node/edge updates, lag monitoring, tombstones, replay, reconciliation, and rebuild.

### 15. What graph metrics matter?

Expected answer: Query latency, depth, nodes/edges explored, supernode hits, cross-partition hops, timeouts, graph growth, and ingestion/replication lag.
