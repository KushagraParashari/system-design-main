# 📰 News Feed Design

---

## 1. Problem Statement

Design a social media news feed like Facebook/Twitter/Instagram. Users post content, follow other users, and see a personalized, chronological-ish feed of posts from people they follow. Target: 500M DAU, 1B posts/day viewed.

---

## 2. Requirements

```
FUNCTIONAL:                        NON-FUNCTIONAL:
✓ Create/delete posts              ✓ Feed load < 200ms
✓ Follow/unfollow users            ✓ 99.99% availability
✓ Personalized feed generation     ✓ Feed freshness < 5 seconds
✓ Like, comment, share             ✓ Handle celebrity users (50M+ followers)
✓ Media attachments                ✓ Eventual consistency acceptable
```

---

## 3. High-Level Design

```
┌────────┐         ┌──────────┐    ┌──────────────┐
│ Client │ ──────→ │ API      │───→│ Post Service │
│        │         │ Gateway  │    └──────┬───────┘
└────────┘         └────┬─────┘           │
                        │           ┌─────▼──────┐
                        │           │ Fan-out    │
                   ┌────▼─────┐    │ Service    │
                   │ Feed     │    └─────┬──────┘
                   │ Service  │          │ write to
                   │ (read)   │    ┌─────▼──────┐
                   └────┬─────┘    │ Feed Cache │
                        │          │ (Redis)    │
                   ┌────▼─────┐    └────────────┘
                   │ Feed     │
                   │ Cache    │
                   └──────────┘
```

---

## 4. Key Design Decisions

### Fan-Out on Write vs Fan-Out on Read

```
FAN-OUT ON WRITE (push model):
  User posts → immediately write post_id to ALL followers' feed caches
  
  Alice posts. Alice has 1000 followers.
  → Write post_id to 1000 feed lists in Redis
  
  ✅ Feed read is instant (pre-computed)
  ❌ Celebrity problem: user with 50M followers → 50M writes per post
  ❌ Wasted work if followers never check their feed

FAN-OUT ON READ (pull model):
  User opens feed → query all followed users' posts → merge/sort → display
  
  ✅ No write amplification
  ❌ Slow: user follows 500 people → 500 queries on every feed load
  
HYBRID (what Facebook/Twitter use):
  Regular users (< 10K followers): fan-out on WRITE
  Celebrities (> 10K followers): fan-out on READ
  
  Feed load:
  1. Read pre-computed feed from Redis (covers regular users)
  2. Fetch recent posts from followed celebrities
  3. Merge and sort by timestamp/ranking
  4. Return top N posts
```

### Feed Ranking

```
Not purely chronological. Ranked by relevance:

Score = f(affinity, weight, decay)
  Affinity: how often you interact with this user (likes, comments, views)
  Weight: post type value (video > photo > text)
  Decay: time since posted (exponential decay)
  
  score = affinity × weight × (1 / (1 + decay_hours))
```

### Data Model

```
Posts Table (MySQL/PostgreSQL with read replicas):
  post_id, user_id, content, media_urls, created_at, like_count

Feed Cache (Redis sorted sets):
  Key: feed:{user_id}
  Members: post_ids
  Scores: timestamps (or ranking scores)
  ZREVRANGE feed:user123 0 19 → top 20 posts

Social Graph (Neo4j or adjacency list):
  user_id → [followed_user_ids]
  Follower count > 10K → flagged as "celebrity"
```

---

## 5. Scale Estimates

```
500M DAU, average user follows 200 people
Feed loads/day: 500M × 10 opens = 5B feed loads
Average user: 1 post/day → 500M new posts/day
Average post: 1KB metadata + media stored separately

Fan-out writes (non-celebrity posts):
  500M posts × avg 200 followers = 100B fan-out writes/day
  Peak: ~2M writes/sec to Redis
```

---

## 6. Deep Dive: Celebrity Users

```
PROBLEM: @Beyonce posts → 50M followers
  Fan-out on write: 50M Redis writes per post (takes minutes, costs $$$)
  
SOLUTION: Don't fan-out for celebrities.
  Instead, when a user opens their feed:
  1. Read pre-computed feed (non-celebrity posts)  ← fast, from Redis
  2. Query: "What did the 5 celebrities I follow post recently?" ← 5 queries
  3. Merge results, sort by ranking score
  4. Return top 20 posts

  Celebrity threshold: 10,000 followers
  Most users follow < 20 celebrities → merging adds < 20ms
```

---

## 7. Trade-offs

| Decision | Trade-off |
|----------|-----------|
| Hybrid fan-out | Complex but handles both regular users and celebrities efficiently |
| Eventual consistency | New post may take 1-5 seconds to appear in followers' feeds |
| Feed caching in Redis | Fast reads but significant memory cost (500M × 200 post IDs) |
| Ranking over chronological | Better engagement but "filter bubble" risk |

---

## 8. Quiz Questions

1. Why can't you use pure fan-out-on-write for Twitter? What happens when @BarackObama tweets?
2. How would you handle a user unfollowing someone? What happens to existing posts in their feed?
3. Design the "pull to refresh" flow. How do you show new posts since the user last checked?

---

## 9. Answer Key

1. **Celebrity problem**: @BarackObama has 130M followers. Fan-out on write = 130M Redis writes per tweet. At 100K writes/sec, that takes 21 minutes — by then it's stale. **Solution**: hybrid model — don't fan out for celebrities. When a user loads their feed, fetch Obama's recent tweets on-the-fly (fan-out on read) and merge with pre-computed feed.

2. **Unfollow**: Remove the follow relationship. For existing posts: (a) Lazy cleanup — posts will naturally age out of the feed cache (sorted set + TTL). (b) Immediate: remove post_ids from that user in the feed cache (expensive scan, usually not done). (c) Practical: just filter out unfollowed user's posts at read time.

3. **Pull to refresh**: Client sends: "GET /feed?after={last_seen_post_id}". Server: query feed cache for posts with ID > last_seen. For celebrities, query recent posts since last check. Merge, rank, return. Client prepends new posts to top of feed.
