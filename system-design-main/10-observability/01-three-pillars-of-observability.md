# 👁️ Three Pillars of Observability

---

## 1. Simple Explanation

Observability is the ability to understand **what your system is doing** from the outside, by examining its outputs. The three pillars are the three types of data your system produces:

```
LOGS:     "What happened" — discrete events with details
METRICS:  "How is it performing" — numeric measurements over time
TRACES:   "How did a request flow" — end-to-end journey across services

Together they answer:
  Metrics → "Something is wrong" (alert triggers)
  Logs    → "What went wrong" (error details)
  Traces  → "Where it went wrong" (which service in the chain)
```

---

## 2. Real-World Analogy

**Hospital patient monitoring**: Metrics = vital signs monitor (heart rate, blood pressure — continuous numbers, triggers alarms). Logs = nurse notes ("Patient complained of pain at 2:15pm, administered ibuprofen"). Traces = patient journey ("Admitted → ER → X-ray → Surgery → ICU → Recovery"). You need all three to understand the patient's health.

---

## 3. Technical Deep Dive

### Pillar 1: Metrics

```
WHAT: Numeric values measured over time
FORMAT: name + labels + value + timestamp

Examples:
  http_requests_total{method="GET", status="200"} = 15432
  http_request_duration_seconds{quantile="0.99"} = 0.250
  memory_usage_bytes{instance="app-1"} = 2147483648

METRIC TYPES:
  Counter:   only goes up (total requests, total errors)
  Gauge:     goes up AND down (CPU %, active connections)
  Histogram: distribution of values (latency buckets)
  Summary:   pre-calculated percentiles (p50, p95, p99)

THE RED METHOD (for request-driven services):
  Rate:    requests per second
  Errors:  error rate (errors / total)
  Duration: latency distribution

THE USE METHOD (for resources):
  Utilization: % of resource used (CPU at 75%)
  Saturation:  work queued (disk I/O queue length)
  Errors:      error count (disk read errors)

TOOLS: Prometheus, Datadog, CloudWatch, Grafana
```

### Pillar 2: Logs

```
WHAT: Discrete events with context
FORMAT: timestamp + level + message + structured fields

STRUCTURED LOG (good):
  {
    "timestamp": "2024-01-15T10:30:00Z",
    "level": "ERROR",
    "service": "payment-api",
    "traceId": "abc-123",
    "userId": "user-456",
    "message": "Payment failed",
    "error": "Card declined",
    "amount": 99.99,
    "currency": "USD"
  }

UNSTRUCTURED LOG (bad):
  [ERROR] 2024-01-15 Payment failed for user 456 amount $99.99

WHY STRUCTURED: searchable, filterable, aggregatable
  Query: level=ERROR AND service=payment-api AND amount>100

LOG LEVELS:
  DEBUG:  development details (don't use in production)
  INFO:   normal operations (request handled, user logged in)
  WARN:   something unusual but handled (retry succeeded)
  ERROR:  something failed (request failed, exception thrown)
  FATAL:  system cannot continue (out of memory, config missing)

TOOLS: ELK (Elasticsearch + Logstash + Kibana), Loki, Datadog Logs
```

### Pillar 3: Distributed Traces

```
WHAT: A trace follows a single request across ALL services

CLIENT → API Gateway → Auth Service → Product Service → Database
         ├─ Span 1 ──┤              │                 │
                      ├── Span 2 ───┤                 │
                                    ├──── Span 3 ─────┤
         ├────────────── Trace (total) ───────────────┤

Each SPAN has:
  - Trace ID (ties all spans together)
  - Span ID (unique identifier)
  - Parent Span ID (who called me)
  - Service name
  - Operation name
  - Start time + duration
  - Tags (HTTP method, status code, user ID)

PROPAGATION:
  Trace ID is passed in HTTP headers:
  traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

TOOLS: Jaeger, Zipkin, AWS X-Ray, Datadog APM, OpenTelemetry
```

### Correlation: Connecting the Three Pillars

```
The power is in CORRELATION using trace IDs:

1. Alert fires: "Error rate > 5%" (METRIC)
2. Click through → Which trace IDs are erroring? (TRACE)
3. Click trace → Which span failed? (Auth service, 500ms timeout)
4. Find logs for that trace ID → "Connection pool exhausted" (LOG)
5. Root cause found in 2 minutes instead of 2 hours
```

---

## 4. Real Systems

| Company | Observability Stack |
|---------|-------------------|
| **Google** | Monarch (metrics), Dapper (traces → open-sourced as OpenTelemetry), custom logs |
| **Netflix** | Atlas (metrics), Edgar (distributed tracing), ELK for logs |
| **Uber** | M3 (metrics, open-sourced), Jaeger (traces, open-sourced), ELK |
| **Stripe** | Datadog (metrics + traces), structured logging with veneur |
| **Shopify** | Prometheus + Grafana (metrics), custom tracing, Splunk (logs) |

---

## 5. Practical Code

```javascript
// OpenTelemetry setup — all three pillars
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { PrometheusExporter } = require('@opentelemetry/exporter-prometheus');
const { JaegerExporter } = require('@opentelemetry/exporter-jaeger');

// Initialize OpenTelemetry
const sdk = new NodeSDK({
  traceExporter: new JaegerExporter({ endpoint: 'http://jaeger:14268/api/traces' }),
  metricReader: new PrometheusExporter({ port: 9464 }),
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();

// Structured logging with trace correlation
const winston = require('winston');
const { trace, context } = require('@opentelemetry/api');

const logger = winston.createLogger({
  format: winston.format.json(),
  transports: [new winston.transports.Console()],
});

function log(level, message, extra = {}) {
  const span = trace.getSpan(context.active());
  const traceId = span?.spanContext()?.traceId || 'no-trace';

  logger.log(level, message, {
    ...extra,
    traceId,           // ← Correlation! Connects log to trace
    service: 'api',
    timestamp: new Date().toISOString(),
  });
}

// Custom metrics
const { metrics } = require('@opentelemetry/api');
const meter = metrics.getMeter('app-metrics');

const requestCounter = meter.createCounter('http_requests_total', {
  description: 'Total HTTP requests',
});

const requestDuration = meter.createHistogram('http_request_duration_ms', {
  description: 'HTTP request duration in ms',
});

// Express middleware — captures all three pillars
function observabilityMiddleware(req, res, next) {
  const start = Date.now();

  res.on('finish', () => {
    const duration = Date.now() - start;
    const labels = { method: req.method, path: req.route?.path || req.path, status: res.statusCode };

    // Metric
    requestCounter.add(1, labels);
    requestDuration.record(duration, labels);

    // Log
    log('info', 'Request completed', { ...labels, duration });
  });

  next();
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Logs without trace IDs | Can't correlate logs to specific requests | Always include traceId in every log line |
| Too many custom metrics | Cardinality explosion, Prometheus OOM | Use labels wisely — avoid user IDs or request IDs as labels |
| No distributed tracing across services | "The request is slow" but can't tell which service is slow | Propagate trace context via HTTP headers (W3C Trace Context) |
| Only logging errors | Can't understand normal behavior to spot anomalies | Log INFO for key events (request start/end, DB queries) |
| Metrics without dashboards | Data collected but nobody looks at it | Build RED/USE dashboards, make them team home screens |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Metrics: numbers over time (RED + USE methods)         │
│  Logs: discrete events (structured JSON, not strings)   │
│  Traces: request journey across services                │
│  Correlation: trace ID connects all three pillars       │
│  OpenTelemetry: vendor-neutral standard for all three   │
│  Metrics alert you, traces locate it, logs explain it   │
│  HIGH CARDINALITY = death of metrics. Be careful.  │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your API's error rate spikes to 8%. Walk through how you'd use metrics, traces, and logs together to find the root cause in under 5 minutes.

2. What's the cardinality problem in metrics? Why is `http_requests{userId="..."}` dangerous?

3. Why is an unstructured log like `"Error processing user 123"` worse than a structured log? Give concrete reasons.

4. Your system has 15 microservices. A request from the mobile app takes 3 seconds. Without distributed tracing, how would you find the slow service? With tracing?

---

## 9. Answer Key

1. **5-minute diagnosis flow**: (a) **Metrics dashboard**: see error rate spike at 14:32, correlate with deployment at 14:30 → likely cause. Check which endpoints: `/api/checkout` has 40% error rate (others normal). (b) **Traces**: filter traces for `/api/checkout` with status=500. See: API Gateway → Auth (OK, 20ms) → Checkout (OK, 50ms) → Payment Service (ERROR, timeout after 5s). (c) **Logs**: filter by traceId from failing trace → Payment Service log: "Connection refused to payment-provider.com:443". Root cause: external payment provider is down.

2. **Cardinality problem**: each unique label combination creates a new time series. `userId` with 10M users × 5 HTTP methods × 10 endpoints = 500M time series → Prometheus runs out of memory and crashes. **Rule**: labels should have LOW cardinality (method: ~5 values, status: ~5 values). NEVER use user IDs, request IDs, or session IDs as metric labels. Put those in logs instead.

3. **Structured > unstructured**: (a) Can't search: "find all errors for user 123 with amount > $100" — impossible to query unstructured text reliably. (b) Can't aggregate: "how many errors per user?" requires parsing strings. (c) Can't alert: metric extraction from structured fields is easy, from text requires regex. (d) Can't correlate: no traceId field to link to traces. (e) Format varies by developer: "Error processing user 123" vs "user_123 processing error" — no consistency.

4. **Without tracing**: check each service's logs/metrics individually. 15 services × 2 minutes each = 30 minutes minimum. Might not even find it if the slow service looks fine in isolation (it's waiting on another service). **With tracing**: filter traces where duration > 2s. Open one trace → waterfall shows: Service A (5ms) → Service B (10ms) → Service K (2700ms) → Service L (20ms). Service K is the bottleneck. Click on Service K's span → see it's doing a full table scan. Total time: 2 minutes.
