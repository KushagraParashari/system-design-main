# 🖥️ Compute: EC2, ECS & Lambda

---

## 1. Simple Explanation (Beginner Level)

AWS gives you three ways to run code — choose based on how much control vs convenience you want:

```
EC2:     You rent a full computer (virtual machine)
         You manage OS, patches, scaling, everything
         
ECS:     You give AWS your Docker containers
         AWS runs them, you manage cluster settings
         
Lambda:  You give AWS just a function
         AWS runs it only when triggered, charges per millisecond
```

---

## 2. Real-World Analogy

| Compute | Analogy |
|---|---|
| **EC2** | Renting an apartment — you furnish it, maintain it, pay monthly |
| **ECS (EC2 launch)** | Co-working space — desks are ready, you bring your laptop (container) |
| **ECS Fargate** | Hotel room — everything is managed, just check in and use it |
| **Lambda** | Food truck — you cook (run) only when a customer (event) arrives, zero cost otherwise |

---

## 3. Technical Working (Step-by-Step)

### Comparison

| Feature | EC2 | ECS/Fargate | Lambda |
|---|---|---|---|
| **Unit** | Virtual machine | Container | Function |
| **Startup time** | Minutes | Seconds | Milliseconds (warm) |
| **Max runtime** | Unlimited | Unlimited | 15 minutes |
| **Scaling** | Manual / ASG | Service auto-scaling | Automatic (1000 concurrent) |
| **Pricing** | Per hour/second | Per task vCPU + memory | Per invocation + duration |
| **OS access** | Full root | Container level | None |
| **Use case** | Full control, legacy apps | Microservices, Docker | Event-driven, APIs, glue |
| **Cold start** | N/A | Minimal | 100ms-2s (init) |

### Architecture Patterns

```
┌────────────────────────────────────────────────────────┐
│           WHEN TO USE WHAT                              │
├────────────────────────────────────────────────────────┤
│                                                        │
│  EC2:                                                  │
│  ├── Monolithic apps not yet containerized              │
│  ├── GPU workloads (ML training)                       │
│  ├── Custom OS/kernel requirements                     │
│  ├── Sustained high-traffic (cheaper than Lambda)      │
│  └── Stateful applications                             │
│                                                        │
│  ECS/Fargate:                                          │
│  ├── Microservices architecture                        │
│  ├── Docker-based deployments                          │
│  ├── Consistent environments (dev = prod)              │
│  ├── Blue/green deployments                            │
│  └── Long-running services with scaling                │
│                                                        │
│  Lambda:                                               │
│  ├── API endpoints (via API Gateway)                   │
│  ├── File processing (S3 triggers)                     │
│  ├── Scheduled tasks (cron jobs)                       │
│  ├── Event processing (SQS, SNS, Kinesis)              │
│  └── Low-traffic or spiky workloads                    │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### ECS Architecture Deep Dive

```
┌──────────────────────────────────────────────────────┐
│                ECS ARCHITECTURE                       │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ECS Cluster                                         │
│  ├── Service: user-api (desired: 3 tasks)            │
│  │   ├── Task 1 ──→ Container: node-api:v2           │
│  │   ├── Task 2 ──→ Container: node-api:v2           │
│  │   └── Task 3 ──→ Container: node-api:v2           │
│  │                                                   │
│  ├── Service: order-api (desired: 2 tasks)           │
│  │   ├── Task 1 ──→ Container: order-api:v1          │
│  │   └── Task 2 ──→ Container: order-api:v1          │
│  │                                                   │
│  └── Service: worker (desired: 1 task)               │
│      └── Task 1 ──→ Container: worker:v3             │
│                                                      │
│  Launch Types:                                       │
│  ├── EC2: You manage the instances (cheaper)         │
│  └── Fargate: AWS manages infra (simpler)            │
│                                                      │
│  ALB routes /users → user-api service                │
│  ALB routes /orders → order-api service              │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Lambda Execution Model

```
Cold Start vs Warm Start:

First invocation (Cold):
┌─────────┬──────────┬─────────────┬──────────┐
│ Download│ Create   │ Initialize  │ Execute  │
│ Code    │Container │ Runtime/Deps│ Function │
│ ~100ms  │ ~200ms   │ ~500ms      │ ~50ms    │
└─────────┴──────────┴─────────────┴──────────┘
Total: ~850ms

Subsequent (Warm — container reused):
┌──────────┐
│ Execute  │
│ Function │
│ ~50ms    │
└──────────┘
Total: ~50ms

Tip: Keep Lambda warm with Provisioned Concurrency
```

---

## 4. Where Used in Real Systems?

| Company | Compute Choice | Why |
|---|---|---|
| **Netflix** | EC2 (custom AMIs) | Full control, GPU encoding, massive scale |
| **Figma** | ECS Fargate | Microservices, Docker-based, auto-scaling |
| **Coca-Cola** | Lambda | Vending machine events — spiky, pay-per-use |
| **iRobot (Roomba)** | Lambda | IoT events from millions of devices |
| **Uber** | EC2 + ECS | High-throughput services, persistent connections |

---

## 5. Practical Example

### EC2 — Launch & Configure
```bash
# Launch EC2 with User Data
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t3.medium \
  --key-name my-keypair \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --user-data file://startup.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=api-server}]'
```

### ECS Fargate — Task Definition + Service
```json
{
  "family": "user-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [
    {
      "name": "user-api",
      "image": "123456789.dkr.ecr.ap-south-1.amazonaws.com/user-api:latest",
      "portMappings": [{ "containerPort": 3000, "protocol": "tcp" }],
      "environment": [
        { "name": "NODE_ENV", "value": "production" },
        { "name": "DB_HOST", "value": "mydb.cluster-xyz.ap-south-1.rds.amazonaws.com" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/user-api",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

### Lambda — API with Node.js
```javascript
// handler.js — Lambda function for REST API
exports.handler = async (event) => {
  const { httpMethod, pathParameters, body } = event;
  
  switch (httpMethod) {
    case 'GET':
      return await getUser(pathParameters.id);
    case 'POST':
      return await createUser(JSON.parse(body));
    default:
      return { statusCode: 405, body: 'Method Not Allowed' };
  }
};

async function getUser(id) {
  const AWS = require('aws-sdk');
  const dynamodb = new AWS.DynamoDB.DocumentClient();
  
  const result = await dynamodb.get({
    TableName: 'users',
    Key: { id },
  }).promise();
  
  if (!result.Item) {
    return { statusCode: 404, body: JSON.stringify({ error: 'Not found' }) };
  }
  
  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(result.Item),
  };
}

async function createUser(data) {
  const AWS = require('aws-sdk');
  const dynamodb = new AWS.DynamoDB.DocumentClient();
  const { v4: uuid } = require('uuid');
  
  const user = { id: uuid(), ...data, createdAt: new Date().toISOString() };
  
  await dynamodb.put({
    TableName: 'users',
    Item: user,
  }).promise();
  
  return {
    statusCode: 201,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user),
  };
}
```

### Lambda with S3 Trigger (Image Resizing)
```javascript
const AWS = require('aws-sdk');
const sharp = require('sharp');

const s3 = new AWS.S3();

exports.handler = async (event) => {
  const bucket = event.Records[0].s3.bucket.name;
  const key = event.Records[0].s3.object.key;
  
  // Skip if already a thumbnail
  if (key.startsWith('thumbnails/')) return;
  
  // Download original image
  const original = await s3.getObject({ Bucket: bucket, Key: key }).promise();
  
  // Resize to thumbnail
  const thumbnail = await sharp(original.Body)
    .resize(200, 200, { fit: 'cover' })
    .jpeg({ quality: 80 })
    .toBuffer();
  
  // Upload thumbnail
  await s3.putObject({
    Bucket: bucket,
    Key: `thumbnails/${key}`,
    Body: thumbnail,
    ContentType: 'image/jpeg',
  }).promise();
  
  console.log(`Thumbnail created: thumbnails/${key}`);
};
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Running cron jobs on EC2 | Use Lambda + EventBridge (scheduled) |
| Monolith on Lambda | Lambda is for small functions; use ECS for monoliths |
| Not using Fargate for new projects | Fargate removes EC2 management overhead — start here |
| Lambda with VPC (slow cold starts) | Keep Lambda outside VPC unless it needs DB access |
| Not setting Lambda memory properly | More memory = more CPU. Often faster AND cheaper |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│        EC2 vs ECS vs LAMBDA                           │
├──────────────────────────────────────────────────────┤
│                                                      │
│  EC2: Full VM. You manage everything.                │
│       Best for: legacy apps, GPU, full control       │
│                                                      │
│  ECS/Fargate: Docker containers managed by AWS.      │
│       Best for: microservices, consistent deploys    │
│                                                      │
│  Lambda: Single function, event-triggered.           │
│       Best for: APIs, file processing, cron jobs     │
│                                                      │
│  Cost order (at scale):                              │
│  EC2 Reserved < Fargate < Lambda < EC2 On-Demand     │
│                                                      │
│  Startup recommendation: Start with Fargate          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Your startup serves 10 requests/day but each takes 30 seconds of CPU. EC2 or Lambda? Why?**
2. **Explain cold start in Lambda. How do you mitigate it?**
3. **When would ECS on EC2 be better than Fargate?**
4. **Design the compute architecture for a video processing pipeline.**
5. **A Lambda function times out after 15 minutes. What are your options?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Lambda. At 10 requests/day, EC2 wastes money running 24/7 (~$30/month for t3.medium). Lambda cost: 10 × 30s × 1024MB memory = 300 seconds/day = ~$0.15/month. Lambda is 200x cheaper for this workload. Rule: if traffic is low or spiky, Lambda wins. If traffic is consistently high (>1M requests/day), EC2 or Fargate becomes cheaper.

**2.** Cold start occurs when Lambda creates a new execution environment: downloading code, starting runtime, initializing dependencies. Duration: 100ms-2s depending on language and package size. Mitigation: (1) Provisioned Concurrency — pre-warms N instances ($$$), (2) Keep functions small (smaller deployment package), (3) Use Node.js/Python over Java/C# (faster init), (4) Move initialization outside handler (runs once per container), (5) Avoid VPC unless necessary (adds ENI creation time), (6) Use Lambda SnapStart (Java) or lazy-loading.

**3.** ECS on EC2 is better than Fargate when: (1) You have Reserved Instances or Savings Plans — significantly cheaper, (2) You need GPU instances (Fargate doesn't support GPUs), (3) You need specific instance types (high-memory, compute-optimized), (4) Workloads with consistent high utilization (Fargate has markup over raw EC2), (5) You need to run daemonsets or sidecar containers that need host-level access. Otherwise, Fargate is simpler and recommended for most workloads.

**4.** Video processing pipeline: (1) Upload: S3 pre-signed URL for direct browser upload, (2) Trigger: S3 event → Lambda (validate file, create job), (3) Transcode: ECS Fargate tasks with high CPU (multiple resolutions: 360p, 720p, 1080p) or AWS MediaConvert, (4) Storage: S3 for output files, (5) CDN: CloudFront for delivery, (6) Metadata: DynamoDB for video metadata, processing status, (7) Notification: SNS/SQS when processing complete. Why not Lambda? Video transcoding takes >15 minutes and needs more than 10GB memory.

**5.** If Lambda hits 15-minute limit: (1) Break into smaller steps — use Step Functions to orchestrate multiple Lambdas, (2) Move to ECS Fargate (no time limit), (3) Optimize the function — parallelize, reduce work, use streaming, (4) Use Step Functions Map state for parallel processing, (5) Offload heavy work to AWS Batch (for batch processing jobs), (6) If it's data processing, consider EMR or Glue. The Step Functions approach is most common — each step is a Lambda with its own 15-minute budget, and state is passed between steps.

</details>

---

*Next: [03-databases-rds-dynamo-aurora.md](./03-databases-rds-dynamo-aurora.md)*
