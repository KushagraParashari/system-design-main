# 🔧 Microservices Architecture

---

## 1. Simple Explanation

Microservices decompose an application into **small, independently deployable services**, each owning a specific business capability. Each service has its own codebase, database, and deployment pipeline. The key insight: **microservices are an organizational scaling pattern**, not primarily a technical one.

```
Microservices exist to solve ORGANIZATIONAL problems:
├── Multiple teams need to deploy independently
├── Different components need different scaling
├── Different components need different tech stacks
└── One team's bad deploy shouldn't take down everything

If you don't have these problems, you don't need microservices.
```

---

## 2. Real-World Analogy

| Monolith | Microservices |
|---|---|
| One restaurant kitchen | Food court with specialized stands |
| One chef cooks everything | Each stand has specialist chefs |
| Change the menu = one kitchen | Change sushi menu = only sushi stand |
| If oven breaks, whole kitchen affected | If pizza oven breaks, sushi still serves |
| Easy coordination | Need a food court manager (service mesh) |

---

## 3. Technical Deep Dive

### Core Principles

```
1. SINGLE RESPONSIBILITY: Each service does one thing well
   ├── User Service → user CRUD, auth
   ├── Order Service → order lifecycle  
   └── Payment Service → payment processing

2. DATA OWNERSHIP: Each service owns its data
   ├── User Service → users database
   ├── Order Service → orders database
   └── NO shared databases! No reaching into another service's DB.

3. INDEPENDENT DEPLOYMENT: Deploy one service without deploying others

4. SMART ENDPOINTS, DUMB PIPES:  
   ├── Business logic lives IN services (smart endpoints)
   └── Communication is simple HTTP/gRPC/events (dumb pipes)

5. DESIGN FOR FAILURE: Every service call CAN fail
   ├── Timeouts, retries, circuit breakers
   └── Graceful degradation (show cached data if service is down)
```

### Service Boundaries (Domain-Driven Design)

```
HOW TO DRAW BOUNDARIES:

  Bounded Contexts from DDD (Domain-Driven Design):
  
  Each service = one bounded context = one business capability
  
  E-Commerce Example:
  ┌──────────────────────────────────────────────┐
  │  Identity Context    │  Catalog Context      │
  │  ├── User            │  ├── Product          │
  │  ├── Authentication  │  ├── Category         │
  │  └── Profile         │  └── Inventory        │
  ├──────────────────────┼───────────────────────┤
  │  Order Context       │  Payment Context      │
  │  ├── Order           │  ├── Payment          │
  │  ├── Cart            │  ├── Refund           │
  │  └── OrderItem       │  └── Invoice          │
  ├──────────────────────┼───────────────────────┤
  │  Shipping Context    │  Notification Context │
  │  ├── Shipment        │  ├── Email            │
  │  ├── Tracking        │  ├── SMS              │
  │  └── Address         │  └── Push             │
  └──────────────────────┴───────────────────────┘

WRONG way to split: By technical layer
  ❌ "API Service" + "Database Service" + "Auth Service"
  
RIGHT way to split: By business capability
  ✅ "Order Service" + "Payment Service" + "User Service"
```

### The Hard Parts

```
┌──────────────────────────────────────────────────────────┐
│  MICROSERVICES COMPLEXITIES YOU MUST HANDLE              │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. DISTRIBUTED TRANSACTIONS                             │
│     No more single-DB transactions across services.     │
│     Use saga pattern (orchestration or choreography).   │
│                                                          │
│  2. DATA CONSISTENCY                                     │
│     Eventual consistency between services.               │
│     User might see briefly inconsistent data.            │
│                                                          │
│  3. SERVICE DISCOVERY                                    │
│     How does Order Service find Payment Service?         │
│     → DNS, Consul, Kubernetes Services                   │
│                                                          │
│  4. OBSERVABILITY                                        │
│     A request spans 5 services. Where is it slow?       │
│     → Distributed tracing (OpenTelemetry, Jaeger)        │
│                                                          │
│  5. DEPLOYMENT COMPLEXITY                                │
│     20 services × 5 environments = 100 deployments       │
│     → CI/CD pipelines, container orchestration           │
│                                                          │
│  6. TESTING                                              │
│     Can't test everything locally.                       │
│     → Contract testing (Pact), integration test envs     │
│                                                          │
│  7. NETWORK LATENCY                                      │
│     Function call: <1μs. Network call: 1-100ms.          │
│     → Batch calls, async where possible                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Communication Between Services

```
SYNCHRONOUS (request-response):
  REST:  Simple, universal
  gRPC:  Fast, typed, streaming

ASYNCHRONOUS (event-driven):
  Events: Service publishes "OrderCreated" → Payment subscribes
  Queues: Order puts payment task on queue → Payment processes

WHICH TO USE:
  ├── Need immediate response? → Sync (REST/gRPC)
  ├── Can process later? → Async (events/queues)
  ├── Multiple consumers? → Events (pub/sub)
  └── Critical ordering? → Queue with ordering guarantees
```

---

## 4. Where Used in Real Systems?

| Company | Approach |
|---|---|
| **Netflix** | ~1000 microservices, pioneered the pattern |
| **Amazon** | Two-pizza teams, each owns a service |
| **Uber** | ~4000+ microservices (often cited as over-splitting) |
| **Spotify** | Squad model — each squad owns services for a feature |

---

## 5. Practical Example

```javascript
// Order Service — owns order data, communicates with others

// Internal database (Order Service OWNS this)
const orderDB = require('./order-db');

// gRPC client to Payment Service
const paymentClient = require('./clients/payment-grpc');

// Event publisher (async communication)
const eventBus = require('./events/publisher');

async function createOrder(userId, items) {
  // 1. Create order in OUR database
  const order = await orderDB.create({ userId, items, status: 'pending' });
  
  // 2. Call Payment Service (sync — need immediate validation)
  try {
    const payment = await paymentClient.charge({
      orderId: order.id,
      amount: order.total,
      userId,
    });
    
    await orderDB.updateStatus(order.id, 'paid');
  } catch (err) {
    await orderDB.updateStatus(order.id, 'payment_failed');
    throw err;
  }
  
  // 3. Publish event (async — notification and shipping don't need to be immediate)
  await eventBus.publish('order.created', {
    orderId: order.id,
    userId,
    items,
    total: order.total,
  });
  // Notification Service and Shipping Service subscribe and handle independently
  
  return order;
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Shared database between services | Each service owns its database. Communicate via APIs/events |
| Splitting too early (5-person startup) | Start monolith. Extract when organizational pain demands it |
| Too fine-grained (one function = one service) | Service = business capability (orders, payments), not CRUD endpoint |
| Synchronous chains (A→B→C→D) | Use async events where possible to decouple |
| No distributed tracing | Every request needs a trace ID propagated across services |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Microservices: organizational scaling pattern   │
│  Split by business capability (DDD bounded ctx)  │
│  Each service: own DB, own deploy, own team      │
│  Hard parts: transactions, consistency, tracing  │
│  Don't split until: team size and deploy pain    │
│  demand it                                       │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **"We should use microservices because they're more scalable." True or false? Explain.**
2. **Order Service needs user data. Should it query User Service's database directly? Why not?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Partially true, mostly false. Microservices enable independent scaling (scale payment service differently than notification service), BUT a well-structured monolith can scale horizontally too (multiple instances behind a load balancer). The real reason for microservices is organizational: independent team deployment, fault isolation, and tech stack flexibility. Scaling is achievable either way.

**2.** Absolutely not. Direct DB access couples services — Order Service must know User Service's schema, migrations break both services, and there's no authorization layer. Instead: Call User Service's API (`GET /users/123`), or subscribe to user events (`UserUpdated`) and maintain a local copy of needed user data. This is the core principle of data ownership in microservices.

</details>

---

*Next: [03-application-vs-data-layer.md](./03-application-vs-data-layer.md)*
