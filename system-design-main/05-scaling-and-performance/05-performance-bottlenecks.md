# 🔍 Performance Bottlenecks

---

## 1. Simple Explanation

A performance bottleneck is the **single slowest component** that limits your entire system's throughput. Like a highway narrowing from 4 lanes to 1 — no matter how fast the 4-lane section is, traffic jams at the merge point.

Finding bottlenecks is more valuable than optimizing everything equally. **Amdahl's Law**: if 80% of time is spent in one component, optimizing everything else gives at most 20% improvement.

---

## 2. Real-World Analogy

**Coffee shop**: Barista makes coffee in 30 seconds. Cashier takes orders in 10 seconds. Who's the bottleneck? The barista — the cashier is idle 20 seconds between customers. Adding a second cashier does nothing. Adding a second barista doubles throughput.

---

## 3. Technical Deep Dive

### The Four Resource Bottlenecks

```
┌────────────────────────────────────────────────────┐
│  CPU BOUND                                         │
│  Symptoms: CPU at 90%+, high load average          │
│  Causes: JSON serialization, encryption, image     │
│          processing, compression, regex parsing     │
│  Fix: optimize hot paths, cache computed results,  │
│       offload to workers, use compiled languages    │
├────────────────────────────────────────────────────┤
│  MEMORY BOUND                                      │
│  Symptoms: OOM kills, high swap usage, GC pauses   │
│  Causes: large in-memory caches, memory leaks,     │
│          loading full datasets, bloated objects      │
│  Fix: stream data, use pagination, fix leaks,      │
│       external cache (Redis), increase heap         │
├────────────────────────────────────────────────────┤
│  I/O BOUND (Disk)                                  │
│  Symptoms: high iowait, slow queries, disk queue   │
│  Causes: full table scans, insufficient indexes,   │
│          writing large logs, temp file spills        │
│  Fix: add indexes, use SSDs, batch writes,         │
│       move hot data to memory/cache                 │
├────────────────────────────────────────────────────┤
│  NETWORK BOUND                                     │
│  Symptoms: high latency, bandwidth saturation       │
│  Causes: chatty APIs (N+1), large payloads,        │
│          cross-region calls, no compression          │
│  Fix: batch requests, compress responses, use CDN, │
│       colocate services, use gRPC over REST         │
└────────────────────────────────────────────────────┘
```

### Profiling Methodology

```
1. MEASURE (don't guess)
   ├── Application: APM tools (Datadog, New Relic)
   ├── Database: slow query log, pg_stat_statements
   ├── System: top, htop, vmstat, iostat, netstat
   └── Application code: flame graphs (0x, perf)

2. IDENTIFY the bottleneck
   ├── Where is time spent? (latency breakdown)
   ├── What resource is saturated? (CPU/mem/IO/net)
   └── What's the throughput limit?

3. FIX the bottleneck (and only the bottleneck)

4. RE-MEASURE (the bottleneck will shift!)
```

### Latency Analysis

```
Request lifecycle — where are the milliseconds?

Client → [DNS: 50ms] → [TCP: 30ms] → [TLS: 50ms]
       → [App server: 5ms]
       → [DB query: 200ms]  ← BOTTLENECK
       → [Serialize: 2ms]
       → [Network: 30ms]
       → Client

Total: 367ms. DB is 54% of total.
Optimizing app server code is pointless here.
```

### Little's Law

```
L = λ × W

L = number of requests in system (concurrency)
λ = arrival rate (requests/second)
W = average time per request (seconds)

Example: 
  λ = 1000 req/sec, W = 0.2 sec
  L = 1000 × 0.2 = 200 concurrent requests
  
  If each request needs 1 thread → you need 200 threads
  If each thread uses 1MB stack → you need 200MB just for threads
  
  If W drops to 0.05 sec (4x faster):
  L = 1000 × 0.05 = 50 concurrent requests
  Same throughput, 4x fewer resources!
```

---

## 4. Real Systems

| Company | Bottleneck Found | Fix Applied |
|---------|-----------------|-------------|
| **Instagram** | Database CPU from complex feed queries | Denormalized feed, added caching layer |
| **Slack** | WebSocket reconnect storms on deploy | Implemented staggered reconnection with jitter |
| **Twitter** | Fan-out on write for celebrities (100M+ followers) | Hybrid: fan-out on write for normal, fan-out on read for celebrities |
| **Shopify** | Single MySQL primary during Black Friday | Sharded database by shop ID |

---

## 5. Practical Code

```javascript
// Simple profiling wrapper to find bottlenecks
class Profiler {
  constructor() {
    this.timers = {};
  }

  start(label) {
    this.timers[label] = process.hrtime.bigint();
  }

  end(label) {
    const elapsed = Number(process.hrtime.bigint() - this.timers[label]) / 1e6;
    console.log(`[PERF] ${label}: ${elapsed.toFixed(2)}ms`);
    return elapsed;
  }
}

// Usage: find the bottleneck in an API handler
async function getOrderDetails(orderId) {
  const prof = new Profiler();

  prof.start('db_query');
  const order = await db.query('SELECT * FROM orders WHERE id = $1', [orderId]);
  prof.end('db_query');          // → 150ms ← bottleneck!

  prof.start('fetch_user');
  const user = await userService.getUser(order.userId);
  prof.end('fetch_user');        // → 30ms

  prof.start('serialize');
  const response = JSON.stringify({ order, user });
  prof.end('serialize');         // → 2ms

  return response;
}

// N+1 query detector
function detectNPlusOne(queryLog) {
  const patterns = {};
  for (const query of queryLog) {
    const normalized = query.replace(/= '[^']*'/g, '= ?');
    patterns[normalized] = (patterns[normalized] || 0) + 1;
  }
  
  const suspects = Object.entries(patterns)
    .filter(([_, count]) => count > 10)
    .sort((a, b) => b[1] - a[1]);

  if (suspects.length) {
    console.warn('⚠️ Possible N+1 queries:');
    suspects.forEach(([q, count]) => console.warn(`  ${count}x: ${q}`));
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Optimizing without measuring | You're guessing, probably wrong | Profile first, then optimize the actual bottleneck |
| Optimizing the wrong layer | App code is fast, DB is slow | Measure latency at each stage, fix the slowest |
| Adding cache before understanding access patterns | May cache wrong data, low hit rate | Analyze access patterns first, cache hot spots |
| Pre-mature optimization of everything | Wastes engineering time | Focus only on the bottleneck (Amdahl's Law) |
| Not re-measuring after a fix | Bottleneck shifts to next component | Always re-profile; new bottleneck will emerge |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Always measure, never guess where bottlenecks are     │
│  Four resources: CPU, Memory, I/O (disk), Network      │
│  Amdahl's Law: optimize the biggest % of time first    │
│  Little's Law: L = λ × W (concurrency = rate × time)  │
│  Most web apps: DB is the bottleneck (70-90% of time)  │
│  Fix: indexes, caching, connection pooling, N+1 fixes  │
│  Tool chain: flame graphs + APM + slow query logs      │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your API has p99 latency of 2 seconds. You run a flame graph and see 60% of time in `JSON.stringify`. Is JSON serialization the bottleneck? What would you investigate next?

2. Using Little's Law: your service handles 5000 req/sec with average latency of 100ms. How many concurrent connections does your server need to support? What happens if latency doubles?

3. A team added 3 more application servers but p99 latency didn't improve. List 3 possible reasons.

4. What's the difference between latency and throughput bottlenecks? Can a system have low latency but be throughput-bottlenecked?

---

## 9. Answer Key

1. **Careful**: flame graph shows CPU time, not wall-clock time. If 60% of CPU is in JSON.stringify but the request is I/O-bound waiting on DB for 1.5s, the real bottleneck is still the DB. Check wall-clock time breakdown, not just CPU flame graphs. Investigate: is the request waiting on external calls? Check I/O wait, network calls.

2. **L = λ × W** = 5000 × 0.1 = **500 concurrent connections**. If latency doubles to 200ms: L = 5000 × 0.2 = **1000 concurrent connections**. Same throughput requires 2x the connection capacity — latency directly impacts resource requirements.

3. **(a)** Database is the bottleneck, not app servers. **(b)** All instances share a single connection pool to the DB, which is exhausted. **(c)** A downstream service (auth, payment) is slow, and adding app servers just creates more concurrent calls to the same slow service.

4. **Latency bottleneck**: individual requests are slow (e.g., one query takes 2s). **Throughput bottleneck**: individual requests are fast but the system can't handle enough of them (e.g., each request takes 10ms but the server can only handle 100 concurrent). Example: Redis → low latency (sub-ms) but throughput-bottlenecked if single-threaded and receiving 500K ops/sec.
