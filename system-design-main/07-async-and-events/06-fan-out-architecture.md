# 📤 Fan-Out Architecture

---

## 1. Simple Explanation (Beginner Level)

**Fan-Out** means one action triggers **multiple parallel operations**. Think of it as "one input, many outputs." In system design, the big question is: **when do you fan out?**

```
Fan-Out on WRITE:                      Fan-Out on READ:
User posts tweet                       User opens feed
    │                                      │
    ├──→ Write to follower A's feed        └──→ Query: "Give me latest
    ├──→ Write to follower B's feed               from everyone I follow"
    ├──→ Write to follower C's feed                    │
    └──→ Write to follower D's feed                    ├── Fetch from User X
                                                       ├── Fetch from User Y
Work done at WRITE time                                └── Merge & sort
(pre-computed feeds)                   Work done at READ time
                                       (computed on demand)
```

---

## 2. Real-World Analogy

**Newspaper delivery:**

| Strategy | How it Works | Trade-off |
|---|---|---|
| **Fan-Out on Write** (Pre-delivery) | Print newspaper → deliver to every subscriber's doorstep at 5 AM | Expensive delivery, but subscribers instantly read |
| **Fan-Out on Read** (On-demand) | Print newspaper → subscriber drives to newsstand to pick up | Cheap distribution, but subscriber waits |

Twitter uses **fan-out on write** for normal users (pre-compute feeds). But for celebrities with 50M+ followers, they use **fan-out on read** (too expensive to write to 50M feeds).

---

## 3. Technical Working (Step-by-Step)

### Fan-Out on Write

```
User A posts a tweet (has 1000 followers)
    │
    ▼
┌──────────────┐
│ Tweet Service │──→ Store tweet in tweets table
└──────┬───────┘
       │
       ▼ (async fan-out)
┌──────────────────┐
│ Fan-Out Worker    │
│                  │
│ For each of      │
│ 1000 followers:  │
│   INSERT into    │
│   their feed     │
│   cache/table    │
└──────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│ Feed Cache (Redis sorted sets)           │
│                                         │
│ feed:user_101 → [tweetA, tweet99, ...]  │
│ feed:user_102 → [tweetA, tweet88, ...]  │
│ feed:user_103 → [tweetA, tweet77, ...]  │
│ ...                                     │
│ feed:user_1100 → [tweetA, ...]          │
└─────────────────────────────────────────┘

When follower opens app:
GET feed:user_101 → instant! Already computed!
```

### Fan-Out on Read

```
User A posts a tweet
    │
    ▼
┌──────────────┐
│ Tweet Service │──→ Store tweet in tweets table (that's it!)
└──────────────┘

When follower opens app:
    │
    ▼
┌──────────────────────────────────────────┐
│ Feed Service                              │
│                                          │
│ 1. Get list of people user follows       │
│    [userA, userB, userC, ... user200]    │
│                                          │
│ 2. For EACH followed user:              │
│    SELECT * FROM tweets                  │
│    WHERE author_id = ? ORDER BY time     │
│                                          │
│ 3. Merge all tweets                      │
│ 4. Sort by timestamp                     │
│ 5. Return top 50                         │
└──────────────────────────────────────────┘

Slower at read time, but ZERO work at write time
```

### Hybrid Approach (What Twitter/X Actually Does)

```
┌─────────────────────────────────────────────────────┐
│               HYBRID FAN-OUT                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Normal User (< 5000 followers):                    │
│  └── Fan-Out on Write                               │
│      Tweet → push to all follower feeds             │
│                                                     │
│  Celebrity (> 5000 followers):                      │
│  └── Fan-Out on Read                                │
│      Tweet stored only once                         │
│      Merged into feed at read time                  │
│                                                     │
│  When user opens feed:                              │
│  1. Get pre-computed feed (from write fan-out)      │
│  2. Fetch latest from celebrities they follow       │
│  3. Merge both → final feed                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | Fan-Out Strategy |
|---|---|
| **Twitter/X** | Hybrid: Write for normal users, Read for celebrities |
| **Instagram** | Fan-Out on Write for most users |
| **Facebook** | Fan-Out on Read with heavy caching |
| **YouTube** | Fan-Out on Write for subscription feed notifications |
| **LinkedIn** | Fan-Out on Write for feed, Read for search |
| **WhatsApp** | Fan-Out on Write — message delivered to all group members |

---

## 5. Practical Example

### Fan-Out on Write (Redis Implementation)
```javascript
const Redis = require('ioredis');
const redis = new Redis();

// User posts a tweet
async function createTweet(userId, content) {
  const tweetId = `tweet:${Date.now()}`;
  const tweet = { id: tweetId, authorId: userId, content, createdAt: Date.now() };
  
  // 1. Store the tweet
  await redis.hset(tweetId, tweet);
  
  // 2. Fan-out to all followers' feeds (async)
  const followers = await redis.smembers(`followers:${userId}`);
  
  const pipeline = redis.pipeline();
  for (const followerId of followers) {
    // Add to each follower's feed (sorted set, score = timestamp)
    pipeline.zadd(`feed:${followerId}`, tweet.createdAt, tweetId);
    // Keep feed at max 1000 items
    pipeline.zremrangebyrank(`feed:${followerId}`, 0, -1001);
  }
  await pipeline.exec();
  
  console.log(`Fan-out to ${followers.length} followers`);
  return tweet;
}

// User reads their feed — instant!
async function getFeed(userId, page = 0, pageSize = 20) {
  const start = page * pageSize;
  const end = start + pageSize - 1;
  
  // Already pre-computed!
  const tweetIds = await redis.zrevrange(`feed:${userId}`, start, end);
  
  const tweets = [];
  for (const id of tweetIds) {
    tweets.push(await redis.hgetall(id));
  }
  
  return tweets;
}
```

### Fan-Out on Read (Database Implementation)
```javascript
// User posts — just store it
async function createTweet(userId, content) {
  return db.query(
    'INSERT INTO tweets (author_id, content, created_at) VALUES ($1, $2, NOW())',
    [userId, content]
  );
}

// User reads feed — compute on the fly
async function getFeed(userId, page = 0, pageSize = 20) {
  const offset = page * pageSize;
  
  // Get tweets from ALL followed users, merged and sorted
  const feed = await db.query(`
    SELECT t.*, u.username, u.avatar
    FROM tweets t
    JOIN follows f ON f.following_id = t.author_id
    JOIN users u ON u.id = t.author_id
    WHERE f.follower_id = $1
    ORDER BY t.created_at DESC
    LIMIT $2 OFFSET $3
  `, [userId, pageSize, offset]);
  
  return feed.rows;
}
```

### Hybrid Approach
```javascript
const CELEBRITY_THRESHOLD = 5000;

async function createTweet(userId, content) {
  const tweet = await db.createTweet(userId, content);
  
  const followerCount = await redis.scard(`followers:${userId}`);
  
  if (followerCount < CELEBRITY_THRESHOLD) {
    // Normal user → fan-out on write
    await fanOutToFollowers(userId, tweet);
  } else {
    // Celebrity → just store, will be merged at read time
    await redis.zadd(`celebrity-tweets:${userId}`, tweet.createdAt, tweet.id);
  }
  
  return tweet;
}

async function getFeed(userId) {
  // 1. Get pre-computed feed (from write fan-out of normal users)
  const preComputed = await redis.zrevrange(`feed:${userId}`, 0, 49);
  
  // 2. Get celebrities this user follows
  const celebsFollowed = await getCelebritiesFollowedBy(userId);
  
  // 3. Fetch recent tweets from each celebrity
  let celebTweets = [];
  for (const celebId of celebsFollowed) {
    const tweets = await redis.zrevrange(`celebrity-tweets:${celebId}`, 0, 9);
    celebTweets.push(...tweets);
  }
  
  // 4. Merge, sort, return top 50
  const allTweets = [...preComputed, ...celebTweets];
  allTweets.sort((a, b) => b.createdAt - a.createdAt);
  
  return allTweets.slice(0, 50);
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Fan-out on write for users with millions of followers | Use hybrid: read fan-out for high-follower accounts |
| Synchronous fan-out (blocking the write) | Fan-out MUST be async (background workers/queues) |
| No limit on feed size | Cap feed at 1000-2000 items with TTL |
| Not handling unfollow properly | When user unfollows, remove entries from their feed |
| Fan-out to inactive users | Skip users who haven't logged in for 30+ days |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│              FAN-OUT ARCHITECTURE                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Fan-Out on Write:                                      │
│  ├── Pre-compute at write time                          │
│  ├── Fast reads, slow writes                            │
│  └── Best for: low follower count, read-heavy           │
│                                                         │
│  Fan-Out on Read:                                       │
│  ├── Compute at read time                               │
│  ├── Fast writes, slow reads                            │
│  └── Best for: celebrities, write-heavy                 │
│                                                         │
│  Hybrid (Real-world):                                   │
│  ├── Write fan-out for normal users                     │
│  ├── Read fan-out for celebrities                       │
│  └── Merge at read time                                 │
│                                                         │
│  Key numbers:                                           │
│  ├── Twitter: ~300M users, ~500M tweets/day             │
│  ├── Average user: 200 followers (write fan-out OK)     │
│  └── Top 1%: 5000+ followers (need read fan-out)        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why can't Twitter use fan-out on write for @elonmusk with 100M+ followers?**
2. **Calculate: If a user has 10,000 followers and tweets 5 times/day, how many feed writes happen daily just for this one user?**
3. **How would you handle the "unfollow" problem in a fan-out on write system?**
4. **Design a fan-out system for WhatsApp group messages (max 1024 members). Which strategy works best?**
5. **What happens when a celebrity tweets and 50M followers are all online? How do you handle the thundering herd?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** 100M followers × 1 tweet = 100M write operations. At 5 tweets/day = 500M writes/day for ONE user. This would take minutes to complete, causing unacceptable delay. The tweet wouldn't appear in feeds for several minutes after posting. Storage cost: 100M feed entries per tweet. Instead, store once and merge at read time.

**2.** 10,000 followers × 5 tweets = **50,000 feed writes per day** for one user. For 1000 such users = 50M writes/day. This is manageable with Redis pipeline batching but shows why celebrities need different treatment.

**3.** When user A unfollows user B: (1) Remove B from A's following list, (2) Remove all of B's tweets from A's feed cache — `ZREM feed:userA tweet1 tweet2...`. Challenge: finding which tweets in A's feed belong to B. Solution: index by author, or do lazy cleanup (filter at read time).

**4.** WhatsApp groups (max 1024): **Fan-out on write** is perfect. 1024 members is tiny. When someone sends a message → write to all 1024 members' message queues. Messages must be delivered reliably (not just cached), so write fan-out with delivery acknowledgment makes sense.

**5.** Thundering herd when celebrity tweets: (1) Don't fan-out at all for celebrities, (2) When followers open app, their feed service fetches celebrity tweets on-demand, (3) Cache the celebrity's recent tweets aggressively (same data for all followers), (4) Use CDN/edge caching for celebrity tweet data, (5) Rate-limit feed refreshes to prevent all 50M hitting at once.

</details>

---

*Next: [07-cqrs.md](./07-cqrs.md)*
