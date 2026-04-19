# 🔗 Distributed Tracing

---

## 1. Simple Explanation

Distributed tracing tracks a **single request's journey** across multiple services. When a user clicks "buy", the request might touch 10+ microservices. A trace shows you exactly what happened in each service, how long each step took, and where failures occurred.

```
User clicks "Buy" → API Gateway → Auth → Cart → Inventory → Payment → Order → Email
                     5ms          20ms   15ms   50ms         200ms     30ms     10ms
                                                              ↑
                                                         BOTTLENECK!
                                    ├──────── Total: 330ms ────────┤
```

---

## 2. Real-World Analogy

**Package tracking**: When you order from Amazon, you get a tracking number (trace ID). You can see: "Package left warehouse (span 1) → arrived at sorting facility (span 2) → on delivery truck (span 3) → delivered (span 4)." Each step has a timestamp and duration. If the package is late, you can see exactly which step caused the delay.

---

## 3. Technical Deep Dive

### Trace Structure

```
TRACE: Collection of spans representing one request
  Trace ID: unique identifier for the entire request
  
SPAN: A single unit of work within a trace
  ├── Span ID: unique identifier for this operation
  ├── Parent Span ID: who called me (builds the tree)
  ├── Service name: which microservice
  ├── Operation name: what was done ("db.query", "http.request")
  ├── Start time + Duration
  ├── Status: OK, ERROR
  ├── Tags: key-value metadata (http.method, http.status_code)
  └── Events/Logs: timestamped events within the span

WATERFALL VIEW:
  ┌─ api-gateway ──────────────────────────────────────────┐ 330ms
  │  ┌─ auth-service ──────┐                               │
  │  └─────────────────────┘ 20ms                          │
  │  ┌─ cart-service ────────────┐                         │
  │  │  ┌─ db.query ────┐       │                         │
  │  │  └───────────────┘ 10ms  │                         │
  │  └───────────────────────────┘ 15ms                    │
  │  ┌─ payment-service ────────────────────────────┐      │
  │  │  ┌─ stripe-api ──────────────────────┐       │      │
  │  │  └───────────────────────────────────┘ 180ms │      │
  │  └──────────────────────────────────────────────┘ 200ms│
  └────────────────────────────────────────────────────────┘
```

### Context Propagation

```
HOW TRACE ID TRAVELS BETWEEN SERVICES:

  Service A                          Service B
  ┌──────────┐                      ┌──────────┐
  │ Create   │  HTTP Header:        │ Extract  │
  │ trace ID │ ─────────────────→   │ trace ID │
  │ abc-123  │  traceparent:       │ abc-123  │
  └──────────┘  00-abc123-span1-01  └──────────┘

W3C Trace Context header format:
  traceparent: version-traceId-parentSpanId-flags
  traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

PROPAGATION METHODS:
  HTTP: traceparent header (W3C standard)
  gRPC: metadata
  Kafka: message headers
  Redis: not built-in (requires custom implementation)
```

### Sampling Strategies

```
At high scale, you can't trace EVERY request (too expensive).

HEAD-BASED SAMPLING:
  Decision made at the START of the trace.
  "Sample 10% of all requests"
  ✅ Simple, predictable cost
  ❌ Might miss rare errors (they're in the 90% not sampled)

TAIL-BASED SAMPLING:
  Decision made AFTER the trace completes.
  "Keep all traces with errors or latency > 1 second"
  ✅ Captures ALL interesting traces
  ❌ Must buffer all traces temporarily (memory intensive)
  ❌ More complex to implement

ADAPTIVE SAMPLING:
  Dynamically adjust rate based on traffic.
  High traffic → lower sample rate. Low traffic → higher rate.
  ✅ Controls cost while maintaining coverage
```

---

## 4. Real Systems

| System | Origin | Used By |
|--------|--------|---------|
| **Dapper** | Google's internal tracing system (2010 paper) | Inspired all modern tracers |
| **Jaeger** | Open-source by Uber | CNCF graduated, widely adopted |
| **Zipkin** | Open-source by Twitter | One of the earliest open-source tracers |
| **AWS X-Ray** | AWS managed tracing | Deep AWS service integration |
| **OpenTelemetry** | CNCF merger of OpenTracing + OpenCensus | Industry standard for instrumentation |

---

## 5. Practical Code

```javascript
const { trace, SpanKind, SpanStatusCode } = require('@opentelemetry/api');

const tracer = trace.getTracer('checkout-service');

// Manual span creation
async function processCheckout(cart) {
  // Create a parent span
  return tracer.startActiveSpan('checkout.process', async (parentSpan) => {
    try {
      // Child span: validate cart
      const items = await tracer.startActiveSpan('cart.validate', async (span) => {
        span.setAttribute('cart.items', cart.items.length);
        span.setAttribute('cart.total', cart.total);
        const result = await validateCart(cart);
        span.end();
        return result;
      });

      // Child span: charge payment
      const payment = await tracer.startActiveSpan('payment.charge', 
        { kind: SpanKind.CLIENT },
        async (span) => {
          span.setAttribute('payment.method', cart.paymentMethod);
          span.setAttribute('payment.amount', cart.total);
          try {
            const result = await chargePayment(cart);
            span.setAttribute('payment.transactionId', result.id);
            span.end();
            return result;
          } catch (err) {
            span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
            span.recordException(err);  // Attach error details to span
            span.end();
            throw err;
          }
        }
      );

      // Child span: create order
      const order = await tracer.startActiveSpan('order.create', async (span) => {
        const result = await createOrder(cart, payment);
        span.setAttribute('order.id', result.id);
        span.end();
        return result;
      });

      parentSpan.setStatus({ code: SpanStatusCode.OK });
      return order;
    } catch (err) {
      parentSpan.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      throw err;
    } finally {
      parentSpan.end();
    }
  });
}

// Auto-instrumentation for HTTP calls (propagates trace context)
const { HttpInstrumentation } = require('@opentelemetry/instrumentation-http');
const { ExpressInstrumentation } = require('@opentelemetry/instrumentation-express');
const { PgInstrumentation } = require('@opentelemetry/instrumentation-pg');

// These automatically create spans for:
// - Incoming HTTP requests (Express)
// - Outgoing HTTP requests (fetch/axios)
// - Database queries (PostgreSQL)
// - And propagate traceparent headers automatically
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Not propagating trace context | Traces break at service boundaries → disconnected spans | Use W3C traceparent header, auto-instrumentation handles this |
| Tracing 100% of requests | Massive storage costs (TBs/day at scale) | Use tail-based sampling: keep errors + slow traces, sample rest |
| Only tracing HTTP calls | Missing DB queries, cache calls, queue operations | Auto-instrument: HTTP, database, Redis, Kafka, gRPC |
| No error details in spans | Trace shows "error" but no WHY | Use `span.recordException(err)` to attach stack traces |
| Not connecting traces to logs/metrics | Three separate systems, no correlation | Use traceId in all three pillars (logs, metrics exemplars, traces) |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Trace = full request journey across services           │
│  Span = one operation (DB query, HTTP call, processing) │
│  traceparent header: propagates trace ID between services│
│  Sampling: head-based (simple), tail-based (smart)       │
│  OpenTelemetry = industry standard for instrumentation   │
│  Auto-instrument: HTTP, DB, Redis, Kafka, gRPC            │
│  Connect traces to logs via shared traceId               │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. A user reports a checkout timeout. You have the request ID. Walk through how you'd use distributed tracing to find the root cause.

2. Your system processes 50K requests/sec. Each trace has 10 spans, each span is ~500 bytes. How much trace data is generated per day? What sampling strategy would you use?

3. Service A calls Service B via HTTP. Service B calls Service C via gRPC. How does the trace ID travel across all three services?

4. What's the difference between head-based and tail-based sampling? When would you prefer each?

---

## 9. Answer Key

1. **Diagnosis flow**: (a) Search traces by request ID. (b) Open the trace waterfall view. (c) See: API Gateway (5ms) → Auth (15ms) → Cart (10ms) → Inventory (20ms) → Payment (timeout after 30,000ms). (d) Payment span shows: outbound HTTP call to `stripe.com` → no response. (e) Open Payment span details: `error=ConnectionTimeout`, `stripe.endpoint=api.stripe.com/v1/charges`. (f) Root cause: Stripe API was down or unreachable. (g) Check Stripe's status page → confirmed outage. Total diagnosis time: 2 minutes.

2. **Data calculation**: 50K req/sec × 10 spans × 500 bytes = 250MB/sec = **21.6TB/day**. **Sampling strategy**: tail-based — keep 100% of errors and slow traces (>1s), sample 1% of successful traces. Estimated reduction: ~10x → 2.16TB/day. Cost for 30-day retention: ~$5K-15K/month on Jaeger/Grafana Tempo.

3. **Propagation**: (a) Service A creates trace ID `abc-123`, adds it to HTTP request header: `traceparent: 00-abc123-spanA-01`. (b) Service B reads `traceparent` from incoming HTTP headers, creates child span with parent=spanA, same trace ID. (c) Service B calls Service C via gRPC — trace ID is added to gRPC metadata: `traceparent: 00-abc123-spanB-01`. (d) Service C reads from gRPC metadata, creates child span. All three services share trace ID `abc-123`.

4. **Head-based**: decision at the START. "Trace 10% of all requests." Pros: simple, predictable cost, no buffering needed. Cons: 90% of traces discarded immediately — might miss the rare error trace. **Tail-based**: decision AFTER trace completes. "Keep all traces with errors or latency > 1s." Pros: captures ALL interesting traces. Cons: must buffer all traces in memory until completion (expensive at scale), more complex infrastructure. **Prefer head-based** for cost-sensitive environments. **Prefer tail-based** when you need to capture every error (payment systems, critical paths).
