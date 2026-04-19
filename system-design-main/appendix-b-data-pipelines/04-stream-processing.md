# ⚡ Stream Processing

---

## 1. Simple Explanation

Stream processing handles data **one event at a time as it arrives**, in contrast to batch processing which collects data and processes it in chunks. It's essential for real-time analytics, fraud detection, and live dashboards.

```
Batch:    Collect 1 hour of data → process all at once → results available after 1 hour
Stream:   Each event → process immediately → result in milliseconds
```

---

## 2. Real-World Analogy

**Assembly line vs warehouse**: Batch = workers wait until a truckload of products arrives, then process everything at once. Stream = products come one by one on a conveyor belt, each processed as it passes by. The assembly line gives you immediate output per item.

---

## 3. Technical Deep Dive

### Stream Processing Concepts

```
EVENT: Single data record (user clicked, order placed, temperature reading)
STREAM: Unbounded, continuous sequence of events
WINDOW: Fixed time range for aggregation within a stream

WINDOW TYPES:
  Tumbling:  [0-5min] [5-10min] [10-15min]  (non-overlapping)
  Sliding:   [0-5min] [1-6min] [2-7min]     (overlapping, moves by step)
  Session:   [activity gap > 30min = new session] (gap-based)

EXAMPLE:
  "Count orders per 5-minute window"
  Tumbling window: 10:00-10:05 → 142 orders, 10:05-10:10 → 156 orders
```

### Event Time vs Processing Time

```
EVENT TIME:    When the event actually happened (embedded in event)
PROCESSING TIME: When the system processes the event

PROBLEM: Events arrive OUT OF ORDER and LATE
  Event A happened at 10:00:01, arrives at 10:00:03
  Event B happened at 10:00:02, arrives at 10:00:02
  Processing order: B then A (wrong order!)

WATERMARK: "I believe all events up to time T have arrived"
  Watermark at 10:00:05 = all events before 10:00:05 are here
  Late events (after watermark) → handle separately (update or discard)
```

### Exactly-Once Semantics

```
AT-MOST-ONCE:  Process event 0 or 1 time (may lose events)
AT-LEAST-ONCE: Process event 1+ times (may duplicate)
EXACTLY-ONCE:  Process event exactly 1 time (hardest to achieve)

HOW:
  Kafka + Flink achieves exactly-once via:
  1. Kafka transactions (atomic writes to output topics)
  2. Flink checkpointing (periodic state snapshots)
  3. Idempotent sinks (same event written twice = same result)
```

---

## 4. Real Systems

| Company | Stream Processing |
|---------|------------------|
| **LinkedIn** | Apache Kafka (created by LinkedIn) + Samza for stream processing |
| **Netflix** | Apache Flink for real-time personalization and monitoring |
| **Uber** | Apache Flink for real-time surge pricing and ETA calculation |
| **Twitter** | Heron (successor to Storm) for trending topics, real-time analytics |
| **Alibaba** | Apache Flink (largest deployment in the world — Singles' Day processing) |

---

## 5. Practical Code

```javascript
const { Kafka } = require('kafkajs');

// Kafka Streams-style processing in Node.js
const kafka = new Kafka({ brokers: ['kafka:9092'] });
const consumer = kafka.consumer({ groupId: 'fraud-detector' });
const producer = kafka.producer();

await consumer.connect();
await producer.connect();
await consumer.subscribe({ topic: 'transactions' });

// Windowed aggregation (tumbling 1-minute window)
const windows = new Map();

await consumer.run({
  eachMessage: async ({ message }) => {
    const event = JSON.parse(message.value.toString());

    // Fraud detection: flag if user > 5 transactions in 1 minute
    const windowKey = `${event.userId}:${Math.floor(Date.now() / 60000)}`;
    const count = (windows.get(windowKey) || 0) + 1;
    windows.set(windowKey, count);

    if (count > 5) {
      await producer.send({
        topic: 'fraud-alerts',
        messages: [{ key: event.userId, value: JSON.stringify({
          type: 'HIGH_VELOCITY',
          userId: event.userId,
          transactionCount: count,
          window: '1 minute',
        })}],
      });
    }

    // Clean old windows (every 100 events)
    if (Math.random() < 0.01) {
      const cutoff = Math.floor(Date.now() / 60000) - 5;
      for (const [key] of windows) {
        if (parseInt(key.split(':')[1]) < cutoff) windows.delete(key);
      }
    }
  }
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Ignoring out-of-order events | Wrong aggregation results | Use event time + watermarks |
| Assuming exactly-once is free | Exactly-once requires transactions, checkpoints, idempotent sinks | Design for at-least-once + idempotent processing |
| Unbounded state | Windowed counts grow forever → OOM | Set TTL on window state, clean old windows |
| Using batch for real-time needs | Batch = hourly delay | Stream processing for sub-second latency |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Stream: process each event on arrival (real-time)      │
│  Windows: tumbling (fixed), sliding (overlapping),      │
│           session (gap-based)                           │
│  Event time > processing time for correctness           │
│  Watermarks: "all events before T have arrived"         │
│  Exactly-once: Kafka transactions + Flink checkpoints   │
│  Tools: Kafka Streams, Apache Flink, Spark Streaming    │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. What's the difference between tumbling and sliding windows? When would you use each?
2. A transaction event with timestamp 10:00:01 arrives at 10:05:00. Your watermark is at 10:03:00. What happens?
3. Why is exactly-once processing so hard in distributed stream processing? How does Kafka + Flink achieve it?

---

## 9. Answer Key

1. **Tumbling**: fixed, non-overlapping windows [0-5, 5-10, 10-15]. Use for: "orders per 5-minute interval." Each event belongs to exactly one window. **Sliding**: overlapping windows [0-5, 1-6, 2-7] with a slide interval. Use for: "orders in the last 5 minutes, updated every minute." Events can belong to multiple windows. Sliding is more granular but uses more memory.

2. **Late event**: The event is 5 minutes late (event time 10:00:01, arrival 10:05:00). The watermark (10:03:00) has already passed event time → window 10:00-10:05 may already be closed. Options: (a) Discard late event (simplest, some data loss). (b) Allowed lateness — keep the window open for an extra N minutes. (c) Emit updated/corrected result (retraction). Flink supports allowed lateness + side output for late events.

3. **Exactly-once difficulty**: (a) Consumer reads message from Kafka → processes → writes result → commits offset. If crash after write but before commit → re-read and re-process → duplicate output. (b) **Kafka + Flink solution**: Flink checkpoints state atomically with Kafka offsets. On recovery, state + offsets are restored together → no duplicates. Flink's sink uses Kafka transactions (writes are atomic). The entire read-process-write cycle is atomic.
