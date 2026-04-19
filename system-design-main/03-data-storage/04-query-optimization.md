# ⚡ Query Optimization

---

## 1. Simple Explanation

Query optimization is the practice of making database queries run faster — from seconds to milliseconds. The key tool is `EXPLAIN ANALYZE`, which shows you the database's execution plan: how it's reading data, what indexes it's using, and where time is being spent.

```
Slow query: "Why is this page taking 5 seconds to load?"
EXPLAIN ANALYZE shows: "Full table scan on 10M rows. No index used."
Add index + rewrite query → 2ms. Problem solved.

90% of database performance issues are query problems, not hardware.
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| EXPLAIN ANALYZE | GPS showing you every turn of your route before you drive |
| Seq Scan | Walking every aisle in a grocery store to find milk |
| Index Scan | Going directly to the dairy section |
| N+1 problem | Asking the librarian for one book at a time instead of giving them the whole list |
| Connection pool | Having 10 dedicated phone lines instead of dialing a new number each time |

---

## 3. Technical Deep Dive

### Reading EXPLAIN ANALYZE

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';

-- OUTPUT:
Index Scan using idx_orders_user_status on orders
  (cost=0.43..8.45 rows=3 width=120)
  (actual time=0.025..0.032 rows=3 loops=1)
  Index Cond: (user_id = 123 AND status = 'pending')
Planning Time: 0.123 ms
Execution Time: 0.052 ms

READING IT:
  cost=0.43..8.45     → Estimated cost (startup..total) in arbitrary units
  rows=3              → Estimated rows to return
  actual time=0.025   → Real time in milliseconds
  rows=3              → Actual rows returned
  loops=1             → How many times this node executed
  Index Cond           → What index conditions were applied

KEY SCAN TYPES:
  Seq Scan        → Full table scan (bad for large tables)
  Index Scan      → Uses index, fetches from table for remaining columns
  Index Only Scan → Answers entirely from index (best!)
  Bitmap Scan     → Index → bitmap of pages → fetch pages (medium selectivity)
```

### The N+1 Query Problem

```
PROBLEM: Loading users with their orders

  Naive code:
    const users = await db.query('SELECT * FROM users LIMIT 100');  // 1 query
    for (const user of users) {
      user.orders = await db.query(                                // 100 queries!
        'SELECT * FROM orders WHERE user_id = $1', [user.id]
      );
    }
    // Total: 1 + 100 = 101 queries  💀

  SOLUTION 1: JOIN
    SELECT u.*, o.* FROM users u
    LEFT JOIN orders o ON o.user_id = u.id
    LIMIT 100;
    // 1 query ✅ (but duplicate user data per order row)

  SOLUTION 2: Batch query
    const users = await db.query('SELECT * FROM users LIMIT 100');
    const userIds = users.map(u => u.id);
    const orders = await db.query(
      'SELECT * FROM orders WHERE user_id = ANY($1)', [userIds]
    );
    // 2 queries ✅ (group orders by user_id in application code)

  SOLUTION 3: Subquery
    SELECT * FROM users WHERE id IN (
      SELECT DISTINCT user_id FROM orders WHERE status = 'pending'
    );
```

### Connection Pooling

```
PROBLEM: Database connections are expensive.
  PostgreSQL: Each connection = 1 OS process + ~10MB RAM
  Opening connection: 5-50ms (TCP + auth + setup)

WITHOUT POOLING:
  500 QPS × new connection each = 500 connections
  PostgreSQL max_connections default = 100 → 💥

WITH POOLING:
  Pool of 20 connections, shared across all requests
  Request → borrow connection → execute → return connection
  
  ┌───────────────────────────────────┐
  │  Connection Pool (PgBouncer)      │
  │  ┌────┐┌────┐┌────┐┌────┐┌────┐  │
  │  │ C1 ││ C2 ││ C3 ││ C4 ││ C5 │  │  20 connections to DB
  │  │busy││idle││busy││idle││idle│  │  Shared by 500+ requests/sec
  │  └────┘└────┘└────┘└────┘└────┘  │
  └───────────────────────────────────┘

POOL SIZE FORMULA:
  pool_size = (CPU cores × 2) + 1
  4-core server → 9 connections optimal
  
  Why so low? PostgreSQL can only execute `core_count` queries
  truly in parallel. More connections = more context switching = slower.

PgBouncer modes:
  Session:     1:1 mapping (least useful)
  Transaction: Connection returned after each transaction (best!)
  Statement:   Connection returned after each statement (dangerous with transactions)
```

### Common Query Optimizations

```sql
-- 1. Avoid SELECT * (fetches columns you don't need)
❌ SELECT * FROM users WHERE id = 123;
✅ SELECT id, name, email FROM users WHERE id = 123;

-- 2. Use EXISTS instead of COUNT for existence checks
❌ SELECT COUNT(*) FROM orders WHERE user_id = 123;  -- Counts ALL rows
   IF count > 0 ...
✅ SELECT EXISTS(SELECT 1 FROM orders WHERE user_id = 123);  -- Stops at first

-- 3. Batch INSERTs
❌ INSERT INTO logs (msg) VALUES ('a');
   INSERT INTO logs (msg) VALUES ('b');  -- 1000 separate round trips
✅ INSERT INTO logs (msg) VALUES ('a'), ('b'), ('c');  -- 1 round trip

-- 4. Use prepared statements (parse once, execute many)
const stmt = await db.prepare('SELECT * FROM users WHERE id = $1');
for (const id of ids) {
  await stmt.execute([id]);  // No re-parsing
}

-- 5. LIMIT early in subqueries
❌ SELECT * FROM (SELECT * FROM orders ORDER BY created_at) sub LIMIT 10;
✅ SELECT * FROM orders ORDER BY created_at LIMIT 10;
```

---

## 4. Where Used in Real Systems?

| Optimization | Where |
|---|---|
| PgBouncer connection pooling | Every PostgreSQL production deployment |
| N+1 detection | Rails (Bullet gem), Django (django-debug-toolbar) |
| Query plan analysis | Every DBA's daily tool |
| Prepared statements | Every ORM (Prisma, Sequelize, SQLAlchemy) |

---

## 5. Practical Example

```javascript
const { Pool } = require('pg');
const pool = new Pool({
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Batch loading (avoiding N+1)
async function getUsersWithOrders(limit = 20) {
  // Query 1: Get users
  const { rows: users } = await pool.query(
    'SELECT id, name, email FROM users ORDER BY created_at DESC LIMIT $1', [limit]
  );
  
  if (!users.length) return [];
  
  // Query 2: Batch-load all orders for these users
  const userIds = users.map(u => u.id);
  const { rows: orders } = await pool.query(
    'SELECT id, user_id, total, status FROM orders WHERE user_id = ANY($1)', [userIds]
  );
  
  // Group orders by user_id in application code
  const ordersByUser = {};
  for (const order of orders) {
    (ordersByUser[order.user_id] ||= []).push(order);
  }
  
  return users.map(user => ({
    ...user,
    orders: ordersByUser[user.id] || [],
  }));
}
// Total: 2 queries regardless of user count ✅
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Never running EXPLAIN ANALYZE | Run it on every slow query — it shows you exactly what's wrong |
| N+1 queries in a loop | Batch queries with IN/ANY or use JOINs |
| SELECT * in production | Select only needed columns |
| Pool size = 500 | Use (cores × 2) + 1. More connections = slower |
| COUNT(*) for existence check | Use EXISTS — stops at first match |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  EXPLAIN ANALYZE: see execution plan + real time │
│  N+1: batch with IN/ANY or JOIN                  │
│  Pool size: (CPU cores × 2) + 1                  │
│  Avoid: SELECT *, COUNT for existence            │
│  Use: prepared statements, batch inserts         │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **EXPLAIN shows "Seq Scan" on a 50M row table with a WHERE clause. What's likely wrong? How do you fix it?**
2. **Your app makes 200 DB queries per page load. The page takes 3 seconds. Diagnose and fix.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Likely: no index on the WHERE column, OR the query uses a function on the indexed column (e.g., `WHERE LOWER(email) = 'alice@mail.com'` won't use a regular index on email). Fix: create appropriate index. For function usage, create a functional index: `CREATE INDEX idx ON users(LOWER(email))`.

**2.** Classic N+1 problem. Loading a list of items, then querying related data for each one in a loop. Fix: (1) batch-load with IN/ANY, (2) use JOINs, (3) use ORM eager loading. Also check connection pool — 200 queries might be queuing. After fixing N+1, should be 2-5 queries total.

</details>

---

*Next: [05-transactions-and-isolation.md](./05-transactions-and-isolation.md)*
