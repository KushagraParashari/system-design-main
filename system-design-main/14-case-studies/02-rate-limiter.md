# 🚦 Rate Limiter Design

---

## 1. Simple Explanation (Beginner Level)

**Rate Limiter** = A system that controls how many requests a user/IP can make in a given time window. Like a bouncer at a club — only lets a certain number of people in per hour.

```
Without rate limiter:
  User → sends 10,000 requests/second → server crashes 💥

With rate limiter:
  User → sends 10,000 requests/second → 
  Rate limiter: "Only 100/min allowed" → 
  Allows 100, rejects 9,900 with HTTP 429 ✅
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Rate limiter** | Toll booth — only X cars per minute |
| **Token bucket** | Bucket with tokens; each request takes 1 token; tokens refill over time |
| **Sliding window** | Restaurant: "max 50 guests per hour" — counted on a rolling basis |
| **Fixed window** | "Max 100 requests between 2:00-2:01" |
| **HTTP 429** | "Too Many Requests" — the bouncer saying "come back later" |
| **Distributed rate limiting** | Multiple toll booths sharing one counter (Redis) |

---

## 3. Technical Working (Step-by-Step)

### Rate Limiting Algorithms

```
┌──────────────────────────────────────────────────────────┐
│       1. TOKEN BUCKET                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Bucket capacity: 10 tokens                              │
│  Refill rate: 2 tokens/second                            │
│                                                          │
│  Time 0: [● ● ● ● ● ● ● ● ● ●]  10 tokens             │
│  Request → take 1 token → 9 tokens left                  │
│  Request → take 1 token → 8 tokens left                  │
│  ...                                                     │
│  Request → take 1 token → 0 tokens left                  │
│  Request → REJECTED (no tokens)                          │
│                                                          │
│  After 1 sec: 2 new tokens added → 2 tokens              │
│  Request → allowed → 1 token left                        │
│                                                          │
│  ✅ Allows bursts (up to bucket capacity)                │
│  ✅ Smooth rate over time                                │
│  ✅ Used by: AWS API Gateway, Stripe                     │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       2. SLIDING WINDOW LOG                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Keep a log of all request timestamps                    │
│  Window: 1 minute, Limit: 5                              │
│                                                          │
│  Timestamps: [2:00:10, 2:00:20, 2:00:30, 2:00:40, 2:00:50] │
│  New request at 2:01:05:                                 │
│  → Remove timestamps older than 2:00:05                  │
│  → [2:00:10, 2:00:20, 2:00:30, 2:00:40, 2:00:50]        │
│  → Count: 5 → REJECTED                                  │
│                                                          │
│  New request at 2:01:15:                                 │
│  → Remove timestamps older than 2:00:15                  │
│  → [2:00:20, 2:00:30, 2:00:40, 2:00:50]                 │
│  → Count: 4 → ALLOWED ✅ (add 2:01:15)                  │
│                                                          │
│  ✅ Most accurate, no edge-case leaks                    │
│  ❌ Memory intensive (stores all timestamps)             │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       3. SLIDING WINDOW COUNTER                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Combine fixed window + weighted previous window         │
│  Window: 1 minute, Limit: 100                            │
│                                                          │
│  2:00-2:01 window: 80 requests                           │
│  2:01-2:02 window: 30 requests (so far)                  │
│  Current time: 2:01:20 (33% into current window)         │
│                                                          │
│  Estimated count = prev × (1 - overlap%) + current       │
│                  = 80 × (1 - 0.33) + 30                  │
│                  = 53.6 + 30 = 83.6                      │
│                                                          │
│  83.6 < 100 → ALLOWED ✅                                │
│                                                          │
│  ✅ Memory efficient (only 2 counters)                   │
│  ✅ Good accuracy                                       │
│  ✅ Used by: Cloudflare                                  │
│                                                          │
├──────────────────────────────────────────────────────────┤
│       4. FIXED WINDOW COUNTER                             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Window: 1 minute, Limit: 100                            │
│  Counter resets at each window boundary                   │
│                                                          │
│  2:00:00 → counter = 0                                   │
│  2:00:30 → counter = 100 → next request REJECTED         │
│  2:01:00 → counter resets to 0 → ALLOWED                 │
│                                                          │
│  ⚠️ Edge problem: 100 requests at 2:00:59 +              │
│     100 requests at 2:01:01 = 200 in 2 seconds!          │
│                                                          │
│  ✅ Simple, memory efficient                             │
│  ❌ Burst at window boundaries                           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Distributed Rate Limiter Architecture

```
┌──────────────────────────────────────────────────────────┐
│       DISTRIBUTED RATE LIMITER                            │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Client → Load Balancer → API Server 1 ─┐               │
│                            API Server 2 ─┤→ Redis        │
│                            API Server 3 ─┘  (shared      │
│                                              counter)    │
│                                                          │
│  Why Redis?                                              │
│  ├── In-memory = fast (<1ms)                             │
│  ├── Atomic operations (INCR, EXPIRE)                    │
│  ├── Shared across all API servers                       │
│  ├── TTL support (auto-reset windows)                    │
│  └── Lua scripts for atomic compound operations          │
│                                                          │
│  Redis Key Design:                                       │
│  rate_limit:{user_id}:{window}                           │
│  rate_limit:user-123:2025-01-15T14:30                    │
│                                                          │
│  Headers returned to client:                             │
│  X-RateLimit-Limit: 100                                  │
│  X-RateLimit-Remaining: 73                               │
│  X-RateLimit-Reset: 1705312200 (unix timestamp)          │
│  Retry-After: 30 (seconds, on 429)                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Rate Limiting Rules

```
┌──────────────────────────────────────────────────────────┐
│       RATE LIMITING RULES                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Level 1 — Per IP:                                       │
│  "Max 1000 requests/min from any IP"                     │
│  Protects against: DDoS, web scraping                    │
│                                                          │
│  Level 2 — Per User:                                     │
│  "Max 100 API calls/min per authenticated user"          │
│  Protects against: Abusive users                         │
│                                                          │
│  Level 3 — Per Endpoint:                                 │
│  "POST /login: max 5 attempts/min"                       │
│  "GET /search: max 30/min"                               │
│  Protects against: Brute force, expensive queries        │
│                                                          │
│  Level 4 — Per API Key / Tier:                           │
│  "Free tier: 100/day, Pro: 10,000/day, Enterprise: ∞"   │
│  Monetization + fair usage                               │
│                                                          │
│  Level 5 — Global:                                       │
│  "Max 1M requests/min total across all users"            │
│  Protects against: System overload                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | Rate Limiting Strategy |
|---|---|
| **Twitter/X API** | 15 requests per 15 min per endpoint per user |
| **GitHub API** | 5000/hour (authenticated), 60/hour (unauthenticated) |
| **Stripe** | 100 reads/sec, 100 writes/sec per API key |
| **AWS API Gateway** | Token bucket, configurable per API |
| **Cloudflare** | Sliding window counter at edge |

---

## 5. Practical Example

### Complete Rate Limiter (Node.js + Redis)
```javascript
const Redis = require('ioredis');
const express = require('express');

const redis = new Redis(process.env.REDIS_URL);
const app = express();

// ========== TOKEN BUCKET ALGORITHM ==========

class TokenBucketLimiter {
  constructor(redis, { maxTokens = 10, refillRate = 1, refillInterval = 1000 } = {}) {
    this.redis = redis;
    this.maxTokens = maxTokens;
    this.refillRate = refillRate;         // tokens per interval
    this.refillInterval = refillInterval; // ms
  }

  async isAllowed(key) {
    const luaScript = `
      local key = KEYS[1]
      local max_tokens = tonumber(ARGV[1])
      local refill_rate = tonumber(ARGV[2])
      local refill_interval = tonumber(ARGV[3])
      local now = tonumber(ARGV[4])
      
      local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
      local tokens = tonumber(bucket[1])
      local last_refill = tonumber(bucket[2])
      
      -- Initialize bucket if new
      if tokens == nil then
        tokens = max_tokens
        last_refill = now
      end
      
      -- Refill tokens
      local elapsed = now - last_refill
      local refills = math.floor(elapsed / refill_interval)
      if refills > 0 then
        tokens = math.min(max_tokens, tokens + refills * refill_rate)
        last_refill = last_refill + refills * refill_interval
      end
      
      -- Try to consume a token
      local allowed = 0
      if tokens > 0 then
        tokens = tokens - 1
        allowed = 1
      end
      
      -- Save state
      redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
      redis.call('EXPIRE', key, math.ceil(max_tokens / refill_rate * refill_interval / 1000) + 10)
      
      return { allowed, tokens }
    `;

    const now = Date.now();
    const result = await this.redis.eval(
      luaScript, 1, `ratelimit:${key}`,
      this.maxTokens, this.refillRate, this.refillInterval, now
    );

    return {
      allowed: result[0] === 1,
      remaining: result[1],
      limit: this.maxTokens,
    };
  }
}

// ========== SLIDING WINDOW COUNTER ==========

class SlidingWindowLimiter {
  constructor(redis, { limit = 100, windowMs = 60000 } = {}) {
    this.redis = redis;
    this.limit = limit;
    this.windowMs = windowMs;
  }

  async isAllowed(key) {
    const luaScript = `
      local key = KEYS[1]
      local limit = tonumber(ARGV[1])
      local window = tonumber(ARGV[2])
      local now = tonumber(ARGV[3])
      
      -- Current and previous window
      local current_window = math.floor(now / window)
      local previous_window = current_window - 1
      local current_key = key .. ':' .. current_window
      local previous_key = key .. ':' .. previous_window
      
      -- Get counts
      local current_count = tonumber(redis.call('GET', current_key) or '0')
      local previous_count = tonumber(redis.call('GET', previous_key) or '0')
      
      -- Calculate weighted count
      local elapsed_in_window = (now % window) / window
      local weighted_count = previous_count * (1 - elapsed_in_window) + current_count
      
      if weighted_count >= limit then
        return { 0, math.ceil(limit - weighted_count), math.ceil(window / 1000 * (1 - elapsed_in_window)) }
      end
      
      -- Increment current window
      redis.call('INCR', current_key)
      redis.call('EXPIRE', current_key, math.ceil(window / 1000) * 2)
      
      return { 1, math.ceil(limit - weighted_count - 1), 0 }
    `;

    const now = Date.now();
    const result = await this.redis.eval(
      luaScript, 1, `ratelimit:sw:${key}`,
      this.limit, this.windowMs, now
    );

    return {
      allowed: result[0] === 1,
      remaining: Math.max(0, result[1]),
      retryAfter: result[2],
    };
  }
}

// ========== MIDDLEWARE ==========

function rateLimitMiddleware(limiter, keyFn) {
  return async (req, res, next) => {
    const key = keyFn(req);
    const result = await limiter.isAllowed(key);

    // Set rate limit headers
    res.setHeader('X-RateLimit-Limit', limiter.limit || limiter.maxTokens);
    res.setHeader('X-RateLimit-Remaining', result.remaining);

    if (!result.allowed) {
      res.setHeader('Retry-After', result.retryAfter || 60);
      return res.status(429).json({
        error: 'Too Many Requests',
        message: 'Rate limit exceeded. Please try again later.',
        retryAfter: result.retryAfter || 60,
      });
    }

    next();
  };
}

// ========== USAGE ==========

// General API rate limit: 100 requests per minute per user
const generalLimiter = new SlidingWindowLimiter(redis, { limit: 100, windowMs: 60000 });

// Login rate limit: 5 attempts per minute per IP
const loginLimiter = new SlidingWindowLimiter(redis, { limit: 5, windowMs: 60000 });

// Premium API: token bucket with burst
const premiumLimiter = new TokenBucketLimiter(redis, { 
  maxTokens: 50,      // Burst up to 50
  refillRate: 10,      // 10 tokens per second steady state
  refillInterval: 1000 
});

// Apply to routes
app.use('/api/', rateLimitMiddleware(generalLimiter, (req) => `user:${req.user?.id || req.ip}`));
app.post('/api/login', rateLimitMiddleware(loginLimiter, (req) => `login:${req.ip}`));
app.use('/api/premium/', rateLimitMiddleware(premiumLimiter, (req) => `premium:${req.user?.id}`));

app.get('/api/data', (req, res) => {
  res.json({ message: 'Here is your data!' });
});

app.listen(3000, () => console.log('Server on :3000'));
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Rate limiting only by IP (shared IPs, VPNs) | Combine IP + User ID + API key |
| Using fixed window (allows burst at boundary) | Use sliding window or token bucket |
| Rate limiter on each server (not shared) | Use Redis/centralized store for distributed limiting |
| No rate limit headers in response | Always include X-RateLimit-* and Retry-After |
| Same limit for all endpoints | Different limits: login (strict), read (generous) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│          RATE LIMITER                                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Algorithms:                                             │
│  ├── Token Bucket: burst allowed, smooth refill ⭐       │
│  ├── Sliding Window Counter: accurate, memory efficient  │
│  ├── Sliding Window Log: most accurate, memory heavy     │
│  └── Fixed Window: simple but boundary burst issue       │
│                                                          │
│  Architecture:                                           │
│  ├── Redis for distributed counter (atomic, fast)        │
│  ├── Lua scripts for atomic multi-step operations        │
│  └── Edge rate limiting (Cloudflare, API Gateway)        │
│                                                          │
│  Response:                                               │
│  ├── 429 Too Many Requests                               │
│  ├── X-RateLimit-Limit, Remaining, Reset headers         │
│  └── Retry-After header                                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Compare token bucket vs sliding window counter — when to use which?**
2. **How do you rate limit in a distributed system with 10 API servers?**
3. **Design rate limiting for a SaaS API with free/pro/enterprise tiers.**
4. **What's the fixed window boundary burst problem and how do you solve it?**
5. **How would you rate limit WebSocket connections (not just HTTP)?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Token bucket: Best when you want to allow bursts. Example: user normally sends 10 req/min but occasionally needs 50 in a burst (uploading photos). Configurable burst (bucket size) + sustained rate (refill rate). Slightly more complex. Sliding window counter: Best for strict, even rate limiting. Example: API quota "100 requests per minute" — should be evenly distributed. Simpler to understand, less memory (2 counters vs bucket state). More accurate near window boundaries than fixed window. Recommendation: Token bucket for user-facing APIs (flexible), sliding window for server-to-server APIs (strict quotas).

**2.** Distributed rate limiting: Problem: 10 API servers, user's requests go to different servers. If each server has its own counter, user gets 10x the limit. Solution: Centralized counter in Redis. All servers check/increment the same Redis key. Use Lua scripts for atomicity (read + increment in one command). Redis latency: <1ms (fast enough for inline middleware). Fallback: if Redis is down, allow requests (fail-open) or deny (fail-closed) — depends on policy. Alternative: local counters + periodic sync (less accurate but survives Redis outages). Sync every 1 second, accept ±10% inaccuracy.

**3.** SaaS API rate limiting: Tiers: Free (100 req/day, 10/min), Pro (10,000 req/day, 100/min), Enterprise (unlimited, 1,000/min). Implementation: (1) Look up user's tier from JWT or API key. (2) Apply tier-specific limits. (3) Use sliding window for daily limits, token bucket for per-minute (allow bursts). (4) Dashboard: show usage stats (consumed/remaining). (5) Overage: free → hard block. Pro → soft block with upgrade prompt. Enterprise → alert but don't block. (6) Store: daily counter in Redis (INCR + EXPIRE 86400), per-minute in token bucket. (7) Headers: include tier info, usage, reset time. (8) Webhook: notify when user hits 80% of limit.

**4.** Fixed window boundary burst: Window = 1 minute, Limit = 100. Scenario: 0 requests from 2:00:00-2:00:58. 100 requests at 2:00:59 (allowed, counter = 100). Counter resets at 2:01:00. 100 more requests at 2:01:01 (allowed, new window). Result: 200 requests in 2 seconds — double the intended rate! Solutions: (1) Sliding window counter: weighs previous window's count by overlap percentage (no clean boundary). (2) Sliding window log: tracks individual timestamps, always accurate. (3) Token bucket: refills gradually, no boundary concept. Most production systems use sliding window counter (Cloudflare's approach) as the best balance of accuracy and efficiency.

**5.** WebSocket rate limiting: WebSockets are persistent — you can't rate limit "connections per minute" the same way. Strategies: (1) Connection rate: limit new WS connections per IP/user (e.g., 5 new connections per minute). (2) Message rate: once connected, limit messages per second (e.g., 10 messages/sec). Use token bucket per connection — allows short bursts of messages. (3) Payload size: limit max message size (e.g., 64KB per message). (4) Bandwidth: limit total bytes/sec per user. (5) Implementation: middleware on the WS server that counts messages per connection. Store counter in-memory (per-connection, no need for Redis). (6) Backpressure: if client sends too fast, slow down reading from their socket (TCP backpressure). (7) Disconnect: after N violations, close the connection with a close code (e.g., 1008 Policy Violation).

</details>

---

*Next: [04-consistent-hashing.md](./04-consistent-hashing.md)*
