# 🎯 Choosing the Right Database

---

## 1. Simple Explanation

"Which database should I use?" is the most common system design question. The answer is always **"it depends"** — on your data model, access patterns, consistency needs, and scale. This guide provides a decision framework based on first principles, not hype.

```
There is no "best" database. Only the best database for YOUR use case.

Step 1: What is your data model? (relational, document, graph, time-series?)
Step 2: What are your access patterns? (read-heavy, write-heavy, both?)
Step 3: What consistency do you need? (strong, eventual, tunable?)
Step 4: What scale? (1K QPS, 100K QPS, 1M QPS?)
```

---

## 2. Real-World Analogy

Choosing a database is like choosing a vehicle:
| Vehicle | Database | Best For |
|---|---|---|
| Sedan (Toyota Camry) | PostgreSQL | Reliable everyday use — fits most needs |
| Sports car (Ferrari) | Redis | Speed — when milliseconds matter |
| Pickup truck | Cassandra | Heavy loads — massive write throughput |
| SUV (4x4) | MongoDB | Flexible terrain — varied data shapes |
| Bus | ClickHouse | Carrying many passengers — analytics at scale |

---

## 3. Technical Deep Dive

### Decision Framework

```
┌──────────────────────────────────────────────────────────────┐
│                  DATABASE DECISION TREE                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Need ACID transactions?                                     │
│  ├── YES → Relational (PostgreSQL, MySQL, CockroachDB)       │
│  └── NO  ↓                                                   │
│                                                              │
│  Data model?                                                 │
│  ├── Flexible/nested documents → MongoDB / DynamoDB          │
│  ├── Simple key → value        → Redis / DynamoDB            │
│  ├── Heavy relationships       → Neo4j / Amazon Neptune      │
│  ├── Time-series               → TimescaleDB / InfluxDB      │
│  ├── Full-text search          → Elasticsearch / Meilisearch │
│  └── Tabular/relational        → PostgreSQL ↓                │
│                                                              │
│  Scale requirement?                                          │
│  ├── < 1TB, moderate traffic   → PostgreSQL (single node)    │
│  ├── Multi-TB, global scale    → CockroachDB / Vitess / Spanner│
│  └── Massive writes, eventual  → Cassandra / ScyllaDB        │
│                                                              │
│  WHEN IN DOUBT: Start with PostgreSQL.                       │
│  It handles 90% of use cases. Specialize when needed.        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Database Comparison Matrix

```
┌────────────────┬────────────┬──────────┬───────────┬──────────┬──────────┐
│ Database       │ Model      │ ACID     │ Scale     │ Best For │ Limit    │
├────────────────┼────────────┼──────────┼───────────┼──────────┼──────────┤
│ PostgreSQL     │ Relational │ Full ✅   │ Vertical+ │ General  │ ~TB scale│
│ MySQL          │ Relational │ Full ✅   │ Vertical+ │ Web apps │ ~TB scale│
│ CockroachDB    │ Relational │ Full ✅   │ Horizontal│ Global   │ Petabytes│
│ MongoDB        │ Document   │ Single✅  │ Horizontal│ Flexible │ Petabytes│
│ DynamoDB       │ Key-Value  │ Item ✅   │ Horizontal│ AWS apps │ Unlimited│
│ Cassandra      │ Wide-column│ No ❌     │ Horizontal│ Writes   │ Petabytes│
│ Redis          │ Key-Value  │ No ❌     │ Cluster   │ Cache    │ ~TB RAM  │
│ Elasticsearch  │ Document   │ No ❌     │ Horizontal│ Search   │ Petabytes│
│ Neo4j          │ Graph      │ Full ✅   │ Limited   │ Graphs   │ Billions │
│ ClickHouse     │ Columnar   │ No ❌     │ Horizontal│ Analytics│ Petabytes│
│ TimescaleDB    │ Relational │ Full ✅   │ Horizontal│ Time data│ Petabytes│
└────────────────┴────────────┴──────────┴───────────┴──────────┴──────────┘
```

### Polyglot Persistence (Multi-Database Architecture)

```
Most production systems use MULTIPLE databases:

  ┌────────────────────────────────────────────────────────────┐
  │  E-COMMERCE EXAMPLE (Typical Stack)                        │
  │                                                            │
  │  PostgreSQL: Users, orders, payments, inventory            │
  │              (ACID transactions, relational data)          │
  │                                                            │
  │  Redis: Session cache, rate limiting, leaderboards         │
  │         (sub-millisecond reads, ephemeral data)            │
  │                                                            │
  │  Elasticsearch: Product search, autocomplete               │
  │                 (full-text, faceted search)                 │
  │                                                            │
  │  MongoDB or S3: Product images, user uploads               │
  │                 (unstructured/blob data)                    │
  │                                                            │
  │  Kafka: Event streaming between services                    │
  │         (not a database, but durable event log)            │
  │                                                            │
  │  ClickHouse: Analytics, reporting dashboards               │
  │              (columnar, fast aggregations)                  │
  └────────────────────────────────────────────────────────────┘

RULE: Start with ONE database (PostgreSQL). 
      Add specialized databases WHEN you hit the limits of the primary.
      Never start with 5 databases on day one.
```

### When PostgreSQL Is Enough (And When It's Not)

```
PostgreSQL handles more than people think:
  ✅ JSONB columns → flexible documents (like MongoDB)
  ✅ Full-text search → GIN + tsvector (basic Elasticsearch)
  ✅ Key-value → hstore or JSONB  
  ✅ Time-series → TimescaleDB extension
  ✅ Geospatial → PostGIS extension
  ✅ Graph queries → recursive CTEs (basic graph traversal)
  ✅ Pub/Sub → LISTEN/NOTIFY

PostgreSQL reaches its limits when:
  ❌ Write throughput > 50K-100K writes/sec sustained
  ❌ Dataset > 5-10TB on single node
  ❌ Need multi-region active-active with low latency
  ❌ Need sub-millisecond reads at massive scale (use Redis)
  ❌ Need specialized search features (use Elasticsearch)
```

---

## 4. Where Used in Real Systems?

| Company | Database Stack |
|---|---|
| **Instagram** | PostgreSQL (primary) + Cassandra (feeds) + Redis (cache) + Elasticsearch (search) |
| **Uber** | MySQL + Cassandra + Redis + Elasticsearch + custom (Schemaless) |
| **Discord** | PostgreSQL → Cassandra (messages at scale) + Redis |
| **Stripe** | PostgreSQL (financial data — ACID critical) + Redis + Elasticsearch |
| **Netflix** | Cassandra (scale) + PostgreSQL + Redis + Elasticsearch + EVCache |

---

## 5. Practical Example

```javascript
// Polyglot persistence: different databases for different needs

// PostgreSQL: Transactional data (orders, payments)
const { Pool } = require('pg');
const pg = new Pool({ connectionString: process.env.PG_URL });

async function createOrder(userId, items) {
  const client = await pg.connect();
  try {
    await client.query('BEGIN');
    const { rows } = await client.query(
      'INSERT INTO orders (user_id, status) VALUES ($1, $2) RETURNING id',
      [userId, 'pending']
    );
    // ... insert items, update inventory (all in one transaction)
    await client.query('COMMIT');
    return rows[0];
  } catch (e) { await client.query('ROLLBACK'); throw e; }
  finally { client.release(); }
}

// Redis: Caching and sessions
const Redis = require('ioredis');
const redis = new Redis(process.env.REDIS_URL);

async function getCachedProduct(id) {
  const cached = await redis.get(`product:${id}`);
  if (cached) return JSON.parse(cached);
  
  const product = await pg.query('SELECT * FROM products WHERE id = $1', [id]);
  await redis.setex(`product:${id}`, 300, JSON.stringify(product.rows[0]));
  return product.rows[0];
}

// Elasticsearch: Search
const { Client } = require('@elastic/elasticsearch');
const es = new Client({ node: process.env.ES_URL });

async function searchProducts(query) {
  const result = await es.search({
    index: 'products',
    body: { query: { multi_match: { query, fields: ['name^3', 'description'] } } }
  });
  return result.hits.hits.map(h => h._source);
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Starting with 5 databases | Start with PostgreSQL. Add others when you hit specific limits |
| Choosing MongoDB because "it's faster" | PostgreSQL is equally fast for most workloads. Choose by data model |
| Using Cassandra for 10K rows | Cassandra overhead isn't worth it until you have billions of rows |
| Redis as primary database | Redis is for caching/ephemeral data. Not primary storage |
| "We might need to scale so let's use NoSQL" | YAGNI — start simple. PostgreSQL scales to millions of users |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Default: Start with PostgreSQL                  │
│  Cache/speed: Add Redis                          │
│  Search: Add Elasticsearch                       │
│  Massive writes: Consider Cassandra              │
│  Flexible docs: Consider MongoDB                 │
│  Analytics: Consider ClickHouse                  │
│  Global ACID: Consider CockroachDB/Spanner       │
│                                                  │
│  MOST COMPANIES: PostgreSQL + Redis + Elastic    │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Design the database stack for a ride-sharing app (Uber-like). What databases and why?**
2. **A startup asks: "MongoDB or PostgreSQL?" What questions do you ask them?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Ride-sharing database stack: **PostgreSQL**: Users, trips, payments, driver profiles (ACID for financial data). **Redis**: Driver location cache (updated every 5s, needs sub-ms reads), session tokens, rate limiting. **Cassandra** or **DynamoDB**: Trip history/events log (massive append-only writes, time-series-like). **Elasticsearch**: Location-based search (find drivers near coordinates using geo queries). **PostGIS** (PostgreSQL extension): Geospatial queries for matching riders with nearby drivers. **Kafka**: Event streaming between services (trip events, location updates).

**2.** Questions: (1) Do you need transactions across multiple tables? → PostgreSQL. (2) Is your schema truly flexible (each document different)? → MongoDB. (3) How much data? Under 1TB? → PostgreSQL handles it fine. (4) Do you need JOINs for reporting? → PostgreSQL. (5) What does your team know? → Familiarity matters more than benchmarks. For most startups: PostgreSQL. Switch when you have specific problems it can't solve.

</details>

---

*You've completed Phase 3! Next: [Phase 4: Application Architecture →](../04-application-architecture/01-monolith-architecture.md)*
