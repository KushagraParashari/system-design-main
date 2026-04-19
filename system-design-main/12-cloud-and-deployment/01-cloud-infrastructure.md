# ☁️ Cloud Infrastructure

---

## 1. Simple Explanation (Beginner Level)

**Cloud Infrastructure** means renting computers, storage, and networking from companies like AWS, Google, or Microsoft instead of buying your own physical servers.

```
On-Premise (Old Way):              Cloud (Modern Way):
┌──────────────────┐              ┌──────────────────┐
│ Buy servers      │              │ Rent servers     │
│ Build data center│              │ Pay per use      │
│ Hire IT team     │              │ Scale in minutes │
│ 6 month setup    │              │ 5 minute setup   │
│ $100K+ upfront   │              │ $0 upfront       │
└──────────────────┘              └──────────────────┘
```

---

## 2. Real-World Analogy

**Electricity analogy:**

| Concept | Old Way (Generator) | Cloud Way (Power Grid) |
|---|---|---|
| Setup | Buy a generator | Plug into wall |
| Cost | Huge upfront | Pay monthly bill |
| Scaling | Buy bigger generator | Use more electricity |
| Maintenance | You fix it | Power company handles |
| Waste | Generator runs even when idle | Pay only what you use |

You don't build a power plant to charge your phone. Similarly, you don't buy servers to run a website.

---

## 3. Technical Working (Step-by-Step)

### Cloud Service Models

```
┌──────────────────────────────────────────────────────┐
│              CLOUD SERVICE MODELS                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  IaaS (Infrastructure as a Service)                  │
│  ├── You get: Virtual machines, storage, network     │
│  ├── You manage: OS, runtime, app, data              │
│  ├── Example: AWS EC2, Google Compute Engine         │
│  └── Like: Renting an empty apartment                │
│                                                      │
│  PaaS (Platform as a Service)                        │
│  ├── You get: Runtime environment + infrastructure   │
│  ├── You manage: App code and data only              │
│  ├── Example: Heroku, AWS Elastic Beanstalk          │
│  └── Like: Renting a furnished apartment             │
│                                                      │
│  SaaS (Software as a Service)                        │
│  ├── You get: Complete application                   │
│  ├── You manage: Nothing (just use it)               │
│  ├── Example: Gmail, Slack, Notion                   │
│  └── Like: Staying in a hotel                        │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Responsibility Comparison

```
                You Manage ←──────────→ Cloud Manages
              
On-Premise:  [App|Data|Runtime|OS|Virtualization|Server|Storage|Network]
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                              ALL yours

IaaS:        [App|Data|Runtime|OS]  [Virtualization|Server|Storage|Network]
              ^^^^^^^^^^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                   Yours                      Cloud manages

PaaS:        [App|Data]  [Runtime|OS|Virtualization|Server|Storage|Network]
              ^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
               Yours                   Cloud manages

SaaS:        []  [App|Data|Runtime|OS|Virtualization|Server|Storage|Network]
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                              Cloud manages EVERYTHING
```

### Regions & Availability Zones

```
AWS Global Infrastructure:

┌─── Region: us-east-1 (N. Virginia) ────────────────────┐
│                                                         │
│  ┌── AZ: us-east-1a ──┐  ┌── AZ: us-east-1b ──┐      │
│  │  Data Center 1      │  │  Data Center 3      │      │
│  │  Data Center 2      │  │  Data Center 4      │      │
│  └─────────────────────┘  └─────────────────────┘      │
│           │                         │                   │
│           └── Low-latency link ─────┘                   │
│                                                         │
│  ┌── AZ: us-east-1c ──┐                               │
│  │  Data Center 5      │                               │
│  │  Data Center 6      │                               │
│  └─────────────────────┘                               │
└─────────────────────────────────────────────────────────┘

Region: Geographic area (Mumbai, Virginia, London)
AZ: Isolated data centers within a region
     - Separate power, cooling, networking
     - Connected via high-speed private links
     - If one AZ fails, others continue
```

### Cloud Provider Comparison

| Feature | AWS | GCP | Azure |
|---|---|---|---|
| **Market Share** | ~32% | ~12% | ~23% |
| **Compute** | EC2 | Compute Engine | Virtual Machines |
| **Serverless** | Lambda | Cloud Functions | Azure Functions |
| **Database** | RDS, DynamoDB | Cloud SQL, Firestore | SQL Database, Cosmos DB |
| **Storage** | S3 | Cloud Storage | Blob Storage |
| **CDN** | CloudFront | Cloud CDN | Azure CDN |
| **Best for** | Everything, most services | Data/ML, Kubernetes | Enterprise, Microsoft stack |

---

## 4. Where Used in Real Systems?

| System | Cloud Usage |
|---|---|
| **Netflix** | Runs entirely on AWS (~100K+ EC2 instances) |
| **Spotify** | Migrated from on-prem to Google Cloud |
| **Uber** | Multi-cloud (AWS + Google Cloud) |
| **Instagram** | AWS initially, now Meta's own infra |
| **Startups** | 99% start on cloud (usually AWS or GCP) |
| **Banks** | Hybrid cloud (sensitive data on-prem + cloud) |

---

## 5. Practical Example

### Deploy Node.js App with AWS SDK
```javascript
const AWS = require('aws-sdk');

// Configure AWS
AWS.config.update({
  region: 'ap-south-1',  // Mumbai
  accessKeyId: process.env.AWS_ACCESS_KEY,
  secretAccessKey: process.env.AWS_SECRET_KEY,
});

const ec2 = new AWS.EC2();

// Launch an EC2 instance
async function launchServer() {
  const params = {
    ImageId: 'ami-0c55b159cbfafe1f0',  // Amazon Linux 2
    InstanceType: 't3.micro',           // 2 vCPU, 1 GB RAM ($0.0104/hr)
    MinCount: 1,
    MaxCount: 1,
    KeyName: 'my-key-pair',
    SecurityGroupIds: ['sg-0123456789'],
    TagSpecifications: [{
      ResourceType: 'instance',
      Tags: [{ Key: 'Name', Value: 'my-app-server' }],
    }],
    UserData: Buffer.from(`#!/bin/bash
      yum update -y
      curl -sL https://rpm.nodesource.com/setup_18.x | bash -
      yum install -y nodejs git
      git clone https://github.com/myapp/backend.git /app
      cd /app && npm install
      npm start
    `).toString('base64'),
  };

  const result = await ec2.runInstances(params).promise();
  console.log('Instance ID:', result.Instances[0].InstanceId);
  return result;
}

// Auto-scaling group
async function createAutoScaling() {
  const autoscaling = new AWS.AutoScaling();
  
  await autoscaling.createAutoScalingGroup({
    AutoScalingGroupName: 'my-app-asg',
    LaunchTemplateName: 'my-app-template',
    MinSize: 2,          // Always at least 2 instances
    MaxSize: 10,         // Scale up to 10
    DesiredCapacity: 2,
    AvailabilityZones: ['ap-south-1a', 'ap-south-1b'],
    TargetGroupARNs: ['arn:aws:elasticloadbalancing:...'],
    Tags: [{ Key: 'Environment', Value: 'production' }],
  }).promise();

  // CPU-based scaling policy
  await autoscaling.putScalingPolicy({
    AutoScalingGroupName: 'my-app-asg',
    PolicyName: 'cpu-scale-out',
    PolicyType: 'TargetTrackingScaling',
    TargetTrackingConfiguration: {
      PredefinedMetricSpecification: {
        PredefinedMetricType: 'ASGAverageCPUUtilization',
      },
      TargetValue: 70.0,  // Scale when CPU > 70%
    },
  }).promise();
}
```

### Cost Optimization
```javascript
// Estimate monthly costs
const costEstimate = {
  // Compute
  ec2: {
    onDemand: '$0.0416/hr × 730hrs = $30.37/month',   // t3.medium
    reserved1yr: '$0.0262/hr × 730hrs = $19.13/month', // 37% savings
    spot: '$0.0125/hr × 730hrs = $9.13/month',         // 70% savings (can be interrupted!)
  },
  
  // Storage
  s3: '$0.023/GB/month',        // First 50TB
  ebs: '$0.10/GB/month',        // gp3 SSD
  
  // Database
  rds: '$0.017/hr (db.t3.micro)',
  
  // Tips to save money
  tips: [
    'Use Reserved Instances for baseline load (1-3 year commitment)',
    'Use Spot Instances for batch processing (70% cheaper, interruptible)',
    'Right-size instances (most are over-provisioned)',
    'Use Auto Scaling to scale down during off-hours',
    'Delete unused EBS volumes and old snapshots',
    'Use S3 lifecycle policies to move old data to Glacier',
    'Set billing alerts at $50, $100, $500',
  ],
};
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Running everything in one AZ | Spread across 2-3 AZs for high availability |
| Using on-demand instances for everything | Use reserved + spot for 50-70% savings |
| Not setting billing alerts | Set alerts at every $50 increment |
| Hardcoding AWS credentials in code | Use IAM roles and environment variables |
| Choosing region by habit | Choose region closest to users (latency matters) |
| Over-provisioning "just in case" | Start small, use auto-scaling to grow |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│              CLOUD INFRASTRUCTURE                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  IaaS: Rent VMs (EC2) — you manage OS + app             │
│  PaaS: Rent platform (Heroku) — just deploy code        │
│  SaaS: Use software (Gmail) — nothing to manage         │
│                                                         │
│  Key Concepts:                                          │
│  ├── Regions: Geographic locations                      │
│  ├── AZs: Isolated data centers in a region             │
│  ├── Auto Scaling: Add/remove servers automatically     │
│  └── Pay-as-you-go: No upfront cost                     │
│                                                         │
│  Cost Optimization:                                     │
│  ├── Reserved Instances: 30-40% savings                 │
│  ├── Spot Instances: 60-70% savings (interruptible)     │
│  └── Right-sizing: Don't over-provision                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Explain IaaS vs PaaS vs SaaS with one real-world example each.**
2. **Why do cloud providers have multiple Availability Zones in a region?**
3. **Your app runs on 4 EC2 instances 24/7. How would you reduce costs by 50%?**
4. **What's the Shared Responsibility Model? What does AWS manage vs what you manage?**
5. **You're launching a product for Indian users. Which AWS region and why? What if users are global?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** IaaS: AWS EC2 — you get a virtual machine, install OS, deploy app, manage everything. PaaS: Heroku — you push code, platform handles servers/OS/scaling. SaaS: Gmail — you just use it, Google manages everything.

**2.** AZs are physically separate data centers with independent power, cooling, and networking. If one AZ has a fire/flood/power outage, your app continues running in other AZs. This gives high availability without needing multiple regions (which adds latency).

**3.** (1) Buy 2 Reserved Instances for base load (37% savings), (2) Use Spot Instances for the other 2 during peak hours (70% savings), (3) Right-size — check if t3.medium can be t3.small, (4) Auto-scale down to 2 instances during night/weekends. Combined savings: 40-60%.

**4.** AWS manages: physical security, hardware, networking, hypervisor (infrastructure OF the cloud). You manage: OS patches, firewall rules, app code, data encryption, IAM policies (infrastructure IN the cloud). In IaaS you manage more, in SaaS you manage nothing.

**5.** Indian users: `ap-south-1` (Mumbai) — lowest latency for India, data residency compliance. Global users: Deploy in multiple regions (us-east-1, eu-west-1, ap-south-1) with Route 53 latency-based routing or CloudFront CDN to serve from nearest edge location.

</details>

---

*Next: [02-cdn-deep-dive.md](./02-cdn-deep-dive.md)*
