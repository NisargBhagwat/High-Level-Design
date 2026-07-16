# Consistent Hashing

## 1. What Consistent Hashing Is

**Consistent hashing** is a key-placement technique designed to minimize remapping when storage or cache nodes are added or removed.

It is commonly used in:

- Distributed caches
- Sharded key-value stores
- Distributed databases
- Request routing
- Content placement

It solves a specific routing problem. It does not by itself move data, replicate it, detect failure, or guarantee consistency.

## 2. The Problem with Simple Modulo Hashing

Simple placement:

```text
node = hash(key) mod N
```

With 3 nodes:

```text
hash(key) mod 3
```

After adding a fourth:

```text
hash(key) mod 4
```

Most keys now produce a different result. This causes:

- Massive data movement
- Cache miss storm
- Network and disk overload
- Extended rebalancing
- Temporary inconsistency

Consistent hashing changes placement so only a fraction of keys move when membership changes.

## 3. Hash Ring Mental Model

Map a large hash space into a logical circle.

```mermaid
flowchart TD
    N1["Node A at position 10"] --> N2["Node B at position 35"]
    N2 --> N3["Node C at position 70"]
    N3 --> N1
```

Hash both nodes and keys into this space. A key is assigned to the first node encountered clockwise from the key's position.

The ring is a conceptual representation; implementations commonly use a sorted list of tokens.

## 4. Key Placement

Example positions:

```text
Node A = 10
Node B = 35
Node C = 70

key-x hashes to 22 -> Node B
key-y hashes to 50 -> Node C
key-z hashes to 85 -> wrap around to Node A
```

Each node owns the range after its predecessor up to its own token.

## 5. Adding a Node

Add Node D at position 55.

Before:

```text
Keys in (35, 70] -> Node C
```

After:

```text
Keys in (35, 55] -> Node D
Keys in (55, 70] -> Node C
```

Only the newly owned range moves from C to D. Keys assigned to A and B remain unchanged.

With balanced placement, adding one node to `N` nodes moves approximately `1/(N+1)` of keys, though real distribution varies.

## 6. Removing or Failing a Node

If Node B is removed, its key range transfers to the next clockwise owner, Node C.

Benefits:

- Limited remapping

New problem:

- One neighbor can receive all failed-node load and data.

Virtual nodes distribute ownership ranges across many physical nodes so failure load spreads more evenly.

## 7. Why One Token per Node Is Poor

Randomly placing three nodes may produce unequal ranges:

```text
Node A owns 5%
Node B owns 20%
Node C owns 75%
```

This creates uneven storage and traffic.

Even spacing can help initially but becomes difficult with heterogeneous capacity, additions, and removals.

Solution: virtual nodes/tokens.

## 8. Virtual Nodes

Each physical node owns many token positions.

```text
Physical A -> tokens A1, A2, A3, ...
Physical B -> tokens B1, B2, B3, ...
Physical C -> tokens C1, C2, C3, ...
```

```mermaid
flowchart TD
    A1["A1"] --> B1["B1"] --> C1["C1"] --> A2["A2"] --> C2["C2"] --> B2["B2"] --> A1
```

Benefits:

- Better statistical balance
- Failure load spreads across nodes
- Easy weighting by assigning more tokens to larger nodes
- Smaller movement units

Costs:

- More routing metadata
- More ownership ranges
- More transfer streams during recovery
- Excessive tokens increase management overhead

## 9. Weighted Capacity

If Node A has twice the capacity of Node B, assign A approximately twice the ownership weight.

Weight can be represented by:

- More virtual tokens
- Larger assigned ranges
- Weighted rendezvous scores

Capacity is multidimensional. Twice the disk does not mean twice the CPU or network. Weight using the bottleneck relevant to the workload.

## 10. Replication on a Ring

For replication factor 3, a key can be stored on its primary owner and the next distinct physical nodes clockwise.

```text
Primary owner: Node B
Replica 2: Node C
Replica 3: Node A
```

Placement should account for failure domains:

- Do not place all replicas in one rack or zone.
- Avoid counting several virtual tokens on the same physical node as independent replicas.

Consistent hashing selects candidates; replication protocols define write/read acknowledgements and repair.

## 11. Membership Changes

Adding/removing nodes requires:

1. Update a versioned membership/ring map.
2. Determine changed ranges.
3. Stream existing data to new owners.
4. Capture concurrent writes.
5. Validate replicas.
6. Switch/finalize ownership.
7. Remove old copies after safety window.

The algorithm minimizes affected keys but does not perform these operational steps automatically.

## 12. Stale Ring Views

Different clients may temporarily hold different membership versions.

Problems:

- Requests reach old owners.
- Writes can split between old and new nodes.
- Data appears missing.

Mitigations:

- Versioned ring configuration
- Redirect/forward from old owner
- Gossip/control-plane updates
- Quorum/consensus membership changes
- Ownership epochs and fencing
- Client retries with refreshed map

Membership is a distributed consistency problem around the hashing algorithm.

## 13. Hot Keys Remain Hot

Consistent hashing balances key ownership statistically. It does not split one popular key.

Example:

```text
post:celebrity-1 -> one primary ownership set
```

Mitigations:

- Replicate hot reads
- Add local/client cache
- Request coalescing
- Split write counters into subkeys
- Rate limiting
- Dedicated placement

Balanced key count does not guarantee balanced QPS.

## 14. Data Skew

One key can contain 1 byte and another 10 GB. Uniform hash distribution balances key count, not necessarily bytes or work.

Monitor:

- Bytes per token/range
- QPS per range
- CPU/I/O per node
- Large keys
- Compaction and repair load

Adaptive range splitting or moving virtual tokens may be needed.

## 15. Bounded-Load Consistent Hashing

Basic consistent hashing can assign more than average load to a node.

Bounded-load variants choose among acceptable owners or redirect placement when a node reaches a capacity threshold.

Trade-off:

- Better load bound
- More placement metadata/coordination
- Less pure locality/stability

Useful when workload skew and capacity limits matter more than strict minimal movement.

## 16. Rendezvous Hashing

Rendezvous, or highest-random-weight hashing, computes a score for each `(key, node)` and chooses the highest.

```text
owner(key) = node with highest hash(key, node)
```

Advantages:

- Minimal remapping under membership changes
- No ring data structure
- Natural ordered replica candidates
- Weighted variants

Disadvantages:

- Naively scores every node per key
- Large node sets need optimization

It is an alternative to ring-based consistent hashing.

## 17. Jump Consistent Hash

Jump consistent hash maps a key to a bucket with low memory and minimal movement as bucket count changes.

Advantages:

- Fast
- No large ring metadata

Limitations:

- Naturally addresses numbered bucket changes
- Weighting and arbitrary removal require additional design

Useful for stable bucket assignment when membership follows supported assumptions.

## 18. Consistent Hashing in Caches

Without stable placement, adding one cache node invalidates most key locations, causing an origin/database stampede.

With consistent hashing:

- Most existing cache keys stay on the same nodes.
- Only affected ranges become cold.

Still required:

- Replication or acceptable cache loss
- Node health detection
- Client map consistency
- Hot-key mitigation
- Warm-up/rate protection
- Eviction and TTL policies

## 19. Consistent Hashing in Databases

Distributed databases can assign partition-key hash ranges to nodes.

Benefits:

- Even placement
- Incremental movement
- Decentralized routing

Trade-offs:

- Range queries by original key lose locality.
- Rebalancing consumes storage/network.
- Replica and repair protocols are complex.
- Secondary indexes and transactions cross ranges.

The hash ring is one layer of a complete database design.

## 20. Consistent Hashing for Request Routing

Route a user, room, or key to a stable worker:

```text
hash(conversation_id) -> chat worker group
```

Benefits:

- Local state/cache affinity
- Scoped ordering
- Reduced remapping after scale change

Problems:

- Worker failure loses local ephemeral state unless externalized.
- Hot rooms overload one owner.
- Long-lived connections do not migrate automatically.

Use stable hashing only when affinity provides actual value.

## 21. Hash Function Requirements

A placement hash should provide:

- Uniform distribution
- Deterministic output
- Fast computation
- Stable implementation across clients/languages
- Sufficient output space

Cryptographic security is not always required, but adversarial keys may require a keyed/secure hash to prevent deliberate collision or hotspot attacks.

Changing hash function can remap all keys and is a major migration.

## 22. Consistency vs Consistent Hashing

The word "consistent" in consistent hashing means placement changes minimally when nodes change.

It does not mean:

- Strong read consistency
- ACID consistency
- Replica agreement
- Exactly-once writes

These are separate distributed-system properties.

## 23. Failure Detection

Removing a node too quickly after a brief network issue can cause:

- Unnecessary remapping
- Data movement
- Cache coldness
- Flapping

Waiting too long sends requests to a failed node.

Use:

- Health thresholds
- Failure suspicion
- Retry to replica
- Hysteresis/cooldown
- Control-plane confirmation

Differentiate temporary request failure from membership removal.

## 24. Rebalancing Throttles

Data transfer competes with live traffic.

Control:

- Bytes per second
- Concurrent range moves
- Disk I/O
- Compaction
- Replica repair
- Priority by risk

Fast rebalance reduces under-replication time but can overload healthy nodes. Slow rebalance preserves traffic but extends risk exposure.

## 25. Real-World Example: Distributed Cache

Initial nodes:

```text
cache-A, cache-B, cache-C
```

Each has many virtual tokens. Clients share a versioned ring map.

Add `cache-D`:

1. Assign D virtual tokens.
2. Only ranges preceding those tokens move/become cold.
3. Requests for unaffected keys remain on A/B/C.
4. Rate-limit misses reaching the database.
5. Warm popular moved keys.
6. Monitor hit rate and node QPS.

Amazon ElastiCache cluster modes are one managed implementation context, but product placement behavior should be verified rather than assumed.

## 26. Advantages

- Minimal key remapping under membership change
- Incremental horizontal scale
- Decentralized deterministic routing
- Virtual nodes support balance and weighting
- Useful for replica placement and affinity
- Reduces cache-wide cold starts

## 27. Disadvantages and New Problems

- Ring/map consistency
- Data still must be migrated
- Hot keys and large keys remain
- Range queries lose original-key locality
- Virtual-node metadata and operations
- Failure detection can cause churn
- Rebalancing consumes bandwidth and I/O
- Replication and consistency are separate systems

## 28. When to Use Consistent Hashing

Good fit:

- Node membership changes over time
- Keys can be independently placed
- Minimal remapping matters
- Distributed cache or key-value ownership
- Stable request affinity

Less suitable:

- Range queries dominate
- One central directory can place a small number of large tenants better
- Workload uses fixed shards and rarely changes
- Keys need complex capacity/relationship placement

## 29. Design Guidelines

- Use many balanced virtual tokens or an appropriate alternative algorithm.
- Version and distribute membership safely.
- Place replicas across independent failure domains.
- Monitor bytes and QPS, not only token count.
- Treat hot keys separately.
- Throttle data movement.
- Keep old owners available/forwarding during cutover where safe.
- Use a stable cross-language hash definition.
- Plan hash-function migration.
- Distinguish transient health failures from membership removal.
- Remember consistent hashing is routing, not consistency or replication.

## 30. Common Misconceptions

### "Consistent hashing evenly balances every workload"

It statistically balances key positions; key sizes and popularity can remain skewed.

### "Adding a node requires no data movement"

It minimizes movement; affected ranges still need transfer or warm-up.

### "Consistent hashing solves hot keys"

One hot key still has one ownership set unless separately split/replicated.

### "The ring must be physically circular"

It is a conceptual hash-space wraparound, usually represented as sorted tokens.

### "Virtual nodes are replicas"

They are ownership tokens. Replicas must be placed on distinct physical failure domains.

### "Consistent hashing provides strong consistency"

It provides placement stability, not data consistency.

## 31. Interview-Ready Summary

Simple `hash(key) mod N` remaps most keys when `N` changes. Consistent hashing maps keys and node tokens into a stable hash space so only adjacent ownership ranges move when nodes join or leave. Virtual nodes improve balance, spread failure load, and support weighting. A complete system still needs versioned membership, data transfer, replication, health detection, stale-router handling, hot-key control, and rebalancing throttles. Rendezvous and jump hashing are alternative minimal-remapping approaches.

## 32. Popular Interview Questions

### 1. What problem does consistent hashing solve?

Expected answer: It minimizes key remapping and data/cache movement when the set of nodes changes.

### 2. Why is `hash(key) mod N` problematic?

Expected answer: Changing `N` changes the modulo result for most keys, causing broad remapping and a cache/data migration storm.

### 3. How does the hash ring work?

Expected answer: Hash nodes and keys into a circular space; assign each key to the first node/token clockwise.

### 4. What happens when a node is added?

Expected answer: It takes ownership of selected ranges from successor nodes; unaffected ranges remain on existing owners.

### 5. What are virtual nodes?

Expected answer: Multiple logical token positions per physical node, improving balance, spreading failure impact, and enabling weighted capacity.

### 6. Does consistent hashing solve hot keys?

Expected answer: No. It balances many keys statistically; one popular key still needs caching, replication, splitting, or rate control.

### 7. How is replication implemented on a ring?

Expected answer: Store on primary owner and additional distinct nodes/tokens according to clockwise or topology-aware selection, respecting failure domains.

### 8. What if clients have stale ring maps?

Expected answer: Version maps, redirect/forward requests, refresh on errors, and fence ownership changes to prevent split writes.

### 9. What is rendezvous hashing?

Expected answer: Score each key-node pair and choose the highest-scoring node, providing minimal remapping without a ring.

### 10. What is jump consistent hash?

Expected answer: A low-memory algorithm mapping keys to numbered buckets with minimal movement when bucket count changes, under its membership assumptions.

### 11. How do heterogeneous nodes work?

Expected answer: Assign weights through more tokens/larger ranges or weighted scoring, based on relevant capacity.

### 12. Why can node removal overload a neighbor?

Expected answer: In a one-token ring the successor inherits the failed range; virtual nodes distribute inherited ranges across physical nodes.

### 13. Does consistent hashing move the data automatically?

Expected answer: No. It determines desired placement; migration, concurrent writes, validation, throttling, and cleanup are separate.

### 14. When is consistent hashing a poor choice?

Expected answer: Range-query-heavy workloads or placement requiring tenant size, geography, or complex constraints may prefer range/directory assignment.

### 15. What should be monitored during rebalance?

Expected answer: Range progress, under-replicated data, bytes/QPS per node, cache hit rate, database fallback, disk/network, errors, and stale routing.
