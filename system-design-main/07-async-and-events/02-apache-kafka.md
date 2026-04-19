# 📊 Apache Kafka

---

## 1. Simple Explanation

Kafka is a **distributed event streaming platform** — a durable, ordered, replayable log. Unlike traditional message queues (where messages are consumed and deleted), Kafka retains messages for a configurable period, allowing multiple consumers to read at their own pace and replay history.

```
Traditional Queue: Message consumed → deleted forever
Kafka:            Message consumed → STILL THERE for other consumers
                  Can replay from any point. It's a distributed LOG.
```

---

## 3. Technical Deep Dive

### Core Concepts

```
TOPIC:     A category/feed of messages (like "order-events", "user-activity")
PARTITION: A topic is split into partitions for parallelism
           Each partition is an ordered, append-only log
OFFSET:    Position of a message within a partition
           Consumer tracks its offset (like a bookmark)
PRODUCER:  Writes messages to topics
CONSUMER:  Reads messages from topics
CONSUMER GROUP: Multiple consumers sharing the work — each partition
                assigned to exactly one consumer in the group

  Topic: order-events (3 partitions)
  ┌─────────────────────────────────────┐
  │ Partition 0: [msg0][msg1][msg2][msg3]│ → Consumer A
  │ Partition 1: [msg0][msg1][msg2]     │ → Consumer B
  │ Partition 2: [msg0][msg1][msg2][msg3]│ → Consumer C
  └─────────────────────────────────────┘
  
  Ordering guaranteed WITHIN a partition (not across).
  Same key → same partition → ordered processing.
```

### Key Design Decisions

```
PARTITION KEY:
  Determines which partition a message goes to.
  hash(key) % num_partitions = partition
  
  ✅ Same user_id → same partition → ordered per user
  ❌ No key → round-robin (no ordering guarantee)
  
  Choose key: user_id, order_id, entity that needs ordering.

PARTITION COUNT:
  = Maximum parallelism (max consumers in a group)
  Start with: 6-12 for most topics
  "More partitions" = more parallelism but more overhead

RETENTION:
  How long to keep messages.
  Time-based: 7 days (default), 30 days, forever
  Size-based: 50GB per partition
```

### Kafka vs Traditional Queues

```
┌──────────────────┬────────────────────┬───────────────────┐
│ Feature          │ Kafka              │ RabbitMQ / SQS   │
├──────────────────┼────────────────────┼───────────────────┤
│ Model            │ Distributed log    │ Message broker    │
│ Messages after   │ Retained (days)    │ Deleted after ack │
│ consumption      │                    │                   │
│ Replay           │ ✅ Yes (rewind)     │ ❌ No              │
│ Ordering         │ Per partition      │ Not guaranteed*   │
│ Throughput       │ Millions/sec       │ Thousands/sec     │
│ Consumer model   │ Pull (consumer     │ Push (broker      │
│                  │ controls pace)     │ pushes to client) │
│ Best for         │ Event streaming,   │ Task queues,      │
│                  │ ETL, CDC           │ job processing    │
└──────────────────┴────────────────────┴───────────────────┘
```

---

## 4. Where Used?

| Company | Kafka Usage |
|---|---|
| **LinkedIn** | Created Kafka. Activity streaming, metrics |
| **Netflix** | Event sourcing, real-time recommendations |
| **Uber** | Trip events, pricing, rider-driver matching |
| **Spotify** | Event pipeline, A/B test data, user activity |

---

## 5. Practical Example

```javascript
const { Kafka } = require('kafkajs');
const kafka = new Kafka({ brokers: ['localhost:9092'] });

// Producer
const producer = kafka.producer();
await producer.connect();

await producer.send({
  topic: 'order-events',
  messages: [{
    key: 'order-123',               // Same key → same partition → ordering
    value: JSON.stringify({
      type: 'ORDER_CREATED',
      orderId: 'order-123',
      userId: 'user-456',
      total: 99.99,
      timestamp: Date.now(),
    }),
  }],
});

// Consumer
const consumer = kafka.consumer({ groupId: 'payment-service' });
await consumer.connect();
await consumer.subscribe({ topic: 'order-events', fromBeginning: false });

await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    const event = JSON.parse(message.value.toString());
    
    if (event.type === 'ORDER_CREATED') {
      await processPayment(event.orderId, event.total);
    }
  },
});
```

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Kafka = distributed log, not just a queue       │
│  Messages retained after consumption (replayable)│
│  Ordering per partition (use correct key!)       │
│  Consumer groups for parallel processing         │
│  Millions msg/sec throughput                     │
│  Use for: event streaming, ETL, CDC, analytics   │
│  Use queues for: task processing, job workers    │
└──────────────────────────────────────────────────┘
```

---

*Next: [03-event-driven-architecture.md](./03-event-driven-architecture.md)*
