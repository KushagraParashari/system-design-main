# 📊 NoSQL Data Modeling

---

## 1. Simple Explanation

NoSQL databases use **different data models** than relational tables. Instead of normalizing data across tables and JOINing at query time, NoSQL modeling is **query-driven** — you design your data structure around how you'll read it, even if that means duplicating data.

```
Relational thinking: "What entities exist? How do they relate?"
  → Design tables, normalize, JOIN at query time

NoSQL thinking: "What queries will I run?"
  → Design documents/rows to answer each query directly
  → Duplicate data if needed. JOINs don't exist (or are expensive).
```

---

## 2. Real-World Analogy

| NoSQL Type | Analogy |
|---|---|
| Document (MongoDB) | Filing cabinet with folders — each folder has all info about one topic |
| Key-Value (Redis) | Dictionary — look up any word instantly by its key |
| Wide-Column (Cassandra) | Spreadsheet where each row can have different columns |
| Graph (Neo4j) | Social network map — people connected by relationship lines |

---

## 3. Technical Deep Dive

### NoSQL Categories

```
┌──────────────────────────────────────────────────────────────┐
│                    NoSQL DATABASE TYPES                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  DOCUMENT (MongoDB, CouchDB, DynamoDB)                       │
│  ├── Data: JSON/BSON documents in collections                │
│  ├── Schema: Flexible (each doc can have different fields)   │
│  ├── Query: Rich queries on any field, aggregation pipeline  │
│  ├── Best for: Content management, user profiles, catalogs   │
│  └── Anti-pattern: Many-to-many relations, heavy JOINs       │
│                                                              │
│  KEY-VALUE (Redis, DynamoDB, etcd)                            │
│  ├── Data: Simple key → value pairs                          │
│  ├── Query: GET by key only (no secondary queries)           │
│  ├── Speed: Fastest possible reads (O(1) lookup)             │
│  ├── Best for: Caching, sessions, leaderboards, counters     │
│  └── Anti-pattern: Complex queries, relationships            │
│                                                              │
│  WIDE-COLUMN (Cassandra, ScyllaDB, HBase)                    │
│  ├── Data: Rows with dynamic columns, sorted by column name  │
│  ├── Query: Partition key + optional clustering key           │
│  ├── Scale: Designed for massive write throughput             │
│  ├── Best for: Time-series, IoT, activity feeds, messaging   │
│  └── Anti-pattern: Ad-hoc queries, aggregations, JOINs       │
│                                                              │
│  GRAPH (Neo4j, Amazon Neptune, JanusGraph)                    │
│  ├── Data: Nodes + Edges (relationships) with properties     │
│  ├── Query: Traverse relationships (Cypher, Gremlin)         │
│  ├── Best for: Social networks, recommendations, fraud       │
│  └── Anti-pattern: Bulk analytics, simple key-value lookups  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Document Modeling (MongoDB)

```javascript
// EMBEDDING vs REFERENCING

// EMBED when: data is accessed together, 1:few relationship
// User with addresses (always fetched together)
{
  _id: "user_123",
  name: "Alice",
  email: "alice@mail.com",
  addresses: [                    // Embedded — no JOIN needed
    { type: "home", street: "123 Main St", city: "NYC" },
    { type: "work", street: "456 Corp Ave", city: "NYC" }
  ]
}

// REFERENCE when: data is shared, many-to-many, or very large
// Blog post with comments (comments can be many, updated independently)
{
  _id: "post_456",
  title: "System Design",
  author_id: "user_123",        // Reference — separate collection
  content: "...",
  tags: ["system-design", "distributed"]
}

// Comments in separate collection (could have millions)
{
  _id: "comment_789",
  post_id: "post_456",          // Reference to post
  user_id: "user_234",          // Reference to user
  text: "Great article!",
  created_at: ISODate("2024-01-15")
}
```

### Wide-Column Modeling (Cassandra)

```
CASSANDRA DATA MODELING RULES:
  1. Start with queries, NOT entities
  2. One table per query pattern
  3. Denormalize aggressively
  4. No JOINs, no aggregations across partitions

EXAMPLE: Chat application
  Query 1: "Get all messages in channel X, sorted by time"
  Query 2: "Get all channels for user Y"

  Table for Query 1:
  CREATE TABLE messages_by_channel (
    channel_id   UUID,
    sent_at      TIMESTAMP,
    message_id   UUID,
    sender_name  TEXT,          -- Denormalized! (not a FK to users)
    content      TEXT,
    PRIMARY KEY (channel_id, sent_at)
  ) WITH CLUSTERING ORDER BY (sent_at DESC);

  Table for Query 2:
  CREATE TABLE channels_by_user (
    user_id      UUID,
    channel_id   UUID,
    channel_name TEXT,          -- Denormalized!
    last_message TEXT,          -- Denormalized!
    PRIMARY KEY (user_id, channel_id)
  );

  Same data stored twice, structured differently for each query.
  Write once (to both tables) → read fast from either.
```

### When to Embed vs Reference (Decision Framework)

```
┌─────────────────────┬───────────────────┬────────────────────┐
│ Factor              │ Embed             │ Reference          │
├─────────────────────┼───────────────────┼────────────────────┤
│ Read together?      │ Always → Embed    │ Sometimes → Ref    │
│ Relationship        │ 1:1, 1:Few        │ 1:Many, Many:Many  │
│ Document size       │ < 16MB            │ Large → Ref        │
│ Update frequency    │ Rarely changes    │ Changes often→ Ref │
│ Shared across docs? │ Not shared → Embed│ Shared → Ref       │
└─────────────────────┴───────────────────┴────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Database | Used By |
|---|---|
| **MongoDB** | Forbes, eBay, Adobe (flexible schemas, content management) |
| **Cassandra** | Discord (messages), Netflix (user activity), Instagram (feeds) |
| **Redis** | Twitter (caching), GitHub (job queues), Snapchat (sessions) |
| **DynamoDB** | Amazon.com (shopping cart), Lyft, Samsung |
| **Neo4j** | Panama Papers investigation, eBay (product recommendations) |

---

## 5. Practical Example

```javascript
// MongoDB: User profiles with embedded addresses and referenced orders
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, unique: true },
  addresses: [{                           // Embedded (1:few, read together)
    label: String,
    street: String,
    city: String,
    zip: String,
  }],
  // Orders NOT embedded — referenced (1:many, query separately)
});

const orderSchema = new mongoose.Schema({
  user_id: { type: mongoose.Schema.Types.ObjectId, ref: 'User', index: true },
  items: [{
    product_name: String,  // Denormalized! Don't need to JOIN with products
    price: Number,
    quantity: Number,
  }],
  total: Number,
  status: { type: String, enum: ['pending', 'shipped', 'delivered'] },
  created_at: { type: Date, default: Date.now, index: true },
});

// Efficient query: user's recent orders (no JOIN needed)
const orders = await Order.find({ user_id: userId })
  .sort({ created_at: -1 })
  .limit(10);
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Normalizing in MongoDB (many collections, $lookup) | Embed related data. MongoDB's $lookup (JOIN) is slow |
| Embedding unbounded arrays | Arrays that grow indefinitely → reference instead |
| Using Cassandra with ad-hoc queries | Design one table per query pattern. No flexibility at query time |
| Treating document DB like relational | Model around queries, not entity relationships |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  NoSQL = query-driven data modeling               │
│  Document: embed related data, rich queries       │
│  Key-Value: fast lookup by key only               │
│  Wide-Column: partition key + clustering, writes  │
│  Graph: relationships are first-class             │
│  Embed: read together, 1:few, rarely changes      │
│  Reference: shared, 1:many, updates independently │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Model a chat app in Cassandra: messages by channel (time-sorted) and user's channel list. Show table schemas.**
2. **When would you choose MongoDB over PostgreSQL? When wouldn't you?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Two tables (one per query): `messages_by_channel(channel_id PK, sent_at CLUSTERING DESC, message_id, sender_name, content)` and `channels_by_user(user_id PK, channel_id CLUSTERING, channel_name, last_message_preview, updated_at)`. Write to both on each message send. Sender name denormalized in messages to avoid lookup.

**2.** Choose MongoDB: variable schema (CMS, product catalogs), rapid prototyping, tree/hierarchical data, when JOINs aren't needed. Choose PostgreSQL: transactions matter, complex queries/reports, many-to-many relationships, need ACID, referential integrity is critical. Never use MongoDB for: financial ledgers, inventory systems (need transactions), heavy analytics/reporting.

</details>

---

*Next: [07-choosing-the-right-database.md](./07-choosing-the-right-database.md)*
