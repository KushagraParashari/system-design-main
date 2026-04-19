# 🔍 DNS & Service Discovery

---

## 1. Simple Explanation

DNS translates names (`api.myapp.com`) to IP addresses. In system design, DNS is the **foundation of service discovery**, load balancing, and geographic routing.

Service discovery is broader: in a dynamic system with hundreds of services scaling up/down, how does Service A find Service B?

```
DNS:              "Where is api.myapp.com?"  → "10.0.1.42"
Service Discovery: "Where is payment-service?" → "10.0.1.42:8080 (healthy), 
                                                  10.0.1.43:8080 (unhealthy)"
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| DNS | Phone directory — look up name, get number |
| DNS caching | Saving contact — no need to look up again |
| TTL | Contact expires after X days — need to re-verify |
| Service discovery | Hospital nurse station — knows which doctors are on-call and where |

---

## 3. Technical Deep Dive

### DNS Resolution Chain

```
Client
  ├── 1. Browser cache ─── Found? → Use it
  ├── 2. OS cache ──────── Found? → Use it
  ├── 3. /etc/hosts ────── Found? → Use it
  └── 4. Recursive Resolver (ISP / 8.8.8.8)
           ├── Cache hit? → Return
           ├── 5. Root DNS (.) → "Ask .com TLD"
           ├── 6. TLD DNS (.com) → "Ask ns1.myapp.com"
           └── 7. Authoritative DNS → "10.0.1.42, TTL=300"

Uncached: 4 hops (20-120ms) | Cached: <1ms
```

### DNS Record Types for System Design

| Record | Maps | Example | Use Case |
|--------|------|---------|----------|
| A | domain → IPv4 | api.myapp.com → 10.0.1.42 | Standard resolution |
| CNAME | domain → domain | www → myapp.com | Aliases (NOT at apex) |
| ALIAS | domain → domain | myapp.com → lb.aws.com | Apex aliases |
| SRV | service → host:port | _http._tcp → 10.0.1.42:8080 | Service discovery |
| NS | domain → nameservers | myapp.com → ns1.cloudflare.com | Delegation |

### TTL Strategy

```
High TTL (3600s):
  Pros: Less DNS traffic, faster cached resolution
  Cons: IP changes take up to 1 hour to propagate
  Use: Stable services

Low TTL (60s):
  Pros: Fast failover (switch IPs in ~60s)
  Cons: More DNS queries
  Use: Services that may failover

Migration strategy:
  1. Lower TTL to 60s
  2. Wait for OLD TTL to expire (critical!)
  3. Change IP
  4. Users converge in ~60s
  5. Raise TTL back
```

### DNS-Based Load Balancing

```
Round-Robin: api.myapp.com → [10.0.1.42, 10.0.1.43, 10.0.1.44]
  ⚠️ No health checks — sends traffic to dead servers

GeoDNS:
  India user  → Mumbai server
  US user     → Virginia server
  Used by: CDNs, Netflix, Google

Weighted: 70% → server-1, 20% → server-2, 10% → server-3
  Use: Canary deployments

Failover: Primary → (health check fails) → Secondary
  Use: Active-passive HA
```

### Service Discovery Patterns

```
┌──────────────────────────────────────────────────────────┐
│  1. CLIENT-SIDE: Client queries registry, picks instance │
│     Client → Registry (Consul) → connects directly       │
│     Pro: No proxy overhead | Con: Client needs SDK        │
│     Used: Netflix Eureka, Consul                          │
│                                                           │
│  2. SERVER-SIDE: Load balancer knows all instances        │
│     Client → Load Balancer → Backend                      │
│     Pro: Simple clients | Con: Extra hop                  │
│     Used: AWS ALB, Kubernetes Services                    │
│                                                           │
│  3. SERVICE MESH: Sidecar proxy handles discovery         │
│     [Service + Envoy] → [Envoy + Service]                 │
│     Pro: Transparent, rich features (mTLS, retries)       │
│     Con: Complexity, resource overhead                     │
│     Used: Istio, Linkerd                                  │
└──────────────────────────────────────────────────────────┘
```

### Registry Comparison

| Registry | Consistency | Health Checks | Used By |
|---|---|---|---|
| **Consul** | CP (Raft) | Active (HTTP, TCP) | HashiCorp stack |
| **etcd** | CP (Raft) | TTL leases | Kubernetes |
| **ZooKeeper** | CP (ZAB) | Session-based | Kafka, Hadoop |
| **Eureka** | AP (peer replicated) | Heartbeat | Netflix, Spring |

---

## 4. Where Used in Real Systems?

| Company | Strategy |
|---|---|
| **Netflix** | Eureka + Route 53 + client-side load balancing |
| **Google** | Internal Borg NameService + Traffic Director |
| **Kubernetes** | CoreDNS for cluster-internal (`svc.cluster.local`) |
| **Cloudflare** | Anycast DNS — same IP from 300+ cities |

---

## 5. Practical Example

### Simple Service Registry

```javascript
class ServiceRegistry {
  constructor() {
    this.services = new Map();
    this.ttl = 30000; // 30s
    setInterval(() => this.evictUnhealthy(), 10000);
  }

  register(name, { id, host, port }) {
    if (!this.services.has(name)) this.services.set(name, []);
    const instances = this.services.get(name);
    const existing = instances.find(i => i.id === id);
    
    if (existing) {
      existing.lastHeartbeat = Date.now();
    } else {
      instances.push({ id, host, port, lastHeartbeat: Date.now() });
      console.log(`✅ Registered ${name}/${id} at ${host}:${port}`);
    }
  }

  heartbeat(name, id) {
    const inst = (this.services.get(name) || []).find(i => i.id === id);
    if (inst) inst.lastHeartbeat = Date.now();
  }

  discover(name) {
    const healthy = (this.services.get(name) || [])
      .filter(i => Date.now() - i.lastHeartbeat < this.ttl);
    
    if (!healthy.length) throw new Error(`No healthy instances of ${name}`);
    return healthy[Math.floor(Math.random() * healthy.length)];
  }

  deregister(name, id) {
    const instances = this.services.get(name) || [];
    const idx = instances.findIndex(i => i.id === id);
    if (idx !== -1) instances.splice(idx, 1);
  }

  evictUnhealthy() {
    for (const [name, instances] of this.services) {
      const healthy = instances.filter(i => Date.now() - i.lastHeartbeat < this.ttl);
      if (healthy.length < instances.length) {
        console.log(`⚠️ Evicted ${instances.length - healthy.length} from ${name}`);
        this.services.set(name, healthy);
      }
    }
  }
}

// Usage
const registry = new ServiceRegistry();
registry.register('payment', { id: 'p1', host: '10.0.1.42', port: 8080 });
registry.register('payment', { id: 'p2', host: '10.0.1.43', port: 8080 });
const { host, port } = registry.discover('payment');
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Changing DNS and expecting instant effect | Lower TTL BEFORE migration, wait for old TTL to expire |
| Using DNS alone for microservice discovery | DNS has no health checks — use Consul, etcd, or K8s |
| CNAME at zone apex (myapp.com) | Violates RFC — use ALIAS/ANAME record |
| Hard-coding IPs in config | Always use DNS names. IPs change |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────┐
│  DNS: names → IPs (cached at multiple levels)  │
│  TTL: controls cache (lower = faster failover) │
│                                                │
│  DNS load balancing:                           │
│  round-robin | GeoDNS | weighted | failover    │
│                                                │
│  Service discovery:                            │
│  client-side | server-side | service mesh      │
│                                                │
│  Key tech: Route53, Consul, etcd, CoreDNS      │
└────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **You're migrating APIs to a new cloud provider. DNS TTL is 3600s. What's your plan?**
2. **Why is DNS round-robin insufficient for production? Name 3 problems.**
3. **Client-side vs server-side discovery — when to choose each?**
4. **How does Anycast DNS work at the BGP level?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Lower TTL to 60s → wait 3600s for caches to expire → switch IP → users converge in 60s → wait 24h → raise TTL back. Never skip the wait step.

**2.** (1) No health checks — traffic goes to dead servers. (2) Client caching — browsers ignore rotation. (3) No load awareness — all servers get equal share regardless of capacity.

**3.** Client-side: when you need sophisticated routing (zone-aware, weighted), no extra hop, services you control. Server-side: when clients are external (mobile, browser), want simple clients, need centralized control (rate limiting, TLS termination).

**4.** Cloudflare announces the same IP prefix from 300+ PoPs via BGP. Routers send packets to the nearest (fewest BGP hops) PoP. If one PoP dies, BGP withdrawal redirects to next nearest. Benefits: automatic geo-routing, DDoS distribution, no DNS TTL issues.

</details>

---

*Next: [03-http-connection-lifecycle.md](./03-http-connection-lifecycle.md)*
