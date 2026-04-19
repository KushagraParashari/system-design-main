# 🗄️ Databases: RDS, DynamoDB & Aurora

---

## 1. Simple Explanation (Beginner Level)

AWS offers **managed databases** — AWS handles backups, patching, replication, and failover. You focus on your app, not on database operations.

```
Self-managed DB (EC2 + PostgreSQL):
├── You install PostgreSQL
├── You configure backups
├── You handle failover
├── You patch security updates
├── You monitor disk space
└── 3 AM pager alerts when it crashes

AWS Managed DB (RDS):
├── AWS installs and patches
├── AWS does automated backups
├── AWS handles failover (Multi-AZ)
├── AWS monitors everything
└── You sleep peacefully
```

---

## 2. Real-World Analogy

| Database | Analogy |
|---|---|
| **RDS** | Renting a furnished apartment — everything works, you just live there |
| **Aurora** | Luxury apartment — same furniture but faster elevator, bigger rooms, better views |
| **DynamoDB** | Vending machine — put coin (key), get item (value), works at any scale, zero maintenance |

---

## 3. Technical Working (Step-by-Step)

### RDS vs Aurora vs DynamoDB

| Feature | RDS | Aurora | DynamoDB |
|---|---|---|---|
| **Type** | Relational (SQL) | Relational (SQL) | NoSQL (key-value/document) |
| **Engines** | PostgreSQL, MySQL, MariaDB, Oracle, SQL Server | MySQL-compatible, PostgreSQL-compatible | Proprietary |
| **Scaling** | Vertical + read replicas | Vertical + 15 read replicas + auto | Horizontal (automatic) |
| **Storage** | 64TB max | 128TB, auto-grows | Unlimited |
| **Replication** | Single-AZ or Multi-AZ | 6 copies across 3 AZs (automatic) | Global tables (multi-region) |
| **Failover** | 1-2 min (Multi-AZ) | <30 seconds | No concept (serverless) |
| **Pricing** | Per instance hour | Per instance hour (20% more than RDS) | Per read/write unit or on-demand |
| **Serverless** | ❌ | ✅ Aurora Serverless v2 | ✅ On-demand mode |
| **Best for** | Traditional SQL apps | High-performance SQL | Key-value, gaming, IoT |

### RDS Architecture

```
┌──────────────────────────────────────────────────────────┐
│                RDS MULTI-AZ SETUP                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  AZ-1a                          AZ-1b                    │
│  ┌──────────────────┐          ┌──────────────────┐      │
│  │  RDS Primary     │─sync───→ │  RDS Standby     │      │
│  │  (Read + Write)  │replication│  (No traffic)    │      │
│  │                  │          │                  │      │
│  │  100GB gp3 EBS   │          │  100GB gp3 EBS   │      │
│  └──────────────────┘          └──────────────────┘      │
│         │                              │                 │
│         │ ← App connects here          │ ← Auto failover │
│         │   (single endpoint)          │   if primary dies│
│                                                          │
│  Read Replicas (optional, separate endpoints):           │
│  ┌──────────────┐  ┌──────────────┐                      │
│  │ Read Replica │  │ Read Replica │  (async replication)  │
│  │ AZ-1a        │  │ AZ-1c        │                      │
│  └──────────────┘  └──────────────┘                      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Aurora Architecture (Why It's Faster)

```
┌──────────────────────────────────────────────────────────┐
│              AURORA STORAGE ARCHITECTURE                  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Traditional RDS:                                        │
│  App → DB Engine → Write to EBS → Replicate EBS          │
│                                                          │
│  Aurora:                                                 │
│  App → DB Engine → Write to shared storage layer          │
│                                                          │
│  ┌────────────────────────────────────────────┐           │
│  │         Shared Distributed Storage         │           │
│  │                                            │           │
│  │   AZ-1a      AZ-1b      AZ-1c             │           │
│  │  ┌──────┐  ┌──────┐  ┌──────┐             │           │
│  │  │Copy 1│  │Copy 3│  │Copy 5│             │           │
│  │  │Copy 2│  │Copy 4│  │Copy 6│             │           │
│  │  └──────┘  └──────┘  └──────┘             │           │
│  │                                            │           │
│  │  6 copies across 3 AZs                     │           │
│  │  Can lose 2 copies → still write           │           │
│  │  Can lose 3 copies → still read            │           │
│  │  Auto-repairs using other copies            │           │
│  └────────────────────────────────────────────┘           │
│                                                          │
│  Result: 5x faster writes, 3x faster reads vs RDS       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### DynamoDB Architecture

```
┌──────────────────────────────────────────────────────────┐
│               DYNAMODB DATA MODEL                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Table: Orders                                           │
│  ┌──────────────────────────────────────────┐            │
│  │ Partition Key │ Sort Key   │ Attributes   │            │
│  │ (user_id)     │ (order_id) │              │            │
│  ├───────────────┼────────────┼──────────────┤            │
│  │ user_123      │ ord_001    │ total: 500   │            │
│  │ user_123      │ ord_002    │ total: 1200  │            │
│  │ user_456      │ ord_003    │ total: 300   │            │
│  └──────────────────────────────────────────┘            │
│                                                          │
│  Partition Key: Determines which partition stores data   │
│  Sort Key: Orders items within a partition               │
│                                                          │
│  Query: Get all orders for user_123                      │
│  → Hits ONE partition → Very fast (single-digit ms)      │
│                                                          │
│  Scan: Get all orders with total > 1000                  │
│  → Reads ENTIRE table → Slow and expensive               │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | Database | Why |
|---|---|---|
| **Airbnb** | RDS (MySQL) | Relational data, transactions (bookings) |
| **Samsung** | Aurora | High-throughput IoT data, auto-scaling storage |
| **Lyft** | Aurora PostgreSQL | Complex queries + high availability |
| **Amazon** | DynamoDB | Shopping cart, session store (infinite scale) |
| **Disney+ Hotstar** | DynamoDB | Millions of concurrent users during IPL |

---

## 5. Practical Example

### RDS PostgreSQL Setup & Usage
```javascript
const { Pool } = require('pg');

// RDS connection (use IAM auth in production)
const pool = new Pool({
  host: 'myapp-db.cluster-xyz.ap-south-1.rds.amazonaws.com',
  port: 5432,
  database: 'myapp',
  user: 'admin',
  password: process.env.DB_PASSWORD,
  ssl: { rejectUnauthorized: true },
  max: 20,           // Connection pool size
  idleTimeoutMillis: 30000,
});

// Using read replicas for read-heavy workloads
const readPool = new Pool({
  host: 'myapp-db.cluster-ro-xyz.ap-south-1.rds.amazonaws.com', // Read-only endpoint
  port: 5432,
  database: 'myapp',
  user: 'readonly_user',
  password: process.env.DB_READONLY_PASSWORD,
  ssl: { rejectUnauthorized: true },
});

// Writes go to primary
app.post('/api/orders', async (req, res) => {
  const result = await pool.query(
    'INSERT INTO orders (user_id, total, status) VALUES ($1, $2, $3) RETURNING *',
    [req.user.id, req.body.total, 'pending']
  );
  res.json(result.rows[0]);
});

// Reads go to replica (slight lag OK for listing)
app.get('/api/orders', async (req, res) => {
  const result = await readPool.query(
    'SELECT * FROM orders WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20',
    [req.user.id]
  );
  res.json(result.rows);
});
```

### DynamoDB — Efficient Access Patterns
```javascript
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient({ region: 'ap-south-1' });

const TABLE = 'Orders';

// Create order
async function createOrder(userId, order) {
  await dynamodb.put({
    TableName: TABLE,
    Item: {
      PK: `USER#${userId}`,        // Partition key
      SK: `ORDER#${order.id}`,     // Sort key
      total: order.total,
      status: 'pending',
      items: order.items,
      createdAt: new Date().toISOString(),
      GSI1PK: `STATUS#pending`,    // Global Secondary Index for status queries
      GSI1SK: new Date().toISOString(),
    },
    ConditionExpression: 'attribute_not_exists(PK)', // Prevent duplicates
  }).promise();
}

// Get all orders for a user (efficient — single partition)
async function getUserOrders(userId) {
  const result = await dynamodb.query({
    TableName: TABLE,
    KeyConditionExpression: 'PK = :pk AND begins_with(SK, :sk)',
    ExpressionAttributeValues: {
      ':pk': `USER#${userId}`,
      ':sk': 'ORDER#',
    },
    ScanIndexForward: false, // Newest first
    Limit: 20,
  }).promise();
  
  return result.Items;
}

// Get all pending orders (uses GSI)
async function getPendingOrders() {
  const result = await dynamodb.query({
    TableName: TABLE,
    IndexName: 'GSI1',
    KeyConditionExpression: 'GSI1PK = :status',
    ExpressionAttributeValues: {
      ':status': 'STATUS#pending',
    },
  }).promise();
  
  return result.Items;
}

// Atomic update (conditional)
async function updateOrderStatus(userId, orderId, newStatus) {
  await dynamodb.update({
    TableName: TABLE,
    Key: {
      PK: `USER#${userId}`,
      SK: `ORDER#${orderId}`,
    },
    UpdateExpression: 'SET #status = :new, GSI1PK = :gsi, updatedAt = :now',
    ConditionExpression: '#status = :old',
    ExpressionAttributeNames: { '#status': 'status' },
    ExpressionAttributeValues: {
      ':new': newStatus,
      ':old': 'pending',
      ':gsi': `STATUS#${newStatus}`,
      ':now': new Date().toISOString(),
    },
  }).promise();
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Running PostgreSQL on EC2 manually | Use RDS or Aurora — managed backups, patching, failover |
| Using DynamoDB like a relational DB | Design for access patterns first, not for normalization |
| Not enabling Multi-AZ for production | Always enable Multi-AZ — it's your failover insurance |
| Using DynamoDB Scan for queries | Use Query with proper partition/sort keys and GSIs |
| Not setting up read replicas for read-heavy apps | Route reads to replicas, writes to primary |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│          RDS vs AURORA vs DYNAMODB                    │
├──────────────────────────────────────────────────────┤
│                                                      │
│  RDS: Managed SQL. PostgreSQL/MySQL.                 │
│       Best for: most web apps, standard SQL          │
│                                                      │
│  Aurora: RDS on steroids. 5x faster writes.          │
│       Best for: high-performance SQL, auto-scaling   │
│       Storage: 6 copies across 3 AZs automatically   │
│                                                      │
│  DynamoDB: Managed NoSQL. Infinite scale.            │
│       Best for: key-value, session, gaming, IoT      │
│       Single-digit ms latency at any scale           │
│                                                      │
│  Decision:                                           │
│  Need SQL/JOINs? → Aurora (or RDS for budget)        │
│  Need infinite scale + simple access? → DynamoDB     │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why is Aurora faster than RDS if they both run PostgreSQL?**
2. **Design the DynamoDB table for a social media app (users, posts, likes, comments).**
3. **When should you NOT use DynamoDB?**
4. **What happens during an RDS Multi-AZ failover? How long does it take?**
5. **Aurora Serverless v2 vs provisioned Aurora — when to use which?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Aurora's architecture separates compute from storage. Traditional RDS writes to local EBS volumes and replicates block-by-block. Aurora writes only redo logs to a shared distributed storage layer (not full data pages) — reducing write amplification by 6x. The storage layer handles replication (6 copies across 3 AZs) asynchronously. Additionally: (1) Aurora's storage auto-grows (no pre-provisioning), (2) Crash recovery is parallel (seconds vs minutes), (3) Read replicas share the same storage (no replication lag for reads). Result: 5x faster writes than MySQL RDS, 3x faster reads.

**2.** DynamoDB social media table (single-table design): PK: `USER#<userId>`, SK: `PROFILE` → user info. PK: `USER#<userId>`, SK: `POST#<timestamp>` → user's posts. PK: `POST#<postId>`, SK: `META` → post details. PK: `POST#<postId>`, SK: `LIKE#<userId>` → likes. PK: `POST#<postId>`, SK: `COMMENT#<timestamp>#<commentId>` → comments. GSI1: GSI1PK: `FEED`, GSI1SK: `<timestamp>` → global feed. This allows: get user profile (Query PK=USER#123, SK=PROFILE), get user's posts (Query PK=USER#123, SK begins_with POST#), get post likes (Query PK=POST#456, SK begins_with LIKE#), get post comments (Query PK=POST#456, SK begins_with COMMENT#).

**3.** Don't use DynamoDB when: (1) You need complex queries with JOINs — DynamoDB has no JOINs, (2) Ad-hoc queries (analytics, reporting) — you must design for access patterns upfront, (3) Transactions across many items (limit: 100 items per transaction), (4) Full-text search — use Elasticsearch instead, (5) Strong consistency across multiple tables — DynamoDB has eventual consistency by default (strong consistency costs 2x), (6) Small projects that don't need infinite scale — PostgreSQL is simpler and cheaper.

**4.** Multi-AZ failover process: (1) Primary instance fails (crash, AZ outage, or planned maintenance), (2) AWS detects failure via health checks, (3) DNS CNAME record is flipped from primary to standby, (4) Standby is promoted to new primary, (5) New standby is provisioned in another AZ. Duration: RDS — typically 1-2 minutes (DNS propagation). Aurora — <30 seconds (shared storage, no data sync needed). Impact: connections are dropped, apps must reconnect. Best practice: use connection pooling with retry logic, set DNS TTL low.

**5.** Aurora Serverless v2 vs Provisioned: Serverless v2: scales capacity automatically (0.5 ACU to 128 ACU), perfect for dev/test environments, unpredictable workloads, multi-tenant SaaS (each tenant DB can scale independently). Charges per ACU-hour. Provisioned: fixed instance sizes, cheaper at consistent high load, predictable performance. Use Serverless when: (1) Traffic is unpredictable/spiky, (2) Dev/test environments (scales to near-zero), (3) New apps where you don't know the traffic pattern, (4) Multi-tenant (each DB auto-scales). Use Provisioned when: (1) Consistent high traffic (cheaper), (2) Latency-sensitive (no scaling delay), (3) You know your resource needs.

</details>

---

*Next: [04-api-gateway-load-balancers.md](./04-api-gateway-load-balancers.md)*
