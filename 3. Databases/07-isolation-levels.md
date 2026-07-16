# Transaction Isolation Levels

## 1. What Isolation Controls

Isolation defines what concurrent transactions may observe and how their combined outcome relates to serial execution.

Without sufficient isolation, individually valid transactions can interact to produce invalid results.

Example:

```text
Inventory = 1
Buyer A reads 1
Buyer B reads 1
Both decide to buy
Both write 0 or create reservations
```

Isolation and atomic update design prevent or detect these races.

## 2. Isolation Is Not Atomicity

- **Atomicity:** all changes of one transaction commit or none commit.
- **Isolation:** concurrent transactions do not interfere beyond the allowed model.

Two transactions can each be atomic and still create a race if isolation or conditional logic is insufficient.

## 3. Serial Execution and Serializability

If transactions run one at a time, their outcome is easy to reason about but throughput is limited.

**Serializability** allows concurrent execution while guaranteeing an outcome equivalent to some serial order.

```text
Concurrent physical execution
Equivalent logical result to A then B, or B then A
```

Serializable isolation is the strongest commonly discussed transaction level, but may block or abort transactions under contention.

## 4. Why Weaker Levels Exist

Stronger coordination costs:

- Lock waiting
- More deadlocks
- Serialization retries
- Range/predicate tracking
- Reduced throughput under contention
- Higher distributed coordination

Weaker levels allow more concurrency but expose anomalies the application must tolerate or prevent explicitly.

The right choice depends on invariants, not a general preference for maximum speed or maximum strength.

## 5. Dirty Read

A transaction reads data written by another transaction that has not committed.

```mermaid
sequenceDiagram
    participant A as Transaction A
    participant B as Transaction B
    A->>A: Set balance = 0, not committed
    B->>B: Read balance = 0
    A->>A: ROLLBACK
    Note over B: B used a value that never committed
```

Dirty reads can expose temporary or rolled-back state.

## 6. Dirty Write

One transaction overwrites another transaction's uncommitted write.

This makes rollback and correctness extremely difficult. Practical transactional databases prevent dirty writes even at weak read isolation.

Do not assume every named isolation level permits every anomaly in the theoretical table; engine behavior matters.

## 7. Non-Repeatable Read

A transaction reads one row twice and sees different committed values because another transaction updated between reads.

```text
Transaction A reads price = 100
Transaction B updates price = 120 and commits
Transaction A reads price = 120
```

This may be acceptable for a short independent query but not for logic requiring a stable view.

## 8. Phantom Read

A transaction repeats a predicate query and sees a changed set of rows.

```text
Transaction A: SELECT orders WHERE status = 'PENDING' -> 10 rows
Transaction B: INSERT a PENDING order and commit
Transaction A repeats query -> 11 rows
```

Protecting existing rows is insufficient; the predicate range itself may need protection or serializable validation.

## 9. Lost Update

Two transactions read the same value and write derived values, causing one update to disappear.

```text
Initial counter = 10
A reads 10, plans 11
B reads 10, plans 11
A writes 11
B writes 11
Final = 11, but two increments occurred
```

Solutions:

- Atomic increment: `SET counter = counter + 1`
- Row lock
- Version check
- Serializable transaction
- Commutative data type

Do not rely solely on isolation-level names; test the exact read-modify-write pattern.

## 10. Read Skew

A transaction reads related facts at different points and sees an inconsistent combination.

Example transfer:

```text
A has 500, B has 500
Reader reads A = 500
Transfer moves 100 from A to B and commits
Reader reads B = 600
Reader calculates total = 1,100
```

A transaction-level snapshot can prevent this inconsistent view.

## 11. Write Skew

Two transactions read the same consistent snapshot, update different rows, and together violate an invariant.

Doctor example:

- At least one doctor must remain on call.
- Alice and Bob are both on call.
- Each transaction sees the other on call.
- Alice removes herself; Bob removes himself.
- They update different rows, so no direct write-write conflict.
- Final state has no doctor on call.

Snapshot isolation can allow this. Serializable isolation, predicate locking, explicit invariant row locking, or redesigned data can prevent it.

## 12. SQL Standard Isolation Levels

The commonly named levels are:

1. Read Uncommitted
2. Read Committed
3. Repeatable Read
4. Serializable

The standard historically defines levels through prohibited anomalies, but real databases implement them differently. Always check the selected engine.

## 13. Read Uncommitted

Conceptually permits the weakest visibility, including dirty reads.

Advantages:

- Minimal read coordination

Disadvantages:

- Reads may observe state that rolls back.
- Business reasoning is difficult.

Some MVCC databases treat this level like Read Committed and still do not expose dirty reads.

Use is rare for correctness-sensitive application work.

## 14. Read Committed

Each statement reads committed data, often using a snapshot as of that statement.

Prevents:

- Dirty reads

May allow:

- Non-repeatable reads
- Phantoms
- Read skew across separate statements
- Lost-update patterns unless write conflict handling prevents them

It is a common default because it balances concurrency and intuitive single-statement behavior.

Application logic requiring a stable multi-statement snapshot needs stronger design.

## 15. Repeatable Read

Commonly ensures rows read by a transaction do not appear to change during it, often through a transaction snapshot or locks.

It prevents more anomalies than Read Committed, but exact phantom and lost-update behavior varies significantly by database.

Snapshot-based Repeatable Read can still permit write skew because transactions update different rows based on the same snapshot.

Do not infer full serializability from the name.

## 16. Serializable

Serializable isolation ensures committed transactions are equivalent to a serial order.

Implementation approaches include:

- Strict two-phase locking
- Serializable Snapshot Isolation with conflict detection
- Optimistic validation
- Timestamp ordering

Application requirement:

- Be prepared for serialization failures and retry the complete transaction.

Serializable does not mean operations physically run one by one; it means the accepted outcome is serializable.

## 17. Summary Table

This conceptual table is useful, but engine documentation takes precedence.

| Isolation level | Dirty read | Non-repeatable read | Phantom | Write skew |
|---|---:|---:|---:|---:|
| Read Uncommitted | Possible conceptually | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible | Possible |
| Repeatable Read / snapshot variant | Prevented | Usually prevented | Engine-dependent | Often possible |
| Serializable | Prevented | Prevented | Prevented | Prevented for committed transactions |

Lost-update behavior also varies by engine and statement pattern.

## 18. Snapshot Isolation

Snapshot isolation gives a transaction a stable snapshot and usually prevents two transactions from committing writes to the same item.

Benefits:

- Readers do not block writers in many cases.
- Stable multi-row reads
- Prevents many common anomalies

Weakness:

- Write skew on different records can violate cross-row predicates.

Snapshot isolation is not automatically serializable.

## 19. MVCC

MVCC stores versions with visibility metadata.

Simplified:

```text
Row version v1 visible to older snapshot
Row version v2 created by committed update
New transactions see v2
Cleanup removes v1 when no snapshot needs it
```

Benefits:

- High read concurrency
- Stable snapshots

Costs:

- Version storage
- Vacuum/garbage collection
- Long snapshots delay cleanup
- Write conflicts still occur

## 20. Lock-Based Isolation

Two-phase locking commonly holds acquired locks until commit or follows strict locking rules.

Range/predicate locks can prevent inserts matching a previously read condition.

Benefits:

- Direct conflict prevention

Costs:

- Blocking
- Deadlocks
- Lock escalation
- Reduced concurrency for broad predicates

Good indexes reduce the amount of data/range a query must lock.

## 21. Optimistic Serializable Execution

Transactions execute using snapshots and the database detects dangerous dependency structures.

If the outcome cannot be serialized, one transaction aborts.

Advantages:

- Less blocking when conflicts are rare

Disadvantages:

- Work is discarded on conflict.
- High contention creates many retries.
- Applications must retry the whole logical transaction.

## 22. SELECT FOR UPDATE

Pessimistic row locking:

```sql
BEGIN;

SELECT available
FROM inventory
WHERE product_id = 100
FOR UPDATE;

-- validate and update

COMMIT;
```

Use when:

- A row must remain unchanged while a short decision is made.
- Conflict likelihood is high.

Avoid when:

- User or remote-service interaction occurs.
- A single atomic conditional update can express the rule.
- Many rows or ranges would be locked.

## 23. Optimistic Version Check

```sql
UPDATE profiles
SET display_name = ?, version = version + 1
WHERE id = ? AND version = ?;
```

If zero rows change, the application reloads or reports a conflict.

This solves lost update for one record without a long lock, but it does not automatically protect multi-row predicates.

## 24. Inventory Example

Bad flow under ordinary committed reads:

```text
Read available
Check in application
Write new value
```

Better:

```sql
UPDATE inventory
SET available = available - :qty
WHERE product_id = :id
  AND available >= :qty;
```

Check affected rows. This atomic predicate may solve the invariant without serializing unrelated inventory.

If reservation history must be inserted too, place the update and insert in one transaction.

## 25. Write Skew Prevention

Options:

- Serializable isolation
- Lock all rows participating in the invariant
- Lock a dedicated invariant/aggregate row
- Materialize the constraint into one counter row
- Use a unique/exclusion constraint where model permits
- Retry on conflict

Modeling an invariant into one atomic item can be simpler than reasoning about a broad predicate.

## 26. Deadlocks vs Serialization Failures

### Deadlock

Transactions hold locks and wait cyclically. One is aborted.

### Serialization failure

The database determines concurrent transactions cannot both be committed while preserving serializability. One is aborted, even without a traditional lock cycle.

Both require complete transaction retry under an idempotent application boundary.

## 27. Isolation and Read Replicas

A transaction on a primary has one isolation context. Reading an asynchronous replica is a separate operation with replication lag.

Example:

1. Commit order on primary.
2. Immediately query replica.
3. Order is not visible yet.

This is not necessarily an isolation-level violation; it is replica consistency behavior.

Use primary reads, version-aware routing, or wait-for-replay when read-your-writes is required.

## 28. Isolation in Distributed Transactions

Serializable isolation across partitions requires distributed ordering or conflict coordination.

Costs include:

- Network round trips
- Clock/timestamp mechanisms
- Distributed locks or validation
- Higher abort rate
- Reduced availability during partitions

Keep transactions partition-local when the data model allows, and reserve cross-partition serializable work for real invariants.

## 29. Choosing an Isolation Level

Ask:

1. What invariant can concurrent transactions violate?
2. Which rows/predicates participate?
3. Can one atomic statement express it?
4. Can a unique/check constraint enforce it?
5. Are stale or changing reads acceptable?
6. How frequent are conflicts?
7. Can the application safely retry?
8. What does the selected database actually guarantee?

Use stronger isolation when correctness requires it, not because it sounds safer; use weaker isolation only with explicit anomaly handling.

## 30. Performance Trade-Offs

Stronger isolation can cause:

- More locks or tracked dependencies
- Longer waits
- More aborts and retries
- Lower throughput on hot records
- Increased tail latency

Weak isolation can cause:

- Incorrect state
- Complex application checks
- Reconciliation cost
- Rare production-only races

Often the best optimization is better data modeling and atomic statements, not globally weakening isolation.

## 31. Testing Concurrency

Unit tests running sequentially do not reveal isolation bugs.

Test:

- Many concurrent updates to one item
- Conflicting state transitions
- Barrier-synchronized transactions
- Deadlock order
- Replica lag
- Retry after abort
- Failover near commit
- Invariant validation after the run

For inventory, assert the final available count and unique reservation count, not only that requests returned success.

## 32. Monitoring

- Lock wait time
- Deadlock count
- Serialization failure rate
- Transaction retry rate
- Long transaction age
- Version/vacuum pressure
- Rows locked or updated
- Hot key/table contention
- Commit latency
- Application conflict responses

High retry rates can amplify load. Backoff and capacity controls may be required during contention spikes.

## 33. Design Guidelines

- Document the isolation level and engine-specific semantics.
- Express invariants with atomic statements and constraints first.
- Use version checks for rare single-record conflicts.
- Use locks only within short transactions.
- Use serializable when cross-record correctness requires it.
- Retry deadlocks and serialization failures under one idempotent operation ID.
- Keep remote calls outside transactions.
- Separate transaction isolation from replica staleness.
- Test concurrent schedules and final invariants.
- Monitor contention and retries before changing levels.

## 34. Common Misconceptions

### "Repeatable Read is identical in every database"

Names overlap, but phantom, lost-update, and snapshot behavior vary by implementation.

### "MVCC eliminates locks"

It reduces reader-writer blocking; writers, schema changes, and constraints still need coordination.

### "Serializable means one transaction at a time"

Transactions can execute concurrently; only committed outcomes must match some serial order.

### "Read Committed prevents lost updates"

Some statement forms are safe, but application read-modify-write can still lose updates depending on engine. Use atomic updates or version checks.

### "A transaction automatically prevents overselling"

Only if the transaction's statements and isolation enforce the inventory invariant.

### "Replica staleness is an isolation anomaly"

It is usually a replication consistency issue outside one transaction context.

## 35. Interview-Ready Summary

Isolation controls interaction among concurrent transactions. Read Uncommitted may expose tentative data; Read Committed reads committed state per statement; Repeatable Read commonly provides a stable row/snapshot view but varies by engine; Serializable guarantees an outcome equivalent to serial execution. MVCC improves reader concurrency but snapshot isolation can allow write skew. Locks prevent conflicts but create waiting and deadlocks. Correct design starts from invariants, uses atomic conditional updates and constraints, selects the required level, and retries deadlock or serialization aborts safely.

## 36. Popular Interview Questions

### 1. What are transaction isolation levels?

Expected answer: Named guarantees controlling concurrent visibility: Read Uncommitted, Read Committed, Repeatable Read, and Serializable, with engine-specific behavior.

### 2. What is a dirty read?

Expected answer: Reading another transaction's uncommitted value that may later roll back.

### 3. What is a non-repeatable read?

Expected answer: Reading the same row twice in one transaction and seeing different committed values.

### 4. What is a phantom read?

Expected answer: Repeating a predicate query and seeing a changed row set because concurrent inserts/deletes now match.

### 5. What is a lost update?

Expected answer: Concurrent read-modify-write operations overwrite one result. Prevent with atomic updates, locks, versions, or serializable execution.

### 6. What is write skew?

Expected answer: Transactions read the same snapshot, update different rows, and jointly violate a cross-row invariant; snapshot isolation may allow it.

### 7. What does Serializable guarantee?

Expected answer: Every committed concurrent execution is equivalent to some serial ordering, often with blocking or transaction abort/retry.

### 8. Is Snapshot Isolation serializable?

Expected answer: Not generally. It prevents many anomalies and write-write conflicts but can permit write skew.

### 9. What is MVCC?

Expected answer: Maintaining row versions and visibility metadata so transactions read appropriate snapshots while writers create new versions.

### 10. Optimistic vs pessimistic locking?

Expected answer: Optimistic checks a version/conflict at write or commit; pessimistic locks before modifying. Choose by conflict likelihood and cost.

### 11. How would you prevent inventory overselling?

Expected answer: Atomic conditional decrement or a short lock/transaction, plus a unique idempotent reservation record and affected-row validation.

### 12. How do you prevent write skew?

Expected answer: Serializable isolation, predicate/aggregate locking, materializing the invariant into one atomic record, or an enforcing constraint.

### 13. Why do serializable transactions fail?

Expected answer: The database detects that concurrent dependency structure cannot be committed in a serial order and aborts one for retry.

### 14. How do you choose an isolation level?

Expected answer: Identify anomalies that violate business invariants, understand engine semantics and contention, use atomic/constraint design, then select the weakest level that remains correct.

### 15. Does Read Committed guarantee read-your-writes from a replica?

Expected answer: No. Transaction isolation on the primary and asynchronous replica visibility are separate guarantees.
