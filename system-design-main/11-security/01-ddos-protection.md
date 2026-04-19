# 🛡️ DDoS Protection

---

## 1. Simple Explanation (Beginner Level)

A **DDoS (Distributed Denial of Service)** attack floods your servers with so much fake traffic that real users can't access your service. It's like 10,000 fake customers blocking the entrance to a shop so real customers can't get in.

```
Normal Traffic:                    DDoS Attack:
10 users → Server → responds      1,000,000 bots → Server → CRASHED
                                   (server overwhelmed, real users blocked)
```

> 📚 Cross-reference: [networking/07-security/04-ddos-protection.md](../../networking/07-security/04-ddos-protection.md)

---

## 2. Real-World Analogy

| Physical World | DDoS Attack |
|---|---|
| Flash mob blocks store entrance | Bot traffic floods your servers |
| Prank callers flood phone lines | SYN flood exhausts TCP connections |
| Fake orders overwhelm kitchen | Application-layer requests exhaust resources |
| Security guards filter crowd | Rate limiting + WAF filter traffic |
| Multiple entrances | Multiple edge servers / CDN absorb attack |

---

## 3. Technical Working (Step-by-Step)

### Types of DDoS Attacks

```
┌──────────────────────────────────────────────────────┐
│              DDoS ATTACK TYPES                        │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Layer 3/4 (Network/Transport):                      │
│  ├── SYN Flood: millions of half-open TCP connects   │
│  ├── UDP Flood: massive UDP packets overwhelm        │
│  ├── ICMP Flood: ping of death                       │
│  └── Amplification: spoof source, reflect traffic    │
│      (e.g., 1 MB request → 100 MB response)          │
│                                                      │
│  Layer 7 (Application):                              │
│  ├── HTTP Flood: millions of GET/POST requests       │
│  ├── Slowloris: keep connections open, exhaust pool  │
│  ├── API abuse: heavy endpoints hit repeatedly       │
│  └── Credential stuffing: brute force logins         │
│                                                      │
│  Hardest to detect: L7 attacks (look like real users)│
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Defense Architecture

```
Internet (attack traffic + legitimate traffic)
    │
    ▼
┌── CDN / Edge (CloudFlare/CloudFront) ──────────┐
│  Absorb L3/L4 attacks (massive bandwidth)      │
│  Global anycast: spread attack across 300+ PoPs│
│  Filter known bad IPs                          │
└────────────────────┬───────────────────────────┘
                     │ (filtered traffic)
                     ▼
┌── WAF (Web Application Firewall) ──────────────┐
│  Block L7 attacks (SQL injection, XSS)         │
│  Rate limiting by IP/path                      │
│  Bot detection (CAPTCHA challenges)             │
│  Geo-blocking (block traffic from countries)    │
└────────────────────┬───────────────────────────┘
                     │ (clean traffic)
                     ▼
┌── Load Balancer ───────────────────────────────┐
│  Distribute across healthy servers             │
│  Connection limits per source IP               │
│  SSL termination (prevent SSL floods)          │
└────────────────────┬───────────────────────────┘
                     │
                     ▼
┌── Application Servers ─────────────────────────┐
│  Rate limiting (per user/API key)              │
│  Request validation                            │
│  Circuit breakers                              │
└────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | DDoS Protection |
|---|---|
| **Cloudflare** | Protects 20% of all websites, handles 100+ Tbps attacks |
| **AWS Shield** | Standard (free, L3/L4) + Advanced ($3K/month, L7 + support) |
| **GitHub** | Survived 1.35 Tbps attack in 2018 (memcached amplification) |
| **Gaming** | Constant DDoS target, custom protections per game server |
| **Banks** | Multi-layer: ISP-level + CDN + WAF + on-premise appliances |

---

## 5. Practical Example

### Rate Limiting in Node.js
```javascript
const express = require('express');
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const Redis = require('ioredis');

const app = express();
const redis = new Redis();

// Global rate limit: 100 requests per 15 minutes per IP
const globalLimiter = rateLimit({
  store: new RedisStore({ sendCommand: (...args) => redis.call(...args) }),
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: { error: 'Too many requests, please try again later' },
  standardHeaders: true,
  keyGenerator: (req) => req.ip,
});

// Strict limit for login (prevent brute force)
const loginLimiter = rateLimit({
  store: new RedisStore({ sendCommand: (...args) => redis.call(...args) }),
  windowMs: 15 * 60 * 1000,
  max: 5,
  message: { error: 'Too many login attempts. Try after 15 minutes.' },
  keyGenerator: (req) => `login:${req.ip}:${req.body.email}`,
});

// Request size limits (prevent payload-based attacks)
app.use(express.json({ limit: '1mb' }));
app.use(express.urlencoded({ limit: '1mb', extended: true }));

// Connection timeout (prevent Slowloris)
const server = app.listen(3000);
server.setTimeout(30000);       // 30 second timeout
server.keepAliveTimeout = 65000;
server.headersTimeout = 66000;

app.use(globalLimiter);
app.post('/api/auth/login', loginLimiter, loginHandler);

// Block suspicious patterns
app.use((req, res, next) => {
  const suspicious = [
    req.headers['user-agent'] === '',
    req.headers['user-agent'] && req.headers['user-agent'].includes('bot'),
    req.url.includes('../'),
    req.url.includes('wp-admin'),
  ];
  
  if (suspicious.some(Boolean)) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  next();
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No rate limiting on APIs | Always rate limit, especially auth endpoints |
| Rate limiting only in app (not edge) | Rate limit at CDN/WAF level first, then app level |
| Exposing origin server IP | Hide origin behind CDN, change IP if leaked |
| No connection timeouts | Set request/header timeouts to prevent Slowloris |
| Blocking by IP only | Use fingerprinting — attackers rotate IPs |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│              DDoS PROTECTION                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  L3/L4 attacks: Volume-based (SYN flood, UDP flood)     │
│  → Defend with: CDN absorption, ISP filtering           │
│                                                         │
│  L7 attacks: Application-level (HTTP flood, Slowloris)  │
│  → Defend with: WAF, rate limiting, bot detection       │
│                                                         │
│  Defense layers:                                        │
│  1. CDN/Edge (absorb volume)                            │
│  2. WAF (filter application attacks)                    │
│  3. Load Balancer (distribute, limit connections)       │
│  4. Application (rate limit, validate, timeout)         │
│                                                         │
│  Key: Defense in depth — no single layer is enough      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What's the difference between L3/L4 and L7 DDoS attacks? Which is harder to defend?**
2. **How does a CDN like Cloudflare absorb a 1 Tbps DDoS attack?**
3. **Design a rate limiting strategy for an e-commerce API with auth, products, and checkout endpoints.**
4. **What is a Slowloris attack and why is it effective against Apache but not Nginx?**
5. **Your origin server's IP gets leaked. What immediate steps do you take?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** L3/L4: Raw volume attacks (SYN/UDP floods). Easy to detect (abnormal packet volume) but hard to absorb (need massive bandwidth). L7: Application-level (HTTP requests that look legitimate). Hard to detect — each request looks like a real user. But easier to absorb per-request. L7 is harder to defend because you can't distinguish attack from real users without intelligence (rate patterns, fingerprinting, CAPTCHAs).

**2.** Cloudflare has 300+ data centers globally (anycast). A 1 Tbps attack gets distributed: each PoP absorbs ~3-5 Gbps. Each PoP has scrubbing infrastructure that filters known-bad traffic patterns, drops malformed packets, and applies rate limits. The origin server sees only clean traffic. The key is having more bandwidth than the attacker.

**3.** Rate limiting strategy: Auth: 5 login attempts per 15 min per IP+email (brute force protection). Products: 100 requests per minute per IP (browsing). Search: 30 requests per minute per IP (expensive queries). Checkout: 10 per hour per user (prevent fraud). Admin API: 20 per minute per API key. Implement at CDN level (first defense) + app level (granular control). Use Redis for distributed rate limiting across multiple servers.

**4.** Slowloris opens connections to the server and sends HTTP headers very slowly (1 byte every 10 seconds), keeping connections alive indefinitely. Apache uses one thread per connection — 1000 Slowloris connections exhaust all threads, no real users can connect. Nginx uses event-driven architecture (like Node.js) — one thread handles thousands of connections. Slow connections don't block others. Also: Nginx's `client_header_timeout` closes slow connections.

**5.** Immediate steps: (1) Change the origin server IP (spin up new server, migrate), (2) Ensure DNS only points to CDN IPs (not origin), (3) Block all traffic not from CDN IP ranges (Security Group), (4) Enable AWS Shield / Cloudflare proxy, (5) Audit how IP leaked (DNS history, email headers, subdomains resolving to origin), (6) Set up monitoring for direct origin access.

</details>

---

*Next: [07-auto-scaling.md](./07-auto-scaling.md)*
