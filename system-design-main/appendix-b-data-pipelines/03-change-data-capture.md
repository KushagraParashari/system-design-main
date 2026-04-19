# 📸 Change Data Capture (CDC)

---

## 1. Simple Explanation

CDC captures **every change** (insert, update, delete) made to a database and streams those changes to other systems in real-time. Instead of periodic batch queries ("what changed since last night?"), CDC gives you a continuous stream of changes as they happen.

```
Traditional sync:                CDC:
  Query DB every hour for         Database transaction log →
  "WHERE updated_at > last_run"   stream every change instantly
  → Misses deletes!               → Captures inserts, updates, deletes
  → Up to 1 hour stale            → Sub-second latency
```

---

## 2. Real-World Analogy

**Security camera vs hourly walkthroughs**: Traditional sync = security guard walks through the building every hour noting changes. CDC = security cameras recording every movement in real-time. The camera captures everything, including brief events the guard would miss.

---

## 3. Technical Deep Dive

### CDC Methods

```
1. LOG-BASED (most common, best approach):
   Read the database's transaction log (WAL/binlog)
   ✅ Zero impact on source database performance
   ✅ Captures ALL changes including deletes
   ✅ Preserves change ordering
   Tools: Debezium, AWS DMS, Maxwell's Daemon

2. TRIGGER-BASED:
   Database triggers fire on every INSERT/UPDATE/DELETE
   Write change to a "changes" table
   ❌ Adds overhead to every write
   ❌ Complex trigger management
   Tools: Custom triggers

3. TIMESTAMP-BASED:
   Poll DB: "SELECT * WHERE updated_at > last_poll"
   ❌ Misses deletes (no updated_at for deleted rows)
   ❌ Polling interval = latency
   ❌ Misses changes between polls

4. DIFF-BASED:
   Compare full table snapshots
   ❌ Extremely expensive for large tables
   ❌ Only works for batch scenarios
```

### Debezium Architecture

```
┌──────────────┐    WAL/Binlog    ┌──────────────┐     ┌──────────┐
│  PostgreSQL  │ ────────────────→│  Debezium    │────→│  Kafka   │
│  (source DB) │  logical repl.  │  Connector   │     │  Topic   │
└──────────────┘                  └──────────────┘     └────┬─────┘
                                                            │
                                         ┌──────────────────┼──────┐
                                         ▼                  ▼      ▼
                                   ┌──────────┐   ┌──────────┐ ┌──────┐
                                   │ Search   │   │ Cache    │ │ DW   │
                                   │ (Elastic)│   │ (Redis)  │ │      │
                                   └──────────┘   └──────────┘ └──────┘

Change event format:
{
  "op": "u",  // c=create, u=update, d=delete
  "before": {"id": 1, "name": "Alice", "email": "old@mail.com"},
  "after":  {"id": 1, "name": "Alice", "email": "new@mail.com"},
  "source": {"db": "users", "table": "profiles", "lsn": 12345}
}
```

### CDC Use Cases

```
1. CACHE INVALIDATION:
   DB change → CDC → Redis DEL → cache is always fresh
   No need for TTL-based expiry!

2. SEARCH INDEX SYNC:
   DB change → CDC → Elasticsearch update
   Search is always up-to-date with DB

3. MICROSERVICE DATA SYNC:
   Service A's DB change → CDC → Kafka → Service B's DB
   Decoupled, no direct DB access between services

4. DATA WAREHOUSE LOADING:
   DB changes → CDC → streaming into warehouse
   Real-time analytics instead of nightly batch ETL

5. AUDIT LOG:
   Every change captured with before/after values
   Full audit trail for compliance
```

---

## 4. Real Systems

| Company | CDC Usage |
|---------|----------|
| **LinkedIn** | Brooklin (CDC platform) for cross-datacenter replication |
| **Netflix** | DBLog for MySQL CDC, feeds into data lake |
| **Airbnb** | Debezium for syncing MySQL to Elasticsearch |
| **Uber** | Custom CDC for cross-region data replication |
| **Shopify** | CDC to keep search index in sync with product catalog |

---

## 5. Practical Code

```javascript
// Consuming Debezium CDC events from Kafka
const { Kafka } = require('kafkajs');

const kafka = new Kafka({ brokers: ['kafka:9092'] });
const consumer = kafka.consumer({ groupId: 'cache-invalidator' });

await consumer.connect();
await consumer.subscribe({ topic: 'dbserver.public.users' });

await consumer.run({
  eachMessage: async ({ message }) => {
    const event = JSON.parse(message.value.toString());

    switch (event.op) {
      case 'c': // CREATE
        console.log('New user:', event.after);
        await redis.setex(`user:${event.after.id}`, 300, JSON.stringify(event.after));
        break;

      case 'u': // UPDATE
        console.log('Updated:', event.before, '→', event.after);
        await redis.del(`user:${event.after.id}`); // Invalidate cache
        await elasticsearch.index({ index: 'users', id: event.after.id, body: event.after });
        break;

      case 'd': // DELETE
        console.log('Deleted:', event.before);
        await redis.del(`user:${event.before.id}`);
        await elasticsearch.delete({ index: 'users', id: event.before.id });
        break;
    }
  }
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Using timestamp-based polling as CDC | Misses deletes, has polling delay, race conditions | Use log-based CDC (Debezium) reading WAL/binlog |
| Not handling initial snapshot | CDC starts from "now" — existing data not captured | Debezium does initial snapshot then switches to streaming |
| Ignoring CDC event ordering | Out-of-order processing → inconsistent state | Kafka partition by primary key ensures per-record ordering |
| Unbounded WAL retention | Transaction log grows forever → disk full | Configure WAL retention limit, ensure CDC consumer keeps up |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  CDC = stream every DB change (insert, update, delete) │
│  Log-based: read WAL/binlog, zero DB performance impact│
│  Debezium: most popular open-source CDC connector       │
│  Use cases: cache sync, search sync, event sourcing     │
│  Event format: operation + before + after states        │
│  Partition by primary key for ordering guarantee        │
│  Always handle initial snapshot + ongoing streaming     │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why is log-based CDC better than timestamp-based polling? List 3 specific advantages.
2. You're using CDC to keep Redis cache in sync with PostgreSQL. A burst of 1000 updates to the same user happens. How do you handle it efficiently?
3. What happens when the CDC consumer goes down for 2 hours then comes back?

---

## 9. Answer Key

1. **Log-based advantages**: (a) Captures deletes — polling `WHERE updated_at > X` never sees deleted rows. (b) Zero source DB impact — reads the WAL, doesn't query tables. (c) Sub-second latency — changes stream immediately vs polling interval. Also: preserves exact ordering of changes, captures all intermediate states (polling only sees the final state).

2. **Burst handling**: (a) Debuplicate — only process the LATEST event for each primary key (compaction). (b) Kafka log compaction — keeps only the latest value per key, older events are discarded. (c) Consumer batching — accumulate events for 100ms, process only the last event per key. (d) Don't update cache on every event — just DELETE the cache key, let the next read repopulate.

3. **Consumer recovery**: Kafka retains messages based on retention policy (e.g., 7 days). Consumer resumes from its last committed offset. All 2 hours of accumulated changes are replayed in order. If retention is shorter than downtime, events are lost — need to do a fresh snapshot. This is why monitoring consumer lag is critical.
