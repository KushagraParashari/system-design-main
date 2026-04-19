# 🔔 Notification Service Design

---

## 1. Problem Statement

Design a scalable notification service that delivers messages across push, email, SMS, and in-app channels. Target: 1B notifications/day, guaranteed delivery, user preference management.

---

## 2. Requirements

```
FUNCTIONAL:                        NON-FUNCTIONAL:
✓ Multi-channel: push, email,      ✓ < 5 second delivery for push
  SMS, in-app                      ✓ At-least-once delivery guarantee
✓ User preferences (opt-in/out)    ✓ 99.9% availability
✓ Template management              ✓ Handle 1B notifications/day
✓ Priority levels                  ✓ No duplicates (deduplication)
✓ Rate limiting per user           ✓ Audit trail for compliance
```

---

## 3. High-Level Design

```
Event Sources → Message Queue → Notification Workers → Channel Providers
(Kafka)         (priority       (template, prefs,     (FCM, SES,
                 queues)         dedup, rate limit)     Twilio)

┌──────────┐    ┌─────────┐    ┌──────────────┐    ┌──────────┐
│ Order    │───→│         │───→│ Worker Pool  │───→│ FCM      │
│ Service  │    │ Kafka   │    │              │    │ SES      │
│ Auth Svc │───→│ (topic  │───→│ • Preferences│───→│ Twilio   │
│ Payment  │───→│  per    │    │ • Templates  │    │ WebSocket│
│ Service  │    │  priority)│  │ • Rate limit │    └──────────┘
└──────────┘    └─────────┘    │ • Dedup      │
                               └──────────────┘
```

---

## 4. Key Design Decisions

### Priority Queues

```
P0 (CRITICAL): Security alerts, payment confirmations
  → Dedicated worker pool, no rate limiting
  → SLA: < 1 second delivery

P1 (HIGH): Order updates, friend requests
  → Standard workers, per-user rate limit
  → SLA: < 30 seconds

P2 (MEDIUM): Social activity, comments
  → Batch-friendly, can be delayed
  → SLA: < 5 minutes

P3 (LOW): Marketing, digests, recommendations
  → Batch processing, time-of-day aware
  → SLA: < 1 hour
```

### Deduplication

```
Each notification has a unique event_id.
Before sending: check Redis SET `sent:{event_id}`
  - Exists → skip (already sent)
  - Not exists → add with 24h TTL → proceed

Why needed:
  Kafka consumer retries → same event processed twice
  Service retries → duplicate send requests
  At-least-once delivery guarantee means duplicates are expected
```

### Template Engine

```
Templates stored in DB with variables:

Template: "order_shipped"
  push: "Your order {{order_id}} has shipped! Track: {{tracking_url}}"
  email: full HTML template with order details
  sms: "Order {{order_id}} shipped. Track at {{short_url}}"

Benefits:
  - Content changes without code deploys
  - A/B testing on notification copy
  - Localization per user language
```

---

## 5. Scale Estimates

```
1B notifications/day
  Push: 600M (60%)
  Email: 300M (30%)
  SMS: 50M (5%)
  In-app: 50M (5%)

Peak QPS: 1B / 86400 × 3 (peak multiplier) ≈ 35K notifications/sec
Storage: event log at 500 bytes each = 500GB/day
```

---

## 6. Deep Dive: Delivery Tracking

```
Track each notification through its lifecycle:

States: CREATED → QUEUED → PROCESSING → SENT → DELIVERED → READ

Store in Cassandra (write-heavy, time-series):
  notification_id | user_id | channel | status | timestamp

Delivery receipts:
  Push: FCM/APNs returns delivery receipt
  Email: open tracking pixel, click tracking
  SMS: Twilio delivery webhook
  In-app: client acknowledges via API

Analytics:
  Sent rate, delivery rate, open rate, click rate
  Per channel, per template, per user segment
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Priority queues | Complex but ensures critical alerts delivered fast |
| At-least-once delivery | May duplicate, but never loses a notification |
| Redis dedup + TTL | Memory cost, but simple and fast |
| Separate workers per channel | More infrastructure, but channel failures are isolated |

---

## 8. Quiz Questions

1. How do you handle FCM/APNs rate limits when sending 600M push notifications per day?
2. A user reports receiving the same notification 3 times. How do you debug and prevent this?
3. Design the preference management for notifications across 4 channels and 10 notification types.

---

## 9. Answer Key

1. **Rate limits**: (a) FCM allows ~1000 messages/sec per project → use multiple FCM projects or batch API (500 recipients per request). (b) Distribute sends across time window (don't burst all at once). (c) Back-pressure: if rate limited, slow down Kafka consumer, messages stay in queue. (d) APNs uses HTTP/2 multiplexing — up to 5000 concurrent streams.

2. **Triple send debug**: (a) Check dedup store — was event_id present? If not, dedup might have failed or TTL expired. (b) Check Kafka — was the message consumed 3 times? (Consumer offset not committed, consumer group rebalance). (c) Check retry logic — was the send retried due to timeout but actually succeeded? **Prevention**: idempotency key per event_id in Redis with 24h TTL. Client-side dedup by notification_id.

3. **Preference model**: Matrix of user × notification_type × channel. Store in PostgreSQL: `user_id | notification_type | push | email | sms | in_app`. Default all ON. User can toggle any combination. Respect global unsubscribe (master switch per channel). Check preferences BEFORE sending — drop the notification if user opted out.
