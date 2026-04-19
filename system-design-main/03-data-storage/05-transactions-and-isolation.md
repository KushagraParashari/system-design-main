# 🔒 Transactions & Isolation Levels

---

## 1. Simple Explanation

A database transaction is a group of operations that either **all succeed or all fail** — there's no partial state. Isolation levels control how transactions interact with each other when running concurrently.

```
Transfer $100 from Alice to Bob:
  1. Deduct $100 from Alice  ← What if system crashes here?
  2. Add $100 to Bob         ← Without transactions: Alice lost $100, Bob got nothing!

WITH transaction: If step 2 fails → step 1 is rolled back. Money is safe.
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Transaction | ATM withdrawal — either you get cash AND account is debited, or neither happens |
| ACID | The contract: your money is always accounted for, no matter what |
| Isolation | Two people editing the same doc — do they see each other's unsaved changes? |
| Deadlock | Two people blocking a doorway, each waiting for the other to move first |

---

## 3. Technical Deep Dive

### ACID Properties

```
ATOMICITY:   All or nothing. If any operation fails, everything rolls back.

CONSISTENCY: Database moves from one valid state to another.
             Constraints (FK, CHECK, UNIQUE) are enforced.

ISOLATION:   Concurrent transactions don't interfere with each other.
             (Level of isolation is configurable — see below)

DURABILITY:  Once committed, data survives crashes (written to disk via WAL).
```

### Isolation Levels

```
┌──────────────────────────────────────────────────────────────┐
│              ISOLATION LEVELS (weakest → strongest)           │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  READ UNCOMMITTED                                            │
│  ├── Can see OTHER transactions' uncommitted changes         │
│  ├── "Dirty reads" possible                                  │
│  ├── Almost never used in practice                           │
│  └── PostgreSQL: doesn't even support this (upgrades to RC)  │
│                                                              │
│  READ COMMITTED (PostgreSQL default)                         │
│  ├── Can only see committed data                             │
│  ├── Non-repeatable reads: re-reading a row may show changed │
│  │   value if another txn committed between your reads       │
│  └── Good enough for most applications                       │
│                                                              │
│  REPEATABLE READ (MySQL InnoDB default)                      │
│  ├── Once you read a row, you see same value for entire txn  │
│  ├── Prevents non-repeatable reads                           │
│  ├── Phantom reads still possible (new rows appear)          │
│  └── PostgreSQL: uses snapshot isolation (MVCC)              │
│                                                              │
│  SERIALIZABLE                                                │
│  ├── Strongest: behaves as if transactions ran one-at-a-time │
│  ├── No anomalies possible                                   │
│  ├── Performance cost: more locks, more aborts               │
│  └── Use for: financial transactions, critical data          │
│                                                              │
└──────────────────────────────────────────────────────────────┘

ANOMALIES BY LEVEL:
┌─────────────────┬──────────┬──────────────┬─────────┬──────────┐
│ Anomaly         │Read Uncom│Read Committed│Repeat R.│Serializ. │
├─────────────────┼──────────┼──────────────┼─────────┼──────────┤
│ Dirty Read      │ ✅ Yes    │ ❌ No         │ ❌ No    │ ❌ No     │
│ Non-Repeatable  │ ✅ Yes    │ ✅ Yes        │ ❌ No    │ ❌ No     │
│ Phantom Read    │ ✅ Yes    │ ✅ Yes        │ ✅ Yes   │ ❌ No     │
│ Write Skew      │ ✅ Yes    │ ✅ Yes        │ ✅ Yes*  │ ❌ No     │
└─────────────────┴──────────┴──────────────┴─────────┴──────────┘
* PostgreSQL's Repeatable Read prevents some write skew via SSI
```

### MVCC (Multi-Version Concurrency Control)

```
PostgreSQL uses MVCC — no read locks needed!

Instead of locking rows for readers, PG keeps multiple VERSIONS:

  Transaction 100: UPDATE users SET name = 'Bob' WHERE id = 1;

  Row versions in table:
  ┌──────┬──────┬───────────┬──────────┐
  │ xmin │ xmax │ name      │ visible? │
  ├──────┼──────┼───────────┼──────────┤
  │  50  │ 100  │ 'Alice'   │ To txn<100│ ← Old version
  │ 100  │  -   │ 'Bob'     │ To txn≥100│ ← New version
  └──────┴──────┴───────────┴──────────┘

  Transaction 90 (started before 100):
    Reads name = 'Alice' (sees pre-100 version)

  Transaction 110 (started after 100 committed):
    Reads name = 'Bob' (sees post-100 version)

  BENEFIT: Readers never block writers, writers never block readers!
  COST: Dead rows (old versions) accumulate → need VACUUM to clean up
```

### Deadlocks

```
DEADLOCK: Two transactions each wait for the other's lock.

  Transaction A:
    UPDATE accounts SET balance = balance - 100 WHERE id = 1;  ← Locks row 1
    UPDATE accounts SET balance = balance + 100 WHERE id = 2;  ← WAITS for row 2

  Transaction B:
    UPDATE accounts SET balance = balance - 50 WHERE id = 2;   ← Locks row 2
    UPDATE accounts SET balance = balance + 50 WHERE id = 1;   ← WAITS for row 1

  A waits for B's lock on row 2
  B waits for A's lock on row 1
  → DEADLOCK! 

  PostgreSQL detects deadlocks and aborts one transaction.
  
PREVENTION:
  ├── Always acquire locks in the same order (sort by ID)
  ├── Keep transactions short
  ├── Use SELECT ... FOR UPDATE to lock early
  └── Set lock_timeout to fail fast instead of waiting forever
```

---

## 4. Where Used in Real Systems?

| Level | Used By |
|---|---|
| **Read Committed** | PostgreSQL default, most web apps |
| **Repeatable Read** | MySQL InnoDB default |
| **Serializable** | Financial systems, CockroachDB default |
| **MVCC** | PostgreSQL, MySQL InnoDB, Oracle, CockroachDB |

---

## 5. Practical Example

```javascript
const pool = require('./db'); // PostgreSQL pool

// Safe money transfer using transactions
async function transfer(fromId, toId, amount) {
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');
    await client.query('SET TRANSACTION ISOLATION LEVEL SERIALIZABLE');
    
    // Lock rows in consistent order (prevent deadlock)
    const [first, second] = fromId < toId ? [fromId, toId] : [toId, fromId];
    
    await client.query(
      'SELECT * FROM accounts WHERE id IN ($1, $2) FOR UPDATE',
      [first, second]
    );
    
    // Check balance
    const { rows } = await client.query(
      'SELECT balance FROM accounts WHERE id = $1', [fromId]
    );
    if (rows[0].balance < amount) {
      throw new Error('Insufficient funds');
    }
    
    // Transfer
    await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
    await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
    
    await client.query('COMMIT');
    return { success: true };
    
  } catch (err) {
    await client.query('ROLLBACK');
    
    // Retry on serialization failure
    if (err.code === '40001') {
      console.log('Serialization conflict — retrying...');
      return transfer(fromId, toId, amount);
    }
    throw err;
  } finally {
    client.release();
  }
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No transaction for multi-step operations | Wrap related operations in BEGIN/COMMIT |
| Using SERIALIZABLE everywhere | Read Committed is fine for most. Use Serializable for financial/critical |
| Long-running transactions | Keep transactions short — hold locks briefly |
| Not handling serialization retries | SERIALIZABLE can abort — always retry on error 40001 |
| Locking rows in random order | Sort by ID to prevent deadlocks |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  ACID: Atomicity, Consistency, Isolation, Durabl.│
│  Read Committed: default, good for most apps     │
│  Serializable: strongest, use for financial ops  │
│  MVCC: readers never block writers               │
│  Deadlock prevention: lock in consistent order   │
│  Always retry on serialization failure (40001)   │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Two users both check available seats (10 left), both book 8 seats. Under READ COMMITTED, what happens? Under SERIALIZABLE?**
2. **Your application sees deadlock errors in production. What's your fix?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** READ COMMITTED: Both see 10 seats. Both book 8. Result: -6 seats (overbooking). This is "write skew." SERIALIZABLE: One transaction succeeds. The other gets a serialization error and must retry — by then sees only 2 seats left, and the booking fails (correctly). Serial prevents the anomaly.

**2.** (1) Ensure all transactions acquire locks in the same order (sort by row ID). (2) Keep transactions short — less time holding locks. (3) Set `lock_timeout` to fail fast. (4) Add retry logic for deadlock errors (PostgreSQL error code `40P01`). (5) Consider `SELECT ... FOR UPDATE SKIP LOCKED` for queue-like patterns to avoid contention entirely.

</details>

---

*Next: [06-nosql-data-modeling.md](./06-nosql-data-modeling.md)*
