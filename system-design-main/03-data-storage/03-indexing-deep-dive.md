# 🔍 Indexing Deep Dive

---

## 1. Simple Explanation

A database index is like a book's table of contents — instead of reading every page to find a topic, you look it up in the index and jump directly to the right page. Without indexes, the database reads **every single row** (full table scan). With the right indexes, it reads only the rows it needs.

```
Without index: SELECT * FROM users WHERE email = 'alice@mail.com'
  → Scans ALL 10 million rows. Time: 5000ms 💀

With index on email: Same query
  → B-tree lookup: 3-4 page reads. Time: 1ms ✅
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Full table scan | Reading every page of a 500-page book to find a term |
| B-tree index | Table of contents → jump to the right chapter |
| Composite index | Index sorted by author THEN title — find all books by Alice, already sorted |
| Covering index | Index includes all the data you need — don't even open the book |

---

## 3. Technical Deep Dive

### Index Types

```
B-TREE INDEX (default, most common):
  Sorted tree structure. Supports: =, <, >, <=, >=, BETWEEN, LIKE 'prefix%'
  
  CREATE INDEX idx_users_email ON users(email);
  CREATE INDEX idx_orders_created ON orders(created_at);
  
  Good for: equality, range queries, sorting
  Bad for: LIKE '%suffix' (can't use sorted tree for suffix search)

HASH INDEX:
  Hash table. Supports: = only (no ranges)
  
  CREATE INDEX idx_users_email ON users USING hash(email);
  
  Fastest for exact equality lookups. Cannot sort, no ranges.
  PostgreSQL: B-tree is almost as fast — rarely need hash.

GIN INDEX (Generalized Inverted Index):
  Inverted index — maps values → rows containing them.
  
  CREATE INDEX idx_posts_tags ON posts USING gin(tags);  -- Array column
  CREATE INDEX idx_docs_search ON documents USING gin(to_tsvector('english', content));
  
  Good for: full-text search, array containment, JSONB queries
  
GiST INDEX (Generalized Search Tree):
  Spatial/geometric data.
  
  CREATE INDEX idx_locations ON stores USING gist(geom);
  
  Good for: PostGIS geospatial queries, range types, nearest-neighbor

BRIN INDEX (Block Range Index):
  Stores min/max values per block of pages.
  Very small index size.
  
  CREATE INDEX idx_logs_created ON logs USING brin(created_at);
  
  Good for: naturally ordered data (timestamps, auto-increment IDs)
  Tiny index: 100GB table → 100KB BRIN index (vs 2GB B-tree)
```

### Composite (Multi-Column) Indexes

```
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

This index serves queries that filter by:
  ✅ user_id only                         (leftmost prefix)
  ✅ user_id AND created_at               (both columns)
  ✅ user_id AND created_at range         (range on rightmost)
  ❌ created_at only                      (NOT the leftmost prefix!)

  The "leftmost prefix" rule:
  Index on (A, B, C) serves:
    ✅ WHERE A = ?
    ✅ WHERE A = ? AND B = ?
    ✅ WHERE A = ? AND B = ? AND C = ?
    ✅ WHERE A = ? AND B > ?
    ❌ WHERE B = ?          (A is missing)
    ❌ WHERE C = ?          (A, B missing)
    ❌ WHERE A = ? AND C = ? (B is missing — C can't use index)

COLUMN ORDER MATTERS:
  Rule: Equality columns first, range/sort column last.
  
  Query: WHERE status = 'active' AND created_at > '2024-01-01' ORDER BY created_at
  Best:  INDEX (status, created_at)  ← Equality first, range/sort last
  Bad:   INDEX (created_at, status)  ← Can't use status after range scan
```

### Covering Indexes (Index-Only Scans)

```
A covering index INCLUDES all columns needed by the query.
The database doesn't need to visit the table at all — answers entirely from index.

Query: SELECT email, name FROM users WHERE email = 'alice@mail.com'

Regular index on (email):
  Step 1: Find email in index → get row pointer
  Step 2: Follow pointer to table → read name  (extra I/O!)

Covering index:
  CREATE INDEX idx_users_email_cover ON users(email) INCLUDE (name);
  
  Step 1: Find email in index → name is RIGHT THERE in the index
  No table access needed! ✅

PostgreSQL INCLUDE clause:
  CREATE INDEX idx ON orders(user_id) INCLUDE (total, status);
  
  Now: SELECT total, status FROM orders WHERE user_id = 123
  → Index-only scan (no table heap access)
```

### Partial Indexes

```
Index only a SUBSET of rows — smaller, faster, more targeted.

-- Only index active users (90% of queries filter for active)
CREATE INDEX idx_active_users ON users(email) WHERE status = 'active';

-- Only index unprocessed orders
CREATE INDEX idx_pending ON orders(created_at) WHERE status = 'pending';

-- Only index non-null values
CREATE INDEX idx_users_phone ON users(phone) WHERE phone IS NOT NULL;

Benefits:
  ├── Much smaller index (fewer rows indexed)
  ├── Faster writes (fewer rows to update in index)
  └── More I/O efficient (index fits in RAM more easily)
```

### Index Costs

```
INDEXES ARE NOT FREE:

  WRITE COST: Every INSERT/UPDATE/DELETE must update ALL indexes.
    5 indexes on a table → 1 INSERT = 6 writes (1 table + 5 indexes)
    
  STORAGE COST: Each index occupies disk space.
    B-tree on a 10GB table ≈ 1-3GB per index
    
  MAINTENANCE COST: Indexes can become bloated/fragmented.
    REINDEX periodically for heavily-updated tables

RULE OF THUMB:
  ├── Index columns used in WHERE, JOIN, ORDER BY
  ├── Don't index columns rarely queried
  ├── Don't index low-cardinality columns (boolean — only 2 values)
  ├── Monitor: pg_stat_user_indexes for unused indexes
  └── 3-5 indexes per table is typical; 10+ is a smell
```

---

## 4. Where Used in Real Systems?

| Index Strategy | Used By |
|---|---|
| Composite indexes for multi-filter queries | Every production database |
| GIN for full-text search | PostgreSQL-based search at DEV.to, Notion |
| BRIN for time-series | TimescaleDB (built on PostgreSQL with BRIN) |
| Covering indexes | High-traffic APIs at Stripe, GitHub |
| Partial indexes | Active-only user queries at any SaaS app |

---

## 5. Practical Example

```sql
-- Finding and fixing slow queries with EXPLAIN ANALYZE

-- Slow: full table scan on 10M rows
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';
-- Seq Scan on orders  (cost=0.00..285123.00 rows=10000000 width=100)
-- Execution Time: 5842.123 ms  💀

-- Add composite index (equality columns first!)
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Fast: index scan, 3 rows returned
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';
-- Index Scan using idx_orders_user_status (cost=0.43..8.45 rows=3)
-- Execution Time: 0.052 ms  ✅

-- Covering index — avoid table access entirely
CREATE INDEX idx_orders_cover ON orders(user_id, status) INCLUDE (total, created_at);

EXPLAIN ANALYZE SELECT total, created_at FROM orders WHERE user_id = 123 AND status = 'pending';
-- Index Only Scan using idx_orders_cover (cost=0.43..4.45 rows=3)
-- Heap Fetches: 0  ← No table access!  ✅

-- Find unused indexes (wasting space and write performance)
SELECT indexrelname, idx_scan, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_stat_user_indexes
WHERE idx_scan = 0     -- Never used!
ORDER BY pg_relation_size(indexrelid) DESC;
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No indexes (full table scans everywhere) | Index WHERE, JOIN, ORDER BY columns |
| Indexing every column (over-indexing) | 3-5 per table; monitor unused indexes |
| Wrong column order in composite index | Equality first, range/sort last |
| Indexing boolean columns | Low cardinality — index won't help much |
| Never checking for unused indexes | Query `pg_stat_user_indexes` regularly; drop unused |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  B-tree: default, equality + range               │
│  GIN: full-text, arrays, JSONB                   │
│  BRIN: time-series, naturally ordered             │
│  Composite: equality columns first, range last   │
│  Covering: INCLUDE extra columns, avoid table I/O│
│  Partial: index only relevant rows (WHERE clause)│
│  Cost: every index slows writes + uses storage   │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **You have an index on (A, B, C). Which queries can use it? WHERE B = 1? WHERE A = 1 AND C = 3?**
2. **A table has 50M rows. 99% are status='completed', 1% are status='pending'. Your query: WHERE status = 'pending'. What's the best index?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** WHERE B = 1 → ❌ Can't use index (A is the leftmost prefix, must be present). WHERE A = 1 AND C = 3 → Partially: uses index for A = 1, but C must be filtered at the row level (B is missing in between). Only A, then (A, B), then (A, B, C) can fully use the index.

**2.** Partial index: `CREATE INDEX idx_pending ON orders(created_at) WHERE status = 'pending'`. This indexes only 500K rows (1%) instead of 50M. The index is ~100x smaller, fits in RAM, and is faster to scan. A regular index on (status) would work but includes all 50M rows — wasteful since you never query completed orders this way.

</details>

---

*Next: [04-query-optimization.md](./04-query-optimization.md)*
