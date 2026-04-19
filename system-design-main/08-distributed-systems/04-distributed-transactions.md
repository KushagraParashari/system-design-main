# 🤝 Distributed Transactions

---

## 1. Simple Explanation

A distributed transaction spans **multiple services or databases** that must all succeed or all fail together. Since you can't use a single database transaction across different systems, you need patterns like 2PC, Saga, or the Outbox pattern.

```
Problem:
  Order Service: Create order
  Payment Service: Charge payment
  Inventory Service: Reserve stock
  
  All three must succeed or all must roll back.
  But they're separate databases — no shared transaction!
```

---

## 3. Technical Deep Dive

### Two-Phase Commit (2PC)

```
PHASE 1 — PREPARE:
  Coordinator: "Can you commit?"
  Participant A: "Yes, prepared" ✅
  Participant B: "Yes, prepared" ✅

PHASE 2 — COMMIT:
  Coordinator: "Commit!"
  Participant A: Commits ✅
  Participant B: Commits ✅

PROBLEMS:
  ├── Blocking: If coordinator crashes between phases, all wait
  ├── Slow: Multiple round trips, holding locks
  ├── Not fault-tolerant: Coordinator is SPOF
  └── Rarely used in microservices (too slow, too fragile)
```

### Saga Pattern (Preferred for Microservices)

```
A saga is a SEQUENCE of local transactions.
Each step has a COMPENSATING action if later steps fail.

  Step 1: Create order (compensate: cancel order)
  Step 2: Reserve inventory (compensate: release inventory)
  Step 3: Charge payment (compensate: refund payment)
  Step 4: Confirm order

  If Step 3 fails:
    Compensate Step 2: release inventory
    Compensate Step 1: cancel order

TWO STYLES:

  ORCHESTRATION: Central coordinator tells each service what to do
  ┌──────────────┐
  │  Orchestrator │
  │              │──→ Order Service: "create order"
  │              │←── "done"
  │              │──→ Inventory: "reserve stock"
  │              │←── "done"
  │              │──→ Payment: "charge"
  │              │←── "failed!"
  │              │──→ Inventory: "release stock" (compensate)
  │              │──→ Order: "cancel" (compensate)
  └──────────────┘

  CHOREOGRAPHY: Services react to events, no central coordinator
  Order Created → Inventory listens → reserves stock → emits event
  Stock Reserved → Payment listens → charges card → emits event
  Payment Failed → Inventory listens → releases stock
                 → Order listens → cancels
```

### Outbox Pattern

```
PROBLEM: How to update DB AND publish event atomically?

  // This can fail between the two operations:
  await db.query('INSERT INTO orders ...'); // ✅ committed
  await kafka.publish('order.created');     // ❌ Kafka down! Event lost!

OUTBOX PATTERN:
  1. Write to DB AND outbox table in SAME transaction
  2. Separate process reads outbox → publishes to Kafka
  3. Marks outbox entries as published

  BEGIN TRANSACTION;
    INSERT INTO orders (id, ...) VALUES (...);
    INSERT INTO outbox (event_type, payload) VALUES ('order.created', '...');
  COMMIT;

  // Background worker (or CDC tool like Debezium):
  SELECT * FROM outbox WHERE published = false;
  → Publish to Kafka → UPDATE outbox SET published = true;
  
  ✅ DB and event are always consistent
  ✅ At-least-once delivery (idempotent consumers handle duplicates)
```

---

## 4. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  2PC: strong but blocking, rarely used           │
│  Saga: sequence of local txns + compensations    │
│  Orchestration: central coordinator (easier)     │
│  Choreography: event-based reaction (decoupled)  │
│  Outbox: atomic DB write + event publishing      │
│  Key: at-least-once + idempotent consumers       │
└──────────────────────────────────────────────────┘
```

---

*Next: [05-consensus-protocols.md](./05-consensus-protocols.md)*
