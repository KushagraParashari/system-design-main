# 📡 Service Communication Patterns

---

## 1. Simple Explanation

In a distributed system, services must communicate. The two fundamental choices are **synchronous** (request-response, caller waits) and **asynchronous** (fire-and-forget or event-driven, caller doesn't wait). Every communication decision impacts latency, coupling, reliability, and complexity.

```
Synchronous:  "Hey, give me the user profile" → waits → gets response
Asynchronous: "Process this order" → moves on → result delivered later

Neither is universally better. The right choice depends on
whether the caller NEEDS the result RIGHT NOW.
```

---

## 2. Real-World Analogy

| Pattern | Analogy |
|---|---|
| Sync REST call | Phone call — you wait on the line for an answer |
| Async message queue | Dropping a letter in a mailbox — you don't wait at the post office |
| gRPC streaming | Walkie-talkie — continuous back-and-forth |
| Pub/Sub | Radio broadcast — many listeners, sender doesn't know who's listening |
| Service mesh | Dedicated courier service that handles delivery details for you |

---

## 3. Technical Deep Dive

### Communication Spectrum

```
┌──────────────────────────────────────────────────────────────┐
│          SERVICE COMMUNICATION PATTERNS                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  SYNCHRONOUS (caller waits for response)                     │
│  ├── REST (HTTP/JSON) — Universal, widely understood         │
│  ├── gRPC (HTTP/2 + Protobuf) — Fast, typed, streaming      │
│  └── GraphQL — Flexible queries, client-driven               │
│                                                              │
│  ASYNCHRONOUS (caller doesn't wait)                          │
│  ├── Message Queue (RabbitMQ, SQS) — Point-to-point          │
│  ├── Event Streaming (Kafka) — Ordered log, replay           │
│  ├── Pub/Sub (SNS, Redis Pub/Sub) — Broadcast to many        │
│  └── Webhooks — HTTP callbacks on events                     │
│                                                              │
│  HYBRID                                                      │
│  ├── Request → Queue → Worker → Callback/Webhook             │
│  ├── CQRS: Sync reads, Async writes                          │
│  └── Saga: Async coordination of distributed transactions    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### When to Use What

```
USE SYNCHRONOUS (REST/gRPC) WHEN:
├── Client needs immediate response (user-facing APIs)
├── Simple CRUD operations
├── Data validation before proceeding
├── Low latency requirement
└── Example: "Get user profile", "Validate payment method"

USE ASYNCHRONOUS (Queues/Events) WHEN:
├── Operation takes long (video processing, email sending)
├── Caller doesn't need result immediately
├── You want services decoupled (can fail independently)
├── Spiky workloads need smoothing
├── Multiple consumers need the same event
└── Example: "Send welcome email", "Process uploaded video"

DECISION MATRIX:
┌──────────────────────┬──────────┬──────────┐
│ Factor               │ Sync     │ Async    │
├──────────────────────┼──────────┼──────────┤
│ Need immediate result│ ✅ Yes   │ ❌ No    │
│ Decoupling           │ ❌ Tight │ ✅ Loose │
│ Error handling       │ ✅ Easy  │ ⚠️ Complex│
│ Load smoothing       │ ❌ No    │ ✅ Yes   │
│ Debugging            │ ✅ Easy  │ ⚠️ Harder│
│ Throughput           │ ⚠️ Limited│ ✅ High  │
└──────────────────────┴──────────┴──────────┘
```

### REST vs gRPC vs GraphQL

```
REST (HTTP + JSON):
  POST /api/v1/orders
  {"userId": "123", "items": [...]}
  
  ✅ Universal, browser-compatible, human-readable
  ✅ Great tooling (Postman, curl, swagger)
  ❌ Over-fetching (get full object when you need 2 fields)
  ❌ Under-fetching (N+1: order → items → each item's details)
  ❌ No streaming, no bi-directional
  USE FOR: Public APIs, browser clients, simple CRUD

gRPC (HTTP/2 + Protocol Buffers):
  service OrderService {
    rpc CreateOrder(OrderRequest) returns (OrderResponse);
    rpc StreamUpdates(OrderId) returns (stream OrderUpdate);
  }
  
  ✅ 2-10x faster than REST (binary, compressed, multiplexed)
  ✅ Strongly typed (code generation from .proto files)
  ✅ 4 modes: unary, server-stream, client-stream, bidirectional
  ✅ Built-in deadlines, cancellation
  ❌ Not browser-native (needs grpc-web proxy)
  ❌ Not human-readable (binary)
  USE FOR: Service-to-service, high-performance internal APIs

GraphQL:
  query { order(id: "123") { total, items { name, price } } }
  
  ✅ Client gets exactly what it needs (no over/under-fetching)
  ✅ Single endpoint, self-documenting schema
  ❌ Complex server implementation (resolvers, N+1 via DataLoader)
  ❌ Caching is harder (no URL-based HTTP caching)
  ❌ Security: unbounded queries can DoS your server
  USE FOR: Client-heavy apps (mobile), evolving API requirements
```

### Service Mesh Pattern

```
Without service mesh:
  Every service handles: retries, timeouts, mTLS, tracing, 
  circuit breaking, service discovery, load balancing...
  → Duplicated logic in every service in every language

With service mesh (Istio/Linkerd):
  ┌──────────────────┐     ┌──────────────────┐
  │ Pod               │     │ Pod               │
  │ ┌──────┐┌───────┐│     │┌───────┐┌──────┐ │
  │ │Service││ Envoy ││────→││ Envoy ││Service│ │
  │ │  A    ││ Proxy ││     ││ Proxy ││  B    │ │
  │ └──────┘└───────┘│     │└───────┘└──────┘ │
  └──────────────────┘     └──────────────────┘
  
  The proxy handles:
  ├── mTLS (mutual authentication)
  ├── Retries with backoff
  ├── Circuit breaking
  ├── Load balancing (round-robin, least connections)
  ├── Distributed tracing (inject trace headers)
  ├── Metrics collection (latency, error rate)
  └── Traffic management (canary, A/B testing)

  Service code just makes a plain HTTP call.
  ALL cross-cutting concerns handled by the sidecar proxy.
```

---

## 4. Where Used in Real Systems?

| Company | Pattern |
|---|---|
| **Google** | gRPC everywhere internally (created it). Stubby predecessor. |
| **Netflix** | REST externally, gRPC internally, Kafka for events |
| **Uber** | gRPC for all inter-service, Kafka for events, custom service mesh |
| **GitHub** | GraphQL public API (v4), REST (v3), Kafka internal events |
| **Shopify** | GraphQL for storefront API, REST admin API |
| **Lyft** | Created Envoy proxy (now part of Istio service mesh) |

---

## 5. Practical Example

```javascript
// Pattern: REST → gRPC → Async Event

// 1. REST endpoint (user-facing)
app.post('/api/orders', async (req, res) => {
  const order = await orderService.create(req.body);
  res.status(201).json(order);
});

// 2. gRPC call (service-to-service)
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('payment.proto');
const PaymentService = grpc.loadPackageDefinition(packageDef).PaymentService;
const paymentClient = new PaymentService('payment:50051', grpc.credentials.createInsecure());

async function chargePayment(orderId, amount) {
  return new Promise((resolve, reject) => {
    paymentClient.charge(
      { orderId, amount },
      { deadline: new Date(Date.now() + 5000) }, // 5s timeout
      (err, response) => err ? reject(err) : resolve(response)
    );
  });
}

// 3. Async event (fire and forget)
const { Kafka } = require('kafkajs');
const kafka = new Kafka({ brokers: ['kafka:9092'] });
const producer = kafka.producer();

async function publishOrderEvent(order) {
  await producer.send({
    topic: 'order-events',
    messages: [{
      key: order.id,
      value: JSON.stringify({
        type: 'ORDER_CREATED',
        data: order,
        timestamp: Date.now(),
      }),
    }],
  });
  // Consumers (email, analytics, inventory) process independently
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using REST for everything (even service-to-service) | Use gRPC between services — faster, typed, streaming |
| Making sync calls for fire-and-forget work | Send email, log analytics → put on a queue |
| Long sync chains (A→B→C→D→E synchronously) | Break chains with async events where possible |
| Introducing service mesh day one | Start with direct calls, add mesh when complexity warrants |
| GraphQL for simple CRUD APIs | REST is simpler for straightforward operations |

---

## 7. Quick Summary

```
┌───────────────────────────────────────────────┐
│  Sync: REST (universal), gRPC (fast),         │
│        GraphQL (flexible)                     │
│  Async: Queues (point-to-point),              │
│         Kafka (streaming), Pub/Sub (broadcast)│
│                                               │
│  Need immediate response? → Sync              │
│  Can process later? → Async                   │
│  Service-to-service? → gRPC                   │
│  Public API? → REST                           │
│  Complex client needs? → GraphQL              │
│                                               │
│  Service mesh: outsource cross-cutting        │
│  concerns to sidecar proxy (Envoy/Istio)      │
└───────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Your order service calls payment, inventory, and notification services synchronously in sequence. Total latency is 800ms. How do you improve?**
2. **When would you choose gRPC over REST for a public-facing API?**
3. **A service mesh adds an Envoy sidecar to every pod. What's the overhead and when is it worth it?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** (1) Make notification async — user doesn't need to wait for email. Put on a queue. (2) Payment and inventory can potentially run in parallel if they don't depend on each other. (3) Use gRPC for internal calls (2-5x faster than REST/JSON). Result: payment (200ms) + inventory (200ms) in parallel = 200ms sync + notification on queue = ~200ms total vs 800ms.

**2.** Rarely for public APIs because: (1) No browser support without grpc-web proxy, (2) Not human-readable (can't use curl easily), (3) Requires client code generation. However, for native mobile apps or partner APIs where you control the client, gRPC is great — smaller payloads save mobile bandwidth, streaming enables real-time updates.

**3.** Overhead: ~2-5ms added latency per hop (proxy processing), ~50-100MB RAM per sidecar pod, CPU for TLS termination. Worth it when: (1) 10+ services with multiple languages (can't use a shared library), (2) Need mTLS without changing service code, (3) Need traffic management (canary, A/B), (4) Need consistent observability across services.

</details>

---

*You've completed Phase 1! Next: [Phase 2: API Design →](../02-api-design/01-rest-api-design.md)*
