# 🧠 Interview Mindset & System Design Framework

---

## 1. Simple Explanation (Beginner Level)

System design interviews test **HOW you think**, not whether you know the "right" answer. There is no single correct design — interviewers want to see your thought process, trade-off analysis, and ability to handle ambiguity.

```
What interviewers look for:

❌ NOT: "The correct architecture for Netflix"
✅ YES: "How this candidate breaks down a problem, 
         asks clarifying questions, makes decisions,
         and communicates trade-offs"
```

---

## 2. Real-World Analogy

| Interview Concept | Analogy |
|---|---|
| **System design interview** | Architect designing a building WITH the client — collaborative, not exam |
| **Clarifying questions** | Architect asking "How many floors? Office or residential? Budget?" |
| **Requirements** | Building blueprint specifications |
| **High-level design** | Floor plan sketch before construction details |
| **Deep dive** | Zooming into plumbing, electrical for one specific floor |
| **Trade-offs** | "Marble floors look great but cost 3x — is it worth it?" |

---

## 3. Technical Working (Step-by-Step)

### The 5-Step Framework (45 minutes)

```
┌──────────────────────────────────────────────────────────┐
│       SYSTEM DESIGN INTERVIEW FRAMEWORK                   │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  STEP 1: CLARIFY REQUIREMENTS (5 min)                    │
│  ├── Ask about scope (which features to design?)         │
│  ├── Functional requirements (what should it DO?)        │
│  ├── Non-functional requirements (scale, latency, etc.)  │
│  ├── Who are the users? How many?                        │
│  └── Any specific constraints?                           │
│                                                          │
│  STEP 2: ESTIMATE SCALE (5 min)                          │
│  ├── Users: DAU, MAU                                     │
│  ├── QPS (queries per second)                            │
│  ├── Storage requirements                                │
│  ├── Bandwidth                                           │
│  └── Read/write ratio                                    │
│                                                          │
│  STEP 3: HIGH-LEVEL DESIGN (10 min)                      │
│  ├── Draw main components                                │
│  ├── API design (key endpoints)                          │
│  ├── Data model (key tables/collections)                 │
│  ├── Data flow (how request travels through system)      │
│  └── Get interviewer buy-in before going deeper          │
│                                                          │
│  STEP 4: DEEP DIVE (20 min)                              │
│  ├── Pick 2-3 interesting components                     │
│  ├── Discuss trade-offs for each decision                │
│  ├── Handle edge cases and failure scenarios             │
│  ├── Optimize for the key non-functional requirements    │
│  └── Show depth in areas you know well                   │
│                                                          │
│  STEP 5: WRAP UP (5 min)                                 │
│  ├── Summarize key decisions                             │
│  ├── Discuss what you'd improve with more time           │
│  ├── Mention monitoring, alerting, deployment            │
│  └── Error handling and edge cases                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Back-of-the-Envelope Estimation Cheat Sheet

```
┌──────────────────────────────────────────────────────────┐
│       ESTIMATION QUICK REFERENCE                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Time:                                                   │
│  ├── 1 day   = 86,400 seconds ≈ 100K seconds            │
│  ├── 1 month = 2.5 million seconds ≈ 2.5M seconds       │
│  └── 1 year  = 30 million seconds ≈ 30M seconds         │
│                                                          │
│  Storage:                                                │
│  ├── 1 char = 1 byte (ASCII) / 2-4 bytes (Unicode)      │
│  ├── 1 tweet (280 chars) ≈ 300 bytes                     │
│  ├── 1 image (compressed) ≈ 200 KB                       │
│  ├── 1 video (1 min, 720p) ≈ 50 MB                      │
│  ├── 1 KB = 1,000 bytes                                  │
│  ├── 1 MB = 1,000 KB                                     │
│  ├── 1 GB = 1,000 MB                                     │
│  ├── 1 TB = 1,000 GB                                     │
│  └── 1 PB = 1,000 TB                                     │
│                                                          │
│  Scale:                                                  │
│  ├── 1 web server: ~1,000 concurrent connections         │
│  ├── 1 DB server: ~10,000 QPS (simple queries)           │
│  ├── Redis: ~100,000 QPS                                 │
│  ├── Kafka: ~1 million messages/sec per broker           │
│  └── CDN: virtually unlimited (distributed)              │
│                                                          │
│  Latency:                                                │
│  ├── L1 cache: 1 ns                                      │
│  ├── L2 cache: 10 ns                                     │
│  ├── RAM: 100 ns                                         │
│  ├── SSD read: 100 μs                                    │
│  ├── HDD read: 10 ms                                     │
│  ├── Same datacenter: 0.5 ms                             │
│  ├── Cross-continent: 100-150 ms                         │
│  └── LLM API call: 200ms-5s                              │
│                                                          │
│  Quick Formula:                                          │
│  QPS = DAU × actions_per_day / 86,400                    │
│  Peak QPS = QPS × 3 (typical burst factor)               │
│  Storage = users × data_per_user × retention_period      │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### How to Discuss Trade-offs

```
┌──────────────────────────────────────────────────────────┐
│       TRADE-OFF DISCUSSION TEMPLATE                       │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  "For [component], we have two options:                   │
│                                                          │
│   Option A: [approach]                                   │
│   ├── Pros: [benefit 1], [benefit 2]                     │
│   └── Cons: [drawback 1], [drawback 2]                   │
│                                                          │
│   Option B: [approach]                                   │
│   ├── Pros: [benefit 1], [benefit 2]                     │
│   └── Cons: [drawback 1], [drawback 2]                   │
│                                                          │
│   Given our requirements of [X],                         │
│   I'd go with Option [A/B] because [reason]."           │
│                                                          │
│  Example:                                                │
│  "For the database, we can use SQL or NoSQL.             │
│   SQL: Strong consistency, joins — but harder to scale.  │
│   NoSQL: Easy horizontal scaling — but eventual          │
│   consistency, no joins.                                 │
│   Since our system is read-heavy with simple queries,    │
│   I'd go with NoSQL (DynamoDB) with caching."            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Common Trade-off Dimensions

```
┌───────────────────────┬──────────────────────────────┐
│ Dimension             │ Trade-off                    │
├───────────────────────┼──────────────────────────────┤
│ Consistency vs        │ Strong = slower, Available = │
│ Availability          │ might serve stale data       │
├───────────────────────┼──────────────────────────────┤
│ Latency vs            │ Cache = fast but stale,      │
│ Freshness             │ DB hit = fresh but slower    │
├───────────────────────┼──────────────────────────────┤
│ Cost vs Performance   │ More servers = faster but    │
│                       │ more expensive               │
├───────────────────────┼──────────────────────────────┤
│ Simplicity vs         │ Monolith = simple,           │
│ Scalability           │ Microservices = scalable     │
├───────────────────────┼──────────────────────────────┤
│ Read vs Write         │ Optimize for one, the other  │
│ Optimization          │ gets slower                  │
├───────────────────────┼──────────────────────────────┤
│ SQL vs NoSQL          │ Structured + joins vs        │
│                       │ flexible + horizontal scale  │
└───────────────────────┴──────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | What They Evaluate |
|---|---|
| **Google** | Scale estimation, distributed systems, data modeling |
| **Amazon** | Customer obsession + scalability + leadership principles |
| **Meta** | Product thinking + scale + trade-off communication |
| **Microsoft** | Clear communication + depth in chosen area |
| **Startups** | Practical design that can be built by a small team |

---

## 5. Practical Example

### Example: Design a URL Shortener (Framework Applied)

```
STEP 1 — CLARIFY:
  Q: "Just shortening, or also analytics?"
  A: "Both — shorten URLs and track click counts."
  Q: "How many URLs per day?"
  A: "100 million new URLs/day."
  Q: "How long should shortened URLs live?"
  A: "Default 5 years, custom expiration optional."
  Q: "Custom short codes allowed?"
  A: "Yes."

STEP 2 — ESTIMATE:
  Write QPS: 100M / 86,400 ≈ 1,200 URLs/sec
  Read QPS: 10:1 read/write → 12,000 reads/sec
  Peak: 12,000 × 3 = 36,000 reads/sec
  Storage (5 years): 
    100M/day × 365 × 5 = 182.5 billion URLs
    Each URL: ~500 bytes (short + long + metadata)
    Total: 182.5B × 500 = 91 TB

STEP 3 — HIGH-LEVEL DESIGN:
  
  Client → API Gateway → URL Service → Database
                              ↓
                            Cache (Redis)
                              ↓
                          Analytics Service → ClickHouse

  API:
  POST /api/v1/shorten { long_url, custom_code?, expiry? }
  GET  /:shortCode → 301 redirect to long_url

  Data Model:
  urls: { short_code (PK), long_url, user_id, created_at, expires_at, clicks }

STEP 4 — DEEP DIVE:
  1. Short code generation (Base62, collision handling)
  2. Database choice (DynamoDB for key-value lookup)
  3. Caching strategy (Redis, cache-aside, TTL)
  4. Analytics pipeline (async, Kafka → ClickHouse)

STEP 5 — WRAP UP:
  "With more time, I'd add: rate limiting, abuse detection,
   geographic analytics, A/B testing short URLs,
   monitoring with CloudWatch."
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Jumping to solution without requirements | Spend 5 minutes asking clarifying questions |
| Designing everything in equal depth | Go deep on 2-3 interesting components |
| Not mentioning trade-offs | Every decision should have "I chose X because..." |
| Staying silent while thinking | Think aloud — interviewer wants to hear your thought process |
| Over-engineering for a startup question | Match complexity to the scale and team size |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       INTERVIEW FRAMEWORK                                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. CLARIFY (5 min): requirements, scope, scale          │
│  2. ESTIMATE (5 min): QPS, storage, bandwidth            │
│  3. HIGH-LEVEL (10 min): components, API, data model     │
│  4. DEEP DIVE (20 min): 2-3 components, trade-offs       │
│  5. WRAP UP (5 min): improvements, monitoring            │
│                                                          │
│  Key Signals:                                            │
│  ├── Think aloud (don't stay silent)                     │
│  ├── Ask questions (don't assume)                        │
│  ├── Discuss trade-offs (don't just pick one option)     │
│  ├── Drive the conversation (don't wait for hints)       │
│  └── Admit what you don't know (don't fake it)           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why do interviewers value trade-off discussions over "correct" answers?**
2. **Walk through the 5-step framework for "Design Twitter's news feed."**
3. **How would you estimate the storage needed for WhatsApp messages globally?**
4. **What's the difference in system design interviews for L4 vs L6 engineers?**
5. **How do you handle a design question about a domain you know nothing about?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** There's no single "correct" architecture — even Netflix and Google redesign their systems constantly. Trade-off discussions show: (1) You understand that every decision has costs and benefits, (2) You can evaluate options against specific requirements, (3) You won't blindly follow trends ("we need microservices!"), (4) You can collaborate — in real life, you'd discuss trade-offs with your team. Saying "I'd use Redis for caching" is worth 1 point. Saying "I'd use Redis because we need sub-millisecond reads, our data fits in memory, and we can tolerate the cache invalidation complexity — alternatively, we could use a CDN for static content caching" is worth 5 points.

**2.** Twitter News Feed: CLARIFY: "Are we designing tweet creation + feed viewing or just the feed? How many users? Real-time or eventual consistency?" Assume: 500M users, 200M DAU, feed = home timeline. ESTIMATE: 200M DAU × 10 feed views/day = 2B reads/day = 23K reads/sec. Peak = 70K reads/sec. Each tweet = 280 chars + metadata ≈ 1KB. HIGH-LEVEL: Tweet Service → Fanout Service → Timeline Cache (Redis). Two approaches: push (fanout-on-write) vs pull (fanout-on-read). DEEP DIVE: (1) Fanout strategy: push for most users, pull for celebrities (hybrid — the Twitter approach), (2) Timeline cache: Redis sorted set per user, store last 800 tweet IDs, (3) Data model: tweets table, followers table, timeline cache. WRAP UP: ranking algorithm, ads insertion, media delivery via CDN.

**3.** WhatsApp storage estimation: Users: 2 billion, 1 billion DAU. Messages: avg 50 messages/user/day = 50B messages/day. Message size: 100 bytes avg text + 200 bytes metadata = 300 bytes. Text storage/day: 50B × 300 bytes = 15 TB/day. Media: 5% of messages have media (photos avg 200KB) = 2.5B × 200KB = 500 TB/day. Total: ~515 TB/day ≈ 188 PB/year. With redundancy (3x replication): 564 PB/year. Add encryption overhead (+10%): ~620 PB/year. This is why WhatsApp deletes media from servers after delivery and uses end-to-end encryption where message storage is on user devices.

**4.** L4 (junior-mid): Expected to cover the basics — clarify requirements, draw a reasonable architecture, discuss 1-2 trade-offs. It's okay to be guided by the interviewer. Depth in 1 area is sufficient. L5 (senior): Should drive the conversation independently. Cover scale, discuss multiple trade-offs, handle failure scenarios. Show awareness of operational concerns (monitoring, deployment). L6+ (staff/principal): Expected to make strategic decisions — why this architecture over alternatives, how it fits with existing systems, organizational impact, cost analysis, multi-year evolution plan. Should ask about business context, not just technical requirements. Should identify non-obvious problems (data privacy, compliance, team structure implications).

**5.** Handling unfamiliar domains: (1) Don't panic — the interviewer doesn't expect domain expertise. (2) Ask more clarifying questions than usual: "I'm not deeply familiar with [domain], so let me ask: what are the key user actions? What data does the system handle?" (3) Map to familiar patterns: most systems are some combination of CRUD, real-time messaging, data pipelines, or search. "This sounds like an event-driven system similar to..." (4) Be transparent: "I haven't designed a trading system before, but I'd approach it by first understanding the latency requirements and data consistency needs." (5) Focus on fundamentals: APIs, data models, caching, scaling — these apply everywhere. (6) The interviewer will guide you on domain-specific details — your job is to ask the right questions and apply general system design principles.

</details>

---

*Next: [02-auth-google-zanzibar.md](./02-auth-google-zanzibar.md)*
