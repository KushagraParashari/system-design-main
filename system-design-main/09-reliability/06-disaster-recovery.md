# 🏚️ Disaster Recovery

---

## 1. Simple Explanation

Disaster recovery (DR) is your plan for **surviving catastrophic failures** — data center fires, region-wide outages, ransomware attacks, or natural disasters. It answers: "If our primary infrastructure is completely destroyed, how do we get back up?"

```
Two critical metrics:
  RPO (Recovery Point Objective): How much data can you lose?
    → "We can afford to lose up to 1 hour of data"
    → Determines backup frequency

  RTO (Recovery Time Objective): How fast must you recover?
    → "We must be back online within 4 hours"
    → Determines DR architecture complexity/cost
```

---

## 2. Real-World Analogy

**House fire**: RPO = how recent are your family photo backups? (If you backed up last week, you lose 7 days of photos.) RTO = how quickly can you move into a temporary home? (If you have a friend's spare room ready, RTO is hours. If you need to find an apartment, RTO is weeks.) The more you invest upfront (insurance, backup house), the faster and more complete the recovery.

---

## 3. Technical Deep Dive

### DR Strategies (Cheapest → Most Expensive)

```
1. BACKUP & RESTORE (Cold DR)
   RPO: hours to days    RTO: hours to days
   ┌──────────┐    nightly     ┌──────────┐
   │ Primary  │ ──backup──→    │ S3/GCS   │
   │  Region  │                │ (backup) │
   └──────────┘                └──────────┘
   On disaster: provision new infra → restore from backup
   Cost: $ (just storage for backups)

2. PILOT LIGHT
   RPO: minutes    RTO: 1-2 hours
   ┌──────────┐    replication   ┌──────────┐
   │ Primary  │ ──────────────→  │ DR Region │
   │  Region  │                  │ (DB only) │
   └──────────┘                  └──────────┘
   Core DB replicated continuously. No app servers running.
   On disaster: spin up app servers in DR region, point DNS.
   Cost: $$ (DB replication + minimal infra)

3. WARM STANDBY
   RPO: seconds    RTO: minutes
   ┌──────────┐    replication   ┌──────────┐
   │ Primary  │ ──────────────→  │ DR Region │
   │ (full)   │                  │ (scaled   │
   └──────────┘                  │  down)    │
                                 └──────────┘
   Reduced-capacity copy running. On disaster: scale up + DNS switch.
   Cost: $$$ (running infra, just smaller)

4. MULTI-SITE ACTIVE-ACTIVE
   RPO: ~0    RTO: ~0
   ┌──────────┐  ←──sync──→  ┌──────────┐
   │ Region A │              │ Region B │
   │ (ACTIVE) │              │ (ACTIVE) │
   └──────────┘              └──────────┘
   Both regions serve traffic simultaneously.
   On disaster: surviving region handles 100%.
   Cost: $$$$ (double infrastructure + sync complexity)
```

### RPO/RTO by Business Criticality

```
TIER   EXAMPLES                  RPO         RTO         DR STRATEGY
────────────────────────────────────────────────────────────────────
1      Payment processing,       ~0          < 1 min     Active-active
       Stock trading

2      E-commerce, messaging     < 1 min     < 15 min    Warm standby

3      Internal tools, CMS       < 1 hour    < 4 hours   Pilot light

4      Dev/staging, analytics    < 24 hours  < 24 hours  Backup & restore
```

### DR Runbook Components

```
A DR runbook must answer:
  1. WHO triggers failover? (on-call lead, VP Eng?)
  2. WHEN to trigger? (criteria: region down > 10 min, data center fire)
  3. HOW to failover:
     □ DNS switch (Route53 failover record)
     □ Database promotion (replica → primary)
     □ App server scaling (warm standby → full capacity)
     □ Cache warming (cold cache = slow for first users)
     □ Verify data integrity
  4. Communication plan:
     □ Status page update
     □ Customer notification
     □ Internal Slack channel alerts
  5. Failback procedure:
     □ How to return to primary region after it recovers
     □ Data reconciliation (writes during DR must sync back)
```

---

## 4. Real Systems

| Company | DR Strategy |
|---------|-------------|
| **Netflix** | Active-active across 3 AWS regions. Evacuates entire region in <10 minutes. |
| **AWS** | S3: 11 nines durability across 3+ AZs. RDS: multi-AZ with automatic failover. |
| **Goldman Sachs** | Hot standby in secondary data center, automated failover for trading systems. |
| **GitLab** | Documented their 2017 database deletion incident — DR revealed backup failures. |
| **Cloudflare** | Multi-region active-active. Anycast routing automatically sends traffic to healthy PoPs. |

---

## 5. Practical Code

```javascript
// DR failover automation
class DisasterRecoveryController {
  constructor(config) {
    this.primary = config.primaryRegion;
    this.dr = config.drRegion;
    this.dns = config.dnsProvider;
    this.db = config.database;
    this.checks = [];
  }

  // Pre-failover health checks
  async preFlightChecks() {
    const results = [];

    // Check DR database is replicating
    const lag = await this.db.getReplicationLag(this.dr);
    results.push({
      check: 'DB Replication Lag',
      value: `${lag}ms`,
      pass: lag < 5000,  // < 5 seconds lag
    });

    // Check DR app servers are running
    const drHealth = await this.dr.healthCheck();
    results.push({
      check: 'DR App Servers',
      value: drHealth.healthyInstances,
      pass: drHealth.healthyInstances >= 2,
    });

    // Check DR capacity
    results.push({
      check: 'DR Capacity',
      value: `${drHealth.currentCapacity}%`,
      pass: drHealth.currentCapacity >= 50,
    });

    return results;
  }

  async initiateFailover(reason) {
    console.log(`🔴 DR FAILOVER INITIATED: ${reason}`);

    // 1. Pre-flight checks
    const checks = await this.preFlightChecks();
    const allPassed = checks.every(c => c.pass);
    if (!allPassed) {
      console.error('❌ Pre-flight checks FAILED:', checks.filter(c => !c.pass));
      throw new Error('Cannot failover: DR region not ready');
    }

    // 2. Scale up DR region
    console.log('📈 Scaling DR region to full capacity...');
    await this.dr.scaleToFull();

    // 3. Promote DR database
    console.log('🗄️ Promoting DR database to primary...');
    await this.db.promoteReplica(this.dr);

    // 4. Switch DNS
    console.log('🌐 Switching DNS to DR region...');
    await this.dns.updateRecord({
      name: 'api.example.com',
      target: this.dr.loadBalancerIP,
      ttl: 60,
    });

    // 5. Verify
    console.log('✅ Verifying DR is serving traffic...');
    await this.verifyDR();

    // 6. Notify
    await this.notifyTeam(`DR failover complete. Reason: ${reason}`);
    await this.updateStatusPage('operating from DR region');

    console.log('✅ Failover complete!');
  }

  async verifyDR() {
    const response = await fetch(`https://${this.dr.endpoint}/health`);
    if (!response.ok) throw new Error('DR verification failed');
  }

  async notifyTeam(message) {
    await slack.send('#incidents', message);
    await pagerduty.trigger(message);
  }
}

// DR drill scheduler — run monthly
async function monthlyDRDrill() {
  const drill = new DisasterRecoveryController(config);
  const checks = await drill.preFlightChecks();
  console.log('Monthly DR Drill Results:', checks);

  // Don't actually failover — just verify readiness
  if (checks.every(c => c.pass)) {
    console.log('✅ DR is ready for failover');
  } else {
    console.error('❌ DR NOT READY — action required');
    await slack.send('#sre', 'DR drill FAILED — see report');
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Never testing DR | Backups that don't restore, replicas that are behind | Run DR drills monthly, actually failover quarterly |
| Backups without restore testing | "We have backups!" but never verified they restore | Test restore monthly — time it, verify data integrity |
| RPO/RTO not defined | No one knows acceptable data loss or downtime | Define per service tier with business stakeholders |
| DR plan in someone's head | That person is on vacation when disaster strikes | Written runbook, accessible to whole team, practiced regularly |
| Forgetting about DNS TTL | DNS has 1-hour TTL → failover takes 1 hour for clients to switch | Set low TTL (60s) on critical DNS records BEFORE disaster |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  RPO = max acceptable data loss (determines backup freq)│
│  RTO = max acceptable downtime (determines DR strategy) │
│  Backup/Restore: cheapest, slowest recovery             │
│  Pilot Light: DB replicated, app cold, medium cost      │
│  Warm Standby: running small, fast scale-up             │
│  Active-Active: instant failover, highest cost          │
│  Test DR regularly — untested DR is not DR               │
│  Written runbook > institutional knowledge              │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your e-commerce platform does $10M/hour in revenue. What RPO and RTO would you recommend? Which DR strategy?

2. GitLab accidentally deleted their production database in 2017. Only 1 of 5 backup methods worked. What lessons should every team learn from this?

3. During DR failover, your DNS has a 1-hour TTL. Users are still hitting the dead primary region. How do you fix this, and how do you prevent it next time?

4. After a successful DR failover, the primary region recovers. Describe the failback process. What data reconciliation challenges exist?

---

## 9. Answer Key

1. **RPO: < 1 minute, RTO: < 15 minutes**. At $10M/hour, even 15 minutes of downtime = $2.5M loss. 1 hour of data loss could mean thousands of unrecorded orders. **Strategy**: Warm Standby minimum (quick scale-up, continuous replication). Ideally Active-Active if the business can absorb the cost (2x infrastructure). The DR investment pays for itself after one prevented incident.

2. **GitLab lessons**: (a) Test EVERY backup method regularly — GitLab discovered 4/5 methods were broken. (b) Monitor backup jobs — failed backups should alert immediately. (c) Have multiple backup strategies (belt and suspenders). (d) Practice restores, not just backups — backup without verified restore = no backup. (e) Document everything publicly (GitLab live-streamed their recovery — excellent transparency). (f) Replication lag monitoring — their replica was far behind.

3. **Immediate fix**: (a) Use a lower-layer solution: update the load balancer/CDN to point to DR (faster than DNS). (b) For users still cached to old DNS: return 302 redirects from old LB IP to new region. (c) Purge DNS caches at major resolvers if possible. **Prevention**: Set TTL to 60 seconds on critical DNS records BEFORE any disaster. Use Route53 health checks with automatic failover (instant DNS switch). Use Anycast or global load balancing (Cloudflare, AWS Global Accelerator) which doesn't depend on DNS TTL.

4. **Failback**: (a) Verify primary region is fully recovered and healthy. (b) Set up replication FROM DR back TO primary (DR is now source of truth). (c) Wait for primary to catch up with DR data. (d) **Data reconciliation**: any writes during DR need to be replicated to primary. Check for conflicts if both regions were briefly accepting writes. (e) Gradually shift traffic back (canary: 10% → 50% → 100%). (f) Monitor closely for 24 hours. (g) Re-establish original replication direction (primary → DR). Failback is often harder than failover — don't rush it.
