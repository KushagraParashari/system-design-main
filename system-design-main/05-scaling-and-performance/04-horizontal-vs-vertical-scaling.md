# ↔️ Horizontal vs Vertical Scaling

---

## 1. Simple Explanation

You have two ways to handle more load:

- **Vertical Scaling (Scale Up)**: Get a bigger, more powerful machine — more CPU, more RAM, faster disks
- **Horizontal Scaling (Scale Out)**: Add more machines of the same size and distribute the work

```
VERTICAL (Scale Up):                HORIZONTAL (Scale Out):
┌──────────────┐                    ┌──────┐ ┌──────┐ ┌──────┐
│              │                    │ App  │ │ App  │ │ App  │
│   MEGA       │                    │  #1  │ │  #2  │ │  #3  │
│   SERVER     │                    └──┬───┘ └──┬───┘ └──┬───┘
│              │                       │        │        │
│  128 CPUs    │          vs        ┌──┴────────┴────────┴──┐
│  1 TB RAM    │                    │     Load Balancer      │
│              │                    └───────────────────────┘
└──────────────┘
  One big box                        Many small boxes
```

---

## 2. Real-World Analogy

**Restaurant analogy**: Your restaurant is full every night.

- **Vertical scaling**: Hire the world's fastest chef who can cook 5x more dishes → expensive, and there's a limit to how fast one person can cook
- **Horizontal scaling**: Open more kitchen stations, each with its own chef → unlimited growth, but now you need a host (load balancer) to seat people across stations

---

## 3. Technical Deep Dive

### Vertical Scaling

```
ADVANTAGES:
  ✅ No code changes needed
  ✅ No distributed system complexity
  ✅ Strong consistency (single machine)
  ✅ Lower operational overhead

LIMITS:
  ❌ Hardware ceiling (max ~448 vCPUs, ~24 TB RAM on AWS)
  ❌ Single point of failure
  ❌ Downtime during upgrades
  ❌ Cost grows exponentially (2x CPU ≠ 2x price, more like 3-4x)

COST CURVE:
  4 vCPU, 16GB  → $0.17/hr
  16 vCPU, 64GB → $0.67/hr  (4x compute, 4x cost ✓)
  64 vCPU, 256GB→ $3.07/hr  (16x compute, 18x cost ✗)
  192 vCPU, 768GB→ $9.22/hr (48x compute, 54x cost ✗)
```

### Horizontal Scaling

```
ADVANTAGES:
  ✅ Near-linear cost scaling
  ✅ No hardware ceiling
  ✅ Fault tolerant (lose 1 of 10 nodes = 10% capacity loss, not 100%)
  ✅ Rolling upgrades (zero downtime)

CHALLENGES:
  ❌ Distributed system complexity
  ❌ Data consistency across nodes
  ❌ Network latency between nodes
  ❌ Session management (stateless required)
  ❌ Operational complexity (deploy, monitor N machines)
```

### When to Use Which

```
USE VERTICAL WHEN:
  • Early stage (< 10K users)
  • Stateful workloads (single DB)
  • Simple applications
  • Budget for ops is limited
  • Strong consistency is required

USE HORIZONTAL WHEN:
  • High traffic/availability requirements
  • Stateless application tier
  • Read-heavy workloads (read replicas)
  • Geographic distribution needed
  • Cost efficiency at scale matters

HYBRID (most common in practice):
  • Vertically scale databases (up to a point)
  • Horizontally scale application/web tier
  • Example: 10 app servers (horizontal) + 1 large primary DB (vertical)
           + 3 read replicas (horizontal for reads)
```

### Scaling Different Layers

```
LAYER             VERTICAL                 HORIZONTAL
─────────────────────────────────────────────────────────
Web/App servers   Rare (stateless)         Standard (behind LB)
Databases         Common (primary)         Read replicas, sharding
Caches            Bigger Redis instance    Redis Cluster
Message queues    Bigger broker            More partitions/brokers
Storage           Bigger disks             Distributed (S3, HDFS)
```

---

## 4. Real Systems

| Company | Strategy |
|---------|----------|
| **Basecamp** | Vertical — single powerful server for years, "majestic monolith" |
| **Netflix** | Horizontal — thousands of microservice instances across regions |
| **Shopify** | Hybrid — sharded databases (horizontal) + large instances (vertical) |
| **Stack Overflow** | Vertical — serves 1.3B monthly page views from ~9 web servers |
| **Instagram** | Horizontal — thousands of Django workers behind load balancers |

---

## 5. Practical Code

```javascript
// Demonstrating horizontal scaling with Node.js cluster module
const cluster = require('cluster');
const http = require('http');
const numCPUs = require('os').cpus().length;

if (cluster.isPrimary) {
  console.log(`Primary ${process.pid} starting ${numCPUs} workers`);

  // Fork workers (one per CPU core = vertical scaling within a machine)
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker) => {
    console.log(`Worker ${worker.process.pid} died, restarting...`);
    cluster.fork(); // Auto-restart failed workers
  });

} else {
  http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Handled by worker ${process.pid}\n`);
  }).listen(8000);
}
```

```javascript
// Capacity planning: when to scale horizontally
function shouldScaleOut(metrics) {
  const rules = {
    cpuThreshold: 70,        // % average across instances
    requestLatencyP99: 500,  // ms
    errorRate: 1,             // %
    instanceCount: metrics.currentInstances
  };

  if (metrics.avgCpu > rules.cpuThreshold) {
    const newCount = Math.ceil(metrics.currentInstances * (metrics.avgCpu / 60));
    return { scale: true, targetInstances: newCount, reason: 'CPU' };
  }

  if (metrics.p99Latency > rules.requestLatencyP99) {
    return { scale: true, targetInstances: metrics.currentInstances + 2, reason: 'Latency' };
  }

  return { scale: false };
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Scaling horizontally too early | Adds complexity before needed | Start vertical, scale out when hitting ceiling |
| Not making apps stateless first | Horizontal scaling breaks with server-side sessions | Externalize state to Redis/DB before scaling out |
| Ignoring the database layer | App scales but DB becomes bottleneck | Scale DB reads (replicas) and writes (sharding) separately |
| Scaling out instead of optimizing | 10 slow servers is worse than 1 optimized server | Profile and optimize first, then scale |
| Equal scaling everywhere | Not all layers bottleneck equally | Identify the bottleneck, scale that layer specifically |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Vertical: bigger machine. Simple, limited, expensive  │
│  Horizontal: more machines. Complex, unlimited, linear │
│  Hybrid: vertical DB + horizontal app = most common    │
│  Stateless apps: easy to scale horizontally             │
│  Stateful services: harder, need sharding/replication  │
│  Always optimize before scaling                         │
│  Stack Overflow serves 1.3B pages from 9 servers       │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your application runs on a single 64-core server at 85% CPU. You can either upgrade to a 128-core server or add 3 more 64-core servers behind a load balancer. What factors determine the right choice?

2. Why does Stack Overflow choose vertical scaling while Netflix chooses horizontal? What's fundamentally different about their workloads?

3. A team horizontally scaled their web servers from 2 to 10, but latency didn't improve. What's the most likely cause?

4. You have a stateful WebSocket server maintaining 100K connections in memory. How do you scale it horizontally without dropping connections?

---

## 9. Answer Key

1. **Key factors**: Is the app stateless? (if yes, horizontal is easier). Can you handle brief downtime? (vertical requires restart). Is the database the bottleneck? (scaling app tier won't help). Cost? (128-core is likely 2.5x the price of 64-core, vs 3 more machines at ~3x but with redundancy). For most apps: horizontal with stateless design wins long-term.

2. **Stack Overflow**: read-heavy, mostly cacheable content, single data center, small team → vertical is operationally simpler. **Netflix**: globally distributed, streaming (bandwidth), millions of concurrent users, large engineering org → horizontal with microservices provides fault isolation and team independence.

3. **Most likely**: the database is the bottleneck, not the web servers. All 10 web servers are waiting on the same database. Fix: add read replicas, caching layer, or optimize queries.

4. **Solutions**: (a) Use sticky sessions so clients reconnect to the same server, (b) Use a pub/sub backbone (Redis) so any server can push to any client, (c) Store connection state externally and use session migration, (d) Use a WebSocket gateway layer (like Socket.IO with Redis adapter) that handles the fan-out.
