# 🔄 HTTP Connection Lifecycle

---

## 1. Simple Explanation

Every API call, every page load, every webhook — they all go through the HTTP connection lifecycle. Understanding how connections are established, maintained, and reused determines whether your system handles 100 or 100,000 requests per second.

```
The expensive part isn't the data transfer — it's the SETUP.
TCP handshake + TLS handshake = 2-3 round trips BEFORE any data moves.
Connection reuse is the single most impactful network optimization.
```

---

## 2. Real-World Analogy

| Phase | Analogy |
|---|---|
| TCP handshake | Phone ringing + person picks up ("Hello?" "Hi, it's me" "Oh hey!") |
| TLS handshake | Verifying identity ("Can you prove you're from the bank?" "Here's my badge") |
| HTTP request | The actual conversation ("I need my account balance") |
| Keep-alive | Staying on the line for follow-up questions |
| Connection pooling | Having a dedicated phone line always connected |

---

## 3. Technical Deep Dive

### Full Connection Lifecycle

```
┌──────────────────────────────────────────────────────────┐
│           HTTP/S CONNECTION LIFECYCLE                      │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. DNS Resolution (0-120ms)                              │
│     domain → IP address                                  │
│                                                          │
│  2. TCP 3-Way Handshake (1 RTT)                           │
│     Client──SYN──→Server                                 │
│     Client←SYN+ACK─Server                                │
│     Client──ACK──→Server                                 │
│                                                          │
│  3. TLS 1.3 Handshake (1 RTT)                             │
│     ClientHello──→Server                                 │
│     ←──ServerHello+Cert+Finished                         │
│     Client──Finished──→Server                            │
│     (TLS 1.2 = 2 RTTs)                                    │
│                                                          │
│  4. HTTP Request/Response (1+ RTT)                        │
│     Request headers + body → Server                      │
│     ← Response headers + body                            │
│                                                          │
│  5. Connection Decision:                                  │
│     ├── Keep-Alive → reuse for next request (skip 1-3)   │
│     └── Close → TCP FIN handshake                        │
│                                                          │
│  FIRST REQUEST:  DNS + TCP + TLS + HTTP = 3-4 RTTs       │
│  NEXT REQUESTS:  HTTP only = 1 RTT (with keep-alive)     │
└──────────────────────────────────────────────────────────┘
```

### TCP Slow Start — The Hidden Performance Killer

```
TCP doesn't blast data at full speed immediately.
It starts slow and ramps up (congestion control).

Initial congestion window: ~14 KB (10 TCP segments)

Request 1: Can send 14 KB immediately
            ↓ (ACK received, window doubles)
            Can send 28 KB
            ↓ (ACK received)
            Can send 56 KB
            ...until bandwidth is saturated or loss occurs

Impact on system design:
├── First response should be < 14 KB for fastest delivery
├── Critical CSS and above-the-fold HTML should fit in 14 KB
├── API responses grow in transfer speed over the connection
└── Connection reuse avoids restarting slow start!

Connection reuse: window is already "warm" (large)
New connection: starts from scratch at 14 KB
```

### HTTP/1.1 vs HTTP/2 vs HTTP/3

```
HTTP/1.1:
┌───────────┐     ┌───────────┐
│  Request 1 │────→│ Response 1│     One at a time per connection
│  Request 2 │wait │           │     (head-of-line blocking)
│  Request 3 │wait │           │     Browsers: 6 parallel connections
└───────────┘     └───────────┘

HTTP/2:
┌───────────┐     ┌───────────┐
│ Stream 1   │────→│ Response 1│     Multiplexed on ONE connection
│ Stream 2   │────→│ Response 2│     Binary framing
│ Stream 3   │────→│ Response 3│     Header compression (HPACK)
└───────────┘     └───────────┘     Server push
                                    ⚠️ TCP HOL blocking remains

HTTP/3 (QUIC):
┌───────────┐     ┌───────────┐
│ Stream 1   │────→│ Response 1│     UDP-based (no TCP HOL)
│ Stream 2   │────→│ Response 2│     0-RTT resumption
│ Stream 3   │────→│ Response 3│     Built-in TLS 1.3
└───────────┘     └───────────┘     Connection migration (mobile!)
```

### Connection Pooling

```
PURPOSE: Avoid repeated TCP + TLS handshake overhead.

Without pooling (5 sequential requests):
  5 × (TCP + TLS + HTTP) = 5 × 3 RTTs = 15 RTTs

With pooling:
  First: TCP + TLS + HTTP = 3 RTTs
  Next 4: HTTP only = 4 × 1 RTT = 4 RTTs
  Total = 7 RTTs (53% reduction!)

Pool configuration:
  ┌──────────────────────────────────┐
  │  Connection Pool Settings        │
  │  max_connections:    20          │ ← Max open connections
  │  min_idle:           5           │ ← Keep warm connections
  │  idle_timeout:       30s         │ ← Close idle after 30s
  │  connection_timeout: 2s          │ ← Error if can't get one
  │  max_lifetime:       300s        │ ← Recycle connections
  └──────────────────────────────────┘

Rule of thumb for DB pool size: (CPU cores × 2) + 1
  4 cores → max 9 connections (not 100!)
  More connections = more context switching = slower
```

---

## 4. Where Used in Real Systems?

| Optimization | Where |
|---|---|
| Connection pooling | Every production web app (PgBouncer, HikariCP) |
| HTTP/2 | gRPC (all Google internal), most CDNs |
| HTTP/3 | YouTube, Google Search, Cloudflare (30%+ of web) |
| TLS session resumption | Any HTTPS service wanting lower latency |
| TCP Fast Open | Linux servers with repeat clients |

---

## 5. Practical Example

```javascript
// Measuring connection phases
const { execSync } = require('child_process');

// Measure each phase of HTTPS connection
const output = execSync(`curl -w "\\n\
DNS:     %{time_namelookup}s\\n\
TCP:     %{time_connect}s\\n\
TLS:     %{time_appconnect}s\\n\
TTFB:    %{time_starttransfer}s\\n\
Total:   %{time_total}s\\n" \
-o /dev/null -s "https://api.github.com"`).toString();

console.log(output);

// Database connection pooling (PostgreSQL)
const { Pool } = require('pg');
const pool = new Pool({
  max: 10,                    // (CPUs * 2) + 1
  idleTimeoutMillis: 30000,   // Close idle after 30s
  connectionTimeoutMillis: 2000, // Error if pool exhausted
});

// Pool automatically manages connections
async function getUser(id) {
  const { rows } = await pool.query(
    'SELECT * FROM users WHERE id = $1', [id]
  );
  return rows[0];
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| New DB connection per request | Use connection pool — setup is 5-50ms vs <1ms from pool |
| Pool size = 1000 on 4-core server | Optimal: (cores × 2) + 1 ≈ 9. More = slower |
| Not using HTTP/2 between services | gRPC/HTTP2 saves connections with multiplexing |
| Ignoring TCP slow start | First response ≤ 14KB for fastest delivery |
| Short keep-alive timeouts | Keep connections warm for frequently used upstreams |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────┐
│  New HTTPS connection: 3-4 RTTs overhead    │
│  Reused connection: 1 RTT (just HTTP)       │
│  Connection pooling is essential             │
│                                             │
│  HTTP/1.1: 1 request per connection          │
│  HTTP/2: multiplexed, binary, compressed     │
│  HTTP/3: UDP, no HOL blocking, 0-RTT        │
│                                             │
│  DB pool size: (CPU cores × 2) + 1          │
│  TCP slow start: first 14KB is fast         │
└─────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why does a fresh HTTPS connection to a cross-continent server take ~500ms before any data is sent?**
2. **Your Node.js service opens a new PostgreSQL connection for each request (500 QPS). What happens? How do you fix it?**
3. **Explain TCP head-of-line blocking in HTTP/2 and how HTTP/3 solves it.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** DNS (~50ms) + TCP handshake (1 RTT = ~150ms) + TLS 1.3 (1 RTT = ~150ms) + HTTP request (1 RTT = ~150ms) = ~500ms. Each RTT at 150ms cross-continent. Fix: CDN (reduce distance), connection reuse (skip TCP+TLS), TLS session tickets (0-RTT resumption).

**2.** PostgreSQL max_connections defaults to 100. At 500 QPS you're creating/closing 500 connections/sec, each with ~5ms overhead. You'll exhaust max_connections, see "too many connections" errors, and each connection consumes ~10MB RAM. Fix: Use a connection pool (max 10-20 connections). Use PgBouncer for connection multiplexing across multiple app instances.

**3.** HTTP/2 multiplexes streams over ONE TCP connection. If a TCP packet is lost, TCP blocks ALL data until retransmission — even packets for other HTTP/2 streams that arrived fine. HTTP/3 uses QUIC (UDP-based) with independent streams. Lost packet in stream A doesn't block stream B.

</details>

---

*Next: [04-network-failure-modes.md](./04-network-failure-modes.md)*
