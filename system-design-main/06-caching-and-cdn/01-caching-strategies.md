# 🗄️ Caching Strategies

---

## 1. Simple Explanation

A cache stores frequently accessed data in a faster storage layer (usually RAM) so you don't repeatedly compute or fetch from a slower layer (database, API). Caching is the **single most impactful performance optimization** in most systems.

```
Without cache: Every request → database query (5-50ms)
With cache:    Hot data → Redis (0.1ms) → 100x faster

Cache hit ratio of 90% means:
  90% of requests answered in 0.1ms (cache)
  10% of requests answered in 10ms (database)
  Average: 1.1ms (vs 10ms without cache = 9x improvement)
```

---

## 3. Technical Deep Dive

### Caching Patterns

```
1. CACHE-ASIDE (Lazy Loading) — Most common
   App → check cache → miss? → query DB → store in cache → return
   
   Read:  Cache miss → fetch from DB → write to cache
   Write: Write to DB → invalidate cache (delete key)
   
   ✅ Only caches data that's actually requested
   ✅ Cache failure doesn't break the app (falls back to DB)
   ❌ First request always misses (cold cache)
   ❌ Stale data possible if DB updated without cache invalidation

2. READ-THROUGH
   App → cache → miss? → cache fetches from DB automatically
   
   ✅ Application code is simpler (cache handles fetching)
   ❌ Requires cache provider support
   
3. WRITE-THROUGH
   App → write to cache → cache writes to DB synchronously
   
   ✅ Cache and DB always consistent
   ❌ Higher write latency (must write to both)
   ❌ Caches data that might never be read

4. WRITE-BEHIND (Write-Back)
   App → write to cache → cache writes to DB asynchronously (later)
   
   ✅ Very fast writes
   ❌ DATA LOSS RISK if cache crashes before writing to DB
   
5. WRITE-AROUND
   App → write to DB → do NOT update cache
   Cache populated only on reads.
   
   ✅ Avoids caching write-heavy data that isn't re-read
   ❌ Recent writes always miss cache
```

### Cache Eviction Policies

```
LRU (Least Recently Used) — Most common
  Evict the item accessed LONGEST AGO.
  ✅ Adapts to access patterns well
  Used by: Redis (default), Memcached

LFU (Least Frequently Used)
  Evict the item accessed LEAST OFTEN.
  ✅ Better for stable popularity patterns
  ❌ New items have low frequency → evicted too soon

TTL (Time To Live)
  Items expire after set duration.
  ✅ Simple, prevents stale data
  ✅ Combine with LRU for best results
  
  Common TTLs:
    Session data: 30 minutes
    User profile: 5 minutes  
    Product page: 1 hour
    Static config: 24 hours
```

### Cache Invalidation (The Hard Problem)

```
"There are only two hard things in CS:
 cache invalidation and naming things."  — Phil Karlton

STRATEGIES:
  1. TTL-based: Data expires after N seconds
     Simple but accepts staleness for TTL duration.

  2. Event-based: Invalidate on writes
     UPDATE users → DELETE cache key 'user:123'
     ✅ Immediate consistency
     ❌ Must be done everywhere data changes

  3. Version-based: Increment version on change
     Key: 'user:123:v5' → update → 'user:123:v6'
     Old key naturally expires.

THUNDERING HERD PROBLEM:
  Popular cached item expires → 1000 concurrent requests 
  → all miss cache → all query DB simultaneously → DB overloaded!
  
  Solutions:
  ├── Lock: First request acquires lock, others wait for cache fill
  ├── Stale-while-revalidate: Serve stale, refresh in background
  └── Probabilistic expiry: Each request has small chance of early refresh
```

---

## 4. Where Used?

| Company | Caching Strategy |
|---|---|
| **Facebook** | Memcached (TAO) for social graph, billions of ops/sec |
| **Twitter** | Redis for timelines + Memcached for user data |
| **Instagram** | Redis for feed ranking, Memcached for general caching |
| **Stripe** | Redis for rate limiting and idempotency keys |

---

## 5. Practical Example

```javascript
const Redis = require('ioredis');
const redis = new Redis();

// Cache-aside pattern
async function getUser(userId) {
  const cacheKey = `user:${userId}`;
  
  // 1. Check cache
  const cached = await redis.get(cacheKey);
  if (cached) return JSON.parse(cached);  // Cache HIT
  
  // 2. Cache miss → query database
  const { rows } = await pool.query('SELECT * FROM users WHERE id = $1', [userId]);
  if (!rows.length) return null;
  
  // 3. Store in cache with TTL
  await redis.setex(cacheKey, 300, JSON.stringify(rows[0])); // 5 min TTL
  
  return rows[0];
}

// Invalidate on write
async function updateUser(userId, data) {
  await pool.query('UPDATE users SET name = $1 WHERE id = $2', [data.name, userId]);
  await redis.del(`user:${userId}`);  // Invalidate cache
}
```

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Cache-aside: most common, read on miss          │
│  Write-through: consistent but slower writes     │
│  Write-behind: fast writes, data loss risk       │
│  Eviction: LRU + TTL is the standard combo       │
│  Invalidation: event-based for consistency       │
│  Thundering herd: use locks or stale-while-reval │
└──────────────────────────────────────────────────┘
```

---

*Next: [02-redis-deep-dive.md](./02-redis-deep-dive.md)*
