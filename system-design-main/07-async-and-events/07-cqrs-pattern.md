# 🔀 CQRS — Command Query Responsibility Segregation

---

## 1. Simple Explanation (Beginner Level)

**CQRS** means separating your system into two sides:
- **Command side** — handles writes (create, update, delete)
- **Query side** — handles reads (fetch, search, list)

```
Traditional (single model):
┌──────────────┐
│   Database   │ ←── Read & Write use SAME model
│   (one)      │ ←── Same tables, same queries
└──────────────┘

CQRS (separated):
┌──────────────┐        ┌──────────────┐
│ Write Model  │        │ Read Model   │
│ (normalized, │        │ (denormalized│
│  consistent) │        │  fast reads) │
└──────────────┘        └──────────────┘
     Commands                Queries
  (POST, PUT, DELETE)     (GET, search)
```

---

## 2. Real-World Analogy

**Library system:**

| Without CQRS | With CQRS |
|---|---|
| One big ledger book for everything | Two separate systems |
| Librarian writes entries AND answers questions from same book | **Write system**: Catalog cards (structured, normalized, source of truth) |
| Gets slow — writing blocks reading | **Read system**: Computer search (fast, optimized for finding books) |
| Can't optimize for both | Each optimized for its job |

The card catalog (write model) is structured by ISBN, author, subject — great for maintaining records. The search computer (read model) is indexed by keyword, popularity, availability — great for finding books fast.

---

## 3. Technical Working (Step-by-Step)

### Why CQRS?

```
Problem: Read and Write have DIFFERENT needs

WRITES need:                       READS need:
├── Normalized data                ├── Denormalized (pre-joined) data
├── ACID transactions              ├── Fast response time
├── Validation & business rules    ├── Multiple view formats
├── Strong consistency             ├── Full-text search
└── Relational DB (PostgreSQL)     └── Cache/Search engine (Redis/Elastic)

Forcing BOTH through one model = compromise on everything
```

### CQRS Architecture

```
┌────────────┐     ┌──────────────────┐     ┌─────────────┐
│  Client    │     │  API Gateway     │     │             │
│  (React)   │────→│                  │     │             │
└────────────┘     │  POST /orders    │────→│  Command    │
                   │  PUT /orders/:id │     │  Service    │
                   │                  │     │  (Write DB) │
                   │  GET /orders     │────→│             │
                   │  GET /orders/:id │     │  Query      │
                   └──────────────────┘     │  Service    │
                                            │  (Read DB)  │
                                            └─────────────┘

                   Sync between Write DB → Read DB via Events

┌──────────┐   event    ┌──────────────┐   projection   ┌──────────┐
│ Write DB │──────────→ │ Event Bus    │──────────────→ │ Read DB  │
│ (Postgres)│           │ (Kafka)      │               │ (Redis/  │
│ normalized│           └──────────────┘               │  Elastic)│
└──────────┘                                           │ denormal.│
                                                       └──────────┘
```

### With Event Sourcing (Common Combination)

```
Command: "Place Order"
    │
    ▼
┌──────────────────────────────────────────┐
│ Command Handler                           │
│ 1. Validate business rules               │
│ 2. Create domain event: OrderPlaced      │
│ 3. Store event in Event Store            │
└──────────────────────────────────────────┘
    │
    ▼ (event published)
┌──────────────────────────────────────────┐
│ Projection / Read Model Updater          │
│ 1. Listen for OrderPlaced event          │
│ 2. Update denormalized read model        │
│    - orders_list_view (for listing)      │
│    - order_details_view (for details)    │
│    - user_orders_view (per-user)         │
│    - analytics_view (for dashboard)      │
└──────────────────────────────────────────┘

Each "projection" is a different READ-optimized view
of the SAME data!
```

---

## 4. Where Used in Real Systems?

| System | CQRS Use |
|---|---|
| **Amazon** | Order write → normalized DB. Order tracking → denormalized read views |
| **Banking** | Transactions (write) in ledger. Balance/statement (read) in materialized views |
| **Netflix** | Content catalog management (write) vs content search/recommendations (read) |
| **E-commerce** | Product updates (write to PG). Product search (read from Elasticsearch) |
| **Social Media** | Post creation (write). News feed (read from pre-computed cache) |

---

## 5. Practical Example

### CQRS E-Commerce System
```javascript
// ==========================================
// COMMAND SIDE (Write)
// ==========================================
const { Pool } = require('pg');
const writeDb = new Pool({ connectionString: 'postgresql://...' });
const Redis = require('ioredis');
const readCache = new Redis();
const eventBus = new Redis();

// Command: Create Order
async function createOrder(command) {
  const { userId, items, shippingAddress } = command;
  
  // 1. Validate business rules
  for (const item of items) {
    const stock = await writeDb.query(
      'SELECT quantity FROM inventory WHERE product_id = $1', [item.productId]
    );
    if (stock.rows[0].quantity < item.quantity) {
      throw new Error(`Insufficient stock for product ${item.productId}`);
    }
  }
  
  // 2. Write to normalized DB (transaction)
  const client = await writeDb.connect();
  try {
    await client.query('BEGIN');
    
    const order = await client.query(
      'INSERT INTO orders (user_id, status, shipping_address) VALUES ($1, $2, $3) RETURNING id',
      [userId, 'placed', shippingAddress]
    );
    
    for (const item of items) {
      await client.query(
        'INSERT INTO order_items (order_id, product_id, quantity, price) VALUES ($1, $2, $3, $4)',
        [order.rows[0].id, item.productId, item.quantity, item.price]
      );
      await client.query(
        'UPDATE inventory SET quantity = quantity - $1 WHERE product_id = $2',
        [item.quantity, item.productId]
      );
    }
    
    await client.query('COMMIT');
    
    // 3. Publish event (async — read model will update)
    const event = {
      type: 'OrderPlaced',
      orderId: order.rows[0].id,
      userId,
      items,
      total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
      timestamp: Date.now(),
    };
    await eventBus.publish('domain-events', JSON.stringify(event));
    
    return { orderId: order.rows[0].id };
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}

// ==========================================
// READ MODEL UPDATER (Projection)
// ==========================================
const subscriber = new Redis();
await subscriber.subscribe('domain-events');

subscriber.on('message', async (channel, message) => {
  const event = JSON.parse(message);
  
  switch (event.type) {
    case 'OrderPlaced':
      await updateReadModels(event);
      break;
    case 'OrderShipped':
      await updateOrderStatus(event);
      break;
  }
});

async function updateReadModels(event) {
  // Denormalized read model — everything the UI needs in ONE object
  const readModel = {
    orderId: event.orderId,
    userId: event.userId,
    items: event.items.map(i => ({
      name: i.productName,
      quantity: i.quantity,
      price: i.price,
      subtotal: i.price * i.quantity,
    })),
    total: event.total,
    status: 'placed',
    createdAt: event.timestamp,
  };
  
  // Store in Redis for fast reads
  await readCache.hset(`order:${event.orderId}`, readModel);
  
  // Add to user's order list
  await readCache.zadd(`user-orders:${event.userId}`, event.timestamp, event.orderId);
  
  // Update analytics
  await readCache.hincrby('stats:daily', 'orderCount', 1);
  await readCache.hincrbyfloat('stats:daily', 'revenue', event.total);
}

// ==========================================
// QUERY SIDE (Read) — Super fast!
// ==========================================
async function getOrder(orderId) {
  // Direct cache hit — no joins, no computation
  return readCache.hgetall(`order:${orderId}`);
}

async function getUserOrders(userId, page = 0) {
  const start = page * 20;
  const orderIds = await readCache.zrevrange(`user-orders:${userId}`, start, start + 19);
  
  const orders = [];
  for (const id of orderIds) {
    orders.push(await readCache.hgetall(`order:${id}`));
  }
  return orders;
}

async function getDashboardStats() {
  return readCache.hgetall('stats:daily');
}

// ==========================================
// API Routes — Clean separation
// ==========================================
// Commands (writes)
app.post('/api/orders', async (req, res) => {
  const result = await createOrder(req.body);
  res.status(202).json(result); // 202 = accepted (async processing)
});

// Queries (reads)
app.get('/api/orders/:id', async (req, res) => {
  const order = await getOrder(req.params.id);
  res.json(order);
});

app.get('/api/users/:id/orders', async (req, res) => {
  const orders = await getUserOrders(req.params.id);
  res.json(orders);
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using CQRS for simple CRUD apps | CQRS adds complexity — only use when read/write patterns differ significantly |
| Expecting immediate consistency | CQRS is eventually consistent — UI must handle "processing" states |
| Sharing the same database for read/write | Separate databases is the whole point — optimize each independently |
| Not handling projection failures | If read model update fails, data becomes stale. Use retry + DLQ |
| Rebuilding read models is impossible | Keep ALL events — you should be able to rebuild any read model from scratch |

### When to Use CQRS vs When NOT To

```
✅ USE CQRS when:
├── Read/write ratio is heavily skewed (100:1 reads)
├── Read and write models have different shapes
├── You need multiple read representations (list, detail, search)
├── Reads need to be ultra-fast (cache/search engine)
└── You need audit trail / event sourcing

❌ DON'T use CQRS when:
├── Simple CRUD application
├── Read and write models are the same
├── Team is small and can't handle complexity
├── Strong consistency is required everywhere
└── You're building an MVP / prototype
```

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│                    CQRS                                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Separate READ and WRITE into different models          │
│                                                         │
│  Write Model: Normalized, consistent, business rules    │
│  Read Model:  Denormalized, fast, multiple views        │
│                                                         │
│  Sync via events:                                       │
│  Write DB ──event──→ Projection ──→ Read DB             │
│                                                         │
│  Often combined with Event Sourcing:                    │
│  Store events (not state) → project into read views     │
│                                                         │
│  Trade-off: Eventual consistency for performance        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Explain the core problem CQRS solves. Why can't a single model serve both reads and writes efficiently?**
2. **What is "eventual consistency" in CQRS? How do you handle it in the UI?**
3. **How would you rebuild a read model from scratch if it gets corrupted?**
4. **When should you NOT use CQRS? Give 3 concrete reasons.**
5. **Design a CQRS system for a product search feature: writes go to PostgreSQL, reads go to Elasticsearch.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Writes need normalized data (3NF) with strong consistency, validations, and ACID transactions. Reads need denormalized data (pre-joined) for speed, often with different shapes (list view vs detail view vs search). A single model forces compromises: either slow reads (normalized) or complex writes (denormalized). CQRS lets you optimize each independently.

**2.** When a command succeeds, the read model might not be updated yet (takes milliseconds to seconds). In the UI: (1) Use optimistic updates — show the change immediately in the UI, (2) Return 202 Accepted instead of 200, (3) Use polling or WebSocket to get the final state, (4) Show "processing" indicator until confirmed.

**3.** Event Sourcing makes this possible: (1) Delete the corrupted read model, (2) Replay ALL events from the Event Store from the beginning, (3) Each event updates the read model projection, (4) After replay completes, read model is fully rebuilt. This is why keeping all events is critical.

**4.** Don't use CQRS when: (1) Simple CRUD app — the overhead of maintaining two models, event sync, and eventual consistency isn't worth it for a basic todo app; (2) Small team — CQRS requires understanding distributed systems, event-driven patterns, and debugging async flows; (3) Strong consistency required — if users MUST see their write immediately (e.g., bank balance after transfer), CQRS's eventual consistency can cause confusion.

**5.** Product search CQRS:
```
Write (Admin updates product):
POST /admin/products → PostgreSQL (normalized: products, categories, tags tables)
  → Emit ProductUpdated event

Projection:
Listen for ProductUpdated → Transform into search document:
{ name, description, category, price, tags, rating, imageUrl }
→ Index into Elasticsearch

Read (User searches):
GET /products?q=laptop&category=electronics
→ Query Elasticsearch directly
→ Fast, full-text search, faceted filtering
→ No PostgreSQL involved at read time
```

</details>

---

*Phase 3 Complete! Next: [Phase 4: Production Infrastructure](../04-production-infrastructure/01-cloud-infrastructure.md)*
