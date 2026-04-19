# 💬 Chat System Design

---

## 1. Problem Statement

Design a real-time chat system like WhatsApp/Slack supporting: 1:1 messaging, group chats (up to 500 members), online/offline status, read receipts, message history, and media sharing. Target: 500M daily active users, 100B messages/day.

---

## 2. Requirements

```
FUNCTIONAL:                        NON-FUNCTIONAL:
✓ 1:1 and group messaging          ✓ Message delivery < 100ms
✓ Online/offline/typing status     ✓ At-least-once delivery
✓ Read receipts                    ✓ 99.99% availability
✓ Message history & search         ✓ End-to-end encryption
✓ Media (images, video, files)     ✓ Offline message queuing
✓ Push notifications               ✓ Multi-device sync
```

---

## 3. High-Level Design

```
┌────────┐     WebSocket     ┌─────────────┐    ┌──────────────┐
│ Client │ ←═══════════════→ │  Chat        │───→│ Message Store│
│        │                   │  Gateway     │    │ (Cassandra)  │
└────────┘                   │  (per-conn)  │    └──────────────┘
                             └──────┬───────┘
                                    │
                        ┌───────────┼───────────┐
                        ▼           ▼           ▼
                   ┌─────────┐ ┌─────────┐ ┌──────────┐
                   │ Presence │ │ Routing │ │ Push     │
                   │ Service  │ │ Service │ │ Notif.   │
                   │ (Redis)  │ │ (Kafka) │ │ Service  │
                   └─────────┘ └─────────┘ └──────────┘
```

---

## 4. Key Design Decisions

### Message Flow

```
Alice sends message to Bob:
  1. Alice's client → WebSocket → Chat Gateway
  2. Gateway → Message Store (persist first!)
  3. Gateway → Routing Service: "Where is Bob connected?"
  4a. Bob online:  Route to Bob's Chat Gateway → WebSocket → Bob
  4b. Bob offline: Queue message + send push notification
  5. Bob comes online → fetch queued messages from store
  
  Message ordering: per-conversation sequence numbers
  Delivery guarantee: at-least-once (client acks, server retries)
```

### Group Messages

```
Group of 500 members:
  Naive: fan out to 500 WebSocket connections = 500 writes
  Better: fan-out on read — store once, each member reads on connect
  
  Hybrid approach:
  - Small group (< 50): fan-out on write (real-time delivery)
  - Large group (50-500): fan-out on read (reduce write amplification)
```

### Data Model

```
Messages Table (Cassandra — write-heavy, time-series):
  partition_key: conversation_id
  clustering_key: message_id (Snowflake/ULID — time-ordered)
  columns: sender_id, content, type, created_at, status

Conversations Table:
  user_id → list of conversation_ids + last_message + unread_count

Presence (Redis):
  Key: presence:{user_id}
  Value: {status: "online", last_seen: timestamp, gateway_id: "gw-3"}
  TTL: 30 seconds (heartbeat refreshes)
```

---

## 5. Scale Estimates

```
500M DAU × 200 messages/user/day = 100B messages/day
Average message: 200 bytes → 20TB/day
Peak QPS: 100B / 86400 ≈ 1.15M messages/sec

Storage (1 year): 20TB × 365 = 7.3PB
Connections: 500M concurrent WebSockets
→ 500 gateway servers × 1M connections each
```

---

## 6. Deep Dive: Presence System

```
CHALLENGE: 500M users, need to show online/offline + typing
SOLUTION: Heartbeat-based with Redis

  Client sends heartbeat every 10 seconds:
    SET presence:user123 online EX 30  (30s expiry)
  
  If no heartbeat for 30s → key expires → user appears offline
  "Last seen" = last heartbeat timestamp

TYPING INDICATORS:
  Client → WebSocket → "user123 is typing in conversation456"
  → Route to other participants (short-lived, no persistence)

FRIEND'S STATUS:
  Don't push status updates to all friends (too expensive)
  Instead: pull on demand when user opens chat list
  Cache friend list status for 5 seconds
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Cassandra for messages | Fast writes, eventual consistency → may briefly show messages out of order |
| Fan-out write for small groups | Lower read latency but more writes |
| Heartbeat presence | Slight delay (up to 30s) in offline detection vs real-time disconnect events |
| At-least-once delivery | Possible duplicate messages → client-side dedup by message ID |

---

## 8. Quiz Questions

1. How would you handle message ordering in a group chat where messages arrive from different servers?
2. WhatsApp delivers messages even when the recipient has been offline for days. How?
3. Design the end-to-end encryption flow for a 1:1 chat.

---

## 9. Answer Key

1. **Ordering**: Use a per-conversation sequence counter (atomic increment in Redis or Cassandra lightweight transaction). Each message gets the next sequence number for that conversation. Clients display messages sorted by sequence number. Concurrent messages may get adjacent sequence numbers — order is deterministic even if arrival order varies.

2. **Offline delivery**: Messages are stored in the message store (Cassandra) immediately. When offline user comes back online, their client sends "give me messages since my last sync point" → server returns all queued messages ordered by sequence. Push notification is also sent as a "wake up" signal. The phone receives the push, wakes the app briefly, which syncs messages.

3. **E2E encryption (Signal Protocol)**: Each device generates public/private key pair. Public keys are uploaded to server. Sender fetches recipient's public key → encrypts message with it → sends encrypted message → server stores encrypted message (can't read it) → recipient decrypts with their private key. Key exchange uses Double Ratchet algorithm for forward secrecy (compromised key doesn't expose past messages).
