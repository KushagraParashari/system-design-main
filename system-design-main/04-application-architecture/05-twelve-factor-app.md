# 🏭 The Twelve-Factor App

---

## 1. Simple Explanation

The Twelve-Factor App is a methodology for building modern, cloud-native applications. Originally written by Heroku's team, it defines **12 best practices** that make applications portable, scalable, and easy to deploy across cloud environments.

```
The twelve factors answer:
"How should I build an app that runs well in any cloud environment,
 scales horizontally, and deploys cleanly?"
```

---

## 3. Technical Deep Dive

### The 12 Factors

```
┌──────────────────────────────────────────────────────────────┐
│  I.   CODEBASE         One codebase tracked in version control│
│                        Multiple deploys (staging, prod)       │
│                                                              │
│  II.  DEPENDENCIES     Explicitly declare and isolate deps   │
│                        package.json, requirements.txt        │
│                        Never rely on system-wide packages    │
│                                                              │
│  III. CONFIG           Store config in environment variables │
│                        NOT in code. DB_URL, API_KEY in env.  │
│                        Config varies between deploys,        │
│                        code does not.                        │
│                                                              │
│  IV.  BACKING SERVICES Treat databases, queues, caches as   │
│                        attached resources. Swap Postgres for │
│                        MySQL by changing config, not code.   │
│                                                              │
│  V.   BUILD/RELEASE/RUN Strictly separate build, release,    │
│                        and run stages. Build: compile.       │
│                        Release: build + config. Run: launch. │
│                                                              │
│  VI.  PROCESSES        App runs as stateless processes.      │
│                        No sticky sessions. State in DB/cache.│
│                        Any process can handle any request.   │
│                                                              │
│  VII. PORT BINDING     App is self-contained. Exports HTTP   │
│                        via port binding (not deployed into   │
│                        Tomcat/Apache).                       │
│                                                              │
│  VIII.CONCURRENCY      Scale out via process model. Run more │
│                        instances, not bigger instances.      │
│                                                              │
│  IX.  DISPOSABILITY    Fast startup, graceful shutdown.      │
│                        Process can be stopped/started at will.│
│                        Handle SIGTERM gracefully.            │
│                                                              │
│  X.   DEV/PROD PARITY  Keep dev, staging, prod as similar   │
│                        as possible. Same DB, same services.  │
│                                                              │
│  XI.  LOGS             Treat logs as event streams. Don't   │
│                        write to files. Stdout → log collector.│
│                                                              │
│  XII. ADMIN PROCESSES  Run admin tasks as one-off processes. │
│                        Migrations, scripts run in same env.  │
└──────────────────────────────────────────────────────────────┘
```

### Most Critical Factors for System Design

```
FACTOR III — CONFIG (Environment Variables):
  ❌ const DB_URL = 'postgres://localhost:5432/mydb';  // Hardcoded!
  ✅ const DB_URL = process.env.DATABASE_URL;          // From environment

FACTOR VI — STATELESS PROCESSES:
  ❌ Storing session in memory (request.session = { user })
  ✅ Storing session in Redis (shared across all instances)
  
  Why? If you scale to 10 instances, user might hit any one.
  In-memory state means they lose their session on different instance.

FACTOR VIII — CONCURRENCY (horizontal scaling):
  ❌ One big server with 128GB RAM
  ✅ Ten small servers with 8GB RAM each behind a load balancer
  
  Horizontal scaling is cheaper, more reliable (no SPOF),
  and enables auto-scaling based on load.

FACTOR IX — DISPOSABILITY:
  // Handle graceful shutdown
  process.on('SIGTERM', async () => {
    console.log('Shutting down gracefully...');
    server.close();              // Stop accepting new requests
    await pool.end();            // Close DB connections
    await redis.quit();          // Close Redis
    process.exit(0);
  });
```

---

## 4. Where Used in Real Systems?

| Factor | Industry Standard |
|---|---|
| Environment config | Every cloud platform: Heroku, AWS, GCP, Vercel |
| Stateless processes | Kubernetes pods, Lambda functions, container orchestration |
| Port binding | Docker containers, Express/Fastify servers |
| Logs as streams | Datadog, Splunk, CloudWatch, ELK stack |

---

## 5. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  12-Factor = build cloud-native applications     │
│  Key factors for system design:                  │
│  ├── III:  Config in env vars, not code          │
│  ├── VI:   Stateless — state in DB/cache         │
│  ├── VIII: Scale horizontally (more instances)   │
│  ├── IX:   Fast start, graceful shutdown         │
│  └── XI:   Logs to stdout, not files             │
└──────────────────────────────────────────────────┘
```

---

*You've completed Phase 4! Next: [Phase 5: Scaling & Performance →](../05-scaling-and-performance/01-load-balancing.md)*
