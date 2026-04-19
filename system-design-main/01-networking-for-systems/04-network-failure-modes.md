# ⚡ Network Failure Modes

---

## 1. Simple Explanation

Networks fail. Not sometimes — **constantly**. Packets get lost, connections time out, DNS goes stale, and entire data centers go offline. The difference between a junior and senior engineer is that the senior **designs for failure from day one**.

```
Three axioms of distributed networking:
1. The network IS unreliable
2. Latency IS non-zero (and variable)
3. The network IS a security risk

Your system MUST handle all three gracefully.
```

---

## 2. Real-World Analogy

| Failure Mode | Analogy |
|---|---|
| Timeout | Calling someone who doesn't pick up — how long do you wait? |
| Retry | Calling again after they didn't answer |
| Exponential backoff | Waiting 1 min, then 2 min, then 4 min before redialing |
| Jitter | Everyone waiting slightly different times so you don't all call simultaneously |
| Circuit breaker | After 5 failed calls, stop trying for 30 minutes |

---

## 3. Technical Deep Dive

### Failure Taxonomy

```
┌──────────────────────────────────────────────────────────┐
│            NETWORK FAILURE MODES                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. TIMEOUT — No response within deadline                │
│     ├── Connect timeout: can't establish connection       │
│     ├── Read timeout: connected but no response data     │
│     └── Idle timeout: connection dies from inactivity    │
│                                                          │
│  2. PARTIAL FAILURE — Some succeed, some fail            │
│     ├── 2 of 5 replicas unreachable                      │
│     ├── Request sent but response lost (did it work??)   │
│     └── 99% of requests succeed, 1% fail (flaky)        │
│                                                          │
│  3. NETWORK PARTITION — Nodes can't talk to each other   │
│     ├── Split brain: both sides think they're primary     │
│     └── CAP theorem forces a choice: CP or AP            │
│                                                          │
│  4. CASCADING FAILURE — One failure causes others         │
│     ├── Service A fails → B queues up → B fails → C...   │
│     └── Thundering herd: all retries hit at once         │
│                                                          │
│  5. CORRUPTION — Data arrives but is wrong               │
│     ├── Bit flips during transmission                    │
│     └── Handled by checksums (TCP, TLS)                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Timeouts — The Most Important Setting You'll Configure

```
RULE: Every network call MUST have a timeout.
      No timeout = your thread/connection waits FOREVER.

Connect Timeout (1-5s):
  How long to wait for TCP connection establishment.
  If server is down, you'll know in 1-5s instead of never.

Read/Response Timeout (1-30s):
  How long to wait after sending request for response.
  Depends on expected operation duration.

Setting timeouts:
  ├── Too short: False failures on slow but valid requests
  ├── Too long: Threads stuck waiting, resources exhausted
  └── Rule of thumb: p99 latency × 2-3 as timeout

Timeout budget for chained calls:
  API Gateway (10s timeout)
    → Service A (5s timeout)
      → Service B (2s timeout)
        → Database (1s timeout)

  Each layer has LESS time than its parent.
  If you give Service B 10s but API Gateway times out at 10s,
  the user gets a timeout even though B might have responded at 9s.
```

### Retries — With Exponential Backoff and Jitter

```
NAIVE RETRY (DON'T):
  Failed? → Retry immediately → Failed? → Retry immediately → ...
  Problem: If server is overloaded, immediate retries make it WORSE

EXPONENTIAL BACKOFF:
  Attempt 1: Wait 1s
  Attempt 2: Wait 2s
  Attempt 3: Wait 4s
  Attempt 4: Wait 8s
  Max wait cap: 32s

  Base formula: wait = min(cap, base × 2^attempt)

WITH JITTER (CRITICAL):
  Without jitter: 1000 clients all retry at exactly 1s, 2s, 4s
  → Thundering herd! All hit the server simultaneously.

  With jitter: Each client adds random delay
  Full jitter:    wait = random(0, min(cap, base × 2^attempt))
  Equal jitter:   wait = min(cap, base × 2^attempt) / 2 
                        + random(0, min(cap, base × 2^attempt) / 2)
  Decorrelated:   wait = random(base, previous_wait × 3)
  
  Full jitter is usually best (proven by AWS research).

WHICH ERRORS TO RETRY:
  ✅ Retry: 408, 429, 500, 502, 503, 504, connection timeout, DNS failure
  ❌ Don't retry: 400, 401, 403, 404, 409, 422 (client errors won't fix themselves)
  ⚠️ Careful: POST/PUT/PATCH — only retry if IDEMPOTENT
```

### Circuit Breaker Pattern

```
PURPOSE: Stop calling a failing service before you exhaust YOUR resources.

                        ┌──────────┐
              success   │  CLOSED  │   (normal operation)
              ┌────────→│ (allow)  │←─────────┐
              │         └────┬─────┘          │
              │              │ failure_count   │ success in
              │              │ > threshold     │ half-open
              │              ▼                 │
              │         ┌──────────┐           │
              │    ┌───→│   OPEN   │           │
              │    │    │ (reject) │           │
              │    │    └────┬─────┘           │
              │    │         │ timeout          │
              │    │         │ expires          │
              │    │         ▼                 │
              │    │    ┌──────────┐           │
              │    └────│HALF-OPEN │───────────┘
              │  failure│ (probe)  │  success
              │         └──────────┘
              │
              └── All requests pass through normally

States:
  CLOSED:    Normal. Count failures. If failures > threshold → OPEN
  OPEN:      Reject all requests immediately (fail fast). After timeout → HALF-OPEN  
  HALF-OPEN: Allow ONE request through. If success → CLOSED. If fail → OPEN

Config:
  failure_threshold: 5       (open after 5 consecutive failures)
  timeout:           30s     (try again after 30s)
  success_threshold: 3       (need 3 successes to close)
```

---

## 4. Where Used in Real Systems?

| Pattern | Used By |
|---|---|
| Exponential backoff + jitter | AWS SDK (all services), Google Cloud client libraries |
| Circuit breaker | Netflix Hystrix (now Resilience4j), Envoy proxy |
| Timeout budgets | Google's deadline propagation across microservices |
| Bulkhead isolation | Netflix: separate thread pools per downstream service |
| Retry budgets | Envoy proxy: max 20% of requests can be retries |

---

## 5. Practical Example

```javascript
// Exponential backoff with full jitter
async function withRetry(fn, { maxRetries = 3, baseDelay = 1000, maxDelay = 30000 } = {}) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) throw err;
      if (!isRetryable(err)) throw err;
      
      // Full jitter: random between 0 and exponential cap
      const expDelay = Math.min(maxDelay, baseDelay * Math.pow(2, attempt));
      const jitteredDelay = Math.random() * expDelay;
      
      console.log(`Attempt ${attempt + 1} failed, retrying in ${Math.round(jitteredDelay)}ms`);
      await new Promise(r => setTimeout(r, jitteredDelay));
    }
  }
}

function isRetryable(err) {
  const retryableCodes = [408, 429, 500, 502, 503, 504];
  return err.status ? retryableCodes.includes(err.status) : true; // Network errors are retryable
}

// Circuit Breaker
class CircuitBreaker {
  constructor({ threshold = 5, timeout = 30000, successThreshold = 3 } = {}) {
    this.state = 'CLOSED';
    this.failures = 0;
    this.successes = 0;
    this.threshold = threshold;
    this.timeout = timeout;
    this.successThreshold = successThreshold;
    this.nextAttempt = 0;
  }

  async call(fn) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is OPEN — failing fast');
      }
      this.state = 'HALF_OPEN';
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (err) {
      this.onFailure();
      throw err;
    }
  }

  onSuccess() {
    if (this.state === 'HALF_OPEN') {
      this.successes++;
      if (this.successes >= this.successThreshold) {
        this.state = 'CLOSED';
        this.failures = 0;
        this.successes = 0;
        console.log('Circuit breaker → CLOSED');
      }
    }
    this.failures = 0;
  }

  onFailure() {
    this.failures++;
    this.successes = 0;
    if (this.failures >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
      console.log(`Circuit breaker → OPEN (retry after ${this.timeout}ms)`);
    }
  }
}

// Usage
const breaker = new CircuitBreaker({ threshold: 3, timeout: 10000 });
const result = await breaker.call(() => 
  withRetry(() => fetch('https://api.payment.com/charge'))
);
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No timeout on network calls | EVERY call needs a timeout. No exceptions |
| Immediate retries without backoff | Use exponential backoff with jitter |
| Retrying non-idempotent operations | Only retry idempotent ops (GET, DELETE, idempotent POST) |
| Same timeout for all services | Timeout should be based on expected operation time |
| No circuit breaker | Calling a dead service exhausts your thread pool |
| Retrying 400/401/403 errors | Client errors won't fix themselves on retry |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Every network call MUST have a timeout           │
│  Retries: exponential backoff + full jitter       │
│  Only retry retryable errors (5xx, timeout)       │
│  Only retry idempotent operations                 │
│  Circuit breaker: stop calling dead services      │
│  Timeout budget: parent > child timeouts          │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Your service retries failed requests 3 times with no backoff. It gets 1000 QPS normally. If the downstream fails, how many QPS does it receive?**
2. **Why is jitter essential in exponential backoff? What happens without it?**
3. **A circuit breaker is OPEN. A new request arrives. What happens?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** 1000 QPS × (1 + 3 retries) = 4000 QPS — you've 4x'd the load on an already failing service. With backoff and jitter, retries spread out. With a circuit breaker, retries stop entirely after threshold.

**2.** Without jitter, all 1000 clients retry at exactly 1s, 2s, 4s — creating synchronized spikes (thundering herd). Jitter randomizes retry timing so clients spread across the window.

**3.** The request is immediately rejected (fail fast) without calling the downstream. The user gets an error in <1ms instead of waiting for a timeout. After the circuit's timeout period, it enters HALF-OPEN and probes with one request.

</details>

---

*Next: [05-service-communication-patterns.md](./05-service-communication-patterns.md)*
