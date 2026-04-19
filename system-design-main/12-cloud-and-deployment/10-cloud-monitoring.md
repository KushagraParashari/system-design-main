# 📊 Monitoring & CloudWatch

---

## 1. Simple Explanation (Beginner Level)

**Monitoring** = watching your system's health in real-time so you can fix problems before users notice them. AWS CloudWatch is the central monitoring service that collects **metrics** (CPU, memory, request count), stores **logs** (application output), triggers **alarms** (alert when CPU > 80%), and creates **dashboards** (visual graphs).

```
Without monitoring:
  User: "App is down!"
  You: "What? Since when? Let me SSH into the server..."

With monitoring:
  CloudWatch alarm at 2 AM: "CPU > 90% for 5 minutes"
  Auto Scaling: Already added 2 more servers
  You: Still sleeping peacefully
```

---

## 2. Real-World Analogy

| Monitoring Concept | Analogy |
|---|---|
| **Metrics** | Car dashboard — speed, fuel, engine temperature |
| **Logs** | Black box recorder — everything that happened |
| **Alarms** | Warning lights — "engine overheating!" |
| **Dashboard** | Control room — all gauges in one screen |
| **Tracing** | GPS tracking — follow a delivery from start to finish |

---

## 3. Technical Working (Step-by-Step)

### Observability Pillars

```
┌──────────────────────────────────────────────────────────┐
│          THREE PILLARS OF OBSERVABILITY                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. METRICS (Numbers)                                    │
│     "CPU is at 75%"                                      │
│     "200 requests/sec"                                   │
│     "Response time p99 = 500ms"                          │
│     → CloudWatch Metrics                                 │
│                                                          │
│  2. LOGS (Text)                                          │
│     "2024-01-15 Error: DB connection timeout"            │
│     "User 123 placed order 456"                          │
│     → CloudWatch Logs                                    │
│                                                          │
│  3. TRACES (Request Journey)                             │
│     "Request → API Gateway → Lambda → DynamoDB (200ms)"  │
│     "Slow: 800ms at DynamoDB GetItem"                    │
│     → AWS X-Ray                                          │
│                                                          │
│  Together they answer:                                   │
│  Metrics: "Something is wrong" (what)                    │
│  Logs: "Here's the error" (why)                          │
│  Traces: "This service is slow" (where)                  │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### CloudWatch Architecture

```
┌──────────────────────────────────────────────────────────┐
│            CLOUDWATCH ARCHITECTURE                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Data Sources:                                           │
│  ├── EC2 (CPU, Network, Disk)                            │
│  ├── RDS (Connections, IOPS, Replication Lag)            │
│  ├── ALB (Request Count, Latency, 5xx)                   │
│  ├── Lambda (Invocations, Errors, Duration)              │
│  ├── Custom Metrics (your app → CloudWatch API)          │
│  └── Logs (application stdout/stderr)                    │
│         │                                                │
│         ▼                                                │
│  ┌─────────────────────────────────────────┐             │
│  │          CloudWatch                      │             │
│  │  ┌─────────┐  ┌────────┐  ┌──────────┐ │             │
│  │  │ Metrics  │  │ Logs   │  │ Alarms   │ │             │
│  │  │ Store    │  │ Groups │  │ Engine   │ │             │
│  │  └────┬────┘  └───┬────┘  └────┬─────┘ │             │
│  │       │           │            │        │             │
│  │  ┌────┴───────────┴────────────┴─────┐  │             │
│  │  │         Dashboards                │  │             │
│  │  └───────────────────────────────────┘  │             │
│  └─────────────────────────────────────────┘             │
│         │              │              │                   │
│         ▼              ▼              ▼                   │
│     Dashboard      SNS Alert      Auto Scaling           │
│     (Grafana)      (PagerDuty)    (Scale up/down)        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Key Metrics to Monitor

| Service | Critical Metrics | Alarm Threshold |
|---|---|---|
| **EC2** | CPUUtilization, StatusCheckFailed | CPU > 80%, StatusCheck = 1 |
| **RDS** | FreeableMemory, ReadIOPS, CPUUtilization, ReplicaLag | Memory < 1GB, CPU > 80% |
| **ALB** | HTTPCode_Target_5XX, TargetResponseTime, HealthyHostCount | 5XX > 10/min, Latency > 2s |
| **Lambda** | Errors, Duration, Throttles, ConcurrentExecutions | Errors > 0, Throttles > 0 |
| **SQS** | ApproximateAgeOfOldestMessage, NumberOfMessagesVisible | Age > 300s, Messages > 10000 |
| **DynamoDB** | ThrottledRequests, ConsumedReadCapacity | Throttles > 0 |

---

## 4. Where Used in Real Systems?

| Company | Monitoring Stack |
|---|---|
| **Netflix** | Atlas (custom metrics) + ELK (logs) + custom alerting |
| **Uber** | M3 (metrics) + ELK (logs) + Jaeger (tracing) |
| **Airbnb** | CloudWatch + Datadog + PagerDuty |
| **Stripe** | Custom + Grafana dashboards + PagerDuty on-call |
| **Most AWS apps** | CloudWatch (metrics/logs/alarms) + X-Ray (traces) |

---

## 5. Practical Example

### Custom Metrics from Node.js App
```javascript
const AWS = require('aws-sdk');
const cloudwatch = new AWS.CloudWatch({ region: 'ap-south-1' });

// Publish custom metric
async function publishMetric(metricName, value, unit = 'Count') {
  await cloudwatch.putMetricData({
    Namespace: 'MyApp',
    MetricData: [{
      MetricName: metricName,
      Value: value,
      Unit: unit,
      Timestamp: new Date(),
      Dimensions: [
        { Name: 'Environment', Value: process.env.NODE_ENV },
        { Name: 'Service', Value: 'user-api' },
      ],
    }],
  }).promise();
}

// Middleware: Track request latency + status codes
function metricsMiddleware(req, res, next) {
  const start = Date.now();
  
  res.on('finish', async () => {
    const duration = Date.now() - start;
    
    // Publish latency
    await publishMetric('RequestLatency', duration, 'Milliseconds');
    
    // Publish status code counts
    if (res.statusCode >= 500) {
      await publishMetric('5xxErrors', 1);
    } else if (res.statusCode >= 400) {
      await publishMetric('4xxErrors', 1);
    }
    
    // Publish request count
    await publishMetric('RequestCount', 1);
  });
  
  next();
}

// Track business metrics
async function trackOrderPlaced(total) {
  await publishMetric('OrdersPlaced', 1);
  await publishMetric('OrderValue', total, 'None');
}
```

### Structured Logging
```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  defaultMeta: {
    service: 'user-api',
    environment: process.env.NODE_ENV,
    version: process.env.APP_VERSION,
  },
  transports: [
    new winston.transports.Console(), // Goes to CloudWatch Logs via ECS/Lambda
  ],
});

// Usage: structured logs for easy searching
logger.info('Order placed', {
  userId: 'user_123',
  orderId: 'order_456',
  total: 1500,
  items: 3,
  paymentMethod: 'UPI',
});

// Error with context
logger.error('Payment failed', {
  userId: 'user_123',
  orderId: 'order_456',
  error: err.message,
  stack: err.stack,
  gateway: 'razorpay',
  retryCount: 2,
});

// CloudWatch Logs Insights query:
// fields @timestamp, @message
// | filter service = "user-api" AND level = "error"
// | stats count() by error
// | sort count desc
// | limit 20
```

### CloudWatch Alarm Setup
```javascript
const cloudwatch = new AWS.CloudWatch({ region: 'ap-south-1' });

async function createAlarms() {
  // Alarm 1: High 5XX error rate
  await cloudwatch.putMetricAlarm({
    AlarmName: 'High-5XX-Errors',
    ComparisonOperator: 'GreaterThanThreshold',
    EvaluationPeriods: 2,
    MetricName: 'HTTPCode_Target_5XX_Count',
    Namespace: 'AWS/ApplicationELB',
    Period: 60,       // 1 minute
    Statistic: 'Sum',
    Threshold: 10,    // More than 10 5xx errors in 1 minute
    ActionsEnabled: true,
    AlarmActions: [
      'arn:aws:sns:ap-south-1:123456789:ops-alerts', // SNS topic → PagerDuty
    ],
    Dimensions: [
      { Name: 'LoadBalancer', Value: 'app/myapp-alb/abc123' },
    ],
    AlarmDescription: 'Triggers when 5XX errors exceed 10 per minute for 2 consecutive minutes',
    TreatMissingData: 'notBreaching',
  }).promise();
  
  // Alarm 2: High response latency
  await cloudwatch.putMetricAlarm({
    AlarmName: 'High-API-Latency',
    ComparisonOperator: 'GreaterThanThreshold',
    EvaluationPeriods: 3,
    MetricName: 'TargetResponseTime',
    Namespace: 'AWS/ApplicationELB',
    Period: 60,
    ExtendedStatistic: 'p99',   // 99th percentile
    Threshold: 2.0,             // > 2 seconds
    AlarmActions: ['arn:aws:sns:ap-south-1:123456789:ops-alerts'],
    Dimensions: [
      { Name: 'LoadBalancer', Value: 'app/myapp-alb/abc123' },
    ],
  }).promise();
  
  // Alarm 3: Low healthy hosts (critical)
  await cloudwatch.putMetricAlarm({
    AlarmName: 'Low-Healthy-Hosts-CRITICAL',
    ComparisonOperator: 'LessThanThreshold',
    EvaluationPeriods: 1,
    MetricName: 'HealthyHostCount',
    Namespace: 'AWS/ApplicationELB',
    Period: 60,
    Statistic: 'Minimum',
    Threshold: 2,    // Less than 2 healthy hosts
    AlarmActions: ['arn:aws:sns:ap-south-1:123456789:critical-alerts'],
    Dimensions: [
      { Name: 'TargetGroup', Value: 'targetgroup/user-api-tg/abc123' },
      { Name: 'LoadBalancer', Value: 'app/myapp-alb/abc123' },
    ],
  }).promise();
  
  console.log('Alarms created');
}
```

### AWS X-Ray Tracing
```javascript
const AWSXRay = require('aws-xray-sdk');
const express = require('express');
const app = express();

// Instrument AWS SDK (traces DynamoDB, S3, etc. calls)
const AWS = AWSXRay.captureAWS(require('aws-sdk'));

// Instrument HTTP calls
const http = AWSXRay.captureHTTPs(require('http'));

// Instrument Express
app.use(AWSXRay.express.openSegment('user-api'));

app.get('/api/users/:id', async (req, res) => {
  // X-Ray automatically traces this DynamoDB call
  const dynamodb = new AWS.DynamoDB.DocumentClient();
  const user = await dynamodb.get({
    TableName: 'users',
    Key: { id: req.params.id },
  }).promise();
  
  // Add custom annotation (searchable in X-Ray)
  const segment = AWSXRay.getSegment();
  const subsegment = segment.addNewSubsegment('processUser');
  subsegment.addAnnotation('userId', req.params.id);
  subsegment.addMetadata('userDetails', user.Item);
  subsegment.close();
  
  res.json(user.Item);
});

app.use(AWSXRay.express.closeSegment());
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Only monitoring CPU/memory | Also monitor business metrics (orders/min, error rate) |
| Alerting on every small spike | Use multiple evaluation periods to avoid false alarms |
| Unstructured log messages (plain strings) | Use structured JSON logs for easy CloudWatch Insights queries |
| No runbook linked to alarms | Every alarm should have a runbook: what to check, how to fix |
| Not monitoring costs | Set up billing alarms — surprise AWS bills are real |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│          MONITORING & CLOUDWATCH                      │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Three Pillars:                                      │
│  ├── Metrics: Numbers (CPU, latency, error rate)     │
│  ├── Logs: Text (application events, errors)         │
│  └── Traces: Request journey (X-Ray)                 │
│                                                      │
│  CloudWatch:                                         │
│  ├── Metrics: Auto-collected + custom                │
│  ├── Logs: Centralized log storage + search          │
│  ├── Alarms: Alert on threshold breach               │
│  ├── Dashboards: Visual graphs                       │
│  └── Logs Insights: SQL-like log queries             │
│                                                      │
│  Best practice:                                      │
│  Monitor → Alert → Auto-remediate                    │
│  (CloudWatch → SNS → Lambda/Auto Scaling)            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What's the difference between metrics, logs, and traces? Give an example of each.**
2. **Design the monitoring setup for an e-commerce app. What alarms would you create?**
3. **CloudWatch Logs Insights vs Elasticsearch — when do you use each?**
4. **What are the "golden signals" of monitoring?**
5. **How does AWS X-Ray trace a request across microservices?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Metrics (numbers over time): CPU utilization = 75% at 14:30. Request rate = 500 req/s. p99 latency = 200ms. Metrics tell you WHAT is happening. Logs (text events): "2024-01-15 14:30:05 ERROR: Database connection pool exhausted. Active: 100, Max: 100". Logs tell you WHY something happened. Traces (request journey): Request #abc123: API Gateway (5ms) → Lambda (10ms) → DynamoDB GetItem (150ms) → DynamoDB PutItem (50ms) → Total: 215ms. Traces tell you WHERE the bottleneck is (DynamoDB GetItem took 70% of time).

**2.** E-commerce monitoring alarms: Infrastructure: CPU > 80% for 5 min, Memory < 10%, Disk > 90%, Healthy hosts < 2. Application: 5XX errors > 5/min, p99 latency > 3s, Error rate > 1%. Business: Orders/minute drops > 50% vs last hour (anomaly detection), Payment success rate < 95%, Cart abandonment spike. Database: RDS CPU > 70%, Free storage < 10GB, Replication lag > 5s, Connection count > 80% max. Queue: SQS message age > 5 minutes, Dead letter queue depth > 0. Cost: Daily spend > $X, Unusual service cost spike.

**3.** CloudWatch Logs Insights: built-in AWS, no extra cost (pay for data scanned), good for simple queries, 15-minute retention for real-time, integrates with alarms. Best for: operational debugging, small-medium log volume, AWS-native stack. Elasticsearch/OpenSearch: dedicated search cluster, rich full-text search, Kibana dashboards, complex aggregations, longer retention. Best for: large log volumes (TB/day), complex log analytics, application-level search, custom dashboards. Recommendation: start with CloudWatch Logs Insights. Move to OpenSearch when you need: cross-account log analysis, complex dashboards, log volume > 100GB/day.

**4.** Google's four golden signals: (1) Latency — how long requests take (track both success AND error latency), (2) Traffic — how many requests per second (demand on your system), (3) Errors — rate of failed requests (5XX, timeouts, wrong results), (4) Saturation — how "full" your system is (CPU, memory, disk, connections). If you can only monitor 4 things, monitor these. They cover: user experience (latency), load (traffic), correctness (errors), and capacity (saturation). RED method (for services): Rate, Errors, Duration. USE method (for resources): Utilization, Saturation, Errors.

**5.** X-Ray traces requests using a unique Trace ID propagated across services: (1) First service generates Trace ID (e.g., API Gateway creates `1-abc123-def456`), (2) Trace ID is passed via HTTP header `X-Amzn-Trace-Id` to downstream services, (3) Each service creates a "segment" with timing data, (4) Within a segment, calls to AWS services (DynamoDB, S3) or HTTP calls create "subsegments", (5) All segments are sent to X-Ray daemon → X-Ray service, (6) X-Ray assembles the full trace from segments across services. Result: a service map showing how services connect and where latency lives. X-Ray SDK instruments: AWS SDK calls, HTTP clients, SQL queries. Sampling: by default traces 1 request/sec + 5% of additional requests (configurable).

</details>

---

*Next: [../07-realtime-systems/01-tcp-vs-udp-realtime.md](../07-realtime-systems/01-tcp-vs-udp-realtime.md)*
