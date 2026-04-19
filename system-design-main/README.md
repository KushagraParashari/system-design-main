# 🏗️ System Design — Production-Grade Engineering Program

> An intensive self-study program designed to build real-world distributed systems engineering competence.
> Structured as an internal training curriculum at a top-tier technology company

---    

> **Update:** The roadmap has been fully audited and expanded. All 111 content files now follow a comprehensive 9-section deep-dive format with practical code, real-world analogies, and interview quizzes.  

## Program Philosophy

This is **not** a collection of blog post summaries. This is a structured engineering program that builds production-grade system design capability through:

- **Depth over breadth** — understand *why*, not just *what*
- **Trade-off reasoning** — every decision has costs; learn to evaluate them
- **Production thinking** — design for failure, observability, and operations from day one
- **Hands-on practice** — every phase includes labs, scenarios, and implementation tasks

```
Prerequisites: Solid understanding of Networking and Operating Systems fundamentals.
Target audience: Backend engineers aiming for Senior/Staff+ roles at top tech companies.
Estimated duration: 16-24 weeks at 10-15 hours/week.
```

---

## Program Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     SYSTEM DESIGN TRAINING PROGRAM                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  FOUNDATION TIER (Phases 1-4)          ~4-6 weeks              │    │
│  │  "I understand how systems are built"                          │    │
│  │                                                                │    │
│  │  Networking → API Design → Data Storage → Architecture         │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                    │
│  ┌─────────────────────────────────▼───────────────────────────────┐    │
│  │  SCALING TIER (Phases 5-8)             ~4-6 weeks              │    │
│  │  "I can build systems that handle load"                        │    │
│  │                                                                │    │
│  │  Scaling → Caching → Async/Events → Distributed Fundamentals  │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                    │
│  ┌─────────────────────────────────▼───────────────────────────────┐    │
│  │  PRODUCTION TIER (Phases 9-11)         ~3-4 weeks              │    │
│  │  "I can ship and operate systems in production"                │    │
│  │                                                                │    │
│  │  Reliability → Observability → Security                        │    │
│  └─────────────────────────────────┬───────────────────────────────┘    │
│                                    │                                    │
│  ┌─────────────────────────────────▼───────────────────────────────┐    │
│  │  MASTERY TIER (Phases 12-14)           ~5-8 weeks              │    │
│  │  "I can design any complex system"                             │    │
│  │                                                                │    │
│  │  Cloud & Deployment → Real-time & Streaming → Case Studies     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  OPTIONAL SPECIALIZATIONS                                      │    │
│  │  AI/ML Systems · Data Pipelines · Mobile & Edge Computing      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Progression Milestones

| Milestone | After Phase | What You Can Do | Interview Level |
|-----------|-------------|-----------------|-----------------|
| **Foundation** | Phase 4 | Design REST APIs, choose databases, structure applications | Junior/Mid |
| **Intermediate** | Phase 7 | Handle scaling, caching, async processing for 100K+ users | Mid/Senior |
| **Advanced** | Phase 11 | Build, secure, and operate production distributed systems | Senior/Staff |
| **Expert** | Phase 14 | Design any large-scale system end-to-end | Staff+/Principal |

---

## 📂 Folder Structure

```
system-design/
├── README.md                                ← You are here (master roadmap)
│
│   ════════════════════════════════════════
│   FOUNDATION TIER
│   ════════════════════════════════════════
│
├── 01-networking-for-systems/               ← Phase 1: Networking & Protocols
│   ├── 01-systems-networking-primer.md
│   ├── 02-dns-and-service-discovery.md
│   ├── 03-http-connection-lifecycle.md
│   ├── 04-network-failure-modes.md
│   └── 05-service-communication-patterns.md
│
├── 02-api-design/                           ← Phase 2: API Design & Communication
│   ├── 01-rest-api-design.md
│   ├── 02-api-versioning-evolution.md
│   ├── 03-grpc-and-protobuf.md
│   ├── 04-graphql-patterns.md
│   ├── 05-idempotency-and-reliability.md
│   ├── 06-rate-limiting-and-throttling.md
│   └── 07-api-gateway-patterns.md
│
├── 03-data-storage/                         ← Phase 3: Data Storage Fundamentals
│   ├── 01-storage-engine-internals.md
│   ├── 02-relational-database-design.md
│   ├── 03-indexing-deep-dive.md
│   ├── 04-query-optimization.md
│   ├── 05-transactions-and-isolation.md
│   ├── 06-nosql-data-modeling.md
│   └── 07-choosing-the-right-database.md
│
├── 04-application-architecture/             ← Phase 4: Architecture Patterns
│   ├── 01-monolith-architecture.md
│   ├── 02-microservices-architecture.md
│   ├── 03-application-vs-data-layer.md
│   ├── 04-event-sourcing.md
│   └── 05-twelve-factor-app.md
│
│   ════════════════════════════════════════
│   SCALING TIER
│   ════════════════════════════════════════
│
├── 05-scaling-and-performance/              ← Phase 5: Scaling & Performance
│   ├── 01-load-balancing.md
│   ├── 02-database-replication.md
│   ├── 03-database-partitioning.md
│   ├── 04-horizontal-vs-vertical-scaling.md
│   ├── 05-performance-bottlenecks.md
│   ├── 06-capacity-planning.md
│   └── 07-cdn-and-edge-computing.md
│
├── 06-caching-and-cdn/                      ← Phase 6: Caching & Content Delivery
│   ├── 01-caching-strategies.md
│   ├── 02-redis-deep-dive.md
│   ├── 03-multi-level-caching.md
│   ├── 04-cache-consistency-patterns.md
│   ├── 05-distributed-cache-architecture.md
│   └── 06-cache-at-every-layer.md
│
├── 07-async-and-events/                     ← Phase 7: Async Processing & Events
│   ├── 01-message-queues.md
│   ├── 02-apache-kafka.md
│   ├── 03-sync-vs-async-patterns.md
│   ├── 04-pub-sub-patterns.md
│   ├── 05-event-driven-architecture.md
│   ├── 06-fan-out-architecture.md
│   └── 07-cqrs-pattern.md
│
├── 08-distributed-systems/                  ← Phase 8: Distributed Fundamentals
│   ├── 01-cap-theorem.md
│   ├── 02-consistent-hashing.md
│   ├── 03-distributed-systems-challenges.md
│   ├── 04-distributed-transactions.md
│   ├── 05-consensus-protocols.md
│   ├── 06-logical-clocks.md
│   └── 07-conflict-resolution.md
│
│   ════════════════════════════════════════
│   PRODUCTION TIER
│   ════════════════════════════════════════
│
├── 09-reliability/                          ← Phase 9: Reliability & Fault Tolerance
│   ├── 01-single-point-of-failure.md
│   ├── 02-slos-slis-error-budgets.md
│   ├── 03-circuit-breakers-and-resilience.md
│   ├── 04-redundancy-and-failover.md
│   ├── 05-chaos-engineering.md
│   └── 06-disaster-recovery.md
│
├── 10-observability/                        ← Phase 10: Observability & Incidents
│   ├── 01-three-pillars-of-observability.md
│   ├── 02-structured-logging.md
│   ├── 03-metrics-and-dashboards.md
│   ├── 04-distributed-tracing.md
│   ├── 05-alerting-and-on-call.md
│   └── 06-incident-management.md
│
├── 11-security/                             ← Phase 11: Security Engineering
│   ├── 01-ddos-protection.md
│   ├── 02-auth-and-authorization.md
│   ├── 03-authentication-patterns.md
│   ├── 04-api-security.md
│   ├── 05-encryption-and-secrets.md
│   └── 06-zero-trust-architecture.md
│
│   ════════════════════════════════════════
│   MASTERY TIER
│   ════════════════════════════════════════
│
├── 12-cloud-and-deployment/                 ← Phase 12: Cloud & Deployment
│   ├── 01-cloud-infrastructure.md
│   ├── 02-cpu-memory-fundamentals.md
│   ├── 03-vpc-networking.md
│   ├── 04-auto-scaling.md
│   ├── 05-core-aws-services.md
│   ├── 06-compute-services.md
│   ├── 07-cloud-database-services.md
│   ├── 08-api-gateway-and-lb.md
│   ├── 09-storage-and-cdn.md
│   └── 10-cloud-monitoring.md
│
├── 13-realtime-and-streaming/               ← Phase 13: Real-time & Streaming
│   ├── 01-tcp-vs-udp-realtime.md
│   ├── 02-webrtc-fundamentals.md
│   ├── 03-webrtc-architectures.md
│   ├── 04-sfu-design.md
│   ├── 05-live-streaming.md
│   ├── 06-realtime-databases.md
│   └── 07-notification-systems.md
│
├── 14-case-studies/                         ← Phase 14: System Design Case Studies
│   ├── 01-interview-framework.md
│   ├── 02-rate-limiter.md
│   ├── 03-key-value-store.md
│   ├── 04-url-shortener.md
│   ├── 05-video-streaming.md
│   ├── 06-hotel-reservation.md
│   ├── 07-chat-system.md
│   ├── 08-news-feed.md
│   ├── 09-ride-sharing.md
│   ├── 10-e-commerce-platform.md
│   ├── 11-search-engine.md
│   ├── 12-notification-service.md
│   └── 13-distributed-file-storage.md
│
│   ════════════════════════════════════════
│   OPTIONAL SPECIALIZATIONS
│   ════════════════════════════════════════
│
├── appendix-a-ai-systems/                   ← AI/ML System Architecture
│   ├── 01-rag-pipelines.md
│   ├── 02-vector-databases.md
│   ├── 03-context-management.md
│   ├── 04-workflow-engines.md
│   └── 05-realtime-ai-systems.md
│
├── appendix-b-data-pipelines/               ← Data Pipeline & Analytics
│   ├── 01-etl-and-data-pipelines.md
│   ├── 02-data-warehouse-and-lake.md
│   ├── 03-change-data-capture.md
│   └── 04-stream-processing.md
│
└── appendix-c-edge-computing/               ← Mobile & Edge
    ├── 01-edge-computing-fundamentals.md
    ├── 02-iot-system-architecture.md
    └── 03-offline-first-architecture.md
```

---

## Phase Details

---

### FOUNDATION TIER

---

### Phase 1 — Networking & Protocols for System Design

```
Duration: 3-4 days   |   Prerequisites: Networking fundamentals
Outcome: "I know how data moves between services and what can go wrong"
```

**Why This Phase Exists**: You can't design systems without understanding what happens on the wire. This phase bridges your networking knowledge with system design concerns — latency budgets, failure modes, and communication patterns that matter in production.

| File | What You'll Learn |
|------|-------------------|
| `01-systems-networking-primer.md` | Latency numbers every engineer should know, bandwidth vs throughput, the physical internet |
| `02-dns-and-service-discovery.md` | DNS resolution chain, TTL strategies, service discovery (Consul, etcd, DNS-based) |
| `03-http-connection-lifecycle.md` | HTTP/1.1 vs HTTP/2 vs HTTP/3, connection pooling, keep-alive, head-of-line blocking |
| `04-network-failure-modes.md` | Timeouts, retries with exponential backoff + jitter, circuit breakers, network partitions |
| `05-service-communication-patterns.md` | Sync (REST, gRPC) vs async (queues, events), service mesh, sidecar pattern |

#### Hands-On Work

| Type | Task |
|------|------|
| 🔬 Lab | Measure latency breakdown of an HTTPS request using `curl -w` (DNS, TCP, TLS, TTFB, transfer) |
| 🛠️ Build | Implement exponential backoff with jitter — test with a deliberately flaky server |
| 🧠 Exercise | Given: Service A → B → C, each with 50ms p99 latency. Calculate end-to-end p99. Why is it NOT 150ms? |
| 🔥 Scenario | *"Your service sees 30% timeouts talking to a downstream API. It was fine yesterday. Diagnose."* |

---

### Phase 2 — API Design & Communication Patterns

```
Duration: 5-7 days   |   Prerequisites: Phase 1
Outcome: "I can design clean, reliable, production-grade APIs"
```

**Why This Phase Exists**: Every system is composed of APIs. Poor API design creates permanent technical debt. This is the #1 skill gap in most engineers' system design capability.

| File | What You'll Learn |
|------|-------------------|
| `01-rest-api-design.md` | Resource modeling, HTTP methods, status codes, pagination (cursor vs offset), filtering, HATEOAS |
| `02-api-versioning-evolution.md` | URI versioning, header versioning, breaking vs non-breaking changes, deprecation strategies |
| `03-grpc-and-protobuf.md` | When REST isn't enough, binary protocols, streaming RPCs, code generation, backward compatibility |
| `04-graphql-patterns.md` | When to use GraphQL, N+1 problem, DataLoader pattern, federation, query cost analysis |
| `05-idempotency-and-reliability.md` | Idempotency keys, exactly-once request semantics, request deduplication, retry safety |
| `06-rate-limiting-and-throttling.md` | Token bucket, sliding window, fixed window, distributed rate limiting with Redis |
| `07-api-gateway-patterns.md` | Authentication, routing, request transformation, aggregation, BFF pattern |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Design and implement a RESTful bookstore API with cursor pagination, filtering, and versioning |
| 🛠️ Build | Implement an idempotent payment endpoint — prove it's safe to retry |
| 🧠 Exercise | Given a badly designed API spec (30 violations), identify all issues and redesign it |
| 🛠️ Build | Implement token bucket rate limiter — first in-memory, then distributed with Redis |
| 🔥 Scenario | *"Your API receives 10x traffic during a flash sale. Design the rate limiting and load shedding strategy."* |

---

### Phase 3 — Data Storage Fundamentals

```
Duration: 7-10 days   |   Prerequisites: Phase 1-2
Outcome: "I deeply understand how databases work and when to use what"
```

**Why This Phase Exists**: "Which database should I use?" is the most common system design question — and most engineers answer it based on hype, not understanding. This phase teaches you how storage engines actually work, so you can reason about database choices from first principles.

| File | What You'll Learn |
|------|-------------------|
| `01-storage-engine-internals.md` | B-trees vs LSM trees, write-ahead log (WAL), page cache, compaction, how PostgreSQL and RocksDB store data |
| `02-relational-database-design.md` | Normalization (1NF-3NF), strategic denormalization, schema design patterns, migration strategies |
| `03-indexing-deep-dive.md` | B-tree indexes, hash indexes, GIN/GiST, composite indexes, covering indexes, index-only scans, partial indexes |
| `04-query-optimization.md` | EXPLAIN ANALYZE, query plans, N+1 problem, connection pooling (PgBouncer), prepared statements |
| `05-transactions-and-isolation.md` | ACID guarantees, isolation levels (read committed → serializable), MVCC, deadlocks, write skew anomalies |
| `06-nosql-data-modeling.md` | Document (MongoDB), wide-column (Cassandra), key-value (Redis/DynamoDB), graph (Neo4j) — modeling patterns |
| `07-choosing-the-right-database.md` | Decision framework based on data model, access patterns, consistency needs, and scale |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Design an e-commerce schema (users, products, orders, reviews), then strategically denormalize for read perf |
| 🔬 Lab | Use `EXPLAIN ANALYZE` in PostgreSQL — take a slow query from 500ms to 5ms with proper indexing |
| 🔬 Lab | Write the same data (social network: users, posts, follows, likes) in PostgreSQL, MongoDB, and Cassandra — compare |
| 🧠 Exercise | Given 3 isolation levels and a concurrent transaction scenario, predict the outcome for each |
| 🔥 Scenario | *"Database CPU is at 90%. You have `pg_stat_statements` output. Find and fix the top 3 problematic queries."* |

---

### Phase 4 — Application Architecture Patterns

```
Duration: 3-5 days   |   Prerequisites: Phase 1-3
Outcome: "I can structure applications for maintainability and evolution"
```

**Why This Phase Exists**: Before you scale, you need the right architecture. This phase teaches you when a monolith is the right answer (often), when to extract services (carefully), and how to design applications that are operationally sound.

| File | What You'll Learn |
|------|-------------------|
| `01-monolith-architecture.md` | When monoliths win, modular monolith pattern, the "majestic monolith" |
| `02-microservices-architecture.md` | When to split, boundaries, service granularity, organizational alignment |
| `03-application-vs-data-layer.md` | Separation of concerns, repository pattern, data access layer design |
| `04-event-sourcing.md` | Event streaming, state reconstruction, read/write segregation |
| `05-twelve-factor-app.md` | Config, logging, backing services, port binding, disposability |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Take a monolith TODO app with users + todos + notifications — extract notifications into a separate service |
| 🧠 Exercise | Given a monolith with 5 controllers (users, orders, payments, inventory, notifications), decide which to extract first and why |
| 🧠 Exercise | Audit a given application against the 12-factor checklist — identify all violations |
| 🔥 Scenario | *"Two teams are stepping on each other's code in the same repo. Propose service boundaries using DDD."* |

---

### ✅ FOUNDATION MILESTONE

At this point you can:
- Design clean APIs for any feature
- Choose the right database with justified reasoning
- Structure applications for maintainability
- Understand network-level concerns in system design

**Self-Assessment**: Design a REST API + database schema for a task management app (like Notion). You should be able to produce a complete spec in 30 minutes.

---

### SCALING TIER

---

### Phase 5 — Scaling & Performance Engineering

```
Duration: 5-7 days   |   Prerequisites: Foundation Tier
Outcome: "I can take a system from 1K to 1M users"
```

**Why This Phase Exists**: Every system that succeeds will need to scale. This phase teaches the concrete techniques — not just "add more servers" but how replication, partitioning, load balancing, and capacity planning actually work.

| File | What You'll Learn |
|------|-------------------|
| `01-load-balancing.md` | L4 vs L7, algorithms (round robin, least connections), health checks |
| `02-database-replication.md` | Leader-follower, multi-leader, replication lag, conflict resolution |
| `03-database-partitioning.md` | Horizontal sharding strategies, consistent hashing, rebalancing |
| `04-horizontal-vs-vertical-scaling.md` | When to scale up vs out, cost analysis, scaling ceiling |
| `05-performance-bottlenecks.md` | Identifying and optimizing CPU, memory, IO bound workloads |
| `06-capacity-planning.md` | Target tracking, throughput estimation, Little's Law, load thresholds |
| `07-cdn-and-edge-computing.md` | Edge delivery, static vs dynamic caching, geographical proximity |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Implement consistent hashing with virtual nodes in code, visualize key distribution |
| 🔬 Lab | Set up PostgreSQL leader-follower replication, measure replication lag under load |
| 🔬 Lab | Load test an API with `k6` or `wrk`, identify the bottleneck (CPU? DB? Memory?), optimize, re-test |
| 🧠 Exercise | Given: 500K DAU, 10 requests/user/day, 2KB response. Calculate servers, bandwidth, storage needed |
| 🔥 Scenario | *"Your primary database just failed. Walk through the complete failover procedure step by step."* |

---

### Phase 6 — Caching & Content Delivery

```
Duration: 4-5 days   |   Prerequisites: Phase 5
Outcome: "I can use caching to achieve 10x performance with proper invalidation"
```

**Why This Phase Exists**: Caching is the single most impactful performance optimization. It's also the most common source of surprising bugs (stale data, cache stampedes, thundering herds). Master it properly.

| File | What You'll Learn |
|------|-------------------|
| `01-caching-strategies.md` | Cache-aside, write-through, write-behind, read-through patterns |
| `02-redis-deep-dive.md` | Memory model, persistence (RDB/AOF), eviction policies, cluster mode |
| `03-multi-level-caching.md` | L1 + L2 caches, balancing freshness vs performance across tiers |
| `04-cache-consistency-patterns.md` | Thundering herds, cache stampede prevention, invalidation events |
| `05-distributed-cache-architecture.md` | Consistent hashing for cache nodes, Redis vs Memcached decisions |
| `06-cache-at-every-layer.md` | Browser → CDN → API Gateway → Application → Distributed Cache |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Implement cache-aside with Redis — measure hit rate over time with realistic access patterns |
| 🔬 Lab | Simulate a cache stampede: 1000 concurrent requests for an expired key. Implement mutex lock + probabilistic early expiry to fix it |
| 🔬 Lab | Benchmark latency: no cache → local in-memory cache → Redis → CDN |
| 🧠 Exercise | Design the caching strategy for a news website (home page, articles, user profiles, trending topics) |
| 🔥 Scenario | *"Cache hit rate dropped from 95% to 40% after a deployment. What happened? How do you diagnose and fix?"* |

---

### Phase 7 — Asynchronous Processing & Event Systems

```
Duration: 5-7 days   |   Prerequisites: Phase 5-6
Outcome: "I can decouple services and process work asynchronously at scale"
```

**Why This Phase Exists**: Synchronous request-response doesn't scale past a point. Real production systems are event-driven — orders trigger payment, which triggers fulfillment, which triggers notification. Master async patterns to build resilient, decoupled systems.

| File | What You'll Learn |
|------|-------------------|
| `01-message-queues.md` | RabbitMQ, SQS, Redis Streams — ordering guarantees, visibility timeout |
| `02-apache-kafka.md` | Partitions, consumer groups, offsets, exactly-once semantics, retention |
| `03-sync-vs-async-patterns.md` | When to go async, decoupling benefits, consistency trade-offs |
| `04-pub-sub-patterns.md` | Pub/sub pattern, message brokers, push vs pull delivery |
| `05-event-driven-architecture.md` | Event sourcing, event-driven design principles |
| `06-fan-out-architecture.md` | Fan-out strategies (on-write vs on-read), SNS/EventBridge |
| `07-cqrs-pattern.md` | Command Query Responsibility Segregation, state decoupling |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Order processing pipeline: Order Service → Payment Service → Fulfillment → Notification (with RabbitMQ or Redis Streams) |
| 🛠️ Build | Implement the saga pattern for a distributed transaction: order + inventory + payment (with rollback) |
| 🔬 Lab | Set up a Kafka topic with 3 partitions and 2 consumer groups — observe partition rebalancing |
| 🧠 Exercise | You have an event-sourced system. Reconstruct the current state from an event log (on paper) |
| 🔥 Scenario | *"A consumer is stuck on a malformed message, blocking the entire queue. Design the DLQ + alerting flow."* |

---

### Phase 8 — Distributed Systems Fundamentals

```
Duration: 7-10 days   |   Prerequisites: Phases 5-7
Outcome: "I can reason about correctness, ordering, and consensus in distributed systems"
```

**Why This Phase Exists**: This is the intellectual core of system design at the Staff+ level. Without this, you're assembling components without understanding why they work (or don't). This phase separates engineers who can design systems from those who can only describe them.

| File | What You'll Learn |
|------|-------------------|
| `01-cap-theorem.md` | CAP theorem, PACELC, consistency spectrum, tunable consistency |
| `02-consistent-hashing.md` | Ring-based hashing, virtual nodes, bounded-load balancing |
| `03-distributed-systems-challenges.md` | Unreliable networks, unreliable clocks, partial failures |
| `04-distributed-transactions.md` | Two-phase commit, saga pattern, transactional outbox |
| `05-consensus-protocols.md` | Paxos, Raft, leader election, ZooKeeper/etcd in practice |
| `06-logical-clocks.md` | Lamport clocks, vector clocks, happens-before relation |
| `07-conflict-resolution.md` | CRDTs, last-write-wins, operational transforms |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Implement simplified Raft leader election (3 nodes, heartbeat, term-based voting) in Node.js |
| 🛠️ Build | Implement vector clocks for a simple distributed key-value store — detect concurrent writes |
| 🔬 Lab | Set up a 3-node etcd cluster, write data, kill the leader, observe automatic failover |
| 🧠 Exercise | Walk through a 2PC scenario where the coordinator crashes after Phase 1. What happens? What's the recovery? |
| 🧠 Exercise | Two users edit a shared counter simultaneously from different continents. Design the CRDT that ensures convergence |
| 🔥 Scenario | *"Your 5-node Cassandra cluster has 2 nodes partitioned from the other 3. What reads/writes succeed with QUORUM? With ONE?"* |

---

### ✅ INTERMEDIATE MILESTONE

At this point you can:
- Scale systems from prototype to production scale
- Use caching effectively with proper invalidation
- Design event-driven architectures with async processing
- Reason about consistency, consensus, and correctness

**Self-Assessment**: Design a simplified Twitter (post tweets, follow users, news feed) handling 10M DAU. Cover scaling, caching, fan-out strategy, and database choices. You should produce a solid design in 45 minutes.

---

### PRODUCTION TIER

---

### Phase 9 — Reliability & Fault Tolerance

```
Duration: 4-5 days   |   Prerequisites: Scaling Tier
Outcome: "I can build systems that stay up when things go wrong"
```

**Why This Phase Exists**: In production, everything fails — servers, networks, disks, entire data centers. The question is not *if* but *when*. This phase teaches you to design for failure, measure reliability, and recover gracefully.

| File | What You'll Learn |
|------|-------------------|
| `01-single-point-of-failure.md` | Identifying SPOFs, eliminating them, redundancy patterns, failover |
| `02-slos-slis-error-budgets.md` | Defining reliability targets, SLIs, SLOs, error budget policies |
| `03-circuit-breakers-and-resilience.md` | Circuit breakers, load shedding, graceful degradation |
| `04-redundancy-and-failover.md` | Active-passive, active-active, data center failover |
| `05-chaos-engineering.md` | Principles, steady state hypothesis, game days, tools |
| `06-disaster-recovery.md` | RPO/RTO, backup strategies, DR drills, recovery procedures |

#### Hands-On Work

| Type | Task |
|------|------|
| 🧠 Exercise | Define SLOs for a food delivery app — ordering (availability), payment (correctness), delivery tracking (latency) |
| 🛠️ Build | Implement circuit breaker pattern with 3 states (closed, open, half-open) and configurable thresholds |
| 🔬 Lab | Run your multi-service application, kill random processes, observe degradation behavior |
| 🧠 Exercise | Calculate: if your SLO is 99.9% availability, how many minutes of downtime is your monthly error budget? |
| 🔥 Scenario | *"Your primary AWS region (us-east-1) is completely down. Walk through the DR failover procedure."* |
| 🔥 Scenario | *"A cascading failure is propagating: Service A overwhelms B, B overwhelms C. How do you stop the cascade?"* |

---

### Phase 10 — Observability & Incident Management

```
Duration: 4-5 days   |   Prerequisites: Phase 9
Outcome: "I can see what my system is doing and respond when things break"
```

**Why This Phase Exists**: You cannot operate what you cannot observe. The difference between a 5-minute and a 5-hour outage is often the quality of your observability. This phase teaches you to build systems that tell you what's wrong.

| File | What You'll Learn |
|------|-------------------|
| `01-three-pillars-of-observability.md` | Logs, metrics, traces — what each provides, how they complement each other, when to use which |
| `02-structured-logging.md` | JSON logs, log levels, correlation IDs, request context propagation, log aggregation (ELK, Loki) |
| `03-metrics-and-dashboards.md` | RED method (rate/errors/duration), USE method (utilization/saturation/errors), Prometheus, Grafana |
| `04-distributed-tracing.md` | OpenTelemetry, trace context propagation, span analysis, sampling strategies, trace-to-logs correlation |
| `05-alerting-and-on-call.md` | Alert fatigue, symptom-based vs cause-based alerts, runbooks, escalation paths, on-call best practices |
| `06-incident-management.md` | Incident severity levels, response process, blameless postmortems, action items, learning from failure |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Instrument a 3-service application with structured logging + correlation IDs that trace across services |
| 🔬 Lab | Set up Prometheus + Grafana, create dashboards showing request rate, error rate, and p99 latency |
| 🧠 Exercise | Write a runbook for: "Database connection pool exhausted" — detection, diagnosis, mitigation, prevention |
| 🧠 Exercise | Conduct a blameless postmortem for a simulated outage scenario (write the full postmortem document) |
| 🔥 Scenario | *"p99 latency jumped from 200ms to 5s. Walk through how you'd use metrics, logs, and traces to find the root cause."* |

---

### Phase 11 — Security Engineering

```
Duration: 4-5 days   |   Prerequisites: Phase 9-10
Outcome: "I can design systems that protect user data and resist attacks"
```

**Why This Phase Exists**: Every system design must address security. It's not an afterthought — it's a design constraint. Interviewers at top companies expect security awareness in every design discussion.

| File | What You'll Learn |
|------|-------------------|
| `01-ddos-protection.md` | Network security, WAF, rate limit defense, attack vector mitigation |
| `02-auth-and-authorization.md` | RBAC, ABAC, Google Zanzibar (ReBAC), identity management |
| `03-authentication-patterns.md` | Session-based vs token-based, JWT, OAuth2 flows, OIDC, SSO, MFA |
| `04-api-security.md` | OWASP top 10, SQL injection, XSS, CSRF, security headers |
| `05-encryption-and-secrets.md` | Encryption in transit and at rest, KMS, secret rotation, Vault |
| `06-zero-trust-architecture.md` | Service identity, workload attestation, BeyondCorp model |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Implement JWT-based auth with access + refresh tokens, token rotation, and secure storage |
| 🧠 Exercise | Audit a given API for OWASP top 10 vulnerabilities — find at least 5 issues |
| 🔬 Lab | Set up mTLS between two services using self-signed certificates |
| 🧠 Exercise | Design the authorization model for a multi-tenant SaaS: admin, manager, member, guest roles with resource-level permissions |
| 🔥 Scenario | *"A developer committed a database password to a public Git repository. Write the incident response plan."* |
| 🔥 Scenario | *"Design the auth system for a healthcare app where HIPAA compliance requires audit logging of all data access."* |

---

### ✅ ADVANCED MILESTONE

At this point you can:
- Design systems that handle failures gracefully
- Build comprehensive observability into any system
- Address security concerns in every design
- Operate production systems with confidence

**Self-Assessment**: Design a payment processing system for an e-commerce platform. Cover reliability (SLOs, failover), security (encryption, PCI compliance considerations), observability (what to monitor, what to alert on), and fault tolerance (what happens when Stripe is down?). You should produce a thorough design in 60 minutes.

---

### MASTERY TIER

---

### Phase 12 — Cloud Infrastructure & Deployment

```
Duration: 5-7 days   |   Prerequisites: Production Tier
Outcome: "I can deploy and manage systems on cloud infrastructure"
```

**Why This Phase Exists**: Designing a system on a whiteboard is different from operating it in production. This phase bridges the gap — containers, orchestration, infrastructure as code, and deployment strategies that prevent outages.

| File | What You'll Learn |
|------|-------------------|
| `01-cloud-infrastructure.md` | IaaS/PaaS/SaaS, Multi-cloud strategy, cloud agnostic vs native |
| `02-cpu-memory-fundamentals.md` | Compute resources, memory allocation, CPU architectures |
| `03-vpc-networking.md` | Virtual Private Cloud, Subnets, Internet Gateways, NAT |
| `04-auto-scaling.md` | Scale-out/Scale-in strategies, predictive scaling, target tracking |
| `05-core-aws-services.md` | IAM, resource management, core cloud service building blocks |
| `06-compute-services.md` | EC2, ECS, Lambda, container orchestration, serverless computation |
| `07-cloud-database-services.md` | RDS, DynamoDB, Aurora, relational vs NoSQL cloud offerings |
| `08-api-gateway-and-lb.md` | Application Load Balancers, Network LBs, API Gateway management |
| `09-storage-and-cdn.md` | S3, EBS, EFS, CloudFront, edge caching |
| `10-cloud-monitoring.md` | CloudWatch, metric tracking, alerts and logs aggregation |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Containerize a Node.js app with multi-stage Docker build, deploy to minikube/kind |
| 🛠️ Build | Write Terraform config for: VPC + subnets + security groups + EC2 + RDS |
| 🔬 Lab | Implement canary deployment: deploy v2 to 10% of traffic, monitor error rates, promote or rollback |
| 🧠 Exercise | Design the CI/CD pipeline for a microservices application with 5 services and shared libraries |
| 🔥 Scenario | *"A canary deployment is showing 5% error rate in the new version. Design the automatic rollback mechanism."* |

---

### Phase 13 — Real-time & Streaming Systems

```
Duration: 5-7 days   |   Prerequisites: Phase 12
Outcome: "I can build systems that process and deliver data in real-time"
```

**Why This Phase Exists**: Modern applications demand real-time capabilities — chat, notifications, live updates, streaming analytics. This phase covers the full spectrum from WebSockets to stream processing.

| File | What You'll Learn |
|------|-------------------|
| `01-tcp-vs-udp-realtime.md` | Protocol differences for real-time, low latency capabilities |
| `02-webrtc-fundamentals.md` | P2P communication, STUN/TURN/ICE routing essentials |
| `03-webrtc-architectures.md` | Mesh, SFU vs MCU topological setups, peer connectivity |
| `04-sfu-design.md` | Selective Forwarding Unit implementation patterns, Mediasoup |
| `05-live-streaming.md` | HLS/DASH, transcoding pipelines, live and VOD scaling |
| `06-realtime-databases.md` | Firebase/Supabase real-time sync, long-polling, WS state |
| `07-notification-systems.md` | Push notifications, email, SMS, WebSocket multi-channel delivery |

#### Hands-On Work

| Type | Task |
|------|------|
| 🛠️ Build | Real-time chat with WebSockets: multiple rooms, typing indicators, presence (online/offline), message history |
| 🛠️ Build | CDC pipeline: PostgreSQL → Debezium → Kafka → Elasticsearch (real-time search index sync) |
| 🔬 Lab | Implement stream processing with windowed aggregation on a simulated click-stream |
| 🧠 Exercise | Compare architectures: "1 million concurrent WebSocket connections" — how many servers? What's the memory footprint? |
| 🔥 Scenario | *"Design the notification system for a food delivery app — order confirmed, driver assigned, driver nearby, delivered."* |

---

### Phase 14 — System Design Case Studies & Interview Mastery

```
Duration: 10-14 days   |   Prerequisites: All previous phases
Outcome: "I can design any large-scale system and communicate it clearly"
```

**Why This Phase Exists**: This is where everything comes together. You'll work through 13 complete system designs, applying every concept from the program. Each case study is structured as an interview-format exercise with deep dives on the hardest parts.

| File | What You'll Learn |
|------|-------------------|
| `01-interview-framework.md` | 5-step framework, estimation limits, trade-off templates |
| `02-rate-limiter.md` | Distributed rate limiting, sliding window, token bucket |
| `03-key-value-store.md` | Partitioning, replication, consistency, conflict resolution |
| `04-url-shortener.md` | Base62 encoding, MD5 truncation, scaling fast lookups |
| `05-video-streaming.md` | YouTube/Netflix: transcoding, ABR, global delivery CDN |
| `06-hotel-reservation.md` | Booking.com: reservation, double-booking prevention, DB isolation |
| `07-chat-system.md` | WhatsApp/Slack: WebSocket, fan-out, presence, receipt tracking |
| `08-news-feed.md` | Fan-out strategies, timeline ranking, celebrity hybrid push/pull |
| `09-ride-sharing.md` | Uber/Lyft: geospatial indexing, dispatch matching, web-sockets |
| `10-e-commerce-platform.md` | Amazon: cart, inventory locking, checkout saga, flash sales |
| `11-search-engine.md` | Web search: inverted index, TF-IDF, crawling, aggregations |
| `12-notification-service.md` | Multi-channel delivery, idempotency, rate limits, tracking |
| `13-distributed-file-storage.md` | GFS/S3: chunking, master node metadata, erasure coding |

#### Each Case Study Format

```
┌─────────────────────────────────────────────────────────────┐
│  1. Requirements Gathering (functional + non-functional)     │
│  2. Back-of-Envelope Estimation (QPS, storage, bandwidth)    │
│  3. High-Level Architecture (diagram + data flow)            │
│  4. API Design (key endpoints)                               │
│  5. Data Model (schema + database choice with justification) │
│  6. Deep Dive A (hardest component — e.g., fan-out)          │
│  7. Deep Dive B (scaling challenge — e.g., hot partitions)   │
│  8. Deep Dive C (reliability — e.g., failover strategy)      │
│  9. Failure Scenarios (what breaks? how to recover?)         │
│  10. Trade-off Summary (key decisions and alternatives)      │
└─────────────────────────────────────────────────────────────┘
```

#### How to Practice

| Day | Activity |
|-----|----------|
| 1-2 | Study `01-interview-framework.md`, do estimation exercises |
| 3-4 | Work through `02-url-shortener.md` and `03-rate-limiter.md` (foundational) |
| 5-6 | Work through `04-chat-system.md` and `05-news-feed.md` (intermediate) |
| 7-8 | Work through `08-video-streaming-platform.md` and `09-ride-sharing.md` (advanced) |
| 9-10 | Work through `10-e-commerce-platform.md` and `13-distributed-file-storage.md` (expert) |
| 11-14 | Mock interviews: set a timer for 45 minutes, pick a random case study, design from scratch |

---

### ✅ EXPERT MILESTONE

At this point you can:
- Design any large-scale distributed system end-to-end
- Communicate architecture decisions clearly with trade-off analysis
- Handle failure scenarios, security, observability in every design
- Confidently approach Staff+ level system design interviews

---

## Optional Specializations

These are **not required** for the core program but valuable for specific career paths.

### Appendix A — AI/ML System Architecture

For engineers building AI-powered products. Covers RAG pipelines, vector databases (Pinecone, Weaviate, pgvector), context window management, LLM workflow orchestration (LangChain, LlamaIndex), and real-time AI inference systems.

### Appendix B — Data Pipeline & Analytics Architecture

For engineers building data infrastructure. Covers batch vs stream processing, data lake architecture (medallion architecture), ETL/ELT patterns, data warehouse design, and analytics infrastructure (ClickHouse, BigQuery, Redshift).

### Appendix C — Mobile & Edge Computing

For engineers building mobile-first or IoT systems. Covers edge computing patterns, offline-first architecture (CRDTs, conflict resolution), client-server sync protocols, and bandwidth-constrained design.

---

## 🔗 Cross-References to Networking & OS

Many system design concepts build directly on your networking and OS knowledge:

| System Design Topic | Networking Reference | OS Reference |
|---------------------|---------------------|--------------|
| DNS & Service Discovery | `networking/04-protocols/05-dns.md` | — |
| HTTP Lifecycle | `networking/04-protocols/04-http-https.md` | — |
| Load Balancing | `networking/08-load-balancing-cdn/01-load-balancer.md` | — |
| CDN Architecture | `networking/08-load-balancing-cdn/04-cdn.md` | — |
| Caching | — | `os/06-memory-management/` |
| Async Processing | `networking/04-protocols/09-websockets.md` | `os/03-threads/04-concurrency-patterns.md` |
| Message Queues | `networking/09-advanced/03-message-queues.md` | `os/05-synchronization/` |
| Microservices | `networking/10-system-design/02-microservices-communication.md` | `os/08-inter-process-comm/` |
| TLS & Security | `networking/07-security/02-tls-ssl.md` | — |
| DDoS Protection | `networking/07-security/04-ddos-protection.md` | — |
| Real-time (WebRTC) | `networking/04-protocols/09-websockets.md` | `os/03-threads/` |
| Containers | — | `os/01-fundamentals/04-os-architecture.md` |
| Connection Pooling | `networking/04-protocols/01-tcp-protocol.md` | `os/04-scheduling/` |

---

## 📖 How to Use This Program

### Study Principles

```
┌─────────────────────────────────────────────────────────────────┐
│  1. SEQUENTIAL — Go Phase 1 → Phase 14. Don't skip.            │
│                                                                 │
│  2. DEPTH OVER SPEED — Spend extra days if needed.              │
│     Understanding > completion.                                 │
│                                                                 │
│  3. BUILD — Do every hands-on lab. Reading alone won't          │
│     build engineering muscle.                                   │
│                                                                 │
│  4. EXPLAIN — After each phase, explain the core concepts       │
│     to someone (or write a summary). If you can't explain it,   │
│     you don't understand it.                                    │
│                                                                 │
│  5. CONNECT — Don't study topics in isolation. Always ask:      │
│     "How does this interact with what I learned before?"        │
│                                                                 │
│  6. FAIL EARLY — The scenarios are designed to expose gaps.     │
│     Struggling is the point. Don't look at answers immediately. │
└─────────────────────────────────────────────────────────────────┘
```

### Each File Format

Every content file follows a consistent 9-section structure:

```
1. Simple Explanation     — What is this concept? (accessible entry)
2. Real-World Analogy     — Connect to something you already understand
3. Technical Deep Dive    — How it actually works (the engineering details)
4. Real Systems           — Where this is used by real companies
5. Practical Code         — Working implementation (Node.js/JavaScript primary)
6. Common Mistakes        — What engineers get wrong (and why)
7. Quick Summary          — Cheat sheet for review
8. Quiz Questions         — Interview-level understanding check
9. Answer Key             — Detailed explanations (hidden by default)
```

### Recommended Schedule

| Week | Phases | Focus |
|------|--------|-------|
| 1-2 | Phase 1-2 | Networking for systems + API design |
| 3-4 | Phase 3-4 | Data storage + architecture patterns |
| 5-6 | Phase 5-6 | Scaling + caching |
| 7-8 | Phase 7-8 | Async processing + distributed systems fundamentals |
| 9-10 | Phase 9-10 | Reliability + observability |
| 11-12 | Phase 11-12 | Security + cloud deployment |
| 13-14 | Phase 13 | Real-time & streaming |
| 15-18 | Phase 14 | Case studies (2 per week) + mock interviews |
| 19-24 | Specializations | Pick 1-2 appendices based on career goals |

### When You're Stuck

1. **Re-read the prerequisites** — the concept likely builds on something from an earlier phase
2. **Draw it out** — system design is visual; use diagrams liberally
3. **Simplify** — start with 1 user, 1 server, 1 database. Then scale
4. **Look at real systems** — many companies publish engineering blog posts about their architecture
5. **Ask "what can go wrong?"** — failure analysis often reveals the real design challenges

---

## Key Numbers Every Engineer Should Know

```
┌─────────────────────────────────────────────────────────────┐
│              LATENCY NUMBERS (2024)                          │
├─────────────────────────────────────────────────────────────┤
│  L1 cache reference ...................... 1 ns              │
│  L2 cache reference ...................... 4 ns              │
│  Main memory reference .................. 100 ns             │
│  SSD random read ........................ 16 μs              │
│  Read 1 MB sequentially from SSD ........ 49 μs              │
│  HDD random read ........................ 2-10 ms            │
│  Read 1 MB sequentially from HDD ........ 825 μs             │
│  Round trip within same datacenter ...... 0.5 ms             │
│  Round trip CA → Netherlands ............ 150 ms             │
│  Packet round trip within same AZ ....... 0.1 ms             │
├─────────────────────────────────────────────────────────────┤
│              THROUGHPUT NUMBERS                              │
├─────────────────────────────────────────────────────────────┤
│  PostgreSQL: 10K-50K QPS (simple queries)                   │
│  Redis: 100K-300K ops/sec                                   │
│  Kafka: 1M msgs/sec per broker                              │
│  Nginx: 10K-100K concurrent connections                     │
│  Single web server: 1K-10K req/sec                          │
├─────────────────────────────────────────────────────────────┤
│              STORAGE ESTIMATES                               │
├─────────────────────────────────────────────────────────────┤
│  1 char = 1 byte (ASCII)                                    │
│  1 tweet = ~300 bytes                                       │
│  1 image (compressed) = ~200 KB                             │
│  1 minute video (720p) = ~50 MB                             │
│  1 day = 86,400 sec ≈ 10^5 sec                             │
│  1 month ≈ 2.5 × 10^6 sec                                  │
│  1 year ≈ 3 × 10^7 sec                                     │
│  QPS = DAU × actions/day / 86,400                           │
│  Peak QPS = QPS × 3                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## What Changed From the Original Roadmap

| Original (9 Phases) | New (14 Phases) | Change |
|---------------------|-----------------|--------|
| 01-fundamentals | Phase 1: Networking for Systems | Refocused — removed beginner content, added failure modes |
| — | **Phase 2: API Design** | **NEW** — REST, gRPC, GraphQL, idempotency, rate limiting |
| 05-database-architecture | Phase 3: Data Storage | **Expanded** — added indexing, query optimization, transactions, storage engines |
| (parts of 02, 03) | Phase 4: Architecture Patterns | **Reorganized** — monolith vs microservices moved here |
| 02-scaling | Phase 5: Scaling & Performance | **Expanded** — added capacity planning, profiling, Little's law |
| (part of 02-scaling) | Phase 6: Caching & CDN | **Promoted** — caching deserves its own phase |
| 03-async-patterns | Phase 7: Async & Events | **Enhanced** — added Kafka, DLQ, saga pattern, workflow engines |
| — | **Phase 8: Distributed Systems** | **NEW** — consensus, clocks, transactions, CRDTs |
| — | **Phase 9: Reliability** | **NEW** — SLOs, chaos engineering, circuit breakers, DR |
| — | **Phase 10: Observability** | **NEW** — logging, metrics, tracing, incident management |
| — | **Phase 11: Security** | **NEW** — AuthN/AuthZ, encryption, OWASP, zero trust |
| 06-cloud-native-aws | Phase 12: Cloud & Deployment | **Expanded** — cloud-agnostic patterns, containers, CI/CD, IaC |
| 07-realtime-systems | Phase 13: Real-time & Streaming | **Expanded** — added CDC, stream processing, notifications |
| 09-interview-prep | Phase 14: Case Studies | **Expanded** — 7 → 13 case studies, structured format |
| 08-ai-systems | Appendix A | **Moved** to optional specialization |
| 04-production-infra | Distributed across Phases 5, 6, 9, 12 | **Reorganized** — content placed in logical homes |

---

*Start here: [01-networking-for-systems/01-systems-networking-primer.md](./01-networking-for-systems/01-systems-networking-primer.md)*

---

> *"The goal is not to learn system design. The goal is to become the kind of engineer who can design systems."*
