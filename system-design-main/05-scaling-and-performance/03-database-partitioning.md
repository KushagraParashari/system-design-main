# 🧩 Database Partitioning (Sharding)

---

## 1. Simple Explanation

When a single database server can't handle your data volume or write throughput, you **split the data across multiple servers**. Each server holds a subset of the data. This is sharding — and it's the most complex but essential scaling technique.

```
Before sharding: 1 server holds 5TB of user data (struggling)

After sharding (by user_id):
  Shard 1: Users 1-1M     (1.25TB)
  Shard 2: Users 1M-2M    (1.25TB)
  Shard 3: Users 2M-3M    (1.25TB)
  Shard 4: Users 3M-4M    (1.25TB)
  
  Each shard handles 25% of traffic. Linear scaling!
```

---

## 3. Technical Deep Dive

### Sharding Strategies

```
1. RANGE-BASED:
   Shard 1: user_id 1 - 999,999
   Shard 2: user_id 1,000,000 - 1,999,999
   
   ✅ Simple, range queries work within one shard
   ❌ Hotspots: if new users are more active, latest shard gets all traffic

2. HASH-BASED:
   shard = hash(user_id) % num_shards
   
   ✅ Even distribution (no hotspots)
   ❌ Range queries span ALL shards (expensive)
   ❌ Adding shards = massive data movement

3. CONSISTENT HASHING:
   Hash ring with virtual nodes. Adding/removing a shard
   only moves data from neighboring shards (~1/N movement).
   
   ✅ Minimal data movement on rebalancing
   ✅ Even distribution with virtual nodes
   Used by: DynamoDB, Cassandra, most modern distributed DBs

4. DIRECTORY-BASED:
   Lookup table: key → shard mapping
   
   ✅ Flexible, can move individual keys between shards
   ❌ Lookup table is a bottleneck/SPOF
```

### Choosing a Shard Key

```
GOOD shard keys:
  ✅ user_id   — queries are usually per-user
  ✅ tenant_id — multi-tenant SaaS, each tenant on a shard
  ✅ region    — geographic data stays together

BAD shard keys:
  ❌ created_at — all writes go to "latest" shard (hotspot!)
  ❌ status     — very few values, uneven distribution
  ❌ country    — US shard would be 100x bigger than others

CRITERIA:
  1. High cardinality (many distinct values)
  2. Even distribution (no hotspot values)
  3. Matches your query patterns (queries include shard key)
```

### Cross-Shard Queries (The Hard Part)

```
PROBLEM: Data on different shards can't JOIN efficiently.

  SELECT * FROM orders JOIN users ON orders.user_id = users.id
  
  If orders and users are on different shards → scatter-gather:
  1. Send query fragment to EVERY shard
  2. Collect partial results
  3. Merge/sort in application layer
  
  This is SLOW. Avoid if possible.

SOLUTIONS:
  ├── Co-locate related data on same shard (partition by same key)
  ├── Denormalize: copy needed data into the same shard
  ├── Application-level joins: query both, merge in code
  └── Use a distributed SQL DB (CockroachDB, Vitess) that handles this
```

---

## 4. Where Used?

| Company | Approach |
|---|---|
| **Instagram** | Sharded PostgreSQL (by user_id) using custom routing |
| **Pinterest** | MySQL sharded with consistent hashing |
| **Uber** | Custom sharding layer on MySQL |
| **Vitess** | MySQL sharding middleware (created by YouTube, used by Slack) |

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Sharding = split data across multiple servers   │
│  Hash-based: even distribution, no range queries │
│  Consistent hashing: minimal data movement       │
│  Shard key: high cardinality, matches queries    │
│  Cross-shard queries are expensive — avoid them  │
│  Consider managed: Vitess, CockroachDB, Spanner  │
└──────────────────────────────────────────────────┘
```

---

*Next: [04-horizontal-vs-vertical-scaling.md](./04-horizontal-vs-vertical-scaling.md)*
