# 📨 Message Queues

---

## 1. Simple Explanation

A message queue decouples producers (senders) from consumers (processors). Instead of calling a service directly, you put a message on a queue and a worker picks it up later. This enables **async processing, load smoothing, and fault tolerance**.

```
Sync:  User → API → process payment → send email → respond (slow!)
Async: User → API → process payment → respond ✅
       Background: Queue → send email (user doesn't wait)
```

---

## 3. Technical Deep Dive

### Queue Semantics

```
POINT-TO-POINT:
  One producer → Queue → One consumer processes each message
  Each message processed EXACTLY ONCE (ideally)
  Use for: job processing, task distribution

PUB/SUB (Publish/Subscribe):
  One producer → Topic → Multiple consumers each get a COPY
  Use for: event broadcasting, notifications to many services

DELIVERY GUARANTEES:
  At-most-once:   Fire and forget. May lose messages. Fastest.
  At-least-once:  Retry until confirmed. May duplicate. Most common.
  Exactly-once:   Process exactly once. Hardest. Requires idempotency.

  In practice: at-least-once + idempotent consumers = effectively exactly-once
```

### Queue Products Comparison

```
┌──────────────┬─────────────────────────────────────────────┐
│ Product      │ Notes                                       │
├──────────────┼─────────────────────────────────────────────┤
│ RabbitMQ     │ Traditional broker. Flexible routing.        │
│              │ AMQP protocol. Good for task queues.         │
│ SQS          │ AWS managed. Simple. Auto-scaling.           │
│              │ No ordering guarantee (Standard).            │
│ Kafka        │ Distributed log. Ordered. Replayable.        │
│              │ High throughput. See dedicated file.          │
│ Redis Streams│ Lightweight. Good for simple pub/sub.        │
│ NATS         │ Ultra-fast. Cloud-native. JetStream for persistence.│
│ BullMQ       │ Node.js job queue on Redis. Great for workers.│
└──────────────┴─────────────────────────────────────────────┘
```

### Dead Letter Queue (DLQ)

```
What happens when a message FAILS to process?

  1. Consumer tries to process message → fails
  2. Retry 3 times → still fails
  3. Move to Dead Letter Queue (DLQ) → investigate later
  4. Alert ops team → manually inspect and fix

  ┌────────┐   fail×3   ┌────────────────┐
  │ Queue  │───────────→│ Dead Letter Q  │ → Alert → Fix
  └────────┘            └────────────────┘

NEVER silently drop messages. DLQ is your safety net.
```

---

## 5. Practical Example

```javascript
// BullMQ — Node.js job queue (Redis-backed)
const { Queue, Worker } = require('bullmq');

// Producer: Add jobs to queue
const emailQueue = new Queue('emails', { connection: { host: 'redis' } });

async function onUserRegistered(user) {
  await emailQueue.add('welcome-email', {
    to: user.email,
    template: 'welcome',
    name: user.name,
  }, {
    attempts: 3,                    // Retry 3 times
    backoff: { type: 'exponential', delay: 2000 },
    removeOnComplete: 1000,         // Keep last 1000 completed
  });
}

// Consumer: Process jobs
const worker = new Worker('emails', async (job) => {
  const { to, template, name } = job.data;
  await sendEmail(to, template, { name });
  console.log(`Email sent to ${to}`);
}, {
  connection: { host: 'redis' },
  concurrency: 5,                   // 5 parallel workers
});

worker.on('failed', (job, err) => {
  console.error(`Job ${job.id} failed: ${err.message}`);
  // After all retries exhausted → goes to DLQ
});
```

---

## 4. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Queue: decouple producer from consumer          │
│  At-least-once + idempotent = effectively exact  │
│  DLQ: never lose failed messages                 │
│  RabbitMQ: flexible routing, task queues         │
│  SQS: managed, simple, auto-scaling              │
│  Kafka: ordered log, replay, high throughput     │
│  BullMQ: Node.js workers on Redis                │
└──────────────────────────────────────────────────┘
```

---

*Next: [02-apache-kafka.md](./02-apache-kafka.md)*
