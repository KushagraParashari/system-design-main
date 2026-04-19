# 🔄 Database Replication

---

## 1. Simple Explanation

Database replication copies data from one server (primary/leader) to other servers (replicas/followers). This provides **high availability** (if primary dies, a replica takes over) and **read scalability** (distribute read queries across replicas).

```
Primary (writes) → Replica 1 (reads)
                 → Replica 2 (reads)
                 → Replica 3 (reads)

Writes: go to primary only
Reads: distributed across replicas (90%+ of traffic is reads)
```

---

## 3. Technical Deep Dive

### Replication Strategies

```
SINGLE-LEADER (most common):
  ┌────────┐    sync/async    ┌──────────┐
  │Primary │───────────────→  │Replica 1 │ (read-only)
  │(writes)│───────────────→  │Replica 2 │ (read-only)
  └────────┘                  └──────────┘
  
  ✅ Simple, well-understood
  ✅ Strong consistency possible (sync replication)
  ❌ Write scalability limited to one server
  Used by: PostgreSQL, MySQL

MULTI-LEADER:
  ┌────────┐ ←────────→ ┌────────┐
  │Leader 1│            │Leader 2│  (both accept writes)
  │(US)    │ ←────────→ │(EU)    │
  └────────┘            └────────┘
  
  ✅ Write in any region (low latency for global users)
  ❌ Conflict resolution is complex (both update same row)
  Used by: CockroachDB, DynamoDB global tables

LEADERLESS:
  ┌──────┐  write to  ┌──────┐
  │Node 1│←──────────→│Node 2│  (all nodes accept writes)
  │      │←──────────→│Node 3│
  └──────┘            └──────┘
  
  Write: send to W nodes (quorum)
  Read:  read from R nodes (quorum)
  Rule: W + R > N ensures consistency
  
  ✅ No single point of failure
  ❌ Complex consistency model
  Used by: Cassandra, DynamoDB, Riak
```

### Synchronous vs Asynchronous

```
SYNCHRONOUS:
  Primary writes → waits for replica to confirm → responds to client
  ✅ Replica always has latest data
  ❌ Slower writes (must wait for network round trip)
  ❌ If replica is down, writes are blocked

ASYNCHRONOUS:
  Primary writes → responds to client immediately → replica catches up later
  ✅ Faster writes
  ❌ Replication lag: replica might be seconds behind
  ❌ Data loss risk: if primary dies before replicating

SEMI-SYNCHRONOUS (practical default):
  One replica is synchronous, others are async.
  Guarantees data exists on at least 2 nodes.
  If sync replica is slow, another takes its role.
```

### Replication Lag and Read-After-Write

```
PROBLEM: User writes data, immediately reads → gets stale data!

  User: POST /api/profile { name: "Alice" }  → goes to primary ✅
  User: GET /api/profile                      → goes to replica (still "Bob"!) ❌
  
  Replica hasn't caught up yet (replication lag).

SOLUTIONS:
  1. Read-your-writes: After write, read from primary (not replica)
  2. Read from primary for X seconds after write
  3. Use session token: if data version < write version → read primary
  4. Causal consistency: track what a client has written, ensure reads are at least that fresh
```

### Failover

```
When primary dies, a replica must be promoted:

AUTOMATIC FAILOVER:
  1. Health check detects primary is down (missed heartbeats)
  2. Elect new primary (replica with most up-to-date data)
  3. Reconfigure other replicas to follow new primary
  4. Update application connection strings

DANGERS:
  ├── Split brain: old primary comes back, two nodes think they're primary
  │   Solution: fencing (shut down old primary forcefully)
  ├── Data loss: async replica may be behind (some transactions lost)
  ├── Cascading failure: failover causes load spike on remaining nodes
  └── Client confusion: cached connections point to old primary
```

---

## 4. Where Used?

| Strategy | Used By |
|---|---|
| Single-leader async | Most PostgreSQL/MySQL deployments |
| Multi-leader | CockroachDB, PlanetScale, DynamoDB global tables |
| Leaderless quorum | Cassandra (W=2, R=2, N=3), DynamoDB |

---

## 6. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  Single-leader: most common, write to one node   │
│  Multi-leader: global writes, conflict resolution│
│  Leaderless: quorum-based, no SPOF               │
│  Sync: consistent but slow. Async: fast but lag  │
│  Handle read-after-write for user experience     │
│  Failover: auto-detect, promote, reconfigure     │
└──────────────────────────────────────────────────┘
```

---

*Next: [03-database-partitioning.md](./03-database-partitioning.md)*
