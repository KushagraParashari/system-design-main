# 📊 SLOs, SLIs, and Error Budgets

---

## 1. Simple Explanation

SLIs, SLOs, and error budgets are the **language of reliability**. They replace vague goals like "the system should be reliable" with measurable targets that engineering and business teams can align on.

```
SLI (Service Level Indicator):  WHAT you measure
  → "Request latency p99 is 200ms"

SLO (Service Level Objective):  TARGET you aim for
  → "99.9% of requests complete within 200ms"

SLA (Service Level Agreement):  PROMISE you make (with consequences)
  → "If we fail SLO, customer gets credits"

ERROR BUDGET:  HOW MUCH failure is acceptable
  → 99.9% SLO = 0.1% error budget = 43.2 minutes/month of downtime
```

---

## 2. Real-World Analogy

**Train schedule**: The SLI is the actual arrival time of each train. The SLO is "95% of trains arrive within 5 minutes of schedule." The SLA is the refund policy if they miss it. The error budget is the 5% of trains allowed to be late — if you've used up your budget by Wednesday, you need to slow down on changes and focus on improving on-time performance.

---

## 3. Technical Deep Dive

### Choosing the Right SLIs

```
SERVICE TYPE          GOOD SLIs
─────────────────────────────────────────────────────
Request-driven       • Availability (successful responses / total)
(APIs, web apps)     • Latency (p50, p95, p99 response time)
                     • Error rate (5xx / total responses)

Data processing      • Freshness (age of newest processed record)
(pipelines, ETL)     • Correctness (% records processed correctly)
                     • Throughput (records/sec)

Storage              • Durability (data not lost)
(databases, S3)      • Availability (successful reads/writes)
                     • Latency (read/write response time)

BAD SLIs (avoid these):
  ✗ Server CPU usage      → doesn't reflect user experience
  ✗ Number of alerts      → internal metric, not user-facing
  ✗ Uptime percentage     → binary (up/down) ignores degradation
```

### Error Budget Math

```
SLO            Error Budget/month    Error Budget/quarter
──────────────────────────────────────────────────────────
99%            7.2 hours             21.6 hours
99.5%          3.6 hours             10.8 hours
99.9% (3 9s)  43.2 minutes          2.16 hours
99.95%         21.6 minutes          1.08 hours
99.99% (4 9s) 4.32 minutes          12.96 minutes
99.999% (5 9s) 26 seconds           1.3 minutes

THE KEY INSIGHT:
  Going from 99.9% → 99.99% costs 10x more engineering effort
  but only gives you 38 more minutes/month of uptime.
  
  Most services should aim for 99.9% — more nines = more cost,
  diminishing returns for users.
```

### Error Budget Policy

```
ERROR BUDGET REMAINING:

  > 50% remaining:
    → Deploy freely, run experiments
    → Focus on features over reliability

  25-50% remaining:
    → Cautious deployments, extra testing
    → No risky changes

  < 25% remaining:
    → Freeze feature releases
    → All engineering effort on reliability
    → Conduct postmortems on recent incidents

  0% (budget exhausted):
    → Complete feature freeze
    → Only reliability improvements deployed
    → Automated rollbacks mandatory
    → Review release process before resuming
```

---

## 4. Real Systems

| Company | Approach |
|---------|----------|
| **Google** | Invented the SLO/error budget model. SRE teams negotiate SLOs with product teams. Error budget depletion → feature freeze. |
| **Netflix** | 4 nines (99.99%) on streaming availability. Error budget drives chaos engineering investment. |
| **Uber** | Different SLOs per service tier: ride-matching = 99.99%, email notifications = 99%. |
| **Datadog** | Public status page tracks SLIs in real-time. Error budget dashboards per-team. |

---

## 5. Practical Code

```javascript
// SLI/SLO tracking implementation
class SLOTracker {
  constructor(name, target, windowMs = 30 * 24 * 60 * 60 * 1000) {
    this.name = name;
    this.target = target;      // e.g., 0.999 (99.9%)
    this.windowMs = windowMs;  // 30-day rolling window
    this.events = [];          // { timestamp, good: boolean }
  }

  recordEvent(good) {
    this.events.push({ timestamp: Date.now(), good });
    this.pruneOldEvents();
  }

  pruneOldEvents() {
    const cutoff = Date.now() - this.windowMs;
    this.events = this.events.filter(e => e.timestamp > cutoff);
  }

  getSLI() {
    if (this.events.length === 0) return 1;
    const good = this.events.filter(e => e.good).length;
    return good / this.events.length;
  }

  getErrorBudget() {
    const sli = this.getSLI();
    const maxBadRatio = 1 - this.target;   // e.g., 0.001 for 99.9%
    const currentBadRatio = 1 - sli;
    const budgetRemaining = 1 - (currentBadRatio / maxBadRatio);
    return {
      sli: (sli * 100).toFixed(3) + '%',
      target: (this.target * 100).toFixed(1) + '%',
      budgetRemaining: (budgetRemaining * 100).toFixed(1) + '%',
      canDeploy: budgetRemaining > 0.25,  // > 25% remaining
      status: budgetRemaining > 0.5 ? 'HEALTHY' :
              budgetRemaining > 0.25 ? 'CAUTION' :
              budgetRemaining > 0 ? 'AT_RISK' : 'EXHAUSTED'
    };
  }
}

// Usage
const apiSLO = new SLOTracker('API Availability', 0.999);

// Middleware to track SLIs
function sliMiddleware(req, res, next) {
  res.on('finish', () => {
    const good = res.statusCode < 500;  // 5xx = bad, everything else = good
    apiSLO.recordEvent(good);
  });
  next();
}

// Latency SLI tracker
class LatencySLO extends SLOTracker {
  constructor(name, target, thresholdMs) {
    super(name, target);
    this.thresholdMs = thresholdMs; // e.g., 200ms for p99
  }

  recordLatency(durationMs) {
    this.recordEvent(durationMs <= this.thresholdMs);
  }
}

const latencySLO = new LatencySLO('API Latency', 0.99, 200);
// 99% of requests should complete within 200ms
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Setting SLO at 100% | Impossible to maintain, blocks all changes | 99.9% gives you 43 min/month for deployments and incidents |
| SLO based on internal metrics (CPU) | Doesn't reflect user experience | SLIs should measure what USERS experience (latency, errors) |
| Same SLO for all services | Background jobs don't need 4 nines | Tier services by criticality: payment = 99.99%, email = 99% |
| No error budget policy | SLO exists but nobody acts on it | Define clear actions at 50%, 25%, 0% budget levels |
| Never reviewing SLOs | Business and usage patterns change | Review SLOs quarterly with product and engineering |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  SLI = what you measure (latency, error rate)           │
│  SLO = target (99.9% of requests < 200ms)               │
│  SLA = contractual promise (breach → credits)           │
│  Error budget = acceptable failure (0.1% = 43 min/mo)   │
│  99.9% → 99.99% = 10x cost for 38 more minutes/month  │
│  Budget remaining drives deploy velocity                │
│  SLIs must reflect USER experience, not server metrics  │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your API has a 99.9% availability SLO. It's day 20 of 30 and you've had 35 minutes of downtime. Can you deploy a risky feature change today?

2. A service has p99 latency of 300ms but p50 of 10ms. The SLO says "99% of requests < 200ms." Is the SLO met? What does this tell you about the latency distribution?

3. Why is "server CPU < 80%" a bad SLI? What would be a better SLI for the same service?

4. Your error budget is exhausted with 10 days left in the month. What actions should the team take?

---

## 9. Answer Key

1. **Error budget**: 99.9% over 30 days = 43.2 minutes of allowed downtime. You've used 35 minutes ≈ 81% consumed. Budget remaining: 19% (< 25%). **No** — per error budget policy, you should be in feature freeze. Only deploy reliability improvements. The risky feature should wait until next month when the budget resets.

2. **SLO check**: p99 = 300ms means 1% of requests exceed 300ms. SLO requires 99% < 200ms. If p99 is 300ms, then requests between 200-300ms could push you over. You need p99 < 200ms to meet the SLO. The SLO is likely NOT met. The wide gap (p50=10ms, p99=300ms) suggests a bimodal distribution — most requests are fast (cache hits?) but some are very slow (cache misses → DB queries?). Investigate the slow tail.

3. **Bad SLI**: CPU < 80% doesn't correlate with user experience. CPU could be at 90% but all requests succeed in 10ms (efficient process). CPU could be at 50% but requests time out (I/O bottleneck). **Better SLI**: "% of HTTP requests returning 2xx within 200ms" — directly measures what users experience.

4. **Actions when budget exhausted**: (a) Immediate feature freeze — only reliability PRs merged. (b) All deployments require SRE review. (c) Automated rollbacks enabled for any deployment causing SLI degradation. (d) Postmortems for every incident that contributed to budget depletion. (e) On-call engineer focused solely on reliability. (f) Review before resuming features when budget resets next month.
