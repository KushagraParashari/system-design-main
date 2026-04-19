# 📡 Pub/Sub Pattern

---

## 1. Simple Explanation (Beginner Level)

**Pub/Sub (Publish/Subscribe)** is a messaging pattern where senders (publishers) don't send to specific receivers. Instead, they publish to a **topic/channel**, and all subscribers to that topic receive the message.

```
Point-to-Point (Queue):              Pub/Sub:
Producer ──→ Queue ──→ ONE Consumer  Publisher ──→ Topic ──→ Subscriber A
                                                         ──→ Subscriber B
Message consumed by ONE consumer     ALL subscribers get a COPY
```

---

## 2. Real-World Analogy

**YouTube subscriptions:** When a creator uploads a video (publish), ALL subscribers get notified. The creator doesn't send individual messages — they publish once, the platform delivers to all.

| YouTube | Pub/Sub |
|---|---|
| Creator uploads video | Publisher publishes message to topic |
| YouTube channel | Topic/Channel |
| Subscribers | Subscriber services |
| All subscribers get notification | All subscribers get the message |
| Creator doesn't know who subscribes | Publisher doesn't know who subscribes |

---

## 3. Technical Working (Step-by-Step)

### Architecture

```
┌───────────┐                                    ┌──────────────┐
│ Publisher  │──publish──→ ┌──────────────┐  ──→ │ Subscriber A │
│ (Order    │             │  Topic:      │  ──→ │ (Payment)    │
│  Service) │             │ "OrderPlaced"│  ──→ │              │
└───────────┘             └──────────────┘       └──────────────┘
                                                 ┌──────────────┐
                                             ──→ │ Subscriber B │
                                                 │ (Inventory)  │
                                                 └──────────────┘
                                                 ┌──────────────┐
                                             ──→ │ Subscriber C │
                                                 │ (Email)      │
                                                 └──────────────┘

Key: Publisher publishes ONCE → ALL subscribers receive independently
     Adding new subscribers requires NO changes to publisher
```

### Pub/Sub vs Queue vs Event-Driven

| Aspect | Queue | Pub/Sub | Event-Driven |
|---|---|---|---|
| **Delivery** | One consumer gets message | ALL subscribers get message | Subscribers react to events |
| **Pattern** | Competing consumers | Fan-out | Reactive |
| **Coupling** | Producer knows queue | Producer knows topic | Producer emits, doesn't care who listens |
| **Use case** | Task distribution | Notifications, broadcasts | Microservice communication |
| **Example** | Job processing | News feed updates | Order → Payment → Inventory |

### Redis Pub/Sub (Simple, In-Memory)
```
Pros: Ultra-fast, simple
Cons: No persistence — if subscriber is offline, messages are LOST
      No replay capability
      
Best for: Real-time notifications, live chat, cache invalidation
NOT for: Reliable message delivery, event sourcing
```

### Kafka Topics (Durable, Distributed)
```
Pros: Persistent, replayable, high throughput
Cons: Complex setup, more infrastructure

Topic: "orders"
┌────────────────────────────────────────────────┐
│ Partition 0: [msg1] [msg4] [msg7] [msg10]      │
│ Partition 1: [msg2] [msg5] [msg8] [msg11]      │
│ Partition 2: [msg3] [msg6] [msg9] [msg12]      │
└────────────────────────────────────────────────┘
  
Consumer Group A (Payment):    reads ALL partitions
Consumer Group B (Email):      reads ALL partitions
Consumer Group C (Analytics):  reads ALL partitions

Each group gets ALL messages independently!
```

---

## 4. Where Used in Real Systems?

| System | Pub/Sub Use |
|---|---|
| **YouTube** | Video upload → notify all subscribers |
| **Twitter/X** | Tweet → fan-out to follower feeds |
| **Slack** | Message in channel → all channel members see it |
| **Stock Market** | Price update → all watching clients receive |
| **Gaming** | Player action → all nearby players see update |
| **Cache Invalidation** | Data changed → all cache servers invalidate |

---

## 5. Practical Example

### Redis Pub/Sub (Real-time Notifications)
```javascript
const Redis = require('ioredis');
const publisher = new Redis();
const subscriber = new Redis();

// PUBLISHER: Order Service
app.post('/api/orders', async (req, res) => {
  const order = await db.createOrder(req.body);
  
  // Publish to channel — all subscribers receive
  publisher.publish('order-events', JSON.stringify({
    type: 'OrderPlaced',
    orderId: order.id,
    userId: req.user.id,
    total: order.total,
    timestamp: Date.now()
  }));
  
  res.status(201).json({ orderId: order.id });
});

// SUBSCRIBER 1: Notification Service
subscriber.subscribe('order-events');
subscriber.on('message', (channel, message) => {
  const event = JSON.parse(message);
  if (event.type === 'OrderPlaced') {
    sendPushNotification(event.userId, `Order #${event.orderId} confirmed!`);
  }
});

// SUBSCRIBER 2: Analytics Service (separate process)
const analyticsSubscriber = new Redis();
analyticsSubscriber.subscribe('order-events');
analyticsSubscriber.on('message', (channel, message) => {
  const event = JSON.parse(message);
  analytics.track(event.type, event);
});
```

### Kafka Pub/Sub (Durable Event Streaming)
```javascript
const { Kafka } = require('kafkajs');
const kafka = new Kafka({ brokers: ['kafka:9092'] });

// PRODUCER
const producer = kafka.producer();
await producer.connect();

app.post('/api/orders', async (req, res) => {
  const order = await db.createOrder(req.body);
  
  await producer.send({
    topic: 'order-events',
    messages: [{
      key: order.userId.toString(),      // Ensures ordering per user
      value: JSON.stringify({
        type: 'OrderPlaced',
        orderId: order.id,
        data: order,
      }),
    }],
  });
  
  res.status(201).json({ orderId: order.id });
});

// CONSUMER GROUP: Payment Service
const paymentConsumer = kafka.consumer({ groupId: 'payment-service' });
await paymentConsumer.connect();
await paymentConsumer.subscribe({ topic: 'order-events' });
await paymentConsumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    const event = JSON.parse(message.value);
    if (event.type === 'OrderPlaced') {
      await processPayment(event.data);
    }
  },
});

// CONSUMER GROUP: Email Service (gets ALL messages independently)
const emailConsumer = kafka.consumer({ groupId: 'email-service' });
await emailConsumer.connect();
await emailConsumer.subscribe({ topic: 'order-events' });
await emailConsumer.run({
  eachMessage: async ({ message }) => {
    const event = JSON.parse(message.value);
    if (event.type === 'OrderPlaced') {
      await sendOrderConfirmation(event.data);
    }
  },
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using Redis Pub/Sub for critical messages | Redis Pub/Sub has no persistence — use Kafka or RabbitMQ |
| Publisher depending on subscriber behavior | Publisher should be completely unaware of subscribers |
| No subscriber failure handling | Handle slow/failed subscribers with DLQ and monitoring |
| Single topic for all events | Use separate topics for different event types |
| Not handling message ordering | Use partition keys (Kafka) for ordered delivery per entity |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│                PUB/SUB PATTERN                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Publisher → Topic → ALL Subscribers get a copy          │
│                                                         │
│  vs Queue: Queue = one consumer, Pub/Sub = all get it   │
│                                                         │
│  Technologies:                                          │
│  ├── Redis Pub/Sub — fast, no persistence               │
│  ├── Kafka — persistent, replayable, high throughput    │
│  ├── Google Pub/Sub — managed, auto-scaling             │
│  └── AWS SNS — serverless pub/sub                       │
│                                                         │
│  Use for: notifications, cache invalidation,            │
│           event broadcasting, fan-out                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **When would you use Pub/Sub vs a regular queue? Give 2 scenarios for each.**
2. **Redis Pub/Sub vs Kafka topics: What's the critical difference and when does it matter?**
3. **A new "Fraud Detection" service needs to analyze all orders. With Pub/Sub, what do you need to change in the Order Service?**
4. **How does Kafka ensure that each consumer group gets ALL messages while individual consumers within a group share the load?**
5. **Design a real-time cache invalidation system using Pub/Sub for a multi-server deployment.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Queue: Email sending (one worker processes each email), Video transcoding (distribute work across workers). Pub/Sub: Order placed → notify payment, inventory, email ALL at once. Price update → all connected clients need the update.

**2.** Redis Pub/Sub: **fire-and-forget** — if subscriber is offline, message is lost forever. No replay. Kafka: **persistent log** — messages stored for days/weeks. New subscribers can read from the beginning. This matters when: a service restarts and needs to catch up on missed events (Kafka handles it, Redis doesn't).

**3.** **Nothing!** That's the beauty of Pub/Sub. The Fraud Detection service just subscribes to the `order-events` topic. Order Service doesn't change at all. Zero coupling.

**4.** Kafka partitions: A topic has N partitions. Within a consumer group, each partition is assigned to exactly one consumer. Different consumer groups read independently. So: Payment group reads ALL partitions, Email group reads ALL partitions. But within Payment group, if there are 3 consumers and 6 partitions, each consumer gets 2 partitions.

**5.** Cache invalidation:
```
App Server 1 ──updates DB──→ publishes "cache:invalidate:user:123"
                                    ↓ (Pub/Sub channel)
App Server 1 ──→ clears local cache for user:123
App Server 2 ──→ clears local cache for user:123
App Server 3 ──→ clears local cache for user:123

All servers clear stale cache simultaneously!
```

</details>

---

*Next: [05-event-driven-architecture.md](./05-event-driven-architecture.md)*
