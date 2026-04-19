# ⚡ Synchronous vs Asynchronous Patterns

---

## 1. Simple Explanation (Beginner Level)

Every operation in software is either **synchronous** (blocking) or **asynchronous** (non-blocking):

- **Synchronous** — You wait for the task to finish before doing anything else
- **Asynchronous** — You start the task and move on; you'll be notified when it's done

```
Synchronous (Blocking):
  You ──→ Order food ──→ WAIT... WAIT... WAIT... ──→ Get food ──→ Eat
  (You stand at the counter doing nothing until food is ready)

Asynchronous (Non-blocking):
  You ──→ Order food ──→ Get a buzzer ──→ Go sit, browse phone ──→ BUZZ! ──→ Get food
  (You do other things while food is being prepared)
```

In system design, this distinction determines how your system handles **load, latency, and resilience**.

---

## 2. Real-World Analogy

| Sync | Async |
|---|---|
| Standing in queue at bank | Taking a token, sitting and waiting |
| Calling someone and waiting on hold | Sending a text message |
| Asking a question in class and waiting | Posting a question on forum |
| Microwave (you stare at it) | Washing machine (you leave and come back) |

```
SYNCHRONOUS RESTAURANT:
  Customer → Waiter → Kitchen → Waiter → Customer
  (Customer blocks the waiter until food arrives)
  Max throughput: 1 customer per waiter at a time

ASYNCHRONOUS RESTAURANT:
  Customer → Waiter takes order → Waiter serves next customer
                    ↓
               Kitchen prepares
                    ↓
               Buzzer rings → Customer picks up food
  Max throughput: Many customers per waiter
```

---

## 3. Technical Working (Step-by-Step)

### Synchronous Communication

```
┌──────────┐                              ┌──────────┐
│ Service A│                              │ Service B│
│          │──── Request ────────────────→│          │
│          │         (BLOCKED)            │Processing│
│          │         (WAITING)            │   ...    │
│          │         (IDLE)               │   ...    │
│          │←─── Response ────────────────│          │
│          │                              │          │
│ Continue │                              └──────────┘
│ execution│
└──────────┘

Time wasted: Entire wait time
Resources blocked: Thread/connection held
```

### Asynchronous Communication

```
┌──────────┐       ┌─────────┐       ┌──────────┐
│ Service A│       │  Queue  │       │ Service B│
│          │──Msg─→│         │       │          │
│          │       │ ┌─────┐ │       │          │
│ Continue │       │ │ Msg │ │──────→│Processing│
│ doing    │       │ └─────┘ │       │   ...    │
│ other    │       └─────────┘       │   ...    │
│ work!    │                         │  Done!   │
│          │←── Callback/Webhook ────│          │
└──────────┘                         └──────────┘

Time wasted: ZERO (Service A keeps working)
Resources blocked: NONE
```

### Comparison Table

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| **Blocking** | Yes — caller waits | No — caller continues |
| **Latency** | Total = sum of all calls | Each call independent |
| **Coupling** | Tight — both must be online | Loose — queue buffers messages |
| **Error handling** | Immediate — know right away | Deferred — handle later |
| **Throughput** | Limited by slowest service | Much higher |
| **Complexity** | Simple to reason about | Harder to debug |
| **Use case** | User-facing reads | Background processing |

### Where Sync vs Async Matters in System Design

```
USER FLOW — "User places an order":

❌ ALL SYNC (Bad):
  User clicks "Buy"
    → Validate order           (50ms)
    → Check inventory          (100ms)
    → Process payment          (500ms)    ← User WAITS
    → Send confirmation email  (200ms)    ← User WAITS
    → Update analytics         (100ms)    ← User WAITS
    → Generate invoice PDF     (300ms)    ← User WAITS
  Total: 1250ms — User stares at spinner for 1.25 seconds

✅ SYNC + ASYNC (Good):
  User clicks "Buy"
    → Validate order           (50ms)   ← SYNC (user needs this)
    → Check inventory          (100ms)  ← SYNC (user needs this)
    → Process payment          (500ms)  ← SYNC (user needs confirmation)
    → Return "Order placed!" to user    ← 650ms total (acceptable!)
    
    ASYNC (in background):
    → Queue: Send confirmation email
    → Queue: Update analytics
    → Queue: Generate invoice PDF
    → Queue: Notify warehouse
  User sees response in 650ms, rest happens in background
```

### Async Patterns at Code Level

```javascript
// SYNC — Blocks the event loop
const fs = require('fs');
const data = fs.readFileSync('/big-file.txt');  // ← Thread BLOCKED
console.log('This waits until file is read');

// ASYNC (Callback)
fs.readFile('/big-file.txt', (err, data) => {
  console.log('File read complete');
});
console.log('This runs IMMEDIATELY, before file is read');

// ASYNC (Promise)
const data = await fs.promises.readFile('/big-file.txt');

// ASYNC (Event-driven)
const EventEmitter = require('events');
const emitter = new EventEmitter();
emitter.on('orderPlaced', (order) => sendEmail(order));
emitter.emit('orderPlaced', { id: 123 });
```

---

## 4. Where Used in Real Systems?

| System | Sync | Async |
|---|---|---|
| **Amazon** | Product page load, checkout | Order processing, email, recommendations |
| **YouTube** | Video page load | Video transcoding, thumbnail generation |
| **Uber** | Show ride price | Driver matching, receipt email, analytics |
| **Stripe** | Payment authorization | Webhook notifications, fraud analysis |
| **Slack** | Message send | Push notifications, search indexing |

---

## 5. Practical Example

### E-Commerce Order Flow (Sync + Async)
```javascript
const express = require('express');
const Queue = require('bull');

const app = express();
const emailQueue = new Queue('email', 'redis://localhost:6379');
const analyticsQueue = new Queue('analytics', 'redis://localhost:6379');
const invoiceQueue = new Queue('invoice', 'redis://localhost:6379');

// SYNC: User-facing operations
app.post('/api/orders', async (req, res) => {
  try {
    // These MUST be sync — user needs the result
    const order = await validateOrder(req.body);
    const inventory = await checkInventory(order.items);
    if (!inventory.available) {
      return res.status(400).json({ error: 'Item out of stock' });
    }
    const payment = await processPayment(order);
    if (!payment.success) {
      return res.status(402).json({ error: 'Payment failed' });
    }
    
    const savedOrder = await db.saveOrder(order);
    
    // ASYNC: Background tasks — user doesn't need to wait
    await emailQueue.add('confirmation', { orderId: savedOrder.id, email: req.user.email });
    await analyticsQueue.add('purchase', { orderId: savedOrder.id, amount: order.total });
    await invoiceQueue.add('generate', { orderId: savedOrder.id });
    
    // Respond immediately — background tasks will process later
    res.status(201).json({ 
      orderId: savedOrder.id,
      status: 'confirmed',
      message: 'Order placed! Confirmation email on its way.'
    });
  } catch (err) {
    res.status(500).json({ error: 'Order failed' });
  }
});

// ASYNC WORKERS — Process background tasks
emailQueue.process('confirmation', async (job) => {
  await sendEmail(job.data.email, `Order #${job.data.orderId} confirmed!`);
});

analyticsQueue.process('purchase', async (job) => {
  await analytics.track('purchase', job.data);
});

invoiceQueue.process('generate', async (job) => {
  const pdf = await generatePDF(job.data.orderId);
  await storage.upload(`invoices/${job.data.orderId}.pdf`, pdf);
});
```

### Webhook Pattern (Async Notification)
```javascript
// STRIPE PAYMENT: Async webhook
// 1. You initiate payment (sync) → Stripe returns "processing"
// 2. Stripe processes payment (async)
// 3. Stripe calls YOUR webhook URL when done

app.post('/webhooks/stripe', async (req, res) => {
  const event = req.body;
  
  switch (event.type) {
    case 'payment_intent.succeeded':
      await db.updateOrder(event.data.orderId, { status: 'paid' });
      break;
    case 'payment_intent.payment_failed':
      await db.updateOrder(event.data.orderId, { status: 'failed' });
      await emailQueue.add('paymentFailed', { orderId: event.data.orderId });
      break;
  }
  
  res.status(200).json({ received: true });  // Always acknowledge quickly
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Making everything sync (user waits for emails, PDFs) | Only sync what the user needs RIGHT NOW |
| Making everything async (user doesn't know if order placed) | Payment & validation must be sync for user feedback |
| Not handling async failures | Use dead-letter queues, retries, and monitoring |
| Ignoring async ordering | Messages can arrive out of order — design for it |
| No idempotency in async handlers | Queues can deliver messages twice — handlers must be idempotent |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│            SYNC vs ASYNC PATTERNS                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Synchronous:                                           │
│  ├── Caller waits for response                          │
│  ├── Simple, immediate feedback                         │
│  └── Use for: user-facing reads, critical operations    │
│                                                         │
│  Asynchronous:                                          │
│  ├── Caller continues immediately                       │
│  ├── Uses queues, events, webhooks                      │
│  └── Use for: emails, PDFs, analytics, notifications    │
│                                                         │
│  Golden Rule:                                           │
│  SYNC what the user NEEDS, ASYNC what can WAIT          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **In an e-commerce checkout, which operations should be sync and which async? Justify each.**
2. **What is a "dead-letter queue" and why is it essential in async systems?**
3. **Your async email worker crashes after processing a message but before acknowledging it. What happens? How do you handle it?**
4. **Compare: sync HTTP call between services vs async message queue. When would you pick each?**
5. **YouTube video upload: Map the entire flow into sync and async parts.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** 
| Operation | Sync/Async | Why |
|---|---|---|
| Validate input | Sync | User needs error feedback immediately |
| Check inventory | Sync | User must know if item is available |
| Process payment | Sync | User must know if payment succeeded |
| Save order to DB | Sync | Must confirm order exists |
| Send email | Async | User doesn't need to wait for email delivery |
| Generate invoice | Async | Can be generated in background |
| Update analytics | Async | Not user-facing |
| Notify warehouse | Async | Happens independently |

**2.** A dead-letter queue (DLQ) stores messages that **failed processing after multiple retries**. Without it, failed messages are lost forever or block the queue. The DLQ lets you inspect failures, fix bugs, and replay messages.

**3.** The message will be **redelivered** (since it wasn't acknowledged). This means the worker processes it again → potential duplicate email. Solution: Make handlers **idempotent** — check if email was already sent for this order before sending again (e.g., store a `email_sent` flag in DB).

**4.** 
- **Sync HTTP:** When the caller NEEDS the response to continue (e.g., auth service → "is this user valid?")
- **Async Queue:** When the caller doesn't need the response (e.g., "send this email") OR when you need to buffer traffic spikes

**5.** YouTube upload:
- **Sync:** File upload to storage, create video record in DB, return video ID to user
- **Async:** Transcode to multiple resolutions (360p, 720p, 1080p), generate thumbnails, run content moderation AI, update search index, notify subscribers

</details>

---

*Next: [02-async-in-microservices.md](./02-async-in-microservices.md)*
