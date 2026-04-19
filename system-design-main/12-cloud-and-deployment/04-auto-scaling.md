# 📈 Auto Scaling — Scaling In & Out

---

## 1. Simple Explanation (Beginner Level)

**Auto Scaling** automatically adds servers when traffic increases and removes them when traffic decreases. You set rules like "if CPU > 70%, add more servers" and the cloud does the rest.

```
Morning (low traffic):     Evening (peak):            Night (low again):
[Server 1]                 [Server 1]                 [Server 1]
[Server 2]                 [Server 2]                 [Server 2]
                           [Server 3] ← added
                           [Server 4] ← added
                           [Server 5] ← added

Cost: $2/hr                Cost: $5/hr                Cost: $2/hr
(pay only for what you use)
```

---

## 2. Real-World Analogy

| Uber Drivers | Auto Scaling |
|---|---|
| Friday night: more drivers online | Traffic spike: more servers launched |
| Tuesday morning: fewer drivers | Low traffic: servers terminated |
| Surge pricing triggers more drivers | CPU threshold triggers new instances |
| Minimum drivers always available | Minimum instance count (baseline) |
| Maximum cap on drivers | Maximum instance count (cost cap) |

---

## 3. Technical Working (Step-by-Step)

### Scaling Strategies

```
┌──────────────────────────────────────────────────────┐
│              SCALING STRATEGIES                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  1. Target Tracking (Most Common)                    │
│     "Keep average CPU at 60%"                        │
│     Cloud auto-adjusts instance count                │
│                                                      │
│  2. Step Scaling                                     │
│     CPU 60-70% → add 1 instance                     │
│     CPU 70-80% → add 2 instances                    │
│     CPU > 80%  → add 4 instances                    │
│                                                      │
│  3. Scheduled Scaling                                │
│     Every weekday 9 AM → scale to 10 instances      │
│     Every weekday 7 PM → scale to 3 instances       │
│     Black Friday → scale to 50 instances             │
│                                                      │
│  4. Predictive Scaling (ML-based)                    │
│     Analyzes traffic patterns                        │
│     Pre-scales before predicted spikes               │
│     AWS uses ML to predict scaling needs             │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Auto Scaling Architecture

```
┌── Auto Scaling Group (ASG) ──────────────────────────┐
│                                                      │
│  Minimum: 2 instances (always running)               │
│  Desired: 4 instances (current state)                │
│  Maximum: 10 instances (cost ceiling)                │
│                                                      │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐                       │
│  │ i1 │ │ i2 │ │ i3 │ │ i4 │  ← current: 4        │
│  └────┘ └────┘ └────┘ └────┘                       │
│                                                      │
│  CloudWatch Alarm:                                   │
│  IF avg(CPU) > 70% for 3 minutes                    │
│  THEN: Launch new instance (scale OUT)               │
│                                                      │
│  IF avg(CPU) < 30% for 10 minutes                   │
│  THEN: Terminate one instance (scale IN)             │
│                                                      │
│  Cooldown: 300 seconds between scaling actions       │
│  (prevent flapping: scale out → immediately scale in)│
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Scale-Out Lifecycle

```
1. CloudWatch detects: CPU > 70% for 3 min
       │
2. Triggers scaling policy: "add 1 instance"
       │
3. ASG launches new EC2 from Launch Template
       │  (AMI with your app pre-installed)
       │
4. Instance boots (~60-90 seconds)
       │
5. Health check passes (HTTP 200 on /health)
       │
6. Instance registered with Load Balancer
       │
7. LB starts sending traffic to new instance
       │
8. Total time: ~2-3 minutes from trigger to serving traffic
```

---

## 4. Where Used in Real Systems?

| System | Auto Scaling Use |
|---|---|
| **Netflix** | Scales hundreds of microservices based on viewer demand |
| **Uber** | Scales ride-matching service during rush hours |
| **Amazon** | Massive scale-out during Prime Day (10x normal traffic) |
| **Slack** | Monday 9 AM spike → auto-scales, weekend → scales down |
| **Gaming** | New game launch → instant massive scale-out |

---

## 5. Practical Example

### AWS Auto Scaling Setup
```javascript
const AWS = require('aws-sdk');
const autoscaling = new AWS.AutoScaling({ region: 'ap-south-1' });
const cloudwatch = new AWS.CloudWatch({ region: 'ap-south-1' });

// Create Auto Scaling Group
async function setupAutoScaling() {
  // 1. Create Launch Template (defines what instance looks like)
  const ec2 = new AWS.EC2();
  await ec2.createLaunchTemplate({
    LaunchTemplateName: 'my-app-template',
    LaunchTemplateData: {
      ImageId: 'ami-abc123',          // Your app AMI
      InstanceType: 't3.medium',
      SecurityGroupIds: ['sg-123'],
      UserData: Buffer.from(`#!/bin/bash
        cd /app && npm start
      `).toString('base64'),
    },
  }).promise();

  // 2. Create ASG
  await autoscaling.createAutoScalingGroup({
    AutoScalingGroupName: 'my-app-asg',
    LaunchTemplate: { LaunchTemplateName: 'my-app-template', Version: '$Latest' },
    MinSize: 2,
    MaxSize: 10,
    DesiredCapacity: 2,
    AvailabilityZones: ['ap-south-1a', 'ap-south-1b'],
    TargetGroupARNs: ['arn:aws:elasticloadbalancing:...'],
    HealthCheckType: 'ELB',
    HealthCheckGracePeriod: 120,
    DefaultCooldown: 300,
    Tags: [{ Key: 'Environment', Value: 'production', PropagateAtLaunch: true }],
  }).promise();

  // 3. Scale-out policy (CPU > 70%)
  const scaleOut = await autoscaling.putScalingPolicy({
    AutoScalingGroupName: 'my-app-asg',
    PolicyName: 'scale-out-cpu',
    PolicyType: 'TargetTrackingScaling',
    TargetTrackingConfiguration: {
      PredefinedMetricSpecification: {
        PredefinedMetricType: 'ASGAverageCPUUtilization',
      },
      TargetValue: 70.0,
    },
  }).promise();

  // 4. Scheduled scaling for known patterns
  await autoscaling.putScheduledUpdateGroupAction({
    AutoScalingGroupName: 'my-app-asg',
    ScheduledActionName: 'morning-scale-up',
    Recurrence: '0 9 * * MON-FRI',   // 9 AM weekdays
    MinSize: 4,
    DesiredCapacity: 6,
  }).promise();

  await autoscaling.putScheduledUpdateGroupAction({
    AutoScalingGroupName: 'my-app-asg',
    ScheduledActionName: 'night-scale-down',
    Recurrence: '0 22 * * *',         // 10 PM daily
    MinSize: 2,
    DesiredCapacity: 2,
  }).promise();

  console.log('Auto Scaling configured!');
}
```

### App-Level Readiness
```javascript
const express = require('express');
const app = express();

let isReady = false;

// Startup: warm up caches, connect to DB
async function startup() {
  await db.connect();
  await redis.connect();
  await warmUpCache();
  isReady = true;
  console.log('App ready to serve traffic');
}

// Health check — LB uses this to decide if instance is healthy
app.get('/health', (req, res) => {
  if (!isReady) return res.status(503).json({ status: 'starting' });
  res.json({ status: 'healthy', uptime: process.uptime() });
});

// Graceful shutdown — critical for scale-in!
process.on('SIGTERM', async () => {
  console.log('SIGTERM: graceful shutdown starting');
  isReady = false;  // Health check fails → LB stops sending traffic
  
  // Wait for in-flight requests to complete (drain)
  await new Promise(resolve => setTimeout(resolve, 10000));
  
  await db.disconnect();
  await redis.disconnect();
  process.exit(0);
});

startup().then(() => app.listen(3000));
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| No cooldown period | Set 300s cooldown to prevent flapping |
| Scaling only on CPU | Also scale on request count, latency, queue depth |
| App takes 5 min to start | Pre-bake AMI with app installed, use warm pools |
| No graceful shutdown | Handle SIGTERM: drain requests, then exit |
| Min=1 (single point of failure) | Always min=2 across 2 AZs |
| Max=unlimited | Set reasonable max to cap costs |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│            AUTO SCALING                                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Scale OUT: Add instances when load increases           │
│  Scale IN: Remove instances when load decreases         │
│                                                         │
│  Strategies:                                            │
│  ├── Target Tracking: "Keep CPU at 60%"                 │
│  ├── Step Scaling: Different actions per threshold       │
│  ├── Scheduled: Known patterns (9AM scale-up)           │
│  └── Predictive: ML-based pre-scaling                   │
│                                                         │
│  Must-haves:                                            │
│  ├── Health checks (LB + ASG)                           │
│  ├── Graceful shutdown (SIGTERM handling)                │
│  ├── Fast startup (pre-baked AMI or containers)         │
│  ├── Stateless app (state in Redis/DB, not local)       │
│  └── Cooldown period (prevent flapping)                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What's the difference between scaling policies: target tracking vs step scaling?**
2. **Your app takes 4 minutes to start. How does this affect auto scaling and how do you fix it?**
3. **What is "flapping" in auto scaling and how does cooldown prevent it?**
4. **Why must your app be stateless for auto scaling to work?**
5. **Design an auto scaling strategy for an e-commerce site expecting a Black Friday sale (10x normal traffic).**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Target Tracking: You set a target (e.g., CPU = 60%). AWS automatically calculates how many instances needed. Simple, hands-off. Step Scaling: You define exact steps — CPU 60% → add 1, CPU 80% → add 3. More control but more configuration. Use Target Tracking for most cases, Step Scaling when you need aggressive responses to specific thresholds.

**2.** Problem: Traffic spike at T=0, new instance ready at T=4min. During those 4 minutes, existing servers are overwhelmed. Fix: (1) Pre-bake AMIs with app + dependencies installed (boot time: 60s), (2) Use containers (Docker) — start in seconds, (3) AWS Warm Pools — pre-initialized stopped instances that start in 30s, (4) Predictive scaling — pre-scale before spike hits.

**3.** Flapping: Scale out (CPU high) → new instance lowers avg CPU → scale in (CPU low) → fewer instances, CPU high again → scale out... repeating rapidly. Cooldown: After a scaling action, wait 300 seconds before allowing another. This gives metrics time to stabilize with the new instance count.

**4.** If app stores user sessions, uploaded files, or cache locally, then when: (1) Scale-in terminates an instance → all local data lost, users lose sessions, (2) Scale-out adds instance → new instance has no user data, LB sends user there → broken experience. Stateless: Store everything externally (sessions in Redis, files in S3, cache in ElastiCache). Any instance can handle any user.

**5.** Black Friday strategy: (1) Pre-scale: Scheduled scaling to 50 instances the night before (don't wait for reactive scaling), (2) Warm pools: 20 additional stopped instances ready to start in 30s, (3) Target tracking: CPU 50% target (aggressive, leave headroom), (4) Step scaling: If latency > 500ms, add 10 instances immediately, (5) Max: 100 instances (cost cap), (6) Test beforehand: Load test at 10x to find bottlenecks (DB might be the real bottleneck, not compute), (7) Database: Pre-scale RDS, increase read replicas, warm caches.

</details>

---

*Phase 4 Complete! Next: [Phase 5: Database Architecture](../05-database-architecture/01-what-is-database.md)*
