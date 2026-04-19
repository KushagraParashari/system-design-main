# ⚖️ Load Balancing

---

## 1. Simple Explanation

A load balancer distributes incoming requests across multiple servers so no single server gets overwhelmed. It's the fundamental tool for horizontal scaling — instead of buying a bigger server, you add more servers and put a load balancer in front.

```
Without load balancer:
  All users → 1 server → 💥 crashes at high traffic

With load balancer:
  Users → [Load Balancer] → Server 1 (33% traffic)
                          → Server 2 (33% traffic)
                          → Server 3 (33% traffic)
```

---

## 3. Technical Deep Dive

### Load Balancing Algorithms

```
ROUND ROBIN:
  Request 1 → Server A
  Request 2 → Server B
  Request 3 → Server C
  Request 4 → Server A  (cycle repeats)
  ✅ Simple  ❌ Ignores server load/capacity

WEIGHTED ROUND ROBIN:
  Server A (weight 5): gets 5 of every 8 requests
  Server B (weight 2): gets 2 of every 8 requests
  Server C (weight 1): gets 1 of every 8 requests
  ✅ Handles different server capacities

LEAST CONNECTIONS:
  Route to server with fewest active connections.
  ✅ Adapts to slow/fast requests  ✅ Best for varying request times

IP HASH:
  hash(client_IP) % server_count → always same server
  ✅ Session affinity (same client → same server)
  ❌ Uneven distribution if IPs cluster

RANDOM:
  Pick a random server. Surprisingly effective at scale.
  ✅ No state needed  ❌ Can be unlucky for small server counts

POWER OF TWO CHOICES:
  Pick 2 random servers, route to the one with fewer connections.
  ✅ Near-optimal load distribution with minimal overhead
  Used by: Nginx, Envoy
```

### Layer 4 vs Layer 7

```
LAYER 4 (Transport Layer):
  Routes based on: IP address + port number
  Does NOT inspect HTTP content (URL, headers, cookies)
  
  ✅ Very fast (~millions of connections/sec)
  ✅ Protocol agnostic (TCP, UDP)
  ❌ Can't route by URL path or headers
  ❌ Can't do SSL termination (if needed at this layer)
  
  Used for: TCP passthrough, database load balancing, gaming

LAYER 7 (Application Layer):
  Routes based on: URL path, headers, cookies, content
  
  ✅ Smart routing (/api → backend, /static → CDN)
  ✅ SSL termination (decrypt once at LB, plain HTTP to backends)
  ✅ Header injection (X-Request-ID, real client IP)
  ✅ Caching, compression, rate limiting
  ❌ Slower than L4 (must parse HTTP)
  
  Used for: Web apps, API routing, microservice routing

  Example L7 routing:
    /api/users/*     → user-service cluster
    /api/orders/*    → order-service cluster
    /static/*        → CDN origin
    /health          → return 200 directly (no backend)
```

### Health Checks

```
Load balancer must know which servers are alive:

PASSIVE HEALTH CHECKS:
  Monitor real traffic. If server returns 5xx → mark unhealthy.
  ✅ No extra traffic  ❌ Can be slow to detect (needs real requests)

ACTIVE HEALTH CHECKS:
  LB sends periodic probes: GET /health every 5 seconds
  Server responds 200 → healthy
  Server responds 5xx or timeout → unhealthy → remove from pool
  
  After 3 consecutive healthy → add back to pool

HEALTH CHECK ENDPOINT:
  app.get('/health', async (req, res) => {
    const dbOk = await pool.query('SELECT 1').then(() => true).catch(() => false);
    const redisOk = await redis.ping().then(() => true).catch(() => false);
    
    if (dbOk && redisOk) {
      res.status(200).json({ status: 'healthy', db: 'ok', redis: 'ok' });
    } else {
      res.status(503).json({ status: 'unhealthy', db: dbOk, redis: redisOk });
    }
  });
```

### Common Load Balancer Products

```
┌──────────────┬────────────────────────────────────────────┐
│ Product      │ Notes                                      │
├──────────────┼────────────────────────────────────────────┤
│ Nginx        │ L7, most popular, reverse proxy + LB       │
│ HAProxy      │ L4/L7, very high performance, config-based │
│ AWS ALB      │ Managed L7, deep AWS integration           │
│ AWS NLB      │ Managed L4, millions of connections/sec    │
│ Envoy        │ Modern L7, gRPC-native, observability      │
│ Cloudflare   │ Edge LB + CDN + DDoS protection            │
│ Traefik      │ Container-native, auto-discovery           │
└──────────────┴────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | Load Balancer |
|---|---|
| **Netflix** | AWS ELB + custom (Zuul/Eureka for service-to-service) |
| **Google** | Custom (Maglev) — handles all Google traffic |
| **Cloudflare** | Anycast + custom LB at 300+ edge locations |
| **GitHub** | HAProxy for HTTP routing |

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No health checks | Always configure health checks. Send traffic only to healthy servers |
| Sticky sessions by default | Stateless apps don't need sticky. Use shared session store (Redis) |
| One load balancer (SPOF) | Always have redundant LBs (active-passive or active-active) |
| Using L4 when you need URL routing | Use L7 for HTTP apps with path-based routing needs |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  L4: fast, protocol-agnostic (TCP/UDP)           │
│  L7: smart, HTTP-aware (path, headers, cookies)  │
│  Algorithms: least connections > round robin      │
│  Health checks: active probes every 5-10s        │
│  Always deploy redundant load balancers          │
│  Stateless apps: no sticky sessions needed       │
└──────────────────────────────────────────────────┘
```

---

*Next: [02-database-replication.md](./02-database-replication.md)*
