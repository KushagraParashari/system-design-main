# 📜 Event Sourcing

---

## 1. Simple Explanation

Event sourcing stores **every change as an immutable event** instead of storing just the current state. Instead of "Account balance = $500", you store "Deposited $1000", "Withdrew $300", "Deposited $100", "Withdrew $300" — and compute the balance by replaying events.

```
Traditional (state-based):
  UPDATE accounts SET balance = 500 WHERE id = 1;
  → You know the balance but NOT how you got there.

Event Sourcing:
  Event 1: AccountCreated { amount: 0 }
  Event 2: Deposited { amount: 1000 }
  Event 3: Withdrawn { amount: 300 }
  Event 4: Deposited { amount: 100 }
  Event 5: Withdrawn { amount: 300 }
  → Replay: 0 + 1000 - 300 + 100 - 300 = $500
  → You know the balance AND every step that led to it.
```

---

## 3. Technical Deep Dive

### How It Works

```
┌──────────────────────────────────────────────────────────┐
│  EVENT STORE (append-only log)                           │
├──────────────────────────────────────────────────────────┤
│  stream: order-123                                       │
│  ┌─────┬────────────────────┬────────────────────────┐   │
│  │ Seq │ Event Type         │ Data                   │   │
│  ├─────┼────────────────────┼────────────────────────┤   │
│  │  1  │ OrderCreated       │ {userId, items, total} │   │
│  │  2  │ PaymentReceived    │ {paymentId, amount}    │   │
│  │  3  │ ItemShipped        │ {trackingNo, carrier}  │   │
│  │  4  │ DeliveryConfirmed  │ {signedBy, date}       │   │
│  └─────┴────────────────────┴────────────────────────┘   │
│                                                          │
│  To get current state: replay events 1→4                 │
│  To get state at any point: replay up to that event      │
│  Events are IMMUTABLE — never modified or deleted         │
└──────────────────────────────────────────────────────────┘

PROJECTION (materialized view from events):
  Events → Project into read-optimized views
  
  OrderCreated → Insert into orders_summary table
  PaymentReceived → Update status = 'paid'
  ItemShipped → Update status = 'shipped', set tracking_no
  
  The projection is derived data — can be rebuilt from events anytime.
```

### When to Use (And When NOT To)

```
USE EVENT SOURCING FOR:
  ✅ Audit trails (financial transactions, compliance)
  ✅ Temporal queries ("What was the state on Jan 15?")
  ✅ Debugging ("How did we get into this state?")
  ✅ Event-driven architectures (events drive downstream systems)
  ✅ Undo/redo functionality
  ✅ Complex domain logic with many state transitions

DON'T USE FOR:
  ❌ Simple CRUD (user profiles, settings — overkill)
  ❌ When you don't need history
  ❌ Simple web apps without complex business logic
  ❌ When team lacks event sourcing experience (steep learning curve)

COMPLEXITY WARNING:
  Event sourcing adds significant complexity:
  ├── Event versioning (what if event schema changes?)
  ├── Snapshots (replaying 1M events is slow)
  ├── CQRS often needed alongside (separate read models)
  ├── Eventual consistency (projections lag behind events)
  └── Debugging requires event replay tooling
```

---

## 4. Where Used in Real Systems?

| Company | Usage |
|---|---|
| **Banking systems** | Every transaction is an event — required by regulators |
| **Git** | Commits are events — repo state = replay all commits |
| **Kafka** | Is essentially an event store — immutable ordered log |
| **LMAX Exchange** | High-frequency trading — event sourcing for auditing and replay |

---

## 5. Practical Example

```javascript
// Simplified event sourcing for an order

class OrderAggregate {
  constructor() {
    this.events = [];
    this.state = { status: null, total: 0, items: [] };
  }

  // Apply event to state
  apply(event) {
    switch (event.type) {
      case 'OrderCreated':
        this.state = { ...this.state, status: 'created', ...event.data };
        break;
      case 'PaymentReceived':
        this.state.status = 'paid';
        break;
      case 'OrderShipped':
        this.state.status = 'shipped';
        this.state.trackingNo = event.data.trackingNo;
        break;
    }
    this.events.push(event);
  }

  // Rebuild state from stored events
  static fromEvents(events) {
    const order = new OrderAggregate();
    events.forEach(e => order.apply(e));
    return order;
  }
}

// Usage
const events = await eventStore.getEvents('order-123');
const order = OrderAggregate.fromEvents(events);
console.log(order.state); // Current state, computed from all events
```

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Store every state change as an immutable event  │
│  Current state = replay all events               │
│  Great for: audit trails, debugging, compliance  │
│  Overkill for: simple CRUD, most web apps        │
│  Adds complexity: versioning, snapshots, CQRS    │
│  Pair with CQRS for read-optimized views         │
└──────────────────────────────────────────────────┘
```

---

*Next: [05-twelve-factor-app.md](./05-twelve-factor-app.md)*
