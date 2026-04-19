# 🗃️ Relational Database Design

---

## 1. Simple Explanation

Relational database design is the art of structuring data into **tables, columns, and relationships** that balance data integrity, query performance, and maintainability. Good schema design prevents entire categories of bugs and performance problems.

```
Key concept: Design for data INTEGRITY first, then optimize for PERFORMANCE.

Normalization:  Eliminate redundancy → data integrity ✅, joins required
Denormalization: Add redundancy → faster reads ✅, consistency risk
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Normalization | Filing documents in one place only — no duplicates to get out of sync |
| Denormalization | Printing copies of popular documents at each desk — faster access but risk outdated copies |
| Foreign key | Cross-reference in a filing cabinet — "see file #42 for customer details" |
| Join | Pulling two related files and combining information on your desk |

---

## 3. Technical Deep Dive

### Normalization (1NF → 3NF)

```
FIRST NORMAL FORM (1NF):
  ❌ Each column must contain atomic (indivisible) values
  ❌ No repeating groups
  
  BAD:  | name   | phones              |
        | Alice  | 555-1234, 555-5678  |  ← Multiple values in one cell
  
  GOOD: | name   | phone    |
        | Alice  | 555-1234 |
        | Alice  | 555-5678 |  ← Separate rows (or separate phone table)

SECOND NORMAL FORM (2NF):
  ❌ No partial dependencies (every non-key column depends on ENTIRE primary key)
  
  BAD (composite key: student_id + course_id):
  | student_id | course_id | student_name | grade |
  student_name depends only on student_id, not on course_id!
  
  GOOD: Split into two tables:
  Students: | student_id | student_name |
  Grades:   | student_id | course_id | grade |

THIRD NORMAL FORM (3NF):
  ❌ No transitive dependencies (non-key → non-key dependency)
  
  BAD:
  | employee_id | department_id | department_name |
  department_name depends on department_id, not employee_id!
  
  GOOD:
  Employees:   | employee_id | department_id |
  Departments: | department_id | department_name |
```

### Strategic Denormalization

```
WHEN TO DENORMALIZE:
  ├── Read-heavy workload (100:1 read/write ratio)
  ├── Expensive JOINs on hot queries
  ├── Aggregations needed in real-time (counts, totals)
  ├── Data that rarely changes
  └── After profiling shows JOINs are the bottleneck

COMMON DENORMALIZATION PATTERNS:

1. Duplicate frequently accessed field:
   Orders: | id | user_id | user_name | total |
   (user_name copied from Users table — avoids JOIN for order display)

2. Pre-computed aggregates:
   Users: | id | name | order_count | total_spent |
   (Updated via trigger or application code on each order)

3. Materialized JSON column:
   Products: | id | name | specs_json |
   (Flexible nested data without separate specs table)

DANGER: Every denormalization creates a consistency obligation.
  If user changes name → must update in Users AND all Orders.
  Use triggers, application logic, or eventual consistency.
```

### Schema Design Patterns

```
E-COMMERCE SCHEMA (normalized):

  ┌───────────┐     ┌──────────┐     ┌────────────┐
  │  users    │     │  orders  │     │ order_items │
  ├───────────┤     ├──────────┤     ├────────────┤
  │ id (PK)   │──┐  │ id (PK)  │──┐  │ id (PK)    │
  │ name      │  └─→│ user_id  │  └─→│ order_id   │
  │ email (UQ)│     │ status   │     │ product_id │──→products
  │ created_at│     │ total    │     │ quantity   │
  └───────────┘     │ created  │     │ unit_price │
                    └──────────┘     └────────────┘

  ┌───────────┐     ┌──────────────┐
  │ products  │     │ categories   │
  ├───────────┤     ├──────────────┤
  │ id (PK)   │     │ id (PK)      │
  │ name      │     │ name         │
  │ price     │     │ parent_id    │──→self (tree structure)
  │ category_id│──→ │              │
  │ stock_count│    └──────────────┘
  └───────────┘

KEY DECISIONS:
  ├── unit_price in order_items (snapshot — product price may change)
  ├── stock_count denormalized in products (avoid counting order_items)
  ├── status as enum: pending → paid → shipped → delivered → cancelled
  └── parent_id in categories for nested categories (adjacency list)
```

### Migration Strategy

```
SAFE MIGRATION STEPS:

1. ADD column (nullable or with default):
   ALTER TABLE users ADD COLUMN phone VARCHAR(20);
   ✅ Non-breaking, no downtime

2. BACKFILL data:
   UPDATE users SET phone = '+1-000-000-0000' WHERE phone IS NULL;
   ✅ Do in batches to avoid locking

3. UPDATE application code to use new column
   ✅ Deploy code that reads/writes both old and new

4. ADD constraint (after all data is valid):
   ALTER TABLE users ALTER COLUMN phone SET NOT NULL;
   ⚠️ Only after all rows have valid data

5. REMOVE old column (if replacing):
   ALTER TABLE users DROP COLUMN old_phone;
   ⚠️ Only after all code updated

NEVER DO: 
  ❌ Rename column in one step (breaks running code)
  ❌ Change type without migration (data truncation risk)
  ❌ Add NOT NULL without default on large table (locks!)
```

---

## 4. Where Used in Real Systems?

| Pattern | Used By |
|---|---|
| Normalized with strategic denormalization | Stripe (payment data must be precise, order lookup denormalized) |
| Heavy denormalization for reads | Facebook (News Feed — pre-computed, denormalized feed tables) |
| JSONB columns for flexibility | Shopify (product metadata varies wildly across merchants) |
| Strict normalization | Banks, healthcare — data integrity is non-negotiable |

---

## 5. Practical Example

```sql
-- E-Commerce Schema
CREATE TABLE users (
    id          BIGSERIAL PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    name        VARCHAR(100) NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE products (
    id          BIGSERIAL PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    price       DECIMAL(10,2) NOT NULL CHECK (price > 0),
    stock       INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    category_id BIGINT REFERENCES categories(id),
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    user_id     BIGINT NOT NULL REFERENCES users(id),
    status      VARCHAR(20) NOT NULL DEFAULT 'pending'
                CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    total       DECIMAL(10,2) NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE order_items (
    id          BIGSERIAL PRIMARY KEY,
    order_id    BIGINT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id  BIGINT NOT NULL REFERENCES products(id),
    quantity    INTEGER NOT NULL CHECK (quantity > 0),
    unit_price  DECIMAL(10,2) NOT NULL, -- Snapshot of price at purchase time
    UNIQUE (order_id, product_id)
);

-- Denormalized: Keep order total in sync
CREATE OR REPLACE FUNCTION update_order_total()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE orders SET total = (
        SELECT COALESCE(SUM(quantity * unit_price), 0)
        FROM order_items WHERE order_id = NEW.order_id
    ) WHERE id = NEW.order_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER order_items_total_trigger
AFTER INSERT OR UPDATE OR DELETE ON order_items
FOR EACH ROW EXECUTE FUNCTION update_order_total();
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Over-normalizing (10 tables for simple data) | Normalize to 3NF, then strategically denormalize for reads |
| Storing price only in products table | Snapshot unit_price in order_items — prices change |
| No foreign key constraints | Use FK constraints — DB enforces integrity you'll forget in code |
| VARCHAR(255) for everything | Use appropriate lengths — it affects index size and memory |
| Renaming column in production | Add new column → migrate data → remove old (no downtime) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Normalize to 3NF → eliminate redundancy         │
│  Denormalize strategically → optimize hot reads  │
│  Snapshot mutable data (price in order_items)    │
│  Use FK constraints for integrity                │
│  Migrate safely: add → backfill → constrain      │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Design a schema for a social media app: users, posts, follows, likes. What do you normalize? What do you denormalize?**
2. **You need to add a required `country` column to a users table with 50M rows in production with zero downtime. How?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Normalized: users (id, name, email), posts (id, user_id, content, created_at), follows (follower_id, following_id, unique constraint), likes (user_id, post_id, unique constraint). Denormalized: posts.like_count (avoid COUNT(*) on millions of likes), users.follower_count, users.post_count. Update counts via triggers or async events. The feed itself is heavily denormalized — pre-computed per user (fan-out on write pattern).

**2.** Step 1: `ALTER TABLE users ADD COLUMN country VARCHAR(2)` (nullable, takes milliseconds). Step 2: Backfill in batches of 10K: `UPDATE users SET country = 'US' WHERE id BETWEEN 1 AND 10000 AND country IS NULL`. Step 3: Deploy code that writes country on new registrations. Step 4: After all rows backfilled, `ALTER TABLE users ALTER COLUMN country SET NOT NULL`. Step 5: Add CHECK constraint if needed. Never add NOT NULL without backfilling first on a large table.

</details>

---

*Next: [03-indexing-deep-dive.md](./03-indexing-deep-dive.md)*
