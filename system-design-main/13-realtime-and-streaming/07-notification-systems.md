# 📲 Notification Systems

---

## 1. Simple Explanation

Notification systems deliver messages to users across multiple channels — push notifications, SMS, email, and in-app alerts. The challenge is delivering reliably at scale while respecting user preferences.

```
Notification Pipeline:
  Event → Notification Service → Channel Router → Delivery
                                   ├→ Push (FCM/APNs)
                                   ├→ Email (SES/SendGrid)
                                   ├→ SMS (Twilio)
                                   └→ In-App (WebSocket)
```

---

## 2. Real-World Analogy

**Post office with multiple delivery options**: Express mail (push — instant), standard mail (email — minutes), telegram (SMS — urgent, expensive), and putting a note on the bulletin board (in-app). The sender chooses the channel based on urgency. Recipients can opt out of certain channels.

---

## 3. Technical Deep Dive

### Architecture

```
┌─────────────────────────────────────────────────┐
│  Event Sources                                   │
│  (order placed, friend request, price alert)     │
└────────────────────┬────────────────────────────┘
                     │ message queue (Kafka/SQS)
                     ▼
┌─────────────────────────────────────────────────┐
│  Notification Service                            │
│  1. Check user preferences (opted in?)           │
│  2. Rate limit (max 3 push/hour/user)            │
│  3. Template rendering                           │
│  4. Channel selection (push, email, SMS)          │
│  5. Deduplication (already sent this?)            │
└────────────────────┬────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   Push Service  Email Service  SMS Service
   (FCM/APNs)   (SES/SendGrid) (Twilio)

KEY REQUIREMENTS:
  At-least-once delivery → never lose a notification
  Idempotency → don't send duplicates
  Priority → payment alerts before marketing
  Preference management → user controls what they receive
```

### Channel Selection

```
URGENCY → CHANNEL MAPPING:
  Critical (security alert, payment)  → Push + SMS + Email
  High (friend message, order update) → Push + Email
  Medium (social activity, news)      → Push only
  Low (weekly digest, recommendations) → Email only

FALLBACK:
  Push failed? → Try SMS
  SMS failed?  → Queue email
  Email failed? → Retry with exponential backoff
```

### Deduplication & Rate Limiting

```
DEDUPLICATION:
  Event ID: "order-confirmed-12345"
  Before sending, check: "Have I sent this notification ID?"
  Store in Redis with TTL: SET notif:order-confirmed-12345 1 EX 86400

RATE LIMITING per user per channel:
  Push: max 10/hour
  Email: max 5/day
  SMS: max 3/day (expensive + annoying)
  
  User exceeds limit → batch into digest or drop
```

---

## 4. Real Systems

| Company | Scale |
|---------|-------|
| **Apple** | APNs handles billions of push notifications daily |
| **Facebook** | 10B+ notifications/day across push, email, in-app |
| **Uber** | Real-time ride updates via push + SMS fallback |
| **Slack** | Push + desktop + email with smart notification bundling |

---

## 5. Practical Code

```javascript
class NotificationService {
  async send(event) {
    // 1. Deduplication
    const dedupeKey = `notif:${event.id}`;
    const alreadySent = await redis.get(dedupeKey);
    if (alreadySent) return; // Already sent

    // 2. User preferences
    const prefs = await this.getUserPreferences(event.userId);
    if (!prefs.channels.includes(event.channel)) return;

    // 3. Rate limiting
    const rateKey = `rate:${event.userId}:${event.channel}`;
    const count = await redis.incr(rateKey);
    if (count === 1) await redis.expire(rateKey, 3600);
    if (count > 10) return; // Exceeded hourly limit

    // 4. Render template
    const content = this.renderTemplate(event.template, event.data);

    // 5. Route to channel
    switch (event.channel) {
      case 'push':  await this.sendPush(event.userId, content); break;
      case 'email': await this.sendEmail(event.userId, content); break;
      case 'sms':   await this.sendSMS(event.userId, content); break;
    }

    // 6. Mark as sent
    await redis.setex(dedupeKey, 86400, '1');
  }

  async sendPush(userId, content) {
    const tokens = await this.getDeviceTokens(userId);
    await fcm.send({ tokens, notification: { title: content.title, body: content.body } });
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| No rate limiting | Users get spammed, disable notifications forever | Rate limit per user, per channel, per hour |
| No deduplication | Retry after failure → user gets same notification twice | Idempotency key per event, check before sending |
| Same urgency for all notifications | Marketing push at 3 AM = uninstall | Priority queues + time-of-day awareness |
| No preference management | Users can't control what they receive → they block everything | Per-channel, per-category opt-in/out settings |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Pipeline: Event → Queue → Service → Channel → Deliver │
│  Channels: Push, Email, SMS, In-App                     │
│  Dedup: idempotency key per notification event          │
│  Rate limit: per user, per channel (push: 10/hr)        │
│  Preferences: let users control every channel           │
│  Priority: critical (push+SMS) → low (email digest)     │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Design the notification pipeline for an e-commerce order lifecycle (placed, shipped, delivered). Which channels for each?
2. Your push notification delivery rate drops to 60%. What are the common causes?
3. How do you handle notification deduplication at scale (100M notifications/day)?

---

## 9. Answer Key

1. **Order lifecycle**: Placed → Push + Email (confirmation with receipt). Shipped → Push + Email (tracking link). Out for delivery → Push only (time-sensitive). Delivered → Push + In-App (with photo proof). Delivery failed → Push + SMS + Email (critical, needs user action).

2. **Low push delivery**: (a) Stale device tokens (user uninstalled app, tokens not cleaned up). (b) User disabled notifications at OS level. (c) FCM/APNs throttling. (d) Large payload rejected (push has strict size limits). (e) Network issues for the device. **Fix**: clean stale tokens, track delivery receipts, monitor per-platform rates.

3. **Dedup at 100M/day**: Use Redis with event ID as key and 24-hour TTL. `SET notif:{eventId} 1 EX 86400`. Before sending, check if key exists. Redis handles 100K+ lookups/sec easily. For higher scale, use a Bloom filter (probabilistic, memory-efficient) → slight false positive rate (skip a legitimate notification) is acceptable to prevent duplicate sends.
