# 🌐 Systems Networking Primer

---

## 1. Simple Explanation

Every system design problem is fundamentally about **moving data between machines**. Before you design any system, you need to understand the physics and protocols that govern that movement — because they set hard constraints on what's possible.

This isn't a networking tutorial. You already know TCP/IP and HTTP. This is about the **numbers, trade-offs, and failure modes** that matter when designing production systems.

```
Three things that constrain every system design:

1. LATENCY   — How long data takes to get from A to B
2. BANDWIDTH — How much data you can move per second
3. RELIABILITY — Whether the data arrives at all

Every architecture decision is, at some level, about 
managing these three constraints.
```

---

## 2. Real-World Analogy

Think of networking like a highway system:

| Highway System | Networking |
|---|---|
| Speed limit (how fast one car goes) | **Latency** (time for one packet) |
| Number of lanes (how many cars at once) | **Bandwidth** (data per second) |
| Road construction / accidents | **Packet loss / failures** |
| Toll booths slowing traffic | **Processing at each hop** |
| Taking surface streets vs highway | **Routing decisions** |
| Distance between cities | **Physical speed-of-light constraint** |

You can't make a car go faster than the speed limit, but you can add more lanes (bandwidth) or build a closer warehouse (CDN). System design is about understanding which constraint to attack.

---

## 3. Technical Deep Dive

### Latency — The Numbers That Matter

These numbers should be **instinctive** for any systems engineer:

```
┌──────────────────────────────────────────────────────────────┐
│              LATENCY NUMBERS EVERY ENGINEER MUST KNOW         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  MEMORY & STORAGE                                            │
│  ├── L1 cache reference ..................... 1 ns            │
│  ├── L2 cache reference ..................... 4 ns            │
│  ├── Main memory (RAM) reference ........... 100 ns          │
│  ├── SSD random read ....................... 16 μs            │
│  ├── Read 1 MB from SSD .................... 49 μs            │
│  ├── HDD random seek ....................... 2-10 ms          │
│  └── Read 1 MB from HDD ................... 825 μs           │
│                                                              │
│  NETWORK                                                     │
│  ├── Same datacenter round trip ............ 0.5 ms           │
│  ├── Same availability zone ................ 0.1 ms           │
│  ├── Same region, different AZ ............. 1-2 ms           │
│  ├── Same continent, different region ...... 20-50 ms         │
│  ├── US West → US East .................... 60-80 ms          │
│  ├── US → Europe .......................... 100-150 ms         │
│  ├── US → Asia ............................ 150-250 ms         │
│  └── Satellite (LEO) ...................... 20-40 ms          │
│                                                              │
│  SYSTEM OPERATIONS                                           │
│  ├── Mutex lock/unlock ..................... 25 ns            │
│  ├── Compress 1 KB with Snappy ............. 3 μs            │
│  ├── Send 1 KB over 1 Gbps network ........ 10 μs            │
│  ├── Redis GET operation ................... 50-100 μs        │
│  ├── PostgreSQL simple query ............... 1-5 ms           │
│  ├── TLS handshake (TLS 1.3) .............. 1 RTT extra      │
│  └── DNS resolution (uncached) ............ 20-120 ms        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Key Insight**: RAM is ~100x faster than SSD, SSD is ~100x faster than HDD, and local network is ~100x faster than cross-continent.

### Bandwidth vs Throughput vs Latency

```
These are THREE DIFFERENT THINGS:

BANDWIDTH = Maximum theoretical data transfer rate
  → "The pipe is 10 Gbps wide"

THROUGHPUT = Actual data transfer rate achieved
  → "We're pushing 6 Gbps through the pipe"
  → Always less than bandwidth (overhead, congestion, protocol)

LATENCY = Time for a single unit of data to travel
  → "One packet takes 50ms to arrive"

CRITICAL: High bandwidth does NOT mean low latency!

Example: A truck carrying hard drives has enormous bandwidth
         (petabytes per trip) but terrible latency (hours).

Example: Satellite internet — 100 Mbps bandwidth, 600ms latency.

For system design:
├── Latency matters for: User-facing requests, real-time systems
├── Bandwidth matters for: Bulk data transfer, replication, backups
└── Throughput matters for: Sustained load, batch processing
```

### What Happens on Every HTTP Request

```
┌──────────────────────────────────────────────────────────────┐
│         ANATOMY OF AN HTTPS REQUEST (FIRST CONNECTION)       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. DNS Resolution ........................ 0-120ms           │
│     ├── Browser cache → OS cache → Resolver → Root → TLD    │
│     └── Cached? 0ms. Uncached? 20-120ms                     │
│                                                              │
│  2. TCP 3-Way Handshake ................... 1 RTT             │
│     ├── SYN → SYN-ACK → ACK                                 │
│     └── ~0.5ms local, ~150ms cross-continent                 │
│                                                              │
│  3. TLS 1.3 Handshake .................... 1 RTT              │
│     ├── ClientHello → ServerHello+Cert+Finished              │
│     └── TLS 1.2 was 2 RTTs — 1.3 saves a round trip         │
│                                                              │
│  4. HTTP Request .......................... 1 RTT             │
│     ├── Request headers + body sent                          │
│     └── Server processes + responds                          │
│                                                              │
│  5. Data Transfer ......................... varies            │
│     ├── TCP slow start ramps up transfer speed               │
│     └── First 14KB sent in initial window                    │
│                                                              │
│  TOTAL (first request, cross-continent, uncached DNS):       │
│  ≈ 120ms (DNS) + 150ms (TCP) + 150ms (TLS) + 150ms (HTTP)  │
│  ≈ 570ms minimum before first byte of response!              │
│                                                              │
│  TOTAL (subsequent request, keep-alive, TLS session):        │
│  ≈ 150ms (just the HTTP request-response)                    │
│                                                              │
│  TOTAL (same datacenter):                                    │
│  ≈ 1-5ms total                                               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Connection Pooling — Why It Matters

```
WITHOUT connection pooling:
  Every request: DNS + TCP + TLS + HTTP = 500ms+ overhead
  
  Request 1: ──[DNS]──[TCP]──[TLS]──[HTTP]──
  Request 2: ──[DNS]──[TCP]──[TLS]──[HTTP]──   ← repeated!
  Request 3: ──[DNS]──[TCP]──[TLS]──[HTTP]──   ← wasted time!

WITH connection pooling (Keep-Alive / HTTP/2):
  Request 1: ──[DNS]──[TCP]──[TLS]──[HTTP]──
  Request 2: ────────────────────────[HTTP]──   ← reuses connection
  Request 3: ────────────────────────[HTTP]──   ← reuses connection
  
  Pool maintains warm connections to frequently-used endpoints.
  
  ┌─────────────────────────────────────────┐
  │  Connection Pool (e.g., database)       │
  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐   │
  │  │Conn 1│ │Conn 2│ │Conn 3│ │Conn 4│   │ ← Pre-established
  │  │ BUSY │ │ IDLE │ │ BUSY │ │ IDLE │   │    connections
  │  └──────┘ └──────┘ └──────┘ └──────┘   │
  │                                         │
  │  New request → grabs idle connection    │
  │  No idle → waits (or creates new, up    │
  │             to pool max)                │
  │  Done → returns connection to pool      │
  └─────────────────────────────────────────┘
```

### HTTP/1.1 vs HTTP/2 vs HTTP/3

```
HTTP/1.1:
  ├── One request at a time per connection (head-of-line blocking)
  ├── Browsers open 6 parallel connections per domain
  ├── Text-based headers (repeated on every request)
  └── Workaround: domain sharding, sprite sheets

HTTP/2:
  ├── Multiplexed: multiple requests on ONE connection
  ├── Binary framing (smaller, faster to parse)
  ├── Header compression (HPACK)
  ├── Server push (server sends resources proactively)
  ├── Stream prioritization
  └── Still TCP underneath → TCP head-of-line blocking remains

HTTP/3 (QUIC):
  ├── Built on UDP instead of TCP
  ├── No TCP head-of-line blocking (streams are independent)
  ├── Built-in encryption (TLS 1.3 integrated)
  ├── 0-RTT connection resumption
  ├── Connection migration (survives IP changes — mobile!)
  └── Better performance on lossy networks

When to care about HTTP version in system design:
├── Service-to-service: HTTP/2 or gRPC (multiplexing saves connections)
├── Client-facing APIs: HTTP/2 minimum, HTTP/3 if mobile-heavy
├── Static assets: HTTP/3 + CDN (best mobile performance)
└── Internal microservices: gRPC (HTTP/2 + protobuf)
```

---

## 4. Where Used in Real Systems?

| Concept | Real-World Application |
|---|---|
| Latency budgets | Google: 200ms budget for search results page — every component gets a time slice |
| Connection pooling | Every web framework uses connection pools (PgBouncer for PostgreSQL, HikariCP for Java) |
| HTTP/2 multiplexing | gRPC uses HTTP/2 — all inter-service communication at Google |
| HTTP/3 / QUIC | YouTube, Google Search, Cloudflare — 30%+ of web traffic |
| CDN edge placement | Netflix: Open Connect boxes placed in ISP data centers (0 hops) |
| TCP tuning | Linux `sysctl` tuning at high-traffic companies (buffer sizes, backlog, keepalive) |

---

## 5. Practical Example

### Measuring Latency Components

```bash
# Measure every phase of an HTTPS request
curl -w "\
   DNS Lookup:  %{time_namelookup}s\n\
  TCP Connect:  %{time_connect}s\n\
TLS Handshake:  %{time_appconnect}s\n\
   TTFB:        %{time_starttransfer}s\n\
   Total:       %{time_total}s\n\
   Size:        %{size_download} bytes\n" \
  -o /dev/null -s "https://google.com"

# Example output:
#    DNS Lookup:  0.012s
#   TCP Connect:  0.025s
# TLS Handshake:  0.058s
#    TTFB:        0.089s
#    Total:       0.095s
#    Size:        14723 bytes
```

### Connection Pooling in Node.js

```javascript
const http = require('http');
const https = require('https');

// WITHOUT connection pooling (default agent)
// Each request opens a new TCP connection
async function withoutPool() {
  const start = Date.now();
  for (let i = 0; i < 10; i++) {
    await fetch('https://jsonplaceholder.typicode.com/posts/1');
  }
  console.log(`Without pool: ${Date.now() - start}ms for 10 requests`);
}

// WITH connection pooling (persistent agent with keep-alive)
const agent = new https.Agent({
  keepAlive: true,        // Reuse connections
  maxSockets: 10,         // Max parallel connections per host
  maxFreeSockets: 5,      // Max idle connections to keep
  timeout: 60000,         // Connection timeout
});

async function withPool() {
  const start = Date.now();
  for (let i = 0; i < 10; i++) {
    await fetch('https://jsonplaceholder.typicode.com/posts/1', {
      agent, // Reuse connection
    });
  }
  console.log(`With pool: ${Date.now() - start}ms for 10 requests`);
}

// Database connection pooling (PostgreSQL)
const { Pool } = require('pg');

const pool = new Pool({
  host: 'localhost',
  database: 'myapp',
  max: 20,                // Maximum connections in pool
  idleTimeoutMillis: 30000, // Close idle connections after 30s
  connectionTimeoutMillis: 2000, // Error if can't connect in 2s
});

// Every query grabs a connection from the pool
async function getUser(id) {
  // pool.query automatically acquires and releases connections
  const result = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
  return result.rows[0];
}

// For transactions, manually acquire a connection
async function transferMoney(fromId, toId, amount) {
  const client = await pool.connect(); // Acquire from pool
  try {
    await client.query('BEGIN');
    await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
    await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release(); // Return to pool — CRITICAL!
  }
}
```

### Bandwidth Estimation

```javascript
// Back-of-envelope bandwidth calculations

function estimateBandwidth({ 
  dailyActiveUsers, 
  requestsPerUserPerDay, 
  avgResponseSizeKB 
}) {
  const totalRequestsPerDay = dailyActiveUsers * requestsPerUserPerDay;
  const requestsPerSecond = Math.ceil(totalRequestsPerDay / 86400);
  const peakQPS = requestsPerSecond * 3; // 3x for peak
  
  const bandwidthMBps = (peakQPS * avgResponseSizeKB) / 1024;
  const bandwidthGbps = (bandwidthMBps * 8) / 1024;
  
  return {
    avgQPS: requestsPerSecond,
    peakQPS,
    bandwidthMBps: bandwidthMBps.toFixed(2),
    bandwidthGbps: bandwidthGbps.toFixed(3),
  };
}

// Example: Medium-sized social media app
console.log(estimateBandwidth({
  dailyActiveUsers: 10_000_000,  // 10M DAU
  requestsPerUserPerDay: 20,
  avgResponseSizeKB: 5,          // JSON API responses
}));
// { avgQPS: 2315, peakQPS: 6945, bandwidthMBps: '33.91', bandwidthGbps: '0.265' }
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| "Latency and bandwidth are the same thing" | Latency = time per trip. Bandwidth = volume per second. You can have high bandwidth with high latency (satellite) |
| "I'll just add more bandwidth to fix slow requests" | If the problem is latency (distance, round trips), more bandwidth won't help |
| Not accounting for TLS overhead | Every HTTPS connection adds 1-2 RTTs. This matters for short-lived connections |
| Opening a new DB connection per request | Use connection pools — connection setup is 5-50ms, pool retrieval is <1ms |
| Ignoring the 14KB initial window | TCP slow start means the first response chunk is limited to ~14KB. Keep critical content small |
| "Our internal services don't need HTTP/2" | Service-to-service calls benefit hugely from multiplexing, especially with many small requests |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────────┐
│           SYSTEMS NETWORKING PRIMER                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Latency = time for one packet round trip                   │
│  ├── Same AZ: 0.1ms | Same region: 1-2ms                   │
│  ├── Cross-continent: 100-250ms                             │
│  └── You CANNOT beat the speed of light                     │
│                                                             │
│  Bandwidth = data volume per second                         │
│  ├── Calculate: peak_QPS × response_size                    │
│  └── High bandwidth ≠ low latency                          │
│                                                             │
│  Connection reuse is critical                               │
│  ├── HTTP Keep-Alive saves TCP + TLS handshakes             │
│  ├── Connection pools for databases                         │
│  └── HTTP/2 multiplexing for services                       │
│                                                             │
│  Know the cost of every HTTPS request                       │
│  ├── DNS + TCP + TLS + HTTP = 500ms+ (first, uncached)      │
│  └── HTTP only = <1ms (pooled, same DC)                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **A request from your US-West server to a database in US-East takes 80ms RTT. You make 3 sequential database calls per API request. What's the minimum latency added by just the network? How would you reduce it?**

2. **Your service handles 50K QPS with average response size of 10KB. Calculate the bandwidth needed. Is a single 10 Gbps link sufficient?**

3. **Why does HTTP/2 still suffer from head-of-line blocking despite multiplexing? How does HTTP/3 solve this?**

4. **A developer sets the database connection pool size to 1000 on a server with 4 CPUs. Is this a good idea? Why or why not?**

5. **Your mobile app makes 12 API calls to render the home screen, each to different endpoints. How would you reduce the total latency?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Network latency alone: 3 × 80ms = 240ms. This is 240ms *minimum* added to every API request just from network round trips. To reduce: (1) Batch the 3 queries into 1 database call (stored procedure or single query with joins), (2) Move the database to the same region as the server, (3) Use read replicas in US-West, (4) Cache frequently accessed data in Redis (same AZ). The best answer is usually "colocate services with their data" — architecture decisions have more impact than network tuning.

**2.** Bandwidth = 50,000 QPS × 10 KB = 500,000 KB/s = 488 MB/s = ~3.9 Gbps. A single 10 Gbps link provides enough theoretical bandwidth, but you should provision for peak (3x = 11.7 Gbps) and never run links above 70% utilization. You'd need at least two 10 Gbps links. Also account for overhead (TCP headers, TLS, HTTP headers add ~5-10%).

**3.** HTTP/2 multiplexes streams over a single TCP connection. If a TCP packet is lost, TCP stops delivering ALL data on that connection until the lost packet is retransmitted — even packets for different HTTP/2 streams that were received successfully. This is TCP-level head-of-line blocking. HTTP/3 (QUIC) solves this by running on UDP and implementing its own reliability per-stream. A lost packet in stream A doesn't block stream B.

**4.** Terrible idea. Connections aren't free — each PostgreSQL connection consumes ~10MB of RAM (for work_mem, sort buffers, etc.). 1000 connections = 10GB of RAM just for connection state. More importantly, with 4 CPUs, only ~4 queries can execute truly in parallel. The rest wait. Optimal pool size for CPU-bound work: `connections = (CPU cores × 2) + 1`. For 4 CPUs: ~9 connections. With IO-heavy queries, maybe 20-30. Use PgBouncer for connection multiplexing if you have many application instances.

**5.** Several strategies: (1) **API aggregation / BFF**: Create a single `/api/home` endpoint that returns all data in one response — 1 round trip instead of 12. (2) **HTTP/2**: Multiplexing sends all 12 requests on a single connection simultaneously — latency = max(12 requests) instead of sum. (3) **GraphQL**: Single query that fetches exactly the data needed for the home screen. (4) **Prefetching**: Start fetching above-the-fold data first, below-the-fold data after initial render. (5) **Caching**: Cache the home feed response at the CDN edge with a short TTL.

</details>

---

*Next: [02-dns-and-service-discovery.md](./02-dns-and-service-discovery.md)*
