# 📈 Metrics & Dashboards

---

## 1. Simple Explanation

Metrics are **numeric measurements collected over time** that tell you how your system is performing. Dashboards visualize these metrics so you can spot problems, track trends, and make decisions. Think of metrics as the vital signs of your system.

```
Key question metrics answer: "Is my system healthy RIGHT NOW?"

  Request rate:    ████████░░ 8,000 QPS (normal: 5-10K)     ✅
  Error rate:      █░░░░░░░░░ 0.3% (SLO: < 1%)              ✅
  Latency p99:     ████████████ 450ms (SLO: < 500ms)        ⚠️
  CPU usage:       ██████░░░░ 62% (threshold: 80%)           ✅
  DB connections:  █████████░ 92/100 (near limit!)           🔴
```

---

## 2. Real-World Analogy

**Car dashboard**: speedometer (throughput), fuel gauge (capacity), temperature gauge (health), warning lights (alerts). You don't stare at the dashboard constantly, but you glance at it regularly. When a warning light turns on, you investigate. System dashboards work exactly the same way.

---

## 3. Technical Deep Dive

### Metric Types (Prometheus Model)

```
COUNTER: Monotonically increasing value. Only grows.
  http_requests_total = 1,523,456
  Use for: request counts, error counts, bytes processed
  Query: rate(http_requests_total[5m]) = requests/sec

GAUGE: Value that goes up and down.
  active_connections = 847
  Use for: current values — connections, queue depth, temperature
  Query: active_connections (direct reading)

HISTOGRAM: Distribution of values in buckets.
  http_request_duration_seconds_bucket{le="0.1"} = 24054
  http_request_duration_seconds_bucket{le="0.5"} = 33792
  http_request_duration_seconds_bucket{le="1.0"} = 34002
  Use for: latency percentiles (p50, p95, p99)
  Query: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

SUMMARY: Pre-computed quantiles on the client side.
  http_request_duration{quantile="0.99"} = 0.250
  Use for: when you need exact percentiles but can't aggregate across instances
```

### The RED Method (Request-Driven Services)

```
RATE:     How many requests per second?
ERRORS:   How many of those requests are failing?
DURATION: How long do the requests take?

Dashboard layout:
┌──────────────────┬──────────────────┬──────────────────┐
│   REQUEST RATE   │   ERROR RATE     │   LATENCY (p99)  │
│   ▆▆▆▇▇▇▇▇▆▆   │   ▁▁▁▁▂▁▁▁▁▁   │   ▃▃▃▃▃▃▅▇▃▃   │
│   8,234 req/s    │   0.3%           │   250ms          │
└──────────────────┴──────────────────┴──────────────────┘
```

### The USE Method (Infrastructure Resources)

```
UTILIZATION: What % of the resource is being used?
SATURATION:  How much work is queued/waiting?
ERRORS:      Any errors related to this resource?

Apply to each resource:
  CPU:    utilization=75%, saturation=load_avg=12, errors=0
  Memory: utilization=85%, saturation=swap_used=2GB, errors=OOM_kills=0
  Disk:   utilization=60%, saturation=io_queue=5, errors=read_errors=0
  Network:utilization=40%, saturation=socket_backlog=100, errors=drops=3
```

### Four Golden Signals (Google SRE)

```
  LATENCY:     How long requests take (distinguish success vs error latency)
  TRAFFIC:     How much demand (requests/sec, sessions, I/O)
  ERRORS:      Rate of failed requests (explicit 5xx, implicit timeout)
  SATURATION:  How "full" the service is (memory %, CPU %, queue depth)
```

---

## 4. Real Systems

| Company | Metrics Stack |
|---------|--------------|
| **Google** | Monarch (custom TSDB), Borgmon (predecessor to Prometheus) |
| **Netflix** | Atlas (open-sourced, dimensional time-series database) |
| **Uber** | M3 (open-sourced, distributed TSDB built on Prometheus + custom) |
| **Soundcloud** | Created Prometheus (now CNCF graduated project) |
| **Grafana Labs** | Grafana (visualization) + Mimir (scalable Prometheus) |

---

## 5. Practical Code

```javascript
const promClient = require('prom-client');

// Create a Registry
const register = new promClient.Registry();
promClient.collectDefaultMetrics({ register }); // CPU, memory, GC metrics

// RED metrics
const httpRequestsTotal = new promClient.Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'path', 'status'],
  registers: [register],
});

const httpRequestDuration = new promClient.Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'path'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
  registers: [register],
});

const activeConnections = new promClient.Gauge({
  name: 'active_connections',
  help: 'Number of active connections',
  registers: [register],
});

// Middleware to track all requests
function metricsMiddleware(req, res, next) {
  activeConnections.inc();
  const end = httpRequestDuration.startTimer({ method: req.method, path: req.route?.path || req.path });

  res.on('finish', () => {
    end();
    activeConnections.dec();
    httpRequestsTotal.inc({
      method: req.method,
      path: req.route?.path || req.path,
      status: res.statusCode,
    });
  });

  next();
}

// Custom business metrics
const ordersPlaced = new promClient.Counter({
  name: 'orders_placed_total',
  help: 'Total orders placed',
  labelNames: ['payment_method'],
  registers: [register],
});

const cartValue = new promClient.Histogram({
  name: 'cart_value_dollars',
  help: 'Shopping cart value at checkout',
  buckets: [10, 25, 50, 100, 250, 500, 1000],
  registers: [register],
});

// Expose metrics endpoint for Prometheus scraping
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| High-cardinality labels | `userId` as label = millions of time series → OOM | Use low-cardinality: method, status, endpoint pattern |
| Averaging latency | Average hides tail latency (p99 might be 10x p50) | Use percentiles: p50, p95, p99 |
| No business metrics | Only infra metrics, can't answer "are users happy?" | Track: orders/sec, signups, checkout success rate |
| Dashboard with 50 panels | Information overload, nobody looks at it | Primary dashboard: 4-6 panels (RED method). Drill-down for details. |
| Metrics without alerting | Beautiful dashboard, but nobody is watching at 3 AM | Set alerts on SLO-based thresholds (error budget burn rate) |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Counter: only goes up (requests, errors)               │
│  Gauge: goes up and down (connections, memory)           │
│  Histogram: value distribution (latency percentiles)     │
│  RED: Rate, Errors, Duration (for services)              │
│  USE: Utilization, Saturation, Errors (for resources)    │
│  Golden Signals: Latency, Traffic, Errors, Saturation    │
│  p99 > average for latency — always use percentiles      │
│  Low cardinality labels only — never userId or requestId │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your p50 latency is 20ms but p99 is 2 seconds. What does this distribution tell you? How would you investigate?

2. You add `userId` as a Prometheus label. You have 5 million users. What happens to Prometheus?

3. Design a RED dashboard for an e-commerce checkout service. What panels would you include?

4. Your error rate metric shows 0.5%, within SLO. But users are complaining. What might the metric be missing?

---

## 9. Answer Key

1. **Bimodal distribution**: 99% of requests are fast (cache hits, simple queries). 1% are very slow (cache misses → cold DB queries, or specific endpoints). **Investigate**: (a) Break down by endpoint — which path has high p99? (b) Check for cache miss correlation. (c) Look at slow request traces — find common patterns. (d) Check for GC pauses or connection pool exhaustion in the slow tail.

2. **Cardinality explosion**: 5M users × 5 methods × 10 endpoints = 250M time series. Prometheus stores each time series independently. Result: massive memory usage (100GB+), slow queries, eventual OOM crash. **Rule**: metric labels should have < 100 unique values. Put userId in logs and traces, not metrics.

3. **Checkout RED dashboard**: **Row 1**: Request rate (orders/sec), Error rate (% failed checkouts), p50/p99 latency. **Row 2**: Error breakdown by type (payment declined, cart expired, inventory unavailable). **Row 3**: Payment method distribution (credit card, PayPal, Apple Pay). **Row 4**: Cart value histogram, conversion rate (checkouts / cart views). **Alert rules**: error rate > 2%, p99 > 5s, order rate drops > 50% from baseline.

4. **Metric blind spots**: (a) Counting only server errors (5xx) — client errors (4xx) from broken UI aren't in error rate. (b) Timeout requests never reach the server → not counted at all. (c) Partial failures: response returns 200 but with incomplete data. (d) CDN errors: users get errors from CDN, never reaching backend metrics. (e) Mobile app crashes: client-side failures don't show in server metrics. **Fix**: add client-side error tracking (Sentry, Crashlytics) + synthetic monitoring.
