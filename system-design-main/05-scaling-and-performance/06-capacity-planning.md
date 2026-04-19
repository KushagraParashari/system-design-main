# 📊 Capacity Planning

---

## 1. Simple Explanation

Capacity planning answers: **"How many resources do I need to serve X users?"** It combines traffic estimation, resource measurement, and growth projection to ensure your system can handle expected load — plus a safety margin.

```
The formula:
  Traffic → Resource requirements → Infrastructure sizing → Cost

Example:
  10M DAU × 20 actions/day = 200M requests/day
  = 200M / 86400 sec ≈ 2,300 QPS average
  = 2,300 × 3 ≈ 7,000 QPS peak
  Each server handles 1,000 QPS → need 7 servers + 3 buffer = 10 servers
```

---

## 2. Real-World Analogy

**Wedding planner**: You need to figure out how many tables, chairs, plates, and staff you need. You know 200 guests are invited. You assume 80% attendance (160 people). Each table seats 8 → 20 tables. 3 courses × 160 = 480 plates. 1 server per 20 guests = 8 servers. You order 10% extra for safety.

---

## 3. Technical Deep Dive

### Back-of-Envelope Estimation Framework

```
STEP 1: Define scale
  DAU (Daily Active Users): 10M
  Actions per user per day: 20
  Read:Write ratio: 10:1

STEP 2: Calculate QPS  
  Total requests/day: 10M × 20 = 200M
  Average QPS: 200M / 86,400 ≈ 2,300
  Peak QPS: 2,300 × 3 = 7,000
  Write QPS: 7,000 / 11 ≈ 636
  Read QPS: 7,000 - 636 ≈ 6,364

STEP 3: Storage
  Average object size: 1 KB
  New objects per day: 200M × 0.1 (write ratio) = 20M
  Daily storage: 20M × 1KB = 20GB/day
  Yearly storage: 20GB × 365 = 7.3TB/year
  With replication (3x): 21.9TB/year

STEP 4: Bandwidth
  Incoming: 636 writes/sec × 1KB = 636KB/s ≈ 5 Mbps
  Outgoing: 6,364 reads/sec × 1KB = 6.2MB/s ≈ 50 Mbps

STEP 5: Memory (cache)
  Cache 20% of daily reads: 200M × 0.9 × 0.2 × 1KB = 36GB
  Redis instances needed: 36GB / 12GB per instance = 3 instances
```

### Key Numbers to Memorize

```
TIME:
  1 day   = 86,400 seconds ≈ 10^5
  1 month = 2.5 × 10^6 seconds
  1 year  = 3 × 10^7 seconds

STORAGE:
  1 char     = 1 byte (ASCII) / 2-4 bytes (UTF-8)
  1 tweet    = ~300 bytes
  1 metadata = ~1 KB
  1 photo    = 200 KB (compressed)
  1 min video= ~50 MB (720p)

SERVERS:
  Web server: 1K-10K QPS (depends on complexity)
  PostgreSQL: 10K-50K QPS (simple queries)
  Redis: 100K-300K ops/sec
  Kafka: 1M msgs/sec per broker
  Nginx: 10K-100K concurrent connections

RULES OF THUMB:
  Peak = 3x average
  80/20 rule: 20% of users generate 80% of traffic
  Replication overhead: 3x storage for fault tolerance
  Cache hit rate target: 90-95%
```

### Growth Projections

```
PLANNING HORIZONS:
  Short-term: 3-6 months (known traffic)
  Medium-term: 1-2 years (projected growth)
  Long-term: 3-5 years (strategic capacity)

GROWTH MODELS:
  Linear: +10K users/month → predictable, easy
  Exponential: 2x every 6 months → startup growth
  Step function: viral event → sudden 10x spike

HEADROOM FORMULA:
  Provision = Current × (1 + growth_rate)^years × safety_factor

  Example: 10 servers today, 50% annual growth, 1.3 safety
  Year 1: 10 × 1.5 × 1.3 = 20 servers
  Year 2: 10 × 2.25 × 1.3 = 30 servers
```

---

## 4. Real Systems

| Company | Scale | Planning Approach |
|---------|-------|-------------------|
| **Netflix** | 200M+ subscribers, 15% of global internet traffic | Capacity planning team, pre-provisions for new season launches |
| **Twitter** | 500M tweets/day, Super Bowl spikes ~4x normal | Pre-scales infrastructure before known events |
| **Amazon** | Peak event: Prime Day. Plans 6 months ahead, provisions 10x normal capacity |
| **Stack Overflow** | 1.3B monthly page views on ~9 servers | Proves you don't always need massive hardware — efficient code + caching |

---

## 5. Practical Code

```javascript
// Capacity planning calculator
function planCapacity({ dau, actionsPerUser, readWriteRatio, avgObjectSizeKB, cacheHitTarget }) {
  const totalRequestsPerDay = dau * actionsPerUser;
  const avgQPS = Math.ceil(totalRequestsPerDay / 86400);
  const peakQPS = avgQPS * 3;

  const writeRatio = 1 / (readWriteRatio + 1);
  const readRatio = readWriteRatio / (readWriteRatio + 1);

  const writeQPS = Math.ceil(peakQPS * writeRatio);
  const readQPS = Math.ceil(peakQPS * readRatio);

  const dailyStorageGB = (totalRequestsPerDay * writeRatio * avgObjectSizeKB) / (1024 * 1024);
  const yearlyStorageTB = (dailyStorageGB * 365) / 1024;

  const cacheMemoryGB = Math.ceil(
    (totalRequestsPerDay * readRatio * cacheHitTarget * avgObjectSizeKB) / (1024 * 1024)
  );

  const bandwidthOutMbps = (readQPS * avgObjectSizeKB * 8) / 1024;

  return {
    traffic: { avgQPS, peakQPS, writeQPS, readQPS },
    storage: {
      dailyGB: dailyStorageGB.toFixed(1),
      yearlyTB: yearlyStorageTB.toFixed(1),
      withReplication: (yearlyStorageTB * 3).toFixed(1) + ' TB'
    },
    cache: { memoryGB: cacheMemoryGB },
    bandwidth: { outboundMbps: bandwidthOutMbps.toFixed(1) },
    servers: {
      appServers: Math.ceil(peakQPS / 2000) + 2,  // 2000 QPS per server + buffer
      dbReadReplicas: Math.ceil(readQPS / 10000),   // 10K QPS per replica
      redisNodes: Math.ceil(cacheMemoryGB / 12)     // 12GB per Redis node
    }
  };
}

// Example: Instagram-scale photo sharing
const plan = planCapacity({
  dau: 10_000_000,
  actionsPerUser: 20,
  readWriteRatio: 10,
  avgObjectSizeKB: 1,
  cacheHitTarget: 0.2
});

console.log(JSON.stringify(plan, null, 2));
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Planning for average, not peak | System fails at peak when it matters most | Always plan for peak = 3x average, known events = 10x |
| Ignoring storage growth | "We have 2TB free" — gone in 3 months | Project storage for 2+ years, include replication overhead |
| Forgetting replication overhead | 1TB data with 3x replication = 3TB, not 1TB | Always multiply by replication factor |
| Not planning for failure | N servers for peak load → 1 dies → overloaded | Plan for N-1 (or N-2) servers handling peak load |
| Linear extrapolation for viral growth | "We grew 10% this month so 10% next month" | Use exponential model for growth-stage companies |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  QPS = DAU × actions / 86,400. Peak = 3x average      │
│  Storage = writes/day × size × 365 × replication       │
│  Cache = 20% of daily read data in memory               │
│  Bandwidth = QPS × object size × 8 for bits             │
│  Always provision for peak + safety margin (30%)        │
│  Plan for N-1 servers handling peak (fault tolerance)   │
│  Review and adjust every quarter                        │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Estimate the infrastructure for a URL shortener with 100M DAU: QPS, storage for 5 years, cache memory, and number of servers.

2. Your database can handle 15K QPS. Your current average load is 8K QPS. At what DAU does the database become the bottleneck, assuming 50% YoY growth?

3. Why is "plan for peak = 3x average" a common rule? When is this not enough?

4. You're designing a chat application expecting 50M DAU. Each user sends 40 messages/day (avg 200 bytes). Calculate daily storage, yearly bandwidth, and connection capacity needed.

---

## 9. Answer Key

1. **URL shortener**: Assumptions — 100M DAU, 1 new URL/user/day (write), 10 reads/URL/day (read). Write QPS: 100M/86400 ≈ 1,157 → peak 3,500. Read QPS: 1B/86400 ≈ 11,574 → peak 35,000. Storage per URL: ~500 bytes (short code + original URL + metadata). 5 years: 100M × 365 × 5 × 500B = 91TB (with 3x replication = 273TB). Cache: top 20% of daily URLs × 500B = 10GB. Servers: 35K read QPS / 5K per cache-fronted server = 7 servers + 3 buffer = 10.

2. **DB bottleneck**: Current 8K QPS at X DAU. With 50% growth: Year 1 = 12K, Year 2 = 18K. DB bottleneck (15K) hit ~18 months from now. Plan now: add read replicas or caching before month 15.

3. **3x rule**: Based on diurnal patterns — traffic is concentrated in 8 peak hours, not spread across 24. When it's not enough: viral events (10-100x), flash sales (50x), Super Bowl-type events (need event-specific planning).

4. **Chat app**: Messages/day = 50M × 40 = 2B. Storage/day = 2B × 200B = 400GB/day = 146TB/year. Bandwidth: 2B × 200B / 86400 = 4.6MB/s average, 14MB/s peak ≈ 112Mbps. Connections: if 30% online at once = 15M concurrent WebSocket connections. At 50K connections per server = 300 WebSocket servers.
