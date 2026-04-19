# 🧅 Application vs Data Layer Separation

---

## 1. Simple Explanation

Separating the application layer (business logic) from the data layer (storage) is a fundamental design principle. The goal: **your business logic shouldn't know or care which database you're using**. This separation makes your code testable, portable, and maintainable.

```
BAD:  Controller → SQL queries mixed with business logic
      (Can't test, can't switch databases, can't reason about logic)

GOOD: Controller → Service (business logic) → Repository (data access)
      (Test service with mock repo, swap Postgres for DynamoDB without touching logic)
```

---

## 3. Technical Deep Dive

### Layered Architecture

```
┌────────────────────────────────────────────────┐
│  PRESENTATION LAYER (Routes/Controllers)       │
│  Handles HTTP requests, validation, response   │
│  formatting. No business logic here.           │
├────────────────────────────────────────────────┤
│  SERVICE LAYER (Business Logic)                │
│  Core domain logic, rules, workflows.          │
│  Doesn't know about HTTP or databases.         │
├────────────────────────────────────────────────┤
│  REPOSITORY LAYER (Data Access)                │
│  Translates between domain objects and storage. │
│  Hides SQL/NoSQL details from service layer.   │
├────────────────────────────────────────────────┤
│  DATABASE (PostgreSQL, MongoDB, Redis, etc.)   │
└────────────────────────────────────────────────┘

Data flows DOWN. Each layer only talks to the one below it.
Controller never calls the database directly.
```

### Repository Pattern

```javascript
// Repository: abstracts data access behind a clean interface

// Interface (what the service layer sees)
class UserRepository {
  async findById(id) { /* */ }
  async findByEmail(email) { /* */ }
  async create(userData) { /* */ }
  async update(id, changes) { /* */ }
}

// PostgreSQL implementation
class PgUserRepository extends UserRepository {
  async findById(id) {
    const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
    return rows[0] ? this.toDomain(rows[0]) : null;
  }
  toDomain(row) { return { id: row.id, name: row.name, email: row.email }; }
}

// MongoDB implementation (same interface, different storage)
class MongoUserRepository extends UserRepository {
  async findById(id) {
    const doc = await collection.findOne({ _id: id });
    return doc ? this.toDomain(doc) : null;
  }
}

// Service layer: doesn't care which implementation is used
class UserService {
  constructor(userRepo) { this.userRepo = userRepo; }
  
  async getUser(id) {
    const user = await this.userRepo.findById(id);
    if (!user) throw new NotFoundError('User not found');
    return user;
  }
}
```

### CQRS (Command Query Responsibility Segregation)

```
CQRS: Use DIFFERENT MODELS for reads vs writes.

Traditional:
  Same model handles both reads and writes.
  Trade-offs: reads want denormalized, writes want normalized.

CQRS:
  ┌──────────────┐     ┌──────────────────┐
  │ WRITE MODEL  │     │ READ MODEL       │
  │ (Commands)   │     │ (Queries)        │
  │              │     │                  │
  │ Normalized   │────→│ Denormalized     │
  │ PostgreSQL   │event│ Elasticsearch /  │
  │ ACID, valid  │     │ Redis / Read DB  │
  └──────────────┘     └──────────────────┘

  Write side: CreateOrder, UpdateUser (commands that change state)
  Read side:  GetOrderHistory, SearchProducts (queries that read state)

  Sync: Write model publishes events → Read model updates its view

  WHY: 
  ├── Read and write have different performance needs  
  ├── Reads can be massively cached/denormalized
  ├── Write validation stays simple in normalized model
  └── Scale reads and writes independently
```

---

## 4. Practical Example

```javascript
// Clean layered architecture example

// 1. REPOSITORY LAYER (data access)
class OrderRepository {
  async create(order) {
    const { rows } = await pool.query(
      'INSERT INTO orders (user_id, total, status) VALUES ($1,$2,$3) RETURNING *',
      [order.userId, order.total, 'pending']
    );
    return rows[0];
  }
  async findByUser(userId, limit = 20) {
    const { rows } = await pool.query(
      'SELECT * FROM orders WHERE user_id = $1 ORDER BY created_at DESC LIMIT $2',
      [userId, limit]
    );
    return rows;
  }
}

// 2. SERVICE LAYER (business logic)
class OrderService {
  constructor(orderRepo, inventoryService, paymentService) {
    this.orderRepo = orderRepo;
    this.inventory = inventoryService;
    this.payment = paymentService;
  }
  
  async placeOrder(userId, items) {
    // Business rule: check inventory
    for (const item of items) {
      const available = await this.inventory.checkStock(item.productId);
      if (available < item.quantity) throw new Error(`${item.name}: insufficient stock`);
    }
    
    // Business rule: calculate total
    const total = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
    
    // Create order (repository handles SQL)
    const order = await this.orderRepo.create({ userId, total, items });
    
    // Business rule: charge payment
    await this.payment.charge(userId, total, order.id);
    
    return order;
  }
}

// 3. CONTROLLER LAYER (HTTP handling)
app.post('/api/orders', async (req, res) => {
  try {
    const order = await orderService.placeOrder(req.user.id, req.body.items);
    res.status(201).json({ data: order });
  } catch (err) {
    if (err instanceof ValidationError) return res.status(400).json({ error: err.message });
    throw err;
  }
});
```

---

## 5. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| SQL queries in route handlers | Use repository pattern — isolate data access |
| Business logic in controllers | Controllers only do: validate input, call service, format response |
| Fat models (logic + data + HTTP) | Separate into layers: controller → service → repository |
| Service layer depends on Express/req/res | Service takes plain objects, returns plain objects |

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Controller: HTTP concerns (request/response)    │
│  Service: Business logic (rules, workflows)      │
│  Repository: Data access (SQL, NoSQL queries)    │
│                                                  │
│  Each layer depends only on the one below it.    │
│  Service doesn't know about HTTP or databases.   │
│  CQRS: separate read/write models for scale.     │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why shouldn't business logic live in the database layer (stored procedures for everything)?**
2. **A startup uses CQRS from day one. Is this a good idea? Why or why not?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Stored procedures: hard to test (need running DB), hard to version control, hard to debug, tightly couples to one DB vendor, can't use in-memory or mock databases for testing, and business rules become invisible (scattered across SQL files instead of readable code). Use stored procs for data-intensive operations (bulk updates, complex queries), keep business rules in the service layer.

**2.** Almost certainly premature. CQRS adds significant complexity: two data models, sync mechanism, eventual consistency. A startup needs to iterate fast — maintaining two models for every feature doubles the work. Start with a simple repository pattern. Add CQRS later when you have clear evidence that read and write performance needs diverge significantly.

</details>

---

*Next: [04-event-sourcing.md](./04-event-sourcing.md)*
