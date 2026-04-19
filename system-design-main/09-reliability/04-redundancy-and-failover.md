# 🔁 Redundancy & Failover

---

## 1. Simple Explanation

Redundancy means having **backup copies** of critical components so that when one fails, another takes over. Failover is the **process** of switching from a failed component to its backup — automatically or manually.

```
WITHOUT REDUNDANCY:              WITH REDUNDANCY:
  Client → Server → DB           Client → LB → Server1 (active)
  Server dies = TOTAL OUTAGE              ↘ Server2 (standby)
                                          → DB Primary → DB Replica
                                  Server1 dies = Server2 takes over
```

---

## 2. Real-World Analogy

**Hospital backup generators**: The hospital has main power (primary). When it fails, a diesel generator (standby) kicks in within seconds (automatic failover). There's also a battery bank (UPS) that bridges the 10-second gap while the generator starts. Critical systems like operating rooms have ALL THREE layers of redundancy.

---

## 3. Technical Deep Dive

### Redundancy Patterns

```
1. ACTIVE-PASSIVE (Hot Standby)
   Primary handles all traffic.
   Standby receives data replication but serves no traffic.
   On failure: standby promoted to primary.
   
   ┌─────────┐     replication     ┌─────────┐
   │ Primary │ ──────────────────→ │ Standby │
   │ (ACTIVE)│                     │(PASSIVE)│
   └─────────┘                     └─────────┘
   
   ✅ Simple, strong consistency
   ❌ Standby wastes resources (idle most of the time)
   ❌ Failover gap (seconds to minutes)
   Used by: PostgreSQL primary-replica, Redis Sentinel

2. ACTIVE-ACTIVE
   ALL nodes handle traffic simultaneously.
   Load balanced across all nodes.
   On failure: traffic redistributed to surviving nodes.
   
   ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ Node 1  │  │ Node 2  │  │ Node 3  │
   │ (ACTIVE)│  │ (ACTIVE)│  │ (ACTIVE)│
   └────┬────┘  └────┬────┘  └────┬────┘
        └──────────┬──────────┘
              Load Balancer
   
   ✅ Full resource utilization
   ✅ Zero failover gap (others already serving)
   ❌ Data consistency challenges (conflict resolution needed)
   ❌ More complex to configure and monitor
   Used by: Cassandra, DynamoDB global tables

3. WARM STANDBY
   Standby runs with reduced capacity.
   Can scale up quickly when needed.
   Cheaper than hot standby, faster than cold.
   
4. COLD STANDBY
   Standby exists but is OFF.
   On failure: boot up, restore data, start serving.
   ✅ Cheapest
   ❌ Slowest recovery (minutes to hours)
   Used by: disaster recovery across regions
```

### Failover Detection

```
HEARTBEAT-BASED:
  Primary sends "I'm alive" every 1 second.
  No heartbeat for 5 seconds → suspected failure.
  No heartbeat for 10 seconds → trigger failover.
  
  ⚠️ FALSE POSITIVES: GC pause, network hiccup → unnecessary failover
  ⚠️ SPLIT BRAIN: both primary and standby think they're the leader

QUORUM-BASED:
  Multiple monitors vote on whether primary is down.
  Majority must agree → prevents false positives.
  Redis Sentinel: 3+ sentinels, majority vote to failover.
  
  Sentinel1: "Primary is down" ✓
  Sentinel2: "Primary is down" ✓ → MAJORITY → FAILOVER
  Sentinel3: "Primary is alive" ✗
```

### Multi-Layer Redundancy

```
LAYER               REDUNDANCY STRATEGY
───────────────────────────────────────────────────
DNS                 Multiple DNS providers, health checks
Load Balancer       Active-passive pair (VRRP/keepalived)
Application         Multiple instances behind LB (active-active)
Cache               Redis Sentinel (active-passive) or Cluster
Database            Primary + replicas (active-passive)
Storage             Multi-AZ replication (S3: 11 nines durability)
Network             Multiple ISPs, redundant switches
Power               UPS + generator + dual power feeds
Data Center         Multi-AZ or multi-region deployment
```

---

## 4. Real Systems

| Company | Redundancy Strategy |
|---------|-------------------|
| **AWS S3** | 11 nines durability (99.999999999%) — data replicated across 3+ AZs |
| **Netflix** | Active-active across 3 AWS regions. Any region can handle full traffic |
| **Google** | Active-active globally. Every service runs in 3+ data centers |
| **Stripe** | Active-passive databases with <30 second automated failover |
| **GitHub** | Active-passive MySQL with orchestrator for automated failover |

---

## 5. Practical Code

```javascript
// Health check and failover manager
class FailoverManager {
  constructor(primary, standbys, options = {}) {
    this.primary = primary;
    this.standbys = standbys;
    this.heartbeatInterval = options.heartbeatMs || 1000;
    this.failureThreshold = options.failureThreshold || 3;
    this.missedHeartbeats = 0;
    this.isFailedOver = false;
  }

  start() {
    this.timer = setInterval(() => this.checkHealth(), this.heartbeatInterval);
  }

  async checkHealth() {
    try {
      const response = await this.primary.healthCheck();
      if (response.status === 'ok') {
        this.missedHeartbeats = 0;
        return;
      }
    } catch (err) {
      this.missedHeartbeats++;
      console.warn(`Primary health check failed (${this.missedHeartbeats}/${this.failureThreshold})`);
    }

    if (this.missedHeartbeats >= this.failureThreshold && !this.isFailedOver) {
      await this.failover();
    }
  }

  async failover() {
    console.error('🔴 Primary failure detected! Initiating failover...');
    this.isFailedOver = true;

    // Find first healthy standby
    for (const standby of this.standbys) {
      try {
        const health = await standby.healthCheck();
        if (health.status === 'ok') {
          console.log(`✅ Promoting standby ${standby.id} to primary`);
          await standby.promote();
          this.primary = standby;
          this.standbys = this.standbys.filter(s => s.id !== standby.id);
          this.missedHeartbeats = 0;
          this.isFailedOver = false;
          return;
        }
      } catch (err) {
        console.warn(`Standby ${standby.id} also unhealthy`);
      }
    }
    console.error('🔴 ALL standbys unhealthy! Manual intervention required.');
  }
}

// Connection wrapper with automatic failover
class ResilientConnection {
  constructor(primaryUrl, replicaUrls) {
    this.primaryUrl = primaryUrl;
    this.replicaUrls = replicaUrls;
    this.currentPrimary = primaryUrl;
  }

  async query(sql, params) {
    try {
      return await this.execute(this.currentPrimary, sql, params);
    } catch (err) {
      console.warn(`Primary failed: ${err.message}. Trying replicas...`);
      for (const replica of this.replicaUrls) {
        try {
          // Replicas are read-only — only works for SELECT queries
          if (sql.trim().toUpperCase().startsWith('SELECT')) {
            return await this.execute(replica, sql, params);
          }
        } catch (e) { continue; }
      }
      throw new Error('All database connections failed');
    }
  }

  async execute(url, sql, params) {
    // Database query execution
    const client = await pool.connect(url);
    try {
      return await client.query(sql, params);
    } finally {
      client.release();
    }
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| No failover testing | "We have a standby" but never tested promotion | Run failover drills monthly — actually kill the primary |
| Split brain on failover | Both old primary and new primary accept writes | Use fencing tokens / STONITH (Shoot The Other Node In The Head) |
| Standby data lag | Replica is 30 seconds behind → promote = 30s data loss | Monitor replication lag, use synchronous replication for critical data |
| Active-active without conflict resolution | Both nodes write same data → inconsistency | Use CRDTs, LWW, or application-level conflict resolution |
| Single AZ deployment with "redundancy" | Two servers in same datacenter → AZ failure = both gone | Spread replicas across AZs (and regions for DR) |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Active-Passive: simple, standby idle, failover gap    │
│  Active-Active: full utilization, consistency complex   │
│  Heartbeat + quorum: detect failures, avoid split brain │
│  Every layer needs redundancy: DNS → app → DB → power  │
│  Test failover regularly — untested backups don't work  │
│  Monitor replication lag — standby data may be behind   │
│  Fencing prevents split brain (STONITH)                 │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your PostgreSQL primary fails. You have a synchronous replica and an asynchronous replica. Which do you promote and why?

2. Explain the split-brain problem in active-passive failover. How do Redis Sentinel and ZooKeeper prevent it?

3. Why does Netflix use active-active across 3 regions instead of active-passive with 1 standby region?

4. Your failover was triggered by a 10-second GC pause, not actual failure. The old primary comes back. You now have two primaries. What happens?

---

## 9. Answer Key

1. **Promote synchronous replica**: it has ALL committed transactions (zero data loss, RPO=0). The async replica may be seconds behind (replication lag → data loss). However, synchronous replication means the primary was slower (waited for sync ACK on every write). Trade-off: sync = safe failover but slower writes; async = faster writes but potential data loss on failover.

2. **Split brain**: Primary appears dead (network partition). Standby promotes itself. Primary recovers → both accept writes → data diverges. **Redis Sentinel**: uses quorum voting — majority of sentinels must agree primary is down. **ZooKeeper**: uses fencing tokens — new leader gets a higher epoch number. Old leader's writes are rejected because its epoch is lower. Storage layer validates the fencing token before accepting writes.

3. **Netflix active-active**: (a) No failover gap — all regions already serving traffic. (b) Lower latency — users connect to nearest region. (c) Continuous validation — all regions are battle-tested, not cold standbys hoping they work. (d) Capacity — 3 regions each at ~40% → any one can absorb another's traffic. Active-passive: standby is cold, untested, may have config drift, and takes minutes to warm up.

4. **Two primaries scenario**: Both accept writes → data divergence. **Fix**: fencing. When new primary was promoted, it got fencing token #2. Old primary had token #1. Storage layer rejects writes with token #1. Old primary realizes it's been fenced, demotes itself to replica, and re-syncs from new primary. Without fencing: manual intervention required — compare data, resolve conflicts, demote one node.
