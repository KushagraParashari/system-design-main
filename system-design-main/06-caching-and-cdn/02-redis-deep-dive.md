# 🔴 Redis Deep Dive

---

## 1. Simple Explanation

Redis is an in-memory data structure store used as a cache, database, message broker, and more. It's **the Swiss Army knife of system design** — whenever you need something fast, Redis is usually the answer.

```
Redis = Remote Dictionary Server
Speed: 100,000+ operations/second on a single thread
Latency: sub-millisecond (0.1-0.5ms typical)

Used for: caching, sessions, rate limiting, leaderboards,
          pub/sub, queues, counters, distributed locks
```

---

## 3. Technical Deep Dive

### Data Structures

```
STRING:  Simple key-value. SET user:123 "Alice", GET user:123
         Use for: caching, counters (INCR), flags

HASH:    Key → field:value pairs. HSET user:123 name "Alice" age 30
         Use for: object storage (user profiles, settings)

LIST:    Ordered list. LPUSH/RPUSH/LPOP/RPOP
         Use for: queues, recent activity, timeline

SET:     Unique unordered collection. SADD/SMEMBERS/SINTER
         Use for: tags, unique visitors, mutual friends

SORTED SET (ZSET): Scored set, sorted by score. ZADD/ZRANGE
         Use for: leaderboards, priority queues, rate limiting

STREAM:  Append-only log with consumer groups.
         Use for: event streaming, message queues (Kafka-lite)
```

### Common Patterns

```
CACHING:
  SET user:123 '{"name":"Alice"}' EX 300    // 5 min TTL
  GET user:123

DISTRIBUTED LOCK:
  SET lock:resource-1 owner-id NX EX 30     // NX = only if not exists
  // Lock acquired if SET returns OK
  // Release: DEL lock:resource-1 (only if you're the owner!)

RATE LIMITING (sliding window):
  MULTI
  ZADD hits:user123 <now> <request-id>
  ZREMRANGEBYSCORE hits:user123 0 <now - window>
  ZCARD hits:user123
  EXEC
  // If count > limit → reject

LEADERBOARD:
  ZADD leaderboard 1500 "player:alice"
  ZADD leaderboard 1200 "player:bob"
  ZREVRANGE leaderboard 0 9 WITHSCORES    // Top 10

SESSION STORE:
  SETEX session:abc123 1800 '{"userId":"123","role":"admin"}'
  // 30 min TTL, auto-cleanup
```

### Persistence Options

```
RDB (Snapshot):
  Periodic point-in-time snapshots to disk.
  ✅ Compact, fast recovery
  ❌ Lose data since last snapshot on crash

AOF (Append-Only File):
  Logs every write operation.
  ✅ Durable (fsync options: always, everysec, no)
  ❌ Larger files, slower recovery

HYBRID (recommended):
  RDB for fast recovery + AOF for durability
  Redis will use AOF to rebuild if available, RDB as fallback.
```

### Redis Cluster

```
Single Redis: limited to one server's RAM (~100GB practical max)

Redis Cluster: shard data across multiple nodes
  ├── 16384 hash slots distributed across nodes
  ├── Key → CRC16(key) % 16384 → node
  ├── Automatic failover with replicas
  └── Scales reads AND writes horizontally

  Node 1: slots 0-5460
  Node 2: slots 5461-10922
  Node 3: slots 10923-16383
  Each node has 1+ replicas for failover.
```

---

## 4. Where Used?

| Company | Redis Usage |
|---|---|
| **Twitter** | Timeline caching, rate limiting |
| **GitHub** | Job queues (Resque), caching |
| **Instagram** | Feed ranking, sessions |
| **Stripe** | Rate limiting, idempotency keys |
| **Discord** | Presence (who's online), sessions |

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Redis: in-memory, sub-millisecond, versatile    │
│  Strings: caching, counters                      │
│  Hashes: objects, user profiles                  │
│  Sorted Sets: leaderboards, rate limiting        │
│  Lists: queues, recent activity                  │
│  Persistence: RDB + AOF hybrid                   │
│  Cluster: shard across nodes for scale           │
│  Not a primary DB — complementary to PostgreSQL  │
└──────────────────────────────────────────────────┘
```

---

*Next: [03-multi-level-caching.md](./03-multi-level-caching.md)*
