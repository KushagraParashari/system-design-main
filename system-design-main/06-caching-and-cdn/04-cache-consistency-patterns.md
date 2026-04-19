# 🔄 Cache Consistency Patterns

---

## 1. Simple Explanation

Cache consistency answers: **"How do you keep cached data in sync with the source of truth (database)?"** The fundamental problem: data exists in two places (cache + DB). When the DB changes, the cache still has the old version.

```
THE PROBLEM:
  1. Cache has: user.name = "Alice"
  2. DB update:  user.name = "Bob"
  3. Next read from cache → still returns "Alice" (stale!)

THE SPECTRUM:
  Strong consistency ←──────────────────→ Eventual consistency
  (always correct,        (faster, cheaper,
   slower writes)          briefly stale)
```

---

## 2. Real-World Analogy

**Whiteboard meeting notes**: You took a photo of the whiteboard (cache). Someone erases and rewrites parts of the whiteboard (DB update). Your photo is now stale. Options: (1) Take a new photo after every change (write-through), (2) Check photo's timestamp and retake if old (TTL), (3) Someone texts you "whiteboard changed!" (event-driven invalidation).

---

## 3. Technical Deep Dive

### The Six Patterns

```
1. CACHE-ASIDE (Lazy Loading)
   Read: app checks cache → miss → read DB → write to cache
   Write: app updates DB → deletes cache key
   ✅ Simple, only caches what's actually read
   ❌ First request is always a miss (cold start)
   ❌ Stale data until cache expires or is invalidated

2. READ-THROUGH
   Read: app reads cache → cache itself fetches from DB on miss
   Write: app updates DB → invalidates cache
   ✅ Application doesn't know about DB (clean separation)
   ❌ Cache library must understand your data source

3. WRITE-THROUGH
   Write: app writes to cache → cache synchronously writes to DB
   Read: always from cache (always fresh)
   ✅ Cache is always consistent with DB
   ❌ Higher write latency (two writes per operation)
   ❌ Caches data that may never be read

4. WRITE-BEHIND (Write-Back)
   Write: app writes to cache → cache asynchronously writes to DB
   Read: always from cache
   ✅ Very fast writes (returns as soon as cache is updated)
   ❌ Data loss risk if cache crashes before DB write
   ❌ Complex — must handle ordering, dedup, failures

5. WRITE-AROUND
   Write: app writes directly to DB, does NOT update cache
   Read: cache-aside pattern (cache miss → read DB → fill cache)
   ✅ Cache not polluted with write-heavy data
   ❌ Read after write = guaranteed cache miss

6. REFRESH-AHEAD
   Cache proactively refreshes entries BEFORE they expire
   ✅ No cache misses for hot data
   ❌ Wastes resources refreshing data that may not be read
```

### Cache Stampede Problem

```
SCENARIO:
  Popular cache key expires at T=100s
  1000 requests arrive at T=100.001s
  ALL 1000 requests see cache miss
  ALL 1000 hit the database simultaneously
  → Database overwhelmed!

SOLUTIONS:
  1. Mutex/Lock: First request acquires lock, fetches DB, fills cache.
     Other requests wait or get stale value.

  2. Probabilistic Early Expiry (PER):
     expire_at = TTL - (random() × beta × log(random()))
     Some requests refresh before actual expiry → prevents thundering herd

  3. Background refresh:
     Separate process refreshes cache before TTL expires.
     Requests always hit cache, never see a miss.
```

### Delete vs Update Cache on Write

```
ALWAYS DELETE, DON'T UPDATE. Here's why:

Thread A: update user.name = "Alice"
Thread B: update user.name = "Bob"

With CACHE UPDATE (race condition):
  1. A writes DB: name = "Alice"
  2. B writes DB: name = "Bob"    ← DB has "Bob" ✓
  3. B updates cache: name = "Bob"
  4. A updates cache: name = "Alice" ← STALE! Cache disagrees with DB

With CACHE DELETE (safe):
  1. A writes DB: name = "Alice"
  2. B writes DB: name = "Bob"    ← DB has "Bob" ✓
  3. A deletes cache key
  4. B deletes cache key
  5. Next read: cache miss → reads "Bob" from DB → correct ✓
```

---

## 4. Real Systems

| Company | Pattern | Why |
|---------|---------|-----|
| **Facebook** | Write-through via TAO | Billions of graph reads need strong consistency with cache |
| **Amazon** | Cache-aside (DynamoDB DAX) | Lazy loading for product catalog, TTL-based expiry |
| **Netflix** | Write-behind for view history | Eventual consistency OK — viewing history can lag seconds |
| **Twitter** | Cache-aside + event-driven invalidation | Timeline cache invalidated on new tweet via Kafka events |
| **Instagram** | Cache-aside with probabilistic early expiry | Prevents stampede on popular photo cache keys |

---

## 5. Practical Code

```javascript
const Redis = require('ioredis');
const redis = new Redis();

// Pattern 1: Cache-aside with DELETE on write (safest)
async function getUserCacheAside(userId) {
  const key = `user:${userId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  await redis.setex(key, 300, JSON.stringify(user));
  return user;
}

async function updateUserCacheAside(userId, data) {
  await db.query('UPDATE users SET name = $1 WHERE id = $2', [data.name, userId]);
  await redis.del(`user:${userId}`);  // DELETE, don't SET
}

// Pattern 2: Mutex lock to prevent cache stampede
async function getUserWithMutex(userId) {
  const key = `user:${userId}`;
  const lockKey = `lock:${key}`;

  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  // Try to acquire lock (SET NX with 5-second expiry)
  const acquired = await redis.set(lockKey, '1', 'NX', 'EX', 5);

  if (acquired) {
    // This instance fetches from DB
    const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
    await redis.setex(key, 300, JSON.stringify(user));
    await redis.del(lockKey);
    return user;
  } else {
    // Another instance is fetching — wait briefly and retry
    await new Promise(r => setTimeout(r, 100));
    return getUserWithMutex(userId);  // Retry (cache should be filled)
  }
}

// Pattern 3: Probabilistic Early Expiry (PER)
async function getUserWithPER(userId) {
  const key = `user:${userId}`;
  const raw = await redis.get(key);

  if (raw) {
    const { data, expiry, delta } = JSON.parse(raw);
    const now = Date.now();

    // Probabilisticaly refresh before expiry
    const shouldRefresh = (now - delta * Math.log(Math.random())) >= expiry;

    if (!shouldRefresh) return data;
    // Fall through to refresh
  }

  const fetchStart = Date.now();
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  const delta = Date.now() - fetchStart;  // Time it took to compute

  const ttl = 300000; // 5 minutes in ms
  const value = { data: user, expiry: Date.now() + ttl, delta };
  await redis.setex(key, 300, JSON.stringify(value));

  return user;
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Updating cache instead of deleting on write | Race condition between concurrent updates → stale cache | Always DELETE the cache key, let next read refill |
| No stampede protection | Popular key expiry → thousand simultaneous DB hits | Use mutex lock or probabilistic early expiry |
| Same TTL for all data | Not all data has the same staleness tolerance | User profiles: 5min, inventory: 10s, static config: 1hr |
| Write-behind without durability | Cache crash = data loss before DB write | If using write-behind, ensure cache persistence (Redis AOF) |
| Ignoring eventual consistency in business logic | Showing stale inventory → overselling | Use strong consistency (write-through) for critical data like stock counts |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Cache-aside: most common, simple, cold start penalty  │
│  Write-through: always consistent, higher write latency│
│  Write-behind: fast writes, data loss risk              │
│  ALWAYS delete cache on write, never update             │
│  Stampede prevention: mutex lock or early expiry (PER)  │
│  Strong consistency for money/inventory                 │
│  Eventual consistency OK for feeds/profiles             │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Explain the race condition that occurs when you UPDATE a cache key on write instead of DELETING it.

2. A cache key holding product inventory (showing "5 left!") has a 5-minute TTL. The last item was sold 2 minutes ago. What happens when a user sees "5 left!" and tries to purchase? How would you fix this?

3. Netflix uses write-behind for viewing history but write-through for billing. Why the difference?

4. Your system has a cache key that gets 50K reads/second. The TTL is 60 seconds. What happens at second 61? Design a solution.

---

## 9. Answer Key

1. **Race condition**: Thread A writes name="Alice" to DB, Thread B writes name="Bob" to DB. If B's cache UPDATE executes first, then A's cache UPDATE executes second → cache has "Alice" but DB has "Bob". With DELETE: both delete the key, next reader gets "Bob" from DB → correct.

2. **Problem**: user sees stale inventory cached from 2 min ago. Purchase attempt → backend checks real DB → rejects if sold out → frustrated user. **Fix**: Use write-through for inventory (update cache AND DB on every sale), or very short TTL (5-10 seconds), or event-driven invalidation (purchase event clears inventory cache key immediately).

3. **Viewing history**: eventual consistency is fine — if your history lags 5 seconds, nobody notices. **Billing**: must be strongly consistent — charging someone twice or missing a charge is a critical business error. The consistency requirement matches the business impact of staleness.

4. **Stampede at second 61**: 50K concurrent cache misses → 50K simultaneous DB queries → database crash. **Solution**: (a) Mutex lock — first miss acquires lock, others wait 50ms and retry (they'll hit the refilled cache). (b) Background refresh thread — refresh at second 55, before expiry. (c) Stale-while-revalidate — serve expired value while one thread refreshes in background.
