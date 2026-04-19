# 🚪 API Gateway Patterns

---

## 1. Simple Explanation

An API gateway is a **single entry point** for all client requests. Instead of clients calling 10 different microservices directly, they call one gateway that routes, authenticates, rate limits, and transforms requests. Think of it as the front door of your API.

```
WITHOUT gateway:
  Mobile app → User Service    (auth + routing in each service)
  Mobile app → Order Service   (auth + routing duplicated)
  Mobile app → Payment Service (auth + routing duplicated)

WITH gateway:
  Mobile app → [API Gateway] → User Service
                             → Order Service
                             → Payment Service
  
  Auth, rate limiting, logging — done ONCE at the gateway.
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| API Gateway | Hotel front desk — guests go there for everything, desk routes to the right department |
| Request routing | "I need housekeeping" → front desk calls housekeeping |
| Authentication | "Show your room key" — verified once at the front desk |
| Rate limiting | "Only 3 room service orders per hour" |
| BFF | Different concierge desks for VIP guests vs regular guests |

---

## 3. Technical Deep Dive

### Gateway Responsibilities

```
┌──────────────────────────────────────────────────────────┐
│               API GATEWAY FUNCTIONS                       │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ROUTING           Route /users → User Service           │
│                    Route /orders → Order Service          │
│                                                          │
│  AUTHENTICATION    Verify JWT/API key at the edge         │
│                    Pass verified user identity downstream │
│                                                          │
│  RATE LIMITING     Per-user, per-endpoint throttling      │
│                                                          │
│  REQUEST/RESPONSE  Transform headers, body format         │
│  TRANSFORMATION    API versioning (translate v1 → v2)     │
│                                                          │
│  LOAD BALANCING    Distribute across service instances    │
│                                                          │
│  CACHING           Cache GET responses at the edge        │
│                                                          │
│  CIRCUIT BREAKING  Stop sending to failing services       │
│                                                          │
│  LOGGING/METRICS   Centralized request logging            │
│                                                          │
│  TLS TERMINATION   HTTPS → HTTP internally                │
│                                                          │
│  CORS HANDLING     Cross-origin policies                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### BFF Pattern (Backend for Frontend)

```
PROBLEM: Mobile, Web, and Smart TV all need different data shapes.
  Mobile: Small payloads, limited bandwidth
  Web: Rich data, more fields
  TV: Simplified UI data, image-heavy

SOLUTION: One gateway per client type

  ┌──────────┐     ┌──────────────┐
  │ Mobile   │────→│ Mobile BFF   │──┐
  └──────────┘     └──────────────┘  │  ┌──────────────┐
                                     ├─→│ User Service  │
  ┌──────────┐     ┌──────────────┐  │  └──────────────┘
  │ Web App  │────→│ Web BFF      │──┤  ┌──────────────┐
  └──────────┘     └──────────────┘  ├─→│ Order Service │
                                     │  └──────────────┘
  ┌──────────┐     ┌──────────────┐  │  ┌──────────────┐
  │ Smart TV │────→│ TV BFF       │──┘  │ Product Svc   │
  └──────────┘     └──────────────┘     └──────────────┘

Each BFF:
  ├── Aggregates data from multiple services
  ├── Returns client-optimized response shape
  ├── Handles client-specific authentication
  └── Owned by the frontend team
```

### Request Aggregation

```
Without aggregation (chattiness problem):
  Client → GET /users/123      (round trip 1)
  Client → GET /orders?user=123 (round trip 2)
  Client → GET /recommendations (round trip 3)
  Total: 3 round trips × 150ms = 450ms (mobile!)

With gateway aggregation:
  Client → GET /api/home-feed
  
  Gateway internally (parallel):
    → GET /users/123          ┐
    → GET /orders?user=123    ├── All in parallel (~150ms total)
    → GET /recommendations    ┘
  
  Gateway combines responses → single payload to client
  Total: 1 round trip × 150ms = 150ms ✅
```

### Gateway Products Comparison

```
┌──────────────┬───────────────────────────────────────────┐
│ Product      │ Notes                                     │
├──────────────┼───────────────────────────────────────────┤
│ Kong         │ Open source, Lua plugins, PostgreSQL      │
│ AWS API GW   │ Managed, pay-per-request, Lambda integ    │
│ NGINX        │ Reverse proxy, fast, config-based         │
│ Envoy        │ Modern, gRPC-native, observability-rich   │
│ Traefik      │ Docker/K8s native, auto-discovery         │
│ Express GW   │ Node.js-based, npm plugins                │
│ Apigee       │ Enterprise-grade, analytics, monetization │
│ KrakenD      │ Ultra-fast, declarative, no-code gateway  │
└──────────────┴───────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | Gateway Approach |
|---|---|
| **Netflix** | Zuul gateway (custom) → migrated to Spring Cloud Gateway |
| **Amazon** | API Gateway (managed) for public APIs, internal load balancers |
| **Uber** | Custom Envoy-based gateway with circuit breaking |
| **Shopify** | Nginx as edge proxy, custom routing layer |

---

## 5. Practical Example

```javascript
const express = require('express');
const httpProxy = require('http-proxy-middleware');
const app = express();

// Centralized auth middleware
async function authenticate(req, res, next) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  
  try {
    req.user = verifyJWT(token);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
}

// Route to microservices
app.use('/api/users', authenticate, httpProxy.createProxyMiddleware({
  target: 'http://user-service:3001',
  pathRewrite: { '^/api/users': '/users' },
}));

app.use('/api/orders', authenticate, httpProxy.createProxyMiddleware({
  target: 'http://order-service:3002',
  pathRewrite: { '^/api/orders': '/orders' },
}));

// Aggregation endpoint
app.get('/api/home-feed', authenticate, async (req, res) => {
  const [user, orders, recommendations] = await Promise.all([
    fetch(`http://user-service:3001/users/${req.user.id}`).then(r => r.json()),
    fetch(`http://order-service:3002/orders?user=${req.user.id}&limit=5`).then(r => r.json()),
    fetch(`http://recommend-service:3003/for/${req.user.id}`).then(r => r.json()),
  ]);
  
  res.json({ user, recent_orders: orders, recommendations });
});

app.listen(8080);
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Gateway becomes business logic layer | Gateway = routing + cross-cutting. Business logic stays in services |
| Single gateway for all traffic | BFF pattern: separate gateways per client type |
| No timeout on upstream calls | Set aggressive timeouts — gateway shouldn't wait forever |
| Gateway as single point of failure | Multiple gateway instances behind a load balancer |
| Too many features in gateway | Keep it thin — auth, routing, rate limiting. Not data transformation |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Gateway = single entry point for all clients    │
│  Handles: auth, routing, rate limiting, TLS      │
│  BFF: per-client gateways for optimized payloads │
│  Aggregation: combine multiple service calls     │
│  Keep it thin — no business logic in gateway     │
│  Deploy multiple instances (no SPOF)             │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **When would you NOT use an API gateway?**
2. **Your mobile app needs 5 API calls to render the home screen, each 200ms. How does a BFF help?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Skip the gateway when: (1) Monolith — no services to route between. (2) Very early stage — adds complexity before you need it. (3) Service mesh handles routing already (Istio/Linkerd). (4) Internal tool with few users — overhead isn't worth it.

**2.** BFF creates a `/api/mobile/home` endpoint that makes all 5 calls in parallel internally (server-to-server, same datacenter = ~1ms each) and returns a single combined response. Client makes 1 round trip (200ms) instead of 5 sequential (1000ms) or 5 parallel limited by mobile connection.

</details>

---

*You've completed Phase 2! Next: [Phase 3: Data Storage →](../03-data-storage/01-storage-engine-internals.md)*
