# CAP Theorem in Distributed Systems

This guide starts from first principles. You do not need prior knowledge of CAP theorem or distributed databases.

## 1. Start with a Single Server

Imagine an application that stores user data on one database server:

```text
Client -> Database Server
```

When a user updates their name, the server stores the new value. Every later request goes to the same server, so there is only one copy of the data.

This design is simple, but it has limitations:

- The server has limited CPU, memory, and storage.
- If the server fails, the application may become unavailable.
- Users far away from the server may experience high latency.
- Maintenance can cause downtime.

To improve availability and serve more users, we can store copies of the data on multiple servers. This is called **replication**.

```text
                 +-> Database A
Client -> System |
                 +-> Database B
```

Now the system is distributed: its data and work exist on multiple network-connected computers.

## 2. The Fundamental Distributed-System Problem

Replication creates an important question:

> What should happen when the copies cannot communicate?

Start with two replicas containing the same value:

```text
Client A -> Replica A <------ network ------> Replica B <- Client B
                 x = 10                         x = 10
```

Now suppose the network connection between the replicas breaks:

```text
Client A -> Replica A          X          Replica B <- Client B
```

Both replicas may still be running, but they cannot exchange messages. This is called a **network partition**.

Client A updates `x` on Replica A:

```text
Replica A: x = 20
Replica B: x = 10
```

Replica B does not know about the update. If Client B asks for `x`, the system has two possible choices:

1. Refuse or delay the request because Replica B cannot guarantee the latest value.
2. Return `10`, even though that value may be stale.

This decision is the heart of CAP theorem.

## 3. CAP Theorem Definition

CAP stands for:

- **C: Consistency**
- **A: Availability**
- **P: Partition tolerance**

CAP theorem states:

> When a network partition occurs, a distributed system cannot guarantee both consistency and availability. It must choose which guarantee to preserve.

In short:

```text
During a partition:

Preserve consistency  -> some requests may fail or wait
Preserve availability -> some responses may contain stale/conflicting data
```

The phrase **during a partition** is essential. When the network is healthy, a distributed system can often provide both consistency and availability.

## 4. C: Consistency

Consistency in CAP means that clients observe the system as though there were one current copy of the data.

After a successful write:

```text
Write x = 20 succeeds
        |
        v
Every later read returns 20 or a newer value
```

If a replica cannot confirm that its value is current, a consistent system must not return potentially stale data. It may:

- Wait for other replicas
- Reject the request
- Return an error
- Time out

CAP consistency is commonly associated with **linearizability**. Operations appear to occur atomically in one global order that respects real time.

### Simple consistency example

Suppose a customer transfers money:

```text
Initial balance: Rs. 10,000
Withdrawal:       Rs.  2,000
New balance:      Rs.  8,000
```

After the withdrawal succeeds, another read should not return `Rs. 10,000`. Returning the old balance could allow incorrect decisions or duplicate spending.

### CAP consistency vs ACID consistency

These terms share a name but mean different things:

- **CAP consistency:** All clients observe data as if there is one current copy.
- **ACID consistency:** A database transaction preserves declared rules and invariants.

For example, an ACID constraint might ensure that a balance cannot become negative. CAP asks whether all distributed replicas expose the same latest balance during communication failure.

## 5. A: Availability

Availability in CAP has a precise meaning:

> Every request sent to a non-failing node eventually receives a non-error response.

The response does not have to contain the newest data.

During a partition, an available replica may respond:

```json
{
  "likes": 99
}
```

even though another replica already contains:

```json
{
  "likes": 100
}
```

The system remains available, but the response is temporarily stale.

### CAP availability vs normal uptime

CAP availability is not the same as saying a service has `99.99%` uptime.

A system may be highly available in everyday production terms but still sacrifice CAP availability during a rare partition by rejecting requests from an isolated replica.

### Replication is not availability

This distinction is essential:

```text
Replication = a mechanism that stores copies of data.
Availability  = a behavioral guarantee that requests receive responses.
```

Adding replicas can improve fault tolerance and read capacity, but their existence does not automatically guarantee CAP availability.

For example, an isolated replica may be alive but reject a consistency-sensitive request because it cannot confirm the latest value. The data copy exists, but that operation is unavailable.

The simplest mental model is:

```text
CP = prioritize a correct/current result; a response is not guaranteed.
AP = prioritize a response; the latest value is not guaranteed.
```

In AP, data is not always inconsistent. It **may** be stale or conflicting during a partition because the system chooses to respond instead of rejecting the request.

## 6. P: Partition Tolerance

A network partition means some distributed nodes cannot communicate reliably.

Possible causes include:

- Broken network link
- Router or switch failure
- Availability-zone connectivity problem
- Extreme latency
- Packet loss
- Firewall or security-group mistake
- Region-to-region connectivity failure
- Network congestion

Partition tolerance means the distributed system continues with defined behavior despite the communication failure.

### Is partition tolerance optional?

For a genuinely distributed system, network failures cannot be eliminated. A system must decide what to do when they happen.

Therefore, the practical CAP question is usually:

```text
When partitioned, choose C or A?
```

It is not normally:

```text
Choose any two letters from C, A, and P.
```

The popular phrase "pick any two" is an oversimplification. Partition tolerance is usually an environmental requirement for distributed systems.

### The primary-replica model

A common database architecture has one primary and multiple replicas:

```text
Writes -------------> Primary
                         |
                         | replication
                         v
Reads -------------> Replica 1
Reads -------------> Replica 2
```

The primary can also serve reads. Replicas are often used to scale read traffic and provide failover candidates.

With asynchronous replication, a replica can temporarily be behind:

```text
Primary: value = 20
Replica: value = 10
```

This delay is called replication lag.

If the network between the primary and replica breaks, the primary may continue receiving writes while the replica remains at an older state:

```text
User 1 reads primary -> 20
User 2 reads replica -> 10
```

Both reads return a response, but CAP consistency is lost because the users observe different values. This is AP behavior for those reads.

However, a read-only replica still cannot accept writes. Therefore, do not label the entire database AP only from this read example. CAP behavior can differ by operation:

| Operation during partition | Result |
|---|---|
| Read from reachable primary | Latest value may be returned |
| Read from disconnected asynchronous replica | Stale value may be returned |
| Write to primary with required acknowledgements | May succeed or fail depending on quorum |
| Write sent to read-only replica | Rejected |

The precise architecture description is often more useful than one permanent label: **single-primary writes with eventually consistent replica reads**.

## 7. CP Systems: Consistency over Availability

A CP system preserves consistency when replicas cannot communicate.

```text
Network partition occurs
          |
Can this replica confirm authoritative state?
          |
       +--+--+
       |     |
      Yes    No
       |     |
    Process  Reject/wait
```

The isolated side may stop accepting writes or reads. Some users receive errors, but the system avoids exposing conflicting authoritative values.

### CP example: one item remaining

```text
Available stock: 1

Replica A receives an order from User A
Replica B receives an order from User B
```

If A and B are partitioned and both accept the order, the store sells two items even though only one exists.

A CP design permits only the side with sufficient agreement, normally a quorum, to reserve the item. The other side rejects or delays the purchase.

### Suitable CP use cases

- Bank balances and transfers
- Payment state transitions
- Inventory reservation when overselling is forbidden
- Unique username allocation
- Distributed locks
- Leader election
- Critical configuration and coordination data
- Coupon or ticket that may be redeemed only once

### Cost of CP behavior

- Some requests fail during partitions.
- Cross-region coordination increases latency.
- The majority side may continue while the minority side becomes unavailable.

## 8. AP Systems: Availability over Consistency

An AP system keeps reachable replicas serving requests during a partition.

```text
Network partition occurs
          |
Both sides continue accepting operations
          |
Values may temporarily diverge
          |
Partition heals
          |
Detect and reconcile conflicts
```

### AP example: social-media likes

Suppose a post has 100 likes before a partition:

```text
Replica A accepts 5 new likes -> 105
Replica B accepts 3 new likes -> 103
```

After the partition heals, the system merges the increments and eventually reaches 108.

Users may temporarily see different counts, but rejecting all likes would usually be worse for the product.

### Suitable AP use cases

- Social likes, views, and counters
- Activity feeds
- Recommendations
- Analytics and telemetry ingestion
- Presence indicators
- DNS
- Some shopping-cart operations
- Logging and metrics pipelines
- Non-critical profile or catalog information

### Cost of AP behavior

- Reads can be stale.
- Concurrent writes can conflict.
- Conflict detection and resolution are required.
- Applications must tolerate temporary disagreement.

## 9. Conflict Resolution in AP Systems

Suppose two disconnected replicas accept different profile updates:

```text
Replica A: city = Mumbai
Replica B: city = Pune
```

When communication returns, the system must decide the final value.

Common approaches include:

### Last-write-wins

The update with the latest timestamp wins.

Advantage: Simple.

Risk: Clock differences can select the wrong winner, and one valid update is silently discarded.

### Version numbers

Each update carries a version. The system uses versions to detect which value is newer or whether writes were concurrent.

### Vector clocks

Replicas track causal histories. The system can detect that two writes occurred concurrently instead of incorrectly assuming one happened after the other.

### Application-level merge

The application understands the data and merges it according to business rules.

Example shopping cart:

```text
Replica A adds Book
Replica B adds Headphones
Final cart contains both items
```

### Keep multiple versions

The system preserves conflicting versions and asks the application or user to resolve them.

### CRDTs

Conflict-free Replicated Data Types are designed so independently updated replicas can merge deterministically.

Examples include counters, sets, and registers designed with specific merge rules.

## 10. What Is a CA System?

A CA system provides consistency and availability while communication works, but it does not continue with both guarantees through a partition.

Possible examples:

- A single-node relational database
- An application and database on one machine
- A distributed design that completely stops when communication breaks

A single-node database avoids replica-to-replica partitions, but the machine itself remains a single point of failure.

Calling a real multi-node system permanently "CA" is usually misleading. Once a partition occurs, it still has to reject some requests or risk inconsistent responses.

As a system architect, assume that communication can eventually fail. Therefore:

```text
No partition: consistency and availability can coexist.
Partition:    the design must choose CP or AP behavior.
```

CA is useful for understanding the theorem, but it is not a realistic partition-handling strategy for a fault-tolerant distributed database.

## 11. CP vs AP Walkthrough

Initial state:

```text
Replica A: x = 10
Replica B: x = 10
```

The network partitions, and Client A writes `x = 20`.

### CP outcome

```text
Replica A accepts x = 20 only if it can reach the required quorum.
Replica B cannot confirm current state and rejects the request.
```

Result:

- Strong consistency is preserved.
- Some operations are unavailable.
- No conflicting authoritative write is accepted by the isolated minority.

### AP outcome

```text
Replica A accepts x = 20.
Replica B continues returning x = 10.
```

Client B might also write `x = 30`:

```text
Replica A: x = 20
Replica B: x = 30
```

Result:

- Both sides remain available.
- Values temporarily disagree.
- A conflict-resolution rule is required after recovery.

## 12. Replication, Leaders, and Consensus

### Leader-based replication

One replica is the leader and coordinates writes:

```text
Clients -> Leader -> Followers
```

During a partition, only the side with the legitimate leader and sufficient agreement should normally commit writes. The other side rejects writes or elects a new leader according to the consensus protocol.

### Leaderless replication

Clients or coordinators write to multiple replicas without one permanent leader:

```text
Client -> Replica A
       -> Replica B
       -> Replica C
```

Leaderless systems often use quorum reads/writes and conflict-repair mechanisms.

### Consensus

Consensus allows distributed nodes to agree on an ordered sequence of decisions despite failures.

Common algorithms include:

- Raft
- Paxos
- Multi-Paxos

With three replicas:

```text
Replica A
Replica B
Replica C

Majority = 2
```

If A and B can communicate while C is isolated, A and B can form a majority. C cannot independently commit conflicting consensus decisions.

Consensus supports CP behavior because the minority partition gives up availability to preserve one authoritative history.

### How primary election voting works

Replicas do not vote merely to declare that the network is broken. They vote to decide which eligible node may become the new primary.

Normal state:

```text
A = Primary
B = Replica
C = Replica

A regularly sends heartbeats to B and C.
```

If B and C stop receiving A's heartbeats, an election timeout eventually expires. Suppose B becomes a candidate:

```text
B votes for B.
B asks C for a vote.
C verifies that B is eligible and sufficiently up to date.
C votes for B.
```

B now has two out of three votes and becomes primary:

```text
A = isolated old primary
B = new primary
C = replica
```

Votes belong to a numbered election term. A node normally votes once per term. When A reconnects and observes the newer term, it recognizes that B is authoritative and rejoins as a replica.

### Why odd numbers of voting nodes are common

A majority is more than half of all votes:

```text
Majority = floor(N / 2) + 1
```

| Voting nodes | Majority | Failures tolerated |
|---:|---:|---:|
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |

Three voting nodes tolerate the same number of failures as four. Five tolerate the same number as six. The extra even-numbered voter adds cost without increasing majority failure tolerance, so `3`, `5`, and `7` voters are common.

Odd numbers are preferred for efficiency; even-sized clusters are not mathematically forbidden. What matters is obtaining a majority.

### What happens to writes on the isolated old primary?

In a consistency-first consensus system, a write is committed only after receiving the required acknowledgements.

Before partition:

```text
1. A stores x = 20.
2. A sends x = 20 to B and C.
3. At least one replica acknowledges it.
4. A has a 2/3 majority and reports success.
```

After A is isolated:

```text
A stores x = 30 locally.
A cannot contact B or C.
A has only 1/3 acknowledgements.
The write cannot be committed and must fail or time out.
```

When A reconnects, any divergent uncommitted value is rolled back or discarded, and A synchronizes with the authoritative history on B and C.

If A had acknowledged `x = 30` without waiting for replication, failover could lose an apparently successful write. This is a durability and consistency tradeoff of weaker/asynchronous acknowledgement.

The crucial distinction is:

```text
Stored locally does not necessarily mean committed.
Committed means the configured acknowledgement rule was satisfied.
```

## 13. Quorum Reads and Writes

Replicated systems often describe their configuration using:

- `N`: Total number of replicas
- `W`: Number of replicas that must acknowledge a write
- `R`: Number of replicas consulted for a read

Example:

```text
N = 3
W = 2
R = 2
```

If:

```text
R + W > N
```

the read and write sets overlap, so at least one read replica should contain the latest acknowledged write.

For overlapping writes, a common condition is:

```text
W > N / 2
```

### Quorum tradeoffs

```text
N = 3, W = 3, R = 1
```

- Writes require every replica and are less available.
- Reads can be fast.

```text
N = 3, W = 1, R = 3
```

- Writes can be fast.
- Reads contact every replica.

```text
N = 3, W = 1, R = 1
```

- Reads and writes are fast and available.
- Stale-read and conflict risk is higher.

Quorum arithmetic alone does not guarantee full linearizability. Concurrent writes, failed operations, leader rules, sloppy quorums, read repair, and conflict handling also matter.

## 14. Consistency Models

Strong and eventual consistency are not the only options.

### Strong consistency / linearizability

Every completed write is immediately visible to later reads as if there were one copy.

### Eventual consistency

If updates stop and communication succeeds, all replicas eventually converge.

Eventual consistency does not mean values remain random or incorrect forever. The system must define how convergence happens.

### Read-your-writes consistency

After a user performs a successful update, that user sees their own update on later reads.

Example:

```text
User changes profile picture
User immediately sees the new picture
Other users may see the old picture briefly
```

### Monotonic reads

After a client sees version 5, it should not later see version 3.

### Consistent prefix

Writes are observed in order, though the observer may temporarily be behind.

```text
Valid:   event 1, event 2
Invalid: event 2 without event 1
```

### Causal consistency

Causally related operations are observed in their correct order.

Example: A reply should not appear before the message it replies to.

### Bounded staleness

Data may be stale, but only within a defined time or number of versions.

These models provide useful middle ground between global strong consistency and unrestricted eventual consistency.

## 15. CAP Applies During Partitions

CAP does not mean:

```text
A CP system is never available.
An AP system is never consistent.
```

Instead:

- A CP system can be highly available while the network is healthy.
- An AP system normally returns current data when replication is working.
- Their unavoidable difference appears during a network partition.

CAP describes which guarantee the system preserves when replicas cannot coordinate.

## 16. PACELC: The Everyday Tradeoff

CAP discusses partitions, but partitions are not happening all the time. Even without a partition, distributed systems trade consistency against latency.

PACELC states:

```text
If there is a Partition (P):
    choose Availability (A) or Consistency (C)
Else (E):
    choose Latency (L) or Consistency (C)
```

### Global write example

Strong global coordination:

```text
India client writes
 -> wait for replicas in multiple distant regions
 -> stronger consistency
 -> higher latency
```

Local-first write:

```text
India client writes
 -> local region accepts immediately
 -> remote replicas update later
 -> lower latency
 -> temporary inconsistency is possible
```

PACELC is often more useful for everyday architecture because latency tradeoffs happen on every request, not only during rare partitions.

## 17. Choosing CAP Behavior by Business Operation

Do not classify an entire application as CP or AP. Different operations can require different guarantees.

An e-commerce system might choose:

| Operation | Likely preference | Reason |
|---|---|---|
| Product description | AP/eventual | Brief staleness is acceptable |
| Product view counter | AP | Losing availability is worse than a temporary count difference |
| Recommendation feed | AP | Approximate/recent data is sufficient |
| Search index | AP/eventual | Index can lag behind the source database |
| Shopping cart | Often AP with merge | User should continue adding items |
| Payment capture | CP | Duplicate or conflicting payment state is dangerous |
| One-time coupon | CP | It must not be redeemed twice |
| Inventory reservation | CP or controlled reservation | Overselling may violate the business invariant |
| Order confirmation | Strong/read-your-writes | User should see the order just created |

The business invariant determines the choice.

## 18. Detailed Real-World Examples

### 18.1 Banking transfer

Requirement:

```text
Money must not be withdrawn twice.
```

Preferred behavior: CP.

During a partition, a replica that cannot coordinate rejects the transfer. The customer may retry, but retries should use an idempotency key so the transfer is not duplicated.

### 18.2 Social-media like counter

Requirement:

```text
Users should be able to like a post even if replicas temporarily disagree.
```

Preferred behavior: AP.

Each region accepts increments and merges them later. A temporary display of `999` instead of `1,001` is usually acceptable.

### 18.3 Shopping cart

A shopping cart often prefers availability:

```text
Region A: user adds a book
Region B: user adds headphones
```

When the partition heals, the cart can contain the union of both additions. Checkout itself may require stronger consistency for prices, inventory, and payment.

### 18.4 Unique username

Requirement:

```text
Only one account may own @nisarg.
```

Preferred behavior: CP.

If two partitions independently accept the same username, resolving the conflict later creates a bad user experience. It is safer to reject one registration temporarily.

### 18.5 Chat messages

Chat is not simply CP or AP. Different guarantees may apply:

- Sending a message may prioritize availability.
- Message IDs provide deduplication.
- Per-conversation ordering may use a leader or partition owner.
- Read receipts and presence can be eventually consistent.
- Compliance archives may require durable acknowledgment before success.

This demonstrates why CAP decisions should be made per operation.

## 19. AWS-Oriented Examples

Avoid permanently labeling an AWS service as only CP or AP. Behavior depends on the operation, region design, and configuration.

### Amazon DynamoDB

DynamoDB supports eventually consistent reads and, for applicable operations, strongly consistent reads.

Possible choices:

```text
Product catalog read -> eventual consistency may be acceptable
Order confirmation   -> strong read may be preferable
```

With multi-region replication, cross-region delay and conflict behavior must be considered separately.

### Amazon Aurora and RDS

Transactions on the writer can provide strong database guarantees. Reads directed to replicas may experience replication lag.

Example problem:

```text
User creates order on writer
Immediate read goes to lagging replica
Order appears missing
```

Possible solutions include reading from the writer after a write, session stickiness to an up-to-date path, version tokens, or waiting until a replica catches up.

### Amazon S3

S3 object operations provide strong read-after-write behavior. However, an application workflow combining S3, a database, a queue, a cache, and multiple regions can still introduce consistency gaps between those components.

### Route 53 and DNS

DNS is globally distributed and cached. A DNS update may not be observed everywhere until cached records expire according to TTL behavior. Availability and distributed operation are prioritized over instant global visibility of every change.

### ElastiCache/Redis replicas

Replicas can improve read capacity and availability, but asynchronous replication can produce stale reads or lose the newest writes during failover. The application must decide whether such behavior is acceptable.

## 20. Common Misconceptions

### Misconception 1: "CAP means pick any two"

Correction: When a partition occurs, choose consistency or availability. In distributed systems, partitions must be handled.

### Misconception 2: "AP means the data is always inconsistent"

Correction: AP systems are normally consistent when communication works. They permit temporary divergence to remain available during a partition.

### Misconception 3: "CP means the application is usually down"

Correction: CP systems can be highly available during normal operation. Only operations unable to reach the required authority or quorum are rejected during specific failures.

### Misconception 4: "Eventual consistency means no guarantees"

Correction: Replicas should converge, and the system should define ordering, conflict detection, and merge behavior.

### Misconception 5: "Replication automatically solves availability"

Correction: Synchronous replicas may be unable to accept writes without quorum. Asynchronous replicas may remain available but expose stale data.

### Misconception 6: "SQL is CP and NoSQL is AP"

Correction: SQL vs NoSQL describes data models and database families, not one universal CAP behavior. Many products provide multiple consistency levels and deployment modes.

### Misconception 7: "A database has one CAP label"

Correction: Guarantees can differ by read type, write type, transaction, region, table, and configuration.

### Misconception 8: "Node failure and partition are easy to distinguish"

Correction: From another node's perspective, a crashed peer and an extremely delayed network can look identical. Distributed nodes cannot always determine whether another node is dead or merely unreachable.

### Misconception 9: "Asynchronous replication means AP"

Correction: Asynchronous replication makes stale reads and acknowledged-write loss more likely, but it does not by itself define AP. A read-only asynchronous replica still rejects writes. AP for writes requires the reachable sides to continue accepting writes and later reconcile possible conflicts.

### Misconception 10: "Synchronous replication means CP"

Correction: Synchronous or quorum acknowledgement helps provide stronger consistency, but CP is defined by partition behavior. A CP system rejects operations on a side that cannot establish authoritative state. Replication mode is an implementation choice, not the CAP definition.

### Misconception 11: "If one replica disconnects, every CP write stops"

Correction: With three voting nodes and a majority requirement, the primary plus one connected replica can still commit writes using two out of three acknowledgements. Writes stop on a side only when it cannot reach the required quorum.

### Misconception 12: "Automatic failover removes the CAP tradeoff"

Correction: Failover requires deciding whether the old primary crashed or is merely disconnected. Majority election and fencing preserve one history by making the minority unavailable. Promoting a stale asynchronous replica may restore service faster but can lose recent writes.

## 21. How to Answer CAP in an Interview

Use this sequence:

1. Define consistency, availability, and partition tolerance precisely.
2. Say that the tradeoff occurs during a network partition.
3. Describe which data is replicated.
4. Identify the business invariant.
5. Explain what each partition does when communication fails.
6. State whether requests fail, wait, or return potentially stale data.
7. Explain conflict resolution if both sides accept writes.
8. Discuss quorum, latency, and PACELC if relevant.
9. Make the choice per operation, not for the entire application.

### Strong interview example

> For payment capture, I choose consistency during a partition. Only the partition that can reach quorum may update payment state; the other returns a retryable error. Client retries use an idempotency key. For product-view counts, I choose availability because temporary count differences are acceptable. Each region accepts increments and merges them asynchronously.

### Questions to ask during design

- What happens if two regions cannot communicate?
- Can both sides accept writes?
- What business invariant must never be violated?
- Is stale data acceptable, and for how long?
- Can operations be merged automatically?
- How are duplicate requests handled?
- What quorum is required?
- What happens to the minority partition?
- What consistency does the user need after their own write?
- How much cross-region latency is acceptable?

## 22. Quick Revision Sheet

```text
CAP theorem:
During a network partition, a distributed system cannot guarantee
both strong consistency and full availability.
```

- **C:** Every read behaves as if there is one latest copy.
- **A:** Every request to a non-failing node gets a non-error response.
- **P:** The system handles failures in communication between nodes.
- **CP:** Preserve consistency; reject or wait on some requests.
- **AP:** Preserve availability; allow stale/conflicting data and reconcile later.
- **CA:** Consistent and available only while there is no partition; not a practical partition strategy for a distributed system.
- Replication creates copies; it does not itself define CAP availability.
- Primary plus asynchronous read replicas can provide AP behavior for stale reads without being fully write-available on every side.
- AP and CP are defined by behavior during a partition, not simply by asynchronous or synchronous replication.
- CAP consistency is different from ACID consistency.
- `R + W > N` creates an overlapping read/write quorum, but does not alone prove linearizability.
- Consensus systems normally require a majority and sacrifice minority availability.
- Three voting nodes require two votes and tolerate one failure; four still tolerate only one.
- An isolated old primary cannot commit writes without the required acknowledgements.
- Eventual consistency means replicas converge after communication and updates stabilize.
- PACELC adds the normal-operation latency-versus-consistency tradeoff.
- Choose guarantees per business operation and invariant.

## 23. Practice Questions

1. Why is "pick any two" an incomplete description of CAP?
2. What does availability mean under the formal CAP definition?
3. Why can a CP system reject writes from a minority partition?
4. How does an AP system resolve two concurrent writes?
5. What is the difference between CAP consistency and ACID consistency?
6. For `N=3`, what are the tradeoffs of `W=2` and `R=2`?
7. Why does `R + W > N` not automatically guarantee linearizability?
8. Would you choose CP or AP for payments, likes, inventory, and presence?
9. How does read-your-writes consistency improve user experience?
10. What additional tradeoff does PACELC describe?
11. Why does adding replicas not automatically guarantee CAP availability?
12. During an election, what are replicas actually voting for?
13. Why do three voting nodes tolerate the same failures as four?
14. What happens to an isolated primary's write when it cannot obtain quorum acknowledgement?
15. Why do asynchronous and synchronous replication not directly define AP and CP?
