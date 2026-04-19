# 🧠 CPU, Memory & Cost Fundamentals

---

## 1. Simple Explanation (Beginner Level)

Understanding **CPU, Memory (RAM), and Disk** is essential to choose the right server size and optimize costs. Every request your app handles consumes these resources. Choose wrong → you either waste money or crash under load.

```
Server Resources:
┌────────────────────────────────────────┐
│  CPU:  The brain — processes logic     │
│  RAM:  Short-term memory — fast access │
│  Disk: Long-term storage — persistent  │
│  Network: Bandwidth for data transfer  │
└────────────────────────────────────────┘

Your app performance = bottleneck of the SLOWEST resource
```

---

## 2. Real-World Analogy

**Kitchen analogy:**

| Kitchen | Server |
|---|---|
| Chef's brain & hands | CPU — does the work |
| Counter space | RAM — workspace (fast, limited) |
| Pantry/fridge | Disk — storage (slower, bigger) |
| Kitchen door | Network — how fast orders come in/out |
| Too many orders, one chef | CPU bottleneck |
| Counter overflowing | Out of memory (OOM) |
| Fridge too far away | Disk I/O bottleneck |

---

## 3. Technical Working (Step-by-Step)

### Latency Numbers Every Developer Should Know

```
┌──────────────────────────────────────────────────────┐
│         LATENCY NUMBERS (approximate)                 │
├──────────────────────────────────────────────────────┤
│                                                      │
│  L1 cache reference:              0.5 ns             │
│  L2 cache reference:              7 ns               │
│  RAM reference:                   100 ns             │
│  SSD random read:                 150,000 ns (150µs) │
│  HDD random read:                10,000,000 ns (10ms)│
│  Network round-trip (same DC):    500,000 ns (0.5ms) │
│  Network round-trip (cross-DC):   ~100ms             │
│                                                      │
│  Key insight:                                        │
│  RAM is 1000x faster than SSD                        │
│  SSD is 67x faster than HDD                          │
│  Same datacenter is 200x faster than cross-region    │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### CPU-Bound vs I/O-Bound

```
CPU-Bound (need more/faster CPUs):
├── Image/video processing
├── Encryption/decryption
├── Data compression
├── Machine learning inference
├── Complex calculations
└── Solution: More CPU cores, GPU, or horizontal scale

I/O-Bound (need more RAM, faster disk/network):
├── Database queries
├── API calls to external services  
├── File reads/writes
├── Waiting for user input
├── Network requests
└── Solution: Async I/O, caching, connection pooling

Node.js is GREAT for I/O-bound (event loop, non-blocking)
Node.js is BAD for CPU-bound (single-threaded, blocks event loop)
```

### Instance Type Selection (AWS)

```
┌──────────────────────────────────────────────────────────┐
│              AWS INSTANCE FAMILIES                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  t3 (Burstable):  Low baseline, bursts when needed       │
│  ├── t3.micro:  2 vCPU, 1 GB RAM   → $7.60/month        │
│  ├── t3.small:  2 vCPU, 2 GB RAM   → $15.18/month       │
│  └── Best for: Dev, low-traffic APIs, small apps         │
│                                                          │
│  m6i (General):  Balanced CPU + RAM                      │
│  ├── m6i.large: 2 vCPU, 8 GB RAM   → $69.12/month       │
│  └── Best for: Web servers, app servers, medium APIs     │
│                                                          │
│  c6i (Compute):  High CPU, less RAM                      │
│  ├── c6i.large: 2 vCPU, 4 GB RAM   → $61.20/month       │
│  └── Best for: Video encoding, ML, batch processing      │
│                                                          │
│  r6i (Memory):  High RAM, less CPU                       │
│  ├── r6i.large: 2 vCPU, 16 GB RAM  → $91.08/month       │
│  └── Best for: Redis, in-memory DB, caching servers      │
│                                                          │
│  i3 (Storage):  High I/O, fast SSD                       │
│  └── Best for: Databases, data warehouses, Elasticsearch │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Memory Management

```
Node.js Memory:

┌─────────────────────────────────┐
│          V8 Heap                │
│  ┌──────────┐ ┌──────────────┐ │
│  │ New Space │ │  Old Space   │ │
│  │ (young)   │ │  (long-lived)│ │
│  │ ~8 MB     │ │  ~1.5 GB     │ │
│  └──────────┘ └──────────────┘ │
│         Garbage Collection      │
└─────────────────────────────────┘

Default max heap: ~1.5 GB (64-bit)
Increase: node --max-old-space-size=4096 app.js

Memory Leak Signs:
├── RSS keeps growing over time
├── Garbage collection pauses get longer
├── Eventually: "FATAL ERROR: CALL_AND_RETRY_LAST Allocation failed"
└── OOM Killer terminates your process
```

---

## 4. Where Used in Real Systems?

| System | Resource Optimization |
|---|---|
| **Netflix** | CPU-optimized for video encoding, memory-optimized for caching |
| **Uber** | Compute-heavy for real-time matching, I/O-heavy for location updates |
| **Instagram** | Memory-optimized Redis for feed caching, storage-optimized for photos |
| **Trading Systems** | Ultra-low latency, co-located servers, FPGA for nanosecond processing |
| **ML Platforms** | GPU instances (P4d) for training, CPU for inference |

---

## 5. Practical Example

### Monitoring Resource Usage
```javascript
const os = require('os');

// System-level monitoring
function getSystemMetrics() {
  const cpus = os.cpus();
  const totalMem = os.totalmem();
  const freeMem = os.freemem();
  
  // CPU usage
  const cpuUsage = cpus.map((cpu, i) => {
    const total = Object.values(cpu.times).reduce((a, b) => a + b, 0);
    const idle = cpu.times.idle;
    return { core: i, usage: `${((1 - idle / total) * 100).toFixed(1)}%` };
  });
  
  return {
    cpu: {
      cores: cpus.length,
      model: cpus[0].model,
      usage: cpuUsage,
    },
    memory: {
      total: `${(totalMem / 1024 / 1024 / 1024).toFixed(1)} GB`,
      free: `${(freeMem / 1024 / 1024 / 1024).toFixed(1)} GB`,
      used: `${((totalMem - freeMem) / totalMem * 100).toFixed(1)}%`,
    },
    process: {
      heapUsed: `${(process.memoryUsage().heapUsed / 1024 / 1024).toFixed(1)} MB`,
      heapTotal: `${(process.memoryUsage().heapTotal / 1024 / 1024).toFixed(1)} MB`,
      rss: `${(process.memoryUsage().rss / 1024 / 1024).toFixed(1)} MB`,
      uptime: `${(process.uptime() / 3600).toFixed(1)} hours`,
    },
  };
}

// CPU-bound detection
app.get('/api/metrics', (req, res) => {
  const metrics = getSystemMetrics();
  
  // Alert thresholds
  const alerts = [];
  if (parseFloat(metrics.memory.used) > 85) {
    alerts.push('HIGH_MEMORY: Consider scaling up or fixing memory leaks');
  }
  
  res.json({ ...metrics, alerts });
});

// Detect event loop lag (CPU bottleneck indicator)
let lastCheck = Date.now();
setInterval(() => {
  const now = Date.now();
  const lag = now - lastCheck - 1000; // Expected 1000ms
  if (lag > 100) {
    console.warn(`Event loop lag: ${lag}ms — possible CPU bottleneck`);
  }
  lastCheck = now;
}, 1000);
```

### Right-Sizing Your Server
```javascript
// Load test results → choose instance type
const loadTestResults = {
  scenario: '100 concurrent users, 60 seconds',
  results: {
    't3.micro (1GB RAM)': {
      avgResponseTime: '450ms',
      p99ResponseTime: '2100ms',
      errorRate: '5%',        // OOM errors!
      cost: '$7.60/month',
      verdict: '❌ Too small',
    },
    't3.small (2GB RAM)': {
      avgResponseTime: '120ms',
      p99ResponseTime: '350ms',
      errorRate: '0.1%',
      cost: '$15.18/month',
      verdict: '✅ Good for low traffic',
    },
    't3.medium (4GB RAM)': {
      avgResponseTime: '80ms',
      p99ResponseTime: '200ms',
      errorRate: '0%',
      cost: '$30.37/month',
      verdict: '✅ Sweet spot for most apps',
    },
    'm6i.large (8GB RAM)': {
      avgResponseTime: '75ms',
      p99ResponseTime: '180ms',
      errorRate: '0%',
      cost: '$69.12/month',
      verdict: '⚠️ Over-provisioned for this load',
    },
  },
};
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Choosing instance type by guessing | Load test → measure → choose based on data |
| CPU-heavy work on single Node.js thread | Use worker threads, or separate CPU workers |
| Ignoring memory leaks in production | Monitor heap size over time, set alerts |
| Not monitoring event loop lag | Track event loop delay — main indicator of Node.js perf |
| Over-provisioning "just in case" | Start small, auto-scale, right-size monthly |
| Forgetting disk I/O bottlenecks | Use SSDs for databases, monitor IOPS |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│          CPU, MEMORY & COST FUNDAMENTALS                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  CPU-bound: Image processing, ML, encryption            │
│  I/O-bound: DB queries, API calls, file reads           │
│  Node.js: Great for I/O, bad for CPU                    │
│                                                         │
│  Instance Types:                                        │
│  ├── t3: Burstable, cheap, dev/small apps               │
│  ├── m6i: Balanced, general purpose                     │
│  ├── c6i: Compute-optimized, CPU-heavy                  │
│  └── r6i: Memory-optimized, caching/in-memory           │
│                                                         │
│  Key Numbers:                                           │
│  ├── RAM: 100ns access                                  │
│  ├── SSD: 150µs access (1500x slower than RAM)          │
│  └── Network: 0.5ms same DC, 100ms cross-region         │
│                                                         │
│  Always: Monitor, load test, right-size                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Your Node.js app's response time spikes during image resizing. Is this CPU-bound or I/O-bound? How do you fix it?**
2. **What's the difference between t3.medium and m6i.large? When would you pick each?**
3. **Your server's RAM usage keeps climbing from 40% to 95% over 3 days. What's happening and how do you debug it?**
4. **Why is "event loop lag" the most important metric for a Node.js application?**
5. **Calculate: Running 5 × t3.medium vs 2 × m6i.large for a web API. Which is cheaper and which performs better?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** CPU-bound — image resizing is pure computation. It blocks Node.js's single event loop thread, making ALL other requests wait. Fix: (1) Use worker threads for image processing, (2) Offload to a separate service/queue (e.g., Bull queue with dedicated worker), (3) Use native sharp library (uses C++ under the hood, releases GIL), (4) Use cloud service (AWS Lambda for image processing).

**2.** t3.medium: 2 vCPU, 4 GB, $30/month — burstable CPU (baseline ~20%, bursts to 100%). Good for apps that are mostly idle but occasionally spike. m6i.large: 2 vCPU, 8 GB, $69/month — dedicated CPU (100% always available), more memory. Pick t3 for: API servers with moderate traffic, dev environments. Pick m6i for: steady high-load APIs, apps that need consistent CPU, anything running Redis/caching.

**3.** Memory leak. Debug: (1) Take heap snapshots at intervals using `process.memoryUsage()`, (2) Use `--inspect` flag and Chrome DevTools to compare heap snapshots, (3) Look for growing arrays, unclosed event listeners, cached data without TTL, (4) Common causes: event listeners not removed, closures holding references, global variables accumulating data, unclosed database connections.

**4.** Node.js runs everything on one thread via the event loop. If the event loop is blocked (CPU-heavy task), NO other request can be processed — even simple GETs will timeout. Event loop lag > 100ms means your app is unresponsive. It's the canary in the coal mine: if event loop is healthy, app is healthy.

**5.** 5 × t3.medium = 5 × $30.37 = $151.85/month, total: 10 vCPU, 20 GB RAM. 2 × m6i.large = 2 × $69.12 = $138.24/month, total: 4 vCPU, 16 GB RAM. m6i is cheaper but has less CPU. For web APIs (I/O-bound), the 5 × t3 setup is better — more CPU cores handle more concurrent requests, and horizontal scaling gives better fault tolerance (lose 1 of 5 vs 1 of 2).

</details>

---

*Next: [05-vpc-networking.md](./05-vpc-networking.md)*
