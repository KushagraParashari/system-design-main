# ☁️ Core AWS Services

---

## 1. Simple Explanation (Beginner Level)

AWS (Amazon Web Services) is like a massive computer store where you **rent** computing resources instead of buying them. Need a server? Rent an EC2. Need a database? Rent RDS. Need storage? Use S3. Pay only for what you use.

```
Your Laptop (Limited):
├── 1 CPU, 8GB RAM, 256GB disk
└── Can't serve millions of users

AWS (Unlimited):
├── Any CPU count, any RAM (up to 24TB!)
├── Infinite storage (S3)
├── Global presence (30+ regions)
└── Pay per second/hour of use
```

---

## 2. Real-World Analogy

| AWS Concept | Real-World |
|---|---|
| AWS Region | City where data centers are located |
| Availability Zone | Different buildings in same city (independent power/network) |
| EC2 | Renting an apartment (virtual server) |
| S3 | Renting a storage locker (unlimited space) |
| RDS | Hiring a database manager (managed DB) |
| Lambda | Hiring a freelancer (pay per task, no monthly salary) |
| VPC | Your private gated community (isolated network) |
| IAM | Building security — who can enter which rooms |

---

## 3. Technical Working (Step-by-Step)

### AWS Global Infrastructure

```
┌──────────────────────────────────────────────────────┐
│              AWS GLOBAL INFRASTRUCTURE                │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Region: ap-south-1 (Mumbai)                         │
│  ├── AZ: ap-south-1a ──→ Data Center Cluster 1       │
│  ├── AZ: ap-south-1b ──→ Data Center Cluster 2       │
│  └── AZ: ap-south-1c ──→ Data Center Cluster 3       │
│                                                      │
│  Region: us-east-1 (N. Virginia)                     │
│  ├── AZ: us-east-1a                                  │
│  ├── AZ: us-east-1b                                  │
│  ├── AZ: us-east-1c                                  │
│  ├── AZ: us-east-1d                                  │
│  ├── AZ: us-east-1e                                  │
│  └── AZ: us-east-1f                                  │
│                                                      │
│  Each AZ: Independent power, cooling, networking     │
│  AZs connected: Low-latency private fiber links      │
│  Regions: Completely independent (for DR)            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Core Services by Category

```
┌───────────────────────────────────────────────────────────┐
│                   AWS CORE SERVICES MAP                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  COMPUTE:                                                 │
│  ├── EC2          Virtual servers (IaaS)                  │
│  ├── Lambda       Serverless functions (FaaS)             │
│  ├── ECS/EKS      Container orchestration                │
│  └── Fargate      Serverless containers                  │
│                                                           │
│  STORAGE:                                                 │
│  ├── S3           Object storage (files, images, backups) │
│  ├── EBS          Block storage (EC2 hard drives)         │
│  ├── EFS          Shared file system (NFS)                │
│  └── Glacier      Archive storage (cheap, slow retrieval) │
│                                                           │
│  DATABASE:                                                │
│  ├── RDS          Managed SQL (PostgreSQL, MySQL, etc.)   │
│  ├── DynamoDB     Managed NoSQL (key-value)               │
│  ├── ElastiCache  Managed Redis / Memcached               │
│  └── Aurora       High-performance MySQL/PostgreSQL       │
│                                                           │
│  NETWORKING:                                              │
│  ├── VPC          Private network                         │
│  ├── ALB/NLB      Load balancers                         │
│  ├── Route 53     DNS service                             │
│  ├── CloudFront   CDN                                     │
│  └── API Gateway  REST/WebSocket API management           │
│                                                           │
│  SECURITY:                                                │
│  ├── IAM          Users, roles, policies                  │
│  ├── KMS          Key management & encryption             │
│  ├── WAF          Web Application Firewall                │
│  └── Cognito      User authentication                     │
│                                                           │
│  MONITORING:                                              │
│  ├── CloudWatch   Logs, metrics, alarms                   │
│  ├── X-Ray        Distributed tracing                     │
│  └── CloudTrail   API activity audit logs                 │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### How Services Connect (Typical Web App)

```
User Request Flow:

 User ──→ Route 53 (DNS) ──→ CloudFront (CDN)
                                    │
                               ALB (Load Balancer)
                              /     |      \
                         EC2-1   EC2-2   EC2-3
                              \     |      /
                          ┌────────────────────┐
                          │   RDS (Primary)     │
                          │   + Read Replica    │
                          └────────────────────┘
                                    │
                          ┌────────────────────┐
                          │   ElastiCache       │
                          │   (Redis)           │
                          └────────────────────┘
                                    │
                          ┌────────────────────┐
                          │   S3 (Static files) │
                          └────────────────────┘
```

---

## 4. Where Used in Real Systems?

| Company | AWS Services Used |
|---|---|
| **Netflix** | EC2, S3, DynamoDB, SQS, Lambda, CloudFront |
| **Airbnb** | EC2, RDS, ElastiCache, S3, EMR |
| **Slack** | EC2, ALB, RDS, ElastiCache, S3 |
| **Hotstar** | EC2, CloudFront, DynamoDB, Lambda, MediaLive |
| **Zomato** | EC2, RDS, ElastiCache, SQS, S3 |

---

## 5. Practical Example

### Setting Up a Complete Web App Infrastructure
```javascript
const AWS = require('aws-sdk');

AWS.config.update({ region: 'ap-south-1' });

const ec2 = new AWS.EC2();
const s3 = new AWS.S3();
const rds = new AWS.RDS();

// 1. Create S3 bucket for static assets
async function createS3Bucket() {
  await s3.createBucket({
    Bucket: 'myapp-static-assets',
  }).promise();
  
  // Enable static website hosting
  await s3.putBucketWebsite({
    Bucket: 'myapp-static-assets',
    WebsiteConfiguration: {
      IndexDocument: { Suffix: 'index.html' },
      ErrorDocument: { Key: 'error.html' },
    },
  }).promise();
  
  console.log('S3 bucket created for static assets');
}

// 2. Launch EC2 instance for API server
async function launchEC2() {
  const params = {
    ImageId: 'ami-0c55b159cbfafe1f0', // Amazon Linux 2
    InstanceType: 't3.medium',
    MinCount: 1,
    MaxCount: 1,
    KeyName: 'my-key-pair',
    SecurityGroupIds: ['sg-0123456789abcdef0'],
    SubnetId: 'subnet-0123456789abcdef0',
    UserData: Buffer.from(`#!/bin/bash
      yum update -y
      curl -sL https://rpm.nodesource.com/setup_18.x | bash -
      yum install -y nodejs
      npm install -g pm2
      # Pull code and start app
      cd /home/ec2-user
      git clone https://github.com/myapp/api.git
      cd api && npm install
      pm2 start server.js --name api -i max
    `).toString('base64'),
    TagSpecifications: [{
      ResourceType: 'instance',
      Tags: [{ Key: 'Name', Value: 'api-server' }],
    }],
  };
  
  const result = await ec2.runInstances(params).promise();
  console.log('EC2 Instance:', result.Instances[0].InstanceId);
}

// 3. Create RDS PostgreSQL
async function createRDS() {
  const params = {
    DBInstanceIdentifier: 'myapp-db',
    DBInstanceClass: 'db.t3.medium',
    Engine: 'postgres',
    EngineVersion: '15.4',
    MasterUsername: 'admin',
    MasterUserPassword: process.env.DB_PASSWORD,
    AllocatedStorage: 100,
    MultiAZ: true, // High availability
    StorageType: 'gp3',
    VpcSecurityGroupIds: ['sg-db-security-group'],
    DBSubnetGroupName: 'myapp-db-subnet-group',
    BackupRetentionPeriod: 7,
    Tags: [{ Key: 'Environment', Value: 'production' }],
  };
  
  const result = await rds.createDBInstance(params).promise();
  console.log('RDS:', result.DBInstance.DBInstanceIdentifier);
}
```

### IAM Policy Example
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::myapp-uploads/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:123456789:table/sessions"
    }
  ]
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using root account for everything | Create IAM users/roles with least privilege |
| Deploying everything in one AZ | Spread across multiple AZs for high availability |
| Hardcoding credentials in code | Use IAM roles, Secrets Manager, or env variables |
| Not setting up billing alerts | Set CloudWatch billing alarms from day 1 |
| Using one big EC2 instead of scaling | Use Auto Scaling Groups + Load Balancers |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│               CORE AWS SERVICES                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Compute: EC2, Lambda, ECS, Fargate                  │
│  Storage: S3, EBS, EFS, Glacier                      │
│  Database: RDS, DynamoDB, ElastiCache, Aurora         │
│  Network: VPC, ALB, Route 53, CloudFront             │
│  Security: IAM, KMS, WAF, Cognito                    │
│  Monitor: CloudWatch, X-Ray, CloudTrail              │
│                                                      │
│  Start with: EC2 + RDS + S3 + ALB + CloudFront       │
│  Scale to: ECS/EKS + Aurora + DynamoDB + Lambda       │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **What's the difference between a Region and an Availability Zone?**
2. **When would you choose Lambda over EC2?**
3. **Your app stores user-uploaded images. Which AWS service and why?**
4. **Explain the difference between ALB and NLB.**
5. **Design the AWS architecture for an e-commerce startup.**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** A Region is a geographical area (e.g., ap-south-1 = Mumbai) containing multiple Availability Zones. An AZ is an isolated data center cluster within a region — separate power, cooling, and networking. AZs within a region are connected by low-latency fiber. Key point: AZ failure shouldn't affect other AZs. Region failure is extremely rare but for Disaster Recovery (DR), deploy across regions.

**2.** Choose Lambda when: (1) Workload is event-driven (file upload processing, API calls), (2) Traffic is unpredictable or spiky, (3) Execution time < 15 minutes, (4) You want zero server management, (5) Cost optimization for low-traffic apps (pay per invocation). Choose EC2 when: (1) Long-running processes, (2) Need full OS control, (3) Consistent high traffic (cheaper at scale), (4) Specific hardware requirements (GPU), (5) Applications that need persistent connections (WebSocket servers).

**3.** S3 (Simple Storage Service). Why: (1) Unlimited storage, (2) 99.999999999% (11 nines) durability, (3) Built-in CDN integration with CloudFront, (4) Lifecycle policies (move old images to Glacier), (5) Pre-signed URLs for secure direct uploads from browser. Setup: User uploads directly to S3 via pre-signed URL → Lambda triggers on upload for resizing → CloudFront serves images with caching.

**4.** ALB (Application Load Balancer): Layer 7 (HTTP/HTTPS), can route based on URL path, hostname, headers. Supports WebSocket, gRPC. Use for web apps, microservices. NLB (Network Load Balancer): Layer 4 (TCP/UDP), ultra-low latency, handles millions of requests/sec. Static IP support. Use for gaming servers, IoT, non-HTTP protocols. In practice: most web applications use ALB. NLB for TCP-level routing or extreme performance needs.

**5.** E-commerce AWS architecture: Frontend: S3 + CloudFront (static React app). DNS: Route 53. API: ALB → ECS Fargate (containerized Node.js services). Database: Aurora PostgreSQL (Multi-AZ) for orders, products, users. Cache: ElastiCache Redis (product catalog, sessions). Search: OpenSearch (product search). Storage: S3 (product images). Queue: SQS (order processing, email notifications). Auth: Cognito (user signup/login). Payments: Lambda (webhook processing). Monitoring: CloudWatch + X-Ray. Security: WAF on ALB, VPC with private subnets for DB/cache.

</details>

---

*Next: [02-compute-ec2-ecs-lambda.md](./02-compute-ec2-ecs-lambda.md)*
