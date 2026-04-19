# 🔐 Idempotency & Reliability

---

## 1. Simple Explanation

An **idempotent** operation produces the same result no matter how many times you call it. This is critical because in distributed systems, clients **will retry** requests — due to timeouts, network errors, or load balancer re-routing. If your API isn't idempotent, retries create duplicates.

```
Idempotent:     DELETE /users/123 → Deletes user (1st call)
                DELETE /users/123 → 404 (already deleted, same effect)

NOT idempotent: POST /payments { amount: $100 } → Charges $100
                POST /payments { amount: $100 } → Charges ANOTHER $100!

The question: "What happens if this request is sent TWICE?"
If the answer is "bad things" — you need idempotency.
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| Idempotent operation | Pressing elevator button 10 times — elevator comes once |
| Non-idempotent | Putting a letter in mailbox — each letter gets delivered separately |
| Idempotency key | Stamping a letter with a unique ID — post office delivers first, ignores duplicates |

---

## 3. Technical Deep Dive

### HTTP Method Idempotency

```
By specification:
  GET    → Idempotent ✅ (reading doesn't change state)
  PUT    → Idempotent ✅ (replaces entire resource — same result each time)
  DELETE → Idempotent ✅ (deleting twice = same end state)
  HEAD   → Idempotent ✅ (like GET without body)
  
  POST   → NOT idempotent ❌ (creates new resource each time)
  PATCH  → NOT idempotent ❌ (depends on implementation)

BUT: You can MAKE POST idempotent using idempotency keys.
```

### Idempotency Key Pattern

```
CLIENT:
  1. Generate unique idempotency key (UUID)
  2. Send request with key in header
  3. If timeout → retry with SAME key
  4. Server deduplicates based on key

  POST /api/v1/payments
  Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
  { "amount": 100.00, "currency": "USD" }

SERVER:
  1. Receive request with idempotency key
  2. Check: have I seen this key before?
     ├── YES → Return cached response (don't process again)
     └── NO  → Process request, cache response with key
  3. Cache entry expires after 24 hours

┌───────────┐     ┌───────────────────────────────────────┐
│  Client    │     │  Server                               │
│            │     │                                       │
│ POST (key) │────→│ key exists in cache?                  │
│            │     │  ├── YES → Return cached response     │
│            │     │  └── NO  → Process, cache, respond    │
│            │     │                                       │
│ Timeout!   │     │ (request was processed successfully)  │
│            │     │                                       │
│ Retry POST │────→│ key exists in cache?                  │
│ (same key) │     │  └── YES → Return cached response ✅  │
│            │     │           (no duplicate charge!)       │
└───────────┘     └───────────────────────────────────────┘
```

### Implementation Pattern

```
STORAGE OPTIONS FOR IDEMPOTENCY KEYS:
  ├── Redis (recommended): Fast, TTL built-in, atomic operations
  ├── PostgreSQL: Durable, but slower — use for financial operations
  └── In-memory: Only for single-server (don't do this in production)

STATE MACHINE:
  Key States:
    started      → Request received, processing began
    completed    → Request processed, response cached  
    (expired)    → TTL elapsed, key removed

  Race Condition Protection:
    Two identical requests arrive simultaneously:
    
    Request A ──→ Redis SET key IF NOT EXISTS ──→ WIN → Process
    Request B ──→ Redis SET key IF NOT EXISTS ──→ FAIL → Wait/Return 409
    
    Use SET NX (set if not exists) for atomic check-and-set.
```

### Exactly-Once Semantics

```
In distributed systems, you can achieve:
  ├── At-most-once:  Send once, don't retry (might lose)
  ├── At-least-once: Retry until confirmed (might duplicate)  
  └── Exactly-once:  Process exactly once (REQUIRES idempotency)

Exactly-once = At-least-once delivery + Idempotent processing
  ├── Client retries ensure delivery (at least once)
  ├── Server deduplicates ensure processing (at most once)
  └── Together = exactly once ✅
```

---

## 4. Where Used in Real Systems?

| Company | Implementation |
|---|---|
| **Stripe** | `Idempotency-Key` header on all POST requests. Cached for 24h. Industry gold standard |
| **PayPal** | `PayPal-Request-Id` header for payment deduplication |
| **AWS** | Client tokens on many APIs (EC2, SQS). SQS has built-in deduplication |
| **Shopify** | Idempotency keys for order creation to prevent double-charging |

---

## 5. Practical Example

```javascript
const Redis = require('ioredis');
const redis = new Redis();

// Idempotency middleware
async function idempotencyMiddleware(req, res, next) {
  // Only applies to state-changing methods
  if (['GET', 'HEAD', 'OPTIONS'].includes(req.method)) return next();
  
  const key = req.headers['idempotency-key'];
  if (!key) return next(); // No key = no deduplication
  
  const cacheKey = `idempotency:${req.path}:${key}`;
  
  // Check for existing result
  const cached = await redis.get(cacheKey);
  if (cached) {
    const { statusCode, body } = JSON.parse(cached);
    console.log(`Idempotency hit: ${key} — returning cached response`);
    return res.status(statusCode).json(body);
  }

  // Try to acquire lock (prevent concurrent duplicates)
  const acquired = await redis.set(cacheKey, JSON.stringify({ status: 'processing' }), 'NX', 'EX', 86400);
  if (!acquired) {
    // Another request with same key is in progress
    return res.status(409).json({ 
      error: { code: 'CONFLICT', message: 'Request with this idempotency key is in progress' }
    });
  }

  // Intercept response to cache it
  const originalJson = res.json.bind(res);
  res.json = (body) => {
    redis.setex(cacheKey, 86400, JSON.stringify({ statusCode: res.statusCode, body }));
    return originalJson(body);
  };
  
  next();
}

app.use(idempotencyMiddleware);

// Payment endpoint — safe to retry
app.post('/api/v1/payments', async (req, res) => {
  const { amount, currency, customer_id } = req.body;
  
  const payment = await processPayment({ amount, currency, customer_id });
  
  res.status(201).json({ data: payment });
  // If client retries → middleware returns cached 201 response
  // No double charge!
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| POST without idempotency for payments | Always use idempotency keys for financial operations |
| Client generates new key on each retry | Same key on retries! New key = new operation |
| Storing keys in memory only | Use Redis or DB — survives server restarts |
| No TTL on idempotency keys | Expire after 24h — don't store forever |
| Server-generated idempotency keys | Client generates — server can't know what's a retry |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Idempotent = safe to retry without side effects │
│  GET, PUT, DELETE are naturally idempotent        │
│  POST needs idempotency keys for safety          │
│                                                  │
│  Pattern: Client sends Idempotency-Key header    │
│  Server: check key → cached? return cache : exec │
│  Storage: Redis with 24h TTL                     │
│                                                  │
│  Exactly-once = at-least-once + idempotent       │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **A user clicks "Pay Now" twice quickly. Without idempotency, what happens? With idempotency?**
2. **PUT is idempotent by spec, but PATCH is not. Why? Give an example.**
3. **Two identical requests arrive at the same millisecond with the same idempotency key. How do you handle?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Without: Two payment charges are created — double billing. With: Second request hits idempotency cache, returns first response. Only one charge. Stripe requires idempotency keys for exactly this reason.

**2.** PUT replaces the entire resource: `PUT /user/123 {name: "Alice"}` always results in `{name: "Alice"}` regardless of how many times called. PATCH applies a transformation: `PATCH /user/123 {balance: "+100"}` — calling twice adds 200. However, if PATCH is absolute (`{balance: 500}`), it IS idempotent.

**3.** Use atomic check-and-set: `Redis SET key value NX` (set if not exists). First request wins the lock and processes. Second request sees key exists → either wait and return cached result, or return 409 Conflict asking client to retry later.

</details>

---

*Next: [06-rate-limiting-and-throttling.md](./06-rate-limiting-and-throttling.md)*
