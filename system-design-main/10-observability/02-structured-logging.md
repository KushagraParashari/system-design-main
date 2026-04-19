# 📝 Structured Logging

---

## 1. Simple Explanation

Structured logging means writing log entries as **machine-parseable data** (JSON) instead of free-form text strings. This makes logs searchable, filterable, and aggregatable — turning them from a debugging afterthought into a powerful observability tool.

```
UNSTRUCTURED (bad):
  "[2024-01-15 10:30:00] ERROR - Payment failed for user 123, order #456, amount $99.99"

STRUCTURED (good):
  {
    "timestamp": "2024-01-15T10:30:00.123Z",
    "level": "error",
    "message": "Payment failed",
    "userId": "user-123",
    "orderId": "order-456",
    "amount": 99.99,
    "currency": "USD",
    "errorCode": "CARD_DECLINED",
    "traceId": "abc-xyz-123"
  }
```

---

## 2. Real-World Analogy

**Medical records**: Unstructured = doctor scribbles notes on a sticky note ("patient had chest pain, gave aspirin"). Structured = filling out a standardized form with fields (patient ID, symptom, severity 1-10, treatment given, dosage, time). The standardized form lets you query across thousands of patients: "How many patients with severity > 7 got aspirin within 10 minutes?"

---

## 3. Technical Deep Dive

### Log Structure Standards

```
EVERY LOG ENTRY MUST HAVE:
  timestamp     ISO 8601 with timezone (2024-01-15T10:30:00.123Z)
  level         debug | info | warn | error | fatal
  message       human-readable description
  service       which microservice produced this
  traceId       correlation ID for distributed tracing
  
CONTEXTUAL FIELDS (add as relevant):
  userId        who triggered this action
  requestId     unique ID for this request
  method        HTTP method or RPC name
  path          URL path or operation
  statusCode    HTTP status or error code
  duration      time taken in milliseconds
  error         error message/stack trace
  
NEVER LOG:
  ✗ Passwords or API keys
  ✗ Credit card numbers
  ✗ SSN or PII without masking
  ✗ Full request/response bodies (too large)
```

### Log Levels — When to Use Each

```
FATAL: Process cannot continue. Requires immediate pager alert.
  → "Database connection string missing from config"
  → "Out of memory, process exiting"

ERROR: Operation failed, but process continues.
  → "Payment charge failed: card declined"
  → "Failed to send email notification"

WARN: Something unexpected, but handled.
  → "Retry succeeded after 2 attempts"
  → "Cache miss rate above 50%"
  → "Deprecated API version called"

INFO: Normal operations worth recording.
  → "User logged in"
  → "Order created: order-456"
  → "HTTP 200 GET /api/users 45ms"

DEBUG: Development details. NEVER in production.
  → "SQL query: SELECT * FROM users WHERE..."
  → "Cache key: user:123, TTL: 300s"
```

### Log Aggregation Pipeline

```
App Instances → Log Shipper → Message Queue → Processor → Storage → UI
              (Fluentd/       (Kafka)        (Logstash)  (Elastic  (Kibana/
               Fluent Bit)                               search)    Grafana)

SCALE NUMBERS:
  1000 instances × 100 logs/sec = 100K logs/sec
  Average log: 500 bytes
  Daily volume: 100K × 500 × 86400 = 4.3TB/day
  
  Retention: 30 days = 129TB → need efficient storage + indexing
  
  COST OPTIMIZATION:
  - Sample debug/info logs (keep 10%)
  - Full retention for error/fatal (keep 100%)
  - Compress older logs
  - Move to cold storage (S3) after 7 days
```

---

## 4. Real Systems

| Company | Logging Stack |
|---------|--------------|
| **Stripe** | Custom structured logging, shipped to Elasticsearch. Every log includes request_id for correlation. |
| **Netflix** | Custom log library, shipped via Kafka to Elasticsearch. Processes 2B+ log events/day. |
| **Uber** | Zap logger (Go, high-performance), shipped to ELK. |
| **Airbnb** | Structured logging with automatic PII redaction. |
| **Datadog** | Offers log management SaaS — auto-parsing, ML-based anomaly detection on log patterns. |

---

## 5. Practical Code

```javascript
const winston = require('winston');
const { trace, context } = require('@opentelemetry/api');

// Create structured logger
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp({ format: 'YYYY-MM-DDTHH:mm:ss.SSSZ' }),
    winston.format.json()
  ),
  defaultMeta: { service: process.env.SERVICE_NAME || 'api' },
  transports: [
    new winston.transports.Console(),
    // Production: ship to ELK/Datadog via Fluentd
  ],
});

// Request context middleware
function requestLogger(req, res, next) {
  const requestId = req.headers['x-request-id'] || crypto.randomUUID();
  const span = trace.getSpan(context.active());
  const traceId = span?.spanContext()?.traceId;

  // Attach context to request
  req.logContext = { requestId, traceId, userId: req.user?.id };

  const start = Date.now();

  // Log request start
  logger.info('Request started', {
    ...req.logContext,
    method: req.method,
    path: req.path,
    userAgent: req.headers['user-agent'],
  });

  // Log request end
  res.on('finish', () => {
    const duration = Date.now() - start;
    const logData = {
      ...req.logContext,
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration,
    };

    if (res.statusCode >= 500) {
      logger.error('Request failed', logData);
    } else if (res.statusCode >= 400) {
      logger.warn('Client error', logData);
    } else {
      logger.info('Request completed', logData);
    }
  });

  next();
}

// PII masking helper
function maskPII(data) {
  const masked = { ...data };
  if (masked.email) masked.email = masked.email.replace(/(.{2}).*@/, '$1***@');
  if (masked.phone) masked.phone = '***' + masked.phone.slice(-4);
  if (masked.ssn) masked.ssn = '***-**-' + masked.ssn.slice(-4);
  if (masked.creditCard) masked.creditCard = '****' + masked.creditCard.slice(-4);
  return masked;
}

// Usage examples
logger.info('User created', maskPII({ email: 'alice@example.com', phone: '1234567890' }));
// → {"email": "al***@example.com", "phone": "***7890", ...}

logger.error('Payment failed', {
  orderId: 'order-456',
  errorCode: 'CARD_DECLINED',
  amount: 99.99,
  traceId: 'abc-123',
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Logging PII in plaintext | Compliance violation (GDPR, PCI-DSS), security risk | Mask or hash PII before logging |
| No trace ID in logs | Can't correlate logs to distributed traces | Include traceId in EVERY log entry |
| Logging at DEBUG level in production | Massive volume, performance impact, cost | Use INFO in production, DEBUG only for local development |
| String concatenation logs | `"User " + userId + " failed"` — can't query userId field | Use structured fields: `{ userId, message: "User failed" }` |
| No log sampling at scale | 100K logs/sec × $0.10/GB = massive cost | Sample INFO logs (10%), keep 100% of ERROR/FATAL |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Always log JSON, never free-form strings               │
│  Required fields: timestamp, level, message, traceId    │
│  Mask PII: emails, phone numbers, credit cards          │
│  Log levels: DEBUG (dev only) → INFO → WARN → ERROR     │
│  Pipeline: App → Shipper → Queue → Processor → Storage  │
│  Sample INFO (10%), keep 100% ERROR/FATAL               │
│  Cost at scale: TB/day — compress + cold storage + sample│
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your team logs 500GB/day. Each log is stored for 30 days. Storage costs $0.10/GB. What's the monthly cost? How would you reduce it by 60%?

2. A developer logs: `console.log("Error: " + err.message + " for user " + userId)`. List 3 problems with this approach.

3. Why is `traceId` the most important field in a structured log entry?

4. Your logs show 10,000 "Payment failed" errors in the last hour, but your error rate metric shows only 2%. How is this possible?

---

## 9. Answer Key

1. **Cost**: 500GB/day × 30 days × $0.10/GB = **$1,500/month**. **Reduce 60%**: (a) Sample INFO logs at 10% → saves ~40% (most logs are INFO). (b) Compress logs (gzip = 5-10x reduction). (c) Move logs older than 7 days to cold storage (S3 at $0.023/GB). (d) Drop DEBUG logs entirely. Combined savings: easily 60-80%.

2. **Problems**: (a) Not machine-parseable — can't search for `userId=123` without regex. (b) PII exposure — userId and potentially sensitive error details logged in plain text. (c) No structured fields — can't aggregate "how many errors per user?" (d) No traceId — can't correlate to the request that caused this error. (e) Uses console.log — no log level, no timestamp, no service name.

3. **TraceId importance**: it's the **correlation key** that connects logs across multiple services AND links logs to distributed traces. When you get paged at 3 AM, the traceId lets you: find ALL logs for the failing request across all 15 services, open the distributed trace to see which service is slow, and correlate with metrics. Without traceId, you're searching through millions of log lines manually.

4. **Explanation**: error rate = errors / total requests. If you have 10K errors but 500K total requests, error rate = 2%. The absolute number (10K) looks alarming, but relative to total traffic it's 2%. **Both views matter**: relative rate for SLO monitoring, absolute count for impact assessment (10K failed payments = potentially $1M lost revenue).
