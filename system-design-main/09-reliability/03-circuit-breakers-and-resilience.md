# 🔌 Circuit Breakers & Resilience Patterns

---

## 1. Simple Explanation

A circuit breaker prevents your system from **repeatedly calling a failing service**, giving it time to recover. Just like an electrical circuit breaker trips to prevent fire, a software circuit breaker trips to prevent cascading failures.

```
States:
  CLOSED → requests flow normally
  OPEN   → requests fail immediately (don't call broken service)
  HALF-OPEN → allow 1 test request to check if service recovered
```

---

## 3. Technical Deep Dive

### Circuit Breaker States

```
  ┌────────┐  failures > threshold  ┌──────┐
  │ CLOSED │───────────────────────→│ OPEN │
  │        │                        │      │ (fail fast, don't call)
  │(normal)│                        │      │
  └────────┘                        └──┬───┘
      ▲                                │ timeout expires
      │  test request succeeds    ┌────▼─────┐
      └───────────────────────────│HALF-OPEN │
                                  │          │ (allow 1 test request)
                                  └──────────┘
                                       │ test fails → back to OPEN
```

### Related Resilience Patterns

```
BULKHEAD:
  Isolate components so one failure doesn't drain all resources.
  Thread pool for Service A (10 threads)
  Thread pool for Service B (10 threads)
  If B is slow and uses all its threads, A still works.

LOAD SHEDDING:
  When overloaded, reject LOW-priority requests to serve HIGH-priority.
  Return 503 Service Unavailable with Retry-After header.
  Better to serve 80% of users well than 100% poorly.

GRACEFUL DEGRADATION:
  When a dependency is down, serve reduced functionality.
  Netflix: recommendations service down → show static popular list
  Amazon: personalization down → show generic homepage
  
RETRY BUDGET:
  Limit retries to 10% of total requests.
  If > 10% of requests are retries → stop retrying (service is overwhelmed).
  Prevents retry storms from making outages worse.

TIMEOUT + DEADLINE PROPAGATION:
  If user's request has 2s deadline and 1.5s elapsed by the time
  it reaches Service C → Service C gets 0.5s deadline.
  Don't waste resources on work the user has already given up on.
```

---

## 5. Practical Example

```javascript
class CircuitBreaker {
  constructor({ failureThreshold = 5, resetTimeout = 30000 } = {}) {
    this.state = 'CLOSED';
    this.failureCount = 0;
    this.failureThreshold = failureThreshold;
    this.resetTimeout = resetTimeout;
    this.nextAttempt = 0;
  }

  async call(fn) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is OPEN');
      }
      this.state = 'HALF-OPEN';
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
    this.failureCount = 0;
    this.state = 'CLOSED';
  }

  onFailure() {
    this.failureCount++;
    if (this.failureCount >= this.failureThreshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.resetTimeout;
    }
  }
}
```

---

## 4. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Circuit breaker: stop calling failing services  │
│  Bulkhead: isolate failure to one component      │
│  Load shedding: drop low-priority under load     │
│  Graceful degradation: reduced but working        │
│  Retry budget: limit retries to 10% of traffic   │
│  Deadline propagation: pass remaining time to deps│
└──────────────────────────────────────────────────┘
```

---

*Next: [04-redundancy-and-failover.md](./04-redundancy-and-failover.md)*
