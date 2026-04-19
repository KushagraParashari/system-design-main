# 🚦 Rate Limiting & Throttling

---

## 1. Simple Explanation

Rate limiting controls **how many requests** a client can make in a given time window. Without it, a single client (or attacker) can monopolize your server, causing denial of service for everyone else.

```
Rate limit: 100 requests per minute per user

Request  1-100:  ✅ 200 OK
Request 101:     ❌ 429 Too Many Requests
                    Retry-After: 35  (seconds until window resets)
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Rate limiting | Amusement park ride: max 20 people per run, then wait for next cycle |
| Token bucket | Cup with a hole: water (tokens) drains out slowly, refills steadily. If empty, wait |
| Throttling | Speed limit on highway — you CAN go faster but you'll get a ticket |
| Load shedding | Nightclub at capacity — bouncer turns people away to protect those inside |

---

## 3. Technical Deep Dive

### Rate Limiting Algorithms

```
┌──────────────────────────────────────────────────────────┐
│  1. FIXED WINDOW                                          │
│     ┌───────────┐┌───────────┐┌───────────┐              │
│     │ 00:00-01:00││ 01:00-02:00││ 02:00-03:00│            │
│     │ count: 95  ││ count: 0  ││ count: 0  │             │
│     └───────────┘└───────────┘└───────────┘              │
│     Limit: 100 per window. Reset at window boundary.      │
│     ✅ Simple  ❌ Burst at window boundaries              │
│     (95 at 0:59 + 100 at 1:01 = 195 in 2 minutes)       │
│                                                          │
│  2. SLIDING WINDOW LOG                                    │
│     Store timestamp of every request. Count requests      │
│     in last 60 seconds from current time.                 │
│     ✅ Accurate  ❌ Memory-heavy (stores all timestamps)  │
│                                                          │
│  3. SLIDING WINDOW COUNTER (Best Hybrid)                  │
│     Weighted combination of current + previous window.    │
│     Est = prev_count × overlap% + current_count          │
│     ✅ Accurate  ✅ Memory-efficient (just 2 counters)    │
│                                                          │
│  4. TOKEN BUCKET (Most Flexible)                          │
│     Bucket holds max N tokens. Refills at rate R/sec.     │
│     Each request takes 1 token. No tokens → rejected.     │
│     ✅ Allows controlled bursts  ✅ Smooth rate           │
│     Used by: AWS, Stripe, most production APIs            │
│                                                          │
│  5. LEAKY BUCKET                                          │
│     Queue fills up. Drains at fixed rate.                 │
│     Excess overflows (rejected).                          │
│     ✅ Perfectly smooth output  ❌ No bursting allowed     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Token Bucket — How It Works

```
Config: bucket_size = 10, refill_rate = 1 token/second

Time 0:   Bucket = [🟢🟢🟢🟢🟢🟢🟢🟢🟢🟢] 10 tokens
          5 requests → take 5 tokens
          Bucket = [🟢🟢🟢🟢🟢⚫⚫⚫⚫⚫] 5 tokens

Time 1s:  +1 token refilled
          Bucket = [🟢🟢🟢🟢🟢🟢⚫⚫⚫⚫] 6 tokens

Time 2s:  +1 token, 8 requests → take 7 tokens (1 rejected)
          Bucket = [⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫] 0 tokens

Time 3s:  +1 token, 1 request → take 1 token
          Bucket = [⚫⚫⚫⚫⚫⚫⚫⚫⚫⚫] 0 tokens

Key: allows BURSTS up to bucket_size, then rate-limited.
     Average rate converges to refill_rate over time.
```

### Distributed Rate Limiting with Redis

```
Single server rate limiting is easy (in-memory counter).
But with multiple API servers, you need SHARED state.

              ┌─────────┐
   Request →  │ Server 1│──┐
              └─────────┘  │    ┌───────────┐
                           ├───→│   Redis   │ (shared counter)
              ┌─────────┐  │    │ user:123  │
   Request →  │ Server 2│──┘    │ count: 95 │
              └─────────┘       └───────────┘

Options:
  1. Centralized Redis: All servers check Redis (simple but adds latency)
  2. Local + Sync: Each server has local counter, periodically syncs
     (faster but slightly inaccurate — good enough for most cases)
  3. Redis Lua script: Atomic check-and-increment (most production systems)
```

### Response Headers

```
Standard rate limit headers:

HTTP/1.1 200 OK
X-RateLimit-Limit: 100          ← Max requests per window
X-RateLimit-Remaining: 45       ← Remaining in current window
X-RateLimit-Reset: 1640000000   ← Unix timestamp when window resets
Retry-After: 35                 ← Seconds to wait (on 429 response)

HTTP/1.1 429 Too Many Requests
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Max 100 requests per minute.",
    "retry_after": 35
  }
}
```

---

## 4. Where Used in Real Systems?

| Company | Strategy |
|---|---|
| **Stripe** | Token bucket per API key. Different limits per endpoint criticality |
| **GitHub** | 5000/hr authenticated, 60/hr unauthenticated. Sliding window |
| **Twitter** | Per-endpoint limits (300 tweets/3hr, 900 reads/15min) |
| **AWS API Gateway** | Token bucket. Burst + sustained rate per API key |

---

## 5. Practical Example

```javascript
const Redis = require('ioredis');
const redis = new Redis();

// Token Bucket with Redis (Lua script for atomicity)
const TOKEN_BUCKET_SCRIPT = `
  local key = KEYS[1]
  local capacity = tonumber(ARGV[1])
  local refill_rate = tonumber(ARGV[2])
  local now = tonumber(ARGV[3])
  local requested = tonumber(ARGV[4])

  local data = redis.call('HMGET', key, 'tokens', 'last_refill')
  local tokens = tonumber(data[1]) or capacity
  local last_refill = tonumber(data[2]) or now

  -- Refill tokens based on elapsed time
  local elapsed = now - last_refill
  tokens = math.min(capacity, tokens + (elapsed * refill_rate))

  local allowed = tokens >= requested
  if allowed then
    tokens = tokens - requested
  end

  redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
  redis.call('EXPIRE', key, math.ceil(capacity / refill_rate) * 2)

  return { allowed and 1 or 0, math.floor(tokens) }
`;

async function tokenBucketCheck(userId, { capacity = 100, refillRate = 1.67 } = {}) {
  const [allowed, remaining] = await redis.eval(
    TOKEN_BUCKET_SCRIPT, 1,
    `ratelimit:${userId}`,
    capacity, refillRate, Date.now() / 1000, 1
  );
  return { allowed: allowed === 1, remaining };
}

// Express middleware
async function rateLimitMiddleware(req, res, next) {
  const userId = req.user?.id || req.ip;
  const { allowed, remaining } = await tokenBucketCheck(userId);
  
  res.set('X-RateLimit-Limit', '100');
  res.set('X-RateLimit-Remaining', String(remaining));
  
  if (!allowed) {
    res.set('Retry-After', '60');
    return res.status(429).json({
      error: { code: 'RATE_LIMITED', message: 'Too many requests', retry_after: 60 }
    });
  }
  next();
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Rate limit by IP only | Rate limit by API key/user ID (NAT puts many users behind one IP) |
| Same limits for all endpoints | Critical endpoints (payment) get stricter limits than reads |
| No rate limit headers | Always include Limit, Remaining, Reset headers |
| In-memory counters with multiple servers | Use Redis for shared state across servers |
| Rate limiting without graceful response | Return 429 with Retry-After header and clear message |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Token bucket: best general-purpose algorithm    │
│  Sliding window counter: accurate + efficient    │
│  Distributed: Redis + Lua for atomicity          │
│  Response: 429 + Retry-After + X-RateLimit-*     │
│  Limit by: user ID > API key > IP address        │
│  Different limits per endpoint importance        │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Fixed window counter: limit 100/min. If 95 requests come at 0:59 and 100 at 1:01, all pass. Why? How does sliding window fix this?**
2. **Design rate limiting for a multi-tenant SaaS: free tier (100/hr), pro (10K/hr), enterprise (unlimited). How?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Fixed window resets at minute boundary. Window [0:00-1:00] has 95 (under 100 ✅). Window [1:00-2:00] has 100 (at limit ✅). But 195 requests in 2 minutes (0:59 to 1:01) = effectively 195/min. Sliding window counter fixes this by weighting: estimate = prev_count × (1 - elapsed_fraction) + current_count = 95 × 0.98 + 100 = 193.1 > 100 → rejected.

**2.** Token bucket per tenant with tier-based config: `{ free: { capacity: 100, refillRate: 100/3600 }, pro: { capacity: 10000, refillRate: 10000/3600 }, enterprise: { capacity: Infinity } }`. Store tier in user profile, look up on each request. Use Redis with tenant-specific keys. Add endpoint-specific sub-limits within each tier.

</details>

---

*Next: [07-api-gateway-patterns.md](./07-api-gateway-patterns.md)*
