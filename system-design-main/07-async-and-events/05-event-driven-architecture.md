# ⚡ Event-Driven Architecture

---

## 1. Simple Explanation (Beginner Level)

**Event-Driven Architecture (EDA)** is a design pattern where the flow of your system is determined by **events** — things that happen. Instead of one service calling another directly, services **emit events** when something happens, and other services **react** to those events.

```
Traditional (Request-Driven):
Order Service ──call──→ Payment Service ──call──→ Inventory Service ──call──→ Email Service
     (tightly coupled: Order Service MUST know about all other services)

Event-Driven:
Order Service ──emits "OrderPlaced"──→ Event Bus
                                          ├──→ Payment Service (reacts)
                                          ├──→ Inventory Service (reacts)
                                          └──→ Email Service (reacts)
     (loosely coupled: Order Service only knows about the event bus)
```

---

## 2. Real-World Analogy

**Fire alarm system:**
- Smoke detector doesn't call the fire department directly
- It **emits an event** (alarm rings)
- **Multiple systems react independently**:
  - Sprinklers activate
  - Fire department notified
  - Building exits unlock
  - Elevators move to ground floor
  - Announcement system plays evacuation message

The smoke detector doesn't know about sprinklers, doors, or elevators. It just raises an alarm. Each system independently reacts to the event.

---

## 3. Technical Working (Step-by-Step)

### Event Types

```
┌──────────────────────────────────────────────────────┐
│                 EVENT TYPES                           │
├──────────────────────────────────────────────────────┤
│                                                      │
│  1. Domain Events (Business facts)                   │
│     "OrderPlaced", "PaymentCompleted"                │
│     → Something that HAPPENED in your business       │
│                                                      │
│  2. Integration Events (Service-to-service)          │
│     Published to event bus for other services         │
│     → Cross-boundary communication                   │
│                                                      │
│  3. Event Notifications (Thin events)                │
│     { type: "OrderPlaced", orderId: "123" }          │
│     → Subscriber queries for full data if needed     │
│                                                      │
│  4. Event-Carried State Transfer (Fat events)        │
│     { type: "OrderPlaced", order: { ...full data } } │
│     → Subscriber has all data, no callback needed    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Event-Driven Flow

```
Timeline of an e-commerce order:

T0: User clicks "Place Order"
    │
T1: Order Service creates order
    │ emits: OrderPlaced { orderId, items, total, userId }
    │
    ├──→ T2: Payment Service processes payment
    │         emits: PaymentCompleted { orderId, transactionId }
    │              │
    │              ├──→ T3: Inventory Service reserves stock
    │              │         emits: StockReserved { orderId, items }
    │              │
    │              └──→ T3: Email Service sends confirmation
    │                        emits: EmailSent { orderId, userId }
    │
    └──→ T2: Analytics Service tracks order
              (no further events)

If Payment FAILS:
    Payment Service emits: PaymentFailed { orderId, reason }
         │
         ├──→ Order Service marks order as failed
         └──→ Email Service sends failure notification
```

### Event Sourcing (Advanced)

```
Traditional DB:                  Event Sourced:
┌──────────────────┐            ┌──────────────────────────┐
│ orders table     │            │ event_store              │
│                  │            │                          │
│ id: 123          │            │ 1. OrderCreated   $0     │
│ status: shipped  │            │ 2. ItemAdded     +$29    │
│ total: $78       │            │ 3. ItemAdded     +$49    │
│ items: [...]     │            │ 4. PaymentDone    $78    │
│                  │            │ 5. OrderShipped          │
└──────────────────┘            └──────────────────────────┘
                                
Only current state             FULL HISTORY of what happened
Can't see how we               Can rebuild state at any point
got here                        Can replay events, audit, debug
```

---

## 4. Where Used in Real Systems?

| System | Event-Driven Use |
|---|---|
| **Uber** | Ride request → Driver matching → ETA calculation → Price update (all event-driven) |
| **Netflix** | User click → Recommendation update → Watch history → Content delivery |
| **Amazon** | Order → Payment → Warehouse pick → Ship → Deliver → Feedback (event chain) |
| **Banking** | Transaction → Fraud check → Balance update → Notification (event stream) |
| **IoT** | Sensor reading → Threshold check → Alert → Action (reactive pipeline) |
| **Gaming** | Player action → Physics engine → State update → Broadcast to players |

---

## 5. Practical Example

### Event-Driven Order System with Node.js
```javascript
const EventEmitter = require('events');
const Redis = require('ioredis');

// ==========================================
// Event Bus (Production: use Kafka/RabbitMQ)
// ==========================================
class EventBus {
  constructor() {
    this.publisher = new Redis();
    this.subscriber = new Redis();
    this.handlers = new Map();
  }

  async publish(eventType, data) {
    const event = {
      id: crypto.randomUUID(),
      type: eventType,
      data,
      timestamp: Date.now(),
      source: process.env.SERVICE_NAME,
    };
    
    // Store event for replay (event store)
    await this.publisher.lpush(`events:${eventType}`, JSON.stringify(event));
    
    // Publish for real-time subscribers
    await this.publisher.publish('events', JSON.stringify(event));
    
    console.log(`[EVENT] Published: ${eventType}`, event.id);
    return event;
  }

  subscribe(eventType, handler) {
    if (!this.handlers.has(eventType)) {
      this.handlers.set(eventType, []);
    }
    this.handlers.get(eventType).push(handler);
  }

  async start() {
    await this.subscriber.subscribe('events');
    this.subscriber.on('message', async (channel, message) => {
      const event = JSON.parse(message);
      const handlers = this.handlers.get(event.type) || [];
      
      for (const handler of handlers) {
        try {
          await handler(event);
        } catch (err) {
          console.error(`[ERROR] Handler failed for ${event.type}:`, err);
          // Dead letter queue
          await this.publisher.lpush('dlq', JSON.stringify({
            event,
            error: err.message,
            failedAt: Date.now(),
          }));
        }
      }
    });
  }
}

// ==========================================
// Services reacting to events
// ==========================================
const bus = new EventBus();

// ORDER SERVICE
app.post('/api/orders', async (req, res) => {
  const order = await db.createOrder(req.body);
  
  // Just emit the event — don't call other services
  await bus.publish('OrderPlaced', {
    orderId: order.id,
    userId: req.user.id,
    items: order.items,
    total: order.total,
  });
  
  res.status(202).json({ orderId: order.id, status: 'processing' });
});

// PAYMENT SERVICE (reacts to OrderPlaced)
bus.subscribe('OrderPlaced', async (event) => {
  const { orderId, total, userId } = event.data;
  
  try {
    const txn = await stripe.charges.create({ amount: total * 100 });
    await bus.publish('PaymentCompleted', { orderId, transactionId: txn.id });
  } catch (err) {
    await bus.publish('PaymentFailed', { orderId, reason: err.message });
  }
});

// INVENTORY SERVICE (reacts to PaymentCompleted)
bus.subscribe('PaymentCompleted', async (event) => {
  const { orderId } = event.data;
  const order = await db.getOrder(orderId);
  
  for (const item of order.items) {
    await db.decrementStock(item.productId, item.quantity);
  }
  
  await bus.publish('StockReserved', { orderId, items: order.items });
});

// EMAIL SERVICE (reacts to multiple events)
bus.subscribe('PaymentCompleted', async (event) => {
  const { orderId } = event.data;
  await sendEmail('order-confirmation', { orderId });
});

bus.subscribe('PaymentFailed', async (event) => {
  const { orderId, reason } = event.data;
  await sendEmail('payment-failed', { orderId, reason });
});

// ANALYTICS SERVICE (reacts to everything)
bus.subscribe('OrderPlaced', async (event) => {
  analytics.track('order_placed', event.data);
});

bus.subscribe('PaymentCompleted', async (event) => {
  analytics.track('payment_success', event.data);
});

await bus.start();
```

### Event Store & Replay
```javascript
// Rebuild state from events (Event Sourcing)
async function rebuildOrderState(orderId) {
  const events = await redis.lrange(`events:order:${orderId}`, 0, -1);
  
  let state = { id: orderId, status: 'unknown', total: 0, items: [] };
  
  for (const raw of events.reverse()) {
    const event = JSON.parse(raw);
    
    switch (event.type) {
      case 'OrderPlaced':
        state.status = 'placed';
        state.items = event.data.items;
        state.total = event.data.total;
        break;
      case 'PaymentCompleted':
        state.status = 'paid';
        state.transactionId = event.data.transactionId;
        break;
      case 'StockReserved':
        state.status = 'confirmed';
        break;
      case 'OrderShipped':
        state.status = 'shipped';
        state.trackingId = event.data.trackingId;
        break;
    }
  }
  
  return state;
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Making events commands ("ProcessPayment") | Events are past-tense facts ("PaymentProcessed") |
| Putting business logic in the event bus | Business logic lives in services; bus only routes |
| No idempotency in handlers | Use event IDs to deduplicate — handlers may receive events multiple times |
| Circular event chains | A → B → C → A creates infinite loops. Design clear event flows |
| Fat events with sensitive data | Don't put passwords/tokens in events. Use references and let subscribers fetch |
| Not handling eventual consistency | UI must handle "processing" states. Data won't be immediately consistent |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│           EVENT-DRIVEN ARCHITECTURE                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Services EMIT events (past-tense facts)                │
│  Other services REACT independently                     │
│                                                         │
│  Benefits:                                              │
│  ├── Loose coupling (services don't call each other)    │
│  ├── Easy to add new subscribers                        │
│  ├── Better fault isolation                             │
│  └── Natural audit trail                                │
│                                                         │
│  Challenges:                                            │
│  ├── Eventual consistency (not immediate)               │
│  ├── Event ordering can be tricky                       │
│  ├── Debugging distributed events is harder             │
│  └── Need correlation IDs for tracing                   │
│                                                         │
│  Event Sourcing:                                        │
│  Store ALL events → rebuild state by replaying          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Explain the difference between "event notification" (thin event) and "event-carried state transfer" (fat event). When would you use each?**
2. **Why should events be named in past tense (OrderPlaced) instead of imperative (PlaceOrder)?**
3. **How do you handle a scenario where the Payment service is down for 10 minutes in an event-driven system?**
4. **What is Event Sourcing? How does it differ from traditional CRUD? Give one benefit and one challenge.**
5. **Design a correlation/tracing system for debugging event flows across 5 microservices.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Thin event: `{ type: "OrderPlaced", orderId: "123" }` — subscriber must call back to Order Service for full data. Less data on bus, but adds coupling. Fat event: `{ type: "OrderPlaced", order: { id, items, total, address } }` — subscriber has everything needed. More data on bus, but subscribers are fully independent. Use thin when data is large/sensitive. Use fat when subscribers need quick, independent processing.

**2.** Events represent something that **already happened** — they're immutable facts. "OrderPlaced" is a fact you can't argue with. "PlaceOrder" is a command (request to do something) which might fail. This distinction is fundamental: commands can be rejected, events are history.

**3.** Events are stored in a durable broker (Kafka/RabbitMQ). When Payment service comes back online, it reads all unprocessed events from where it left off (consumer offset in Kafka). No events are lost. This is a key advantage over synchronous HTTP calls which would fail immediately.

**4.** Event Sourcing stores every state change as an immutable event instead of overwriting current state. Traditional CRUD: `UPDATE orders SET status='shipped'`. Event Sourcing: append `OrderShipped` event. Benefit: Complete audit trail, can rebuild state at any point in time, debug exactly what happened. Challenge: Reading current state requires replaying all events (solved with snapshots/projections), eventual consistency, storage grows over time.

**5.** Correlation tracing:
```
- Generate correlationId at the entry point (e.g., API gateway)
- Pass correlationId in EVERY event: { correlationId: "abc-123", type: "OrderPlaced", ... }
- Every service logs with correlationId
- Use distributed tracing (Jaeger/Zipkin) to visualize the flow
- Store correlationId → [event1, event2, event3...] mapping for debugging
- Dashboard: input correlationId → see full event chain with timestamps
```

</details>

---

*Next: [06-fan-out-architecture.md](./06-fan-out-architecture.md)*
