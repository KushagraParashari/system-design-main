# 🐒 Chaos Engineering

---

## 1. Simple Explanation

Chaos engineering is the practice of **intentionally injecting failures** into your production (or staging) system to discover weaknesses before they cause real outages. Instead of waiting for things to break, you break them on purpose — in controlled experiments.

```
Traditional approach:       Chaos engineering:
  Wait for failure            Cause failure intentionally
  → Scramble to fix           → Observe system behavior
  → Learn after the fact      → Fix weaknesses proactively
  → 3 AM incident             → 2 PM planned experiment
```

---

## 2. Real-World Analogy

**Fire drills**: Buildings have fire alarms and sprinklers, but you don't wait for a real fire to test them. You pull the fire alarm, make everyone evacuate, time it, find bottlenecks (stairwell too narrow, exit 3 was locked). Fix the problems. Same idea — test your system's resilience by simulating disasters.

---

## 3. Technical Deep Dive

### The Chaos Engineering Process

```
1. DEFINE STEADY STATE
   What does "normal" look like?
   → Metrics: latency p99 < 200ms, error rate < 0.1%, throughput > 5000 QPS
   → This is your baseline to compare against.

2. FORM HYPOTHESIS
   "If we kill 1 of 3 database replicas, the system should
   automatically failover with < 5 seconds of elevated latency
   and zero data loss."

3. DESIGN EXPERIMENT
   → What to break: database replica
   → Blast radius: single AZ, non-production first
   → Duration: 5 minutes
   → Abort criteria: error rate > 5% OR p99 > 2 seconds
   → Rollback plan: restart the replica

4. RUN EXPERIMENT
   → Kill the replica
   → Monitor dashboards in real-time

5. ANALYZE RESULTS
   → Did the system behave as hypothesized?
   → What surprised us?
   → What do we need to fix?

6. FIX AND REPEAT
   → Fix discovered weaknesses
   → Run the same experiment again to verify
   → Escalate to larger blast radius
```

### Types of Chaos Experiments

```
INFRASTRUCTURE CHAOS:
  • Kill a server instance
  • Kill an entire AZ/region
  • Fill disk to 100%
  • Corrupt network (latency, packet loss, partition)
  • DNS failure

APPLICATION CHAOS:
  • Inject 500 errors from a downstream service
  • Add 5-second latency to database calls
  • Return malformed responses from a dependency
  • Kill the leader in a consensus cluster
  • Exhaust connection pool

STATE CHAOS:
  • Clock skew between nodes
  • Corrupt or delete a cache key
  • Inject stale data
  • Simulate split brain

RESOURCE CHAOS:
  • CPU stress (100% utilization)
  • Memory stress (exhaust heap)
  • File descriptor exhaustion
  • Thread pool exhaustion
```

### Game Day

```
A Game Day is a scheduled, team-wide chaos engineering event.

PLANNING (1-2 weeks before):
  → Choose scenario (e.g., "primary database fails during peak")
  → Define roles: Experiment Lead, Observers, On-Call Engineer
  → Prepare dashboards and runbooks
  → Get stakeholder approval (especially for production)
  → Define abort criteria

EXECUTION (2-4 hours):
  → Brief the team on the scenario
  → Inject the failure
  → On-call engineer responds WITHOUT knowing what was injected
  → Observers track: detection time, response time, mitigation steps
  → Debrief immediately after

POST-GAME (within 1 week):
  → Write findings report
  → Create tickets for discovered weaknesses
  → Schedule fixes and follow-up game day
```

---

## 4. Real Systems

| Company | Chaos Practice |
|---------|----------------|
| **Netflix** | Invented Chaos Monkey (2011). Randomly kills EC2 instances in production. Also: Chaos Kong (region failure), Chaos Gorilla (AZ failure). |
| **Amazon** | GameDays — simulates regional failures before Prime Day. Tests complete loss of a region. |
| **Google** | DiRT (Disaster Recovery Testing) — annual exercise that tests recovery for all Google services. |
| **Shopify** | "FireStore" exercises — simulates database failures during off-peak hours. |
| **Gremlin** | Commercial chaos engineering platform — provides safe, controlled failure injection. |

---

## 5. Practical Code

```javascript
// Simple chaos engineering framework
class ChaosExperiment {
  constructor(name, hypothesis) {
    this.name = name;
    this.hypothesis = hypothesis;
    this.metrics = { before: null, during: null, after: null };
    this.abortCriteria = {};
    this.isRunning = false;
  }

  setAbortCriteria({ maxErrorRate, maxLatencyMs }) {
    this.abortCriteria = { maxErrorRate, maxLatencyMs };
  }

  async run(injectFn, durationMs, monitorFn) {
    console.log(`🔬 Starting experiment: ${this.name}`);
    console.log(`📋 Hypothesis: ${this.hypothesis}`);

    // 1. Capture steady state
    this.metrics.before = await monitorFn();
    console.log('📊 Steady state:', this.metrics.before);

    // 2. Inject failure
    this.isRunning = true;
    const cleanup = await injectFn();

    // 3. Monitor during experiment
    const checkInterval = setInterval(async () => {
      this.metrics.during = await monitorFn();
      console.log('📊 Current:', this.metrics.during);

      // Check abort criteria
      if (this.metrics.during.errorRate > this.abortCriteria.maxErrorRate ||
          this.metrics.during.p99Latency > this.abortCriteria.maxLatencyMs) {
        console.error('🛑 ABORT CRITERIA MET — rolling back!');
        clearInterval(checkInterval);
        await cleanup();
        this.isRunning = false;
      }
    }, 5000);

    // 4. End experiment after duration
    await new Promise(r => setTimeout(r, durationMs));

    if (this.isRunning) {
      clearInterval(checkInterval);
      await cleanup();
      this.isRunning = false;
    }

    // 5. Capture recovery
    await new Promise(r => setTimeout(r, 10000)); // Wait for recovery
    this.metrics.after = await monitorFn();

    // 6. Report
    return this.generateReport();
  }

  generateReport() {
    return {
      experiment: this.name,
      hypothesis: this.hypothesis,
      steadyState: this.metrics.before,
      duringChaos: this.metrics.during,
      afterRecovery: this.metrics.after,
      recovered: this.metrics.after?.errorRate < this.abortCriteria.maxErrorRate,
      findings: []
    };
  }
}

// Example: Test database failover
const experiment = new ChaosExperiment(
  'Database Primary Failure',
  'System should failover to replica within 30 seconds with < 1% error rate'
);

experiment.setAbortCriteria({ maxErrorRate: 5, maxLatencyMs: 5000 });

await experiment.run(
  async () => {
    // Inject: kill DB primary
    await exec('docker stop postgres-primary');
    return async () => await exec('docker start postgres-primary');
  },
  60000,  // Run for 60 seconds
  async () => ({
    errorRate: await getErrorRate(),
    p99Latency: await getP99Latency(),
    qps: await getQPS()
  })
);
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Running chaos in production without testing in staging first | May cause real outage | Always test in staging, then canary in production |
| No abort criteria | Experiment spirals into real incident | Define clear abort thresholds and automatic rollback |
| Not measuring steady state first | Can't tell if chaos caused degradation without baseline | Capture metrics for 10+ minutes before the experiment |
| Chaos without buy-in from stakeholders | Blame game when things go wrong | Get management approval, document the plan, brief the team |
| Not acting on findings | "Cool, it broke" but no tickets filed | Every experiment must produce action items with owners |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Chaos engineering: break things on purpose to learn    │
│  Process: steady state → hypothesis → inject → analyze  │
│  Types: infrastructure, application, state, resource    │
│  Game Days: scheduled team exercises                    │
│  ALWAYS have abort criteria and rollback plan           │
│  Start in staging, graduate to production canary        │
│  Netflix: Chaos Monkey (instances), Chaos Kong (region) │
│  Every experiment → findings → tickets → fixes          │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your team has never done chaos engineering. Design the first three experiments you would run, ordered by risk level.

2. During a chaos experiment (killing 1 of 3 app servers), latency spiked to 10x normal and stayed there even after the server was restored. What likely went wrong?

3. Why does Netflix run Chaos Monkey in PRODUCTION and not just staging?

4. You're running a game day simulating complete loss of your primary AWS region. What steady-state metrics would you define? What abort criteria?

---

## 9. Answer Key

1. **Three beginner experiments**: (a) **Low risk**: Kill a single stateless app server behind a load balancer. Expected: LB detects health check failure, routes traffic to remaining servers, no user impact. (b) **Medium risk**: Inject 2-second latency to Redis cache. Expected: requests slow down but don't fail (fallback to DB). (c) **Higher risk**: Kill the database primary. Expected: automated failover to replica within 30 seconds. — Start with (a) in staging, then production. Only attempt (c) after (a) and (b) succeed.

2. **Likely causes**: (a) Connection pool exhaustion: when the server died, in-flight connections hung, filling the pool. New requests couldn't get connections. Fix: connection timeout + pool size tuning. (b) Thundering herd: all cached data was on the dead server. When it died, all requests hit the DB simultaneously, overwhelming it. Fix: cache warming + request coalescing. (c) Health check delay: LB was slow to remove the dead server from rotation, sending traffic to a black hole. Fix: faster health check intervals.

3. **Netflix in production**: (a) Staging doesn't reflect real production scale, traffic patterns, or data. (b) Production-only issues: multi-tenancy, real user behavior, real dependency failures. (c) Forces production readiness: if your service can't handle instance death in production, it's not production-ready. (d) Builds muscle memory: on-call engineers get practice handling real failures in a controlled setting. (e) Catches config drift between staging and production. Netflix gates production chaos: low traffic hours, small blast radius, automatic abort.

4. **Steady state metrics**: Requests/sec, p50/p99 latency, error rate (5xx), successful login rate, checkout success rate, data replication lag. **Abort criteria**: error rate > 10%, p99 > 5 seconds, data loss detected, checkout success rate drops below 95%. At any abort trigger, restore region connectivity immediately and halt the game day.
