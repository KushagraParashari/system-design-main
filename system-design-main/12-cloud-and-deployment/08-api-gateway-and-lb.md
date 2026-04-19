# 🚪 API Gateway & Load Balancers (AWS)

---

## 1. Simple Explanation (Beginner Level)

**API Gateway** is the front door to your APIs — it handles authentication, rate limiting, request routing, and throttling before your request reaches the backend.

**Load Balancer** distributes traffic across multiple servers so no single server gets overwhelmed.

```
Without:
  User ──→ Your Single Server (crashes under load)

With API Gateway + Load Balancer:
  User ──→ API Gateway (auth, throttle, transform)
              │
              └──→ Load Balancer
                    ├──→ Server 1
                    ├──→ Server 2
                    └──→ Server 3
```

---

## 2. Real-World Analogy

| Component | Analogy |
|---|---|
| **API Gateway** | Hotel reception — checks your ID, tells you which floor to go, limits visitors per hour |
| **ALB** | Traffic police at an intersection — directs cars to different lanes based on destination |
| **NLB** | Highway toll booth — just counts and lets through as fast as possible |

---

## 3. Technical Working (Step-by-Step)

### AWS API Gateway Types

| Feature | REST API | HTTP API | WebSocket API |
|---|---|---|---|
| **Protocol** | REST | REST/HTTP | WebSocket |
| **Cost** | $3.50/million | $1.00/million | $1.00/million + connection |
| **Auth** | IAM, Cognito, Lambda | IAM, Cognito, JWT | IAM, Lambda |
| **Caching** | ✅ Built-in | ❌ | ❌ |
| **Throttling** | ✅ | ✅ | ✅ |
| **Request transform** | ✅ VTL templates | ❌ | ❌ |
| **Use case** | Full-featured APIs | Simple, fast APIs | Chat, real-time |

### API Gateway Architecture

```
┌──────────────────────────────────────────────────────────┐
│              API GATEWAY FLOW                             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Client Request                                          │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────┐                                         │
│  │ API Gateway  │                                        │
│  │             │                                         │
│  │ 1. Auth     │──→ Cognito / Lambda Authorizer          │
│  │ 2. Throttle │──→ 10,000 req/sec default               │
│  │ 3. Cache    │──→ Return cached response if hit         │
│  │ 4. Transform│──→ Map request to backend format         │
│  │ 5. Route    │──→ Send to correct backend               │
│  └─────────────┘                                         │
│       │                                                  │
│       ▼                                                  │
│  Integration Targets:                                    │
│  ├── Lambda Function                                     │
│  ├── HTTP Backend (ALB, EC2, external API)               │
│  ├── AWS Service (DynamoDB, S3, SQS directly)            │
│  └── Mock (return static response)                       │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### AWS Load Balancer Types

```
┌──────────────────────────────────────────────────────────┐
│         ALB vs NLB vs GWLB                               │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ALB (Application Load Balancer) — Layer 7:              │
│  ├── HTTP/HTTPS/gRPC/WebSocket                           │
│  ├── Path-based routing (/api → service A)               │
│  ├── Host-based routing (api.example.com → service A)    │
│  ├── SSL termination                                     │
│  ├── Sticky sessions                                     │
│  └── ~400ms added latency                                │
│                                                          │
│  NLB (Network Load Balancer) — Layer 4:                  │
│  ├── TCP/UDP/TLS                                         │
│  ├── Ultra-low latency (~100µs)                          │
│  ├── Millions of requests/sec                            │
│  ├── Static IP / Elastic IP support                      │
│  ├── Preserves source IP                                 │
│  └── No content-based routing                            │
│                                                          │
│  GWLB (Gateway Load Balancer) — Layer 3:                 │
│  ├── For network appliances (firewalls, IDS)             │
│  └── Transparent to traffic                              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### ALB Path-Based Routing

```
                    Internet
                       │
                  ┌────┴────┐
                  │   ALB   │
                  └────┬────┘
                       │
         ┌─────────────┼─────────────┐
         │             │             │
    /api/users    /api/orders    /api/payments
         │             │             │
    ┌────┴────┐   ┌────┴────┐   ┌────┴────┐
    │ User    │   │ Order   │   │ Payment │
    │ Service │   │ Service │   │ Service │
    │ (ECS)   │   │ (ECS)   │   │ (ECS)   │
    └─────────┘   └─────────┘   └─────────┘
```

---

## 4. Where Used in Real Systems?

| Company | Setup |
|---|---|
| **Netflix** | API Gateway (Zuul) → ALB → EC2/ECS microservices |
| **Uber** | Custom API Gateway → NLB (gRPC, high throughput) |
| **Stripe** | API Gateway with strict rate limiting per API key |
| **AWS itself** | Every AWS API uses API Gateway internally |
| **Hotstar** | API Gateway + ALB for millions of concurrent IPL viewers |

---

## 5. Practical Example

### API Gateway with Lambda
```javascript
// serverless.yml (Serverless Framework)
// Automatically creates API Gateway + Lambda integration

/*
service: my-api

provider:
  name: aws
  runtime: nodejs18.x
  region: ap-south-1

functions:
  getUser:
    handler: handlers/user.get
    events:
      - httpApi:
          path: /users/{id}
          method: GET
          
  createUser:
    handler: handlers/user.create
    events:
      - httpApi:
          path: /users
          method: POST
          authorizer:
            name: jwtAuth
            
  authorizer:
    jwtAuth:
      type: jwt
      identitySource: $request.header.Authorization
      issuerUrl: https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_xxxxx
      audience:
        - my-app-client-id
*/

// handlers/user.js
const AWS = require('aws-sdk');
const dynamodb = new AWS.DynamoDB.DocumentClient();

module.exports.get = async (event) => {
  const { id } = event.pathParameters;
  
  const result = await dynamodb.get({
    TableName: 'users',
    Key: { id },
  }).promise();
  
  if (!result.Item) {
    return { statusCode: 404, body: JSON.stringify({ error: 'User not found' }) };
  }
  
  return {
    statusCode: 200,
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'max-age=60', // API Gateway can cache this
    },
    body: JSON.stringify(result.Item),
  };
};

module.exports.create = async (event) => {
  const body = JSON.parse(event.body);
  const user = {
    id: require('crypto').randomUUID(),
    ...body,
    createdAt: new Date().toISOString(),
  };
  
  await dynamodb.put({ TableName: 'users', Item: user }).promise();
  
  return { statusCode: 201, body: JSON.stringify(user) };
};
```

### ALB Setup with Target Groups
```javascript
const AWS = require('aws-sdk');
const elbv2 = new AWS.ELBv2({ region: 'ap-south-1' });

async function createALB() {
  // 1. Create ALB
  const alb = await elbv2.createLoadBalancer({
    Name: 'myapp-alb',
    Subnets: ['subnet-public-1a', 'subnet-public-1b'],
    SecurityGroups: ['sg-alb-public'],
    Scheme: 'internet-facing',
    Type: 'application',
  }).promise();
  
  const albArn = alb.LoadBalancers[0].LoadBalancerArn;
  
  // 2. Create target groups for each microservice
  const userTG = await elbv2.createTargetGroup({
    Name: 'user-service-tg',
    Protocol: 'HTTP',
    Port: 3000,
    VpcId: 'vpc-0123456789',
    TargetType: 'ip',        // For Fargate
    HealthCheckPath: '/health',
    HealthCheckIntervalSeconds: 15,
    HealthyThresholdCount: 2,
    UnhealthyThresholdCount: 3,
  }).promise();
  
  const orderTG = await elbv2.createTargetGroup({
    Name: 'order-service-tg',
    Protocol: 'HTTP',
    Port: 3001,
    VpcId: 'vpc-0123456789',
    TargetType: 'ip',
    HealthCheckPath: '/health',
  }).promise();
  
  // 3. Create HTTPS listener with path-based rules
  const listener = await elbv2.createListener({
    LoadBalancerArn: albArn,
    Protocol: 'HTTPS',
    Port: 443,
    Certificates: [{ CertificateArn: 'arn:aws:acm:...:certificate/...' }],
    DefaultActions: [{ Type: 'fixed-response', FixedResponseConfig: {
      StatusCode: '404', ContentType: 'application/json',
      MessageBody: '{"error": "Not Found"}',
    }}],
  }).promise();
  
  // 4. Path-based routing rules
  await elbv2.createRule({
    ListenerArn: listener.Listeners[0].ListenerArn,
    Priority: 1,
    Conditions: [{ Field: 'path-pattern', Values: ['/api/users*'] }],
    Actions: [{ Type: 'forward', TargetGroupArn: userTG.TargetGroups[0].TargetGroupArn }],
  }).promise();
  
  await elbv2.createRule({
    ListenerArn: listener.Listeners[0].ListenerArn,
    Priority: 2,
    Conditions: [{ Field: 'path-pattern', Values: ['/api/orders*'] }],
    Actions: [{ Type: 'forward', TargetGroupArn: orderTG.TargetGroups[0].TargetGroupArn }],
  }).promise();
  
  console.log('ALB created with path-based routing');
}
```

### Lambda Authorizer for API Gateway
```javascript
// Custom authorizer — validates JWT and returns IAM policy
exports.handler = async (event) => {
  const token = event.authorizationToken?.replace('Bearer ', '');
  
  if (!token) {
    throw new Error('Unauthorized');
  }
  
  try {
    const jwt = require('jsonwebtoken');
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    return {
      principalId: decoded.sub,
      policyDocument: {
        Version: '2012-10-17',
        Statement: [{
          Action: 'execute-api:Invoke',
          Effect: 'Allow',
          Resource: event.methodArn,
        }],
      },
      context: {
        userId: decoded.sub,
        role: decoded.role,
      },
    };
  } catch (err) {
    throw new Error('Unauthorized');
  }
};
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using REST API Gateway when HTTP API is sufficient | HTTP API is 70% cheaper and faster for simple APIs |
| Not setting up API Gateway throttling | Set per-route throttling to protect backends |
| Using ALB for TCP/non-HTTP traffic | Use NLB for TCP, UDP, or gRPC passthrough |
| Putting API Gateway + ALB + API Gateway | Don't chain gateways — pick one pattern |
| No health checks on target groups | Configure proper health checks with correct paths |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────┐
│       API GATEWAY & LOAD BALANCERS                    │
├──────────────────────────────────────────────────────┤
│                                                      │
│  API Gateway: Auth, throttle, cache, route            │
│  ├── REST API: Full-featured, $3.50/M                │
│  ├── HTTP API: Simple, $1.00/M (prefer this)         │
│  └── WebSocket: Real-time connections                │
│                                                      │
│  Load Balancers:                                     │
│  ├── ALB: HTTP/HTTPS, path routing (most apps)       │
│  ├── NLB: TCP/UDP, ultra-low latency                 │
│  └── GWLB: Network appliances                        │
│                                                      │
│  Pattern:                                            │
│  API Gateway → Lambda (serverless)                   │
│  OR                                                  │
│  ALB → ECS/EC2 (containers/VMs)                      │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **API Gateway vs ALB — when do you use each?**
2. **What is a Lambda Authorizer and when is it better than Cognito?**
3. **Design the gateway layer for a food delivery app with 5 microservices.**
4. **What happens when API Gateway throttles a request?**
5. **NLB preserves source IP but ALB doesn't by default. Why does this matter?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** API Gateway: when you need auth, throttling, caching, request transformation, usage plans (API keys), and direct Lambda integration. Best for serverless architectures. ALB: when you already have ECS/EC2 backends, need simple path/host-based routing, want lower cost at high traffic ($0.008/LCU-hour vs API Gateway per-request pricing), or need WebSocket/gRPC passthrough. Combined pattern: API Gateway for external-facing APIs (auth/throttle), ALB for internal service-to-service routing.

**2.** Lambda Authorizer is a custom Lambda function that validates tokens and returns an IAM policy. Better than Cognito when: (1) Using third-party identity providers not supported by Cognito, (2) Need custom authorization logic (check database, validate business rules), (3) Token format is non-standard, (4) Need to enrich the request with user context (role, permissions). Cognito is better when: (1) Standard OAuth2/OIDC flows, (2) Don't want to manage auth code, (3) Need built-in user signup/login, (4) Simple JWT validation. Lambda Authorizer results can be cached (up to 3600s) to avoid calling Lambda on every request.

**3.** Food delivery gateway design: External API Gateway (HTTP API): handles customer app requests, JWT auth via Cognito, rate limiting (100 req/s per user). Internal ALB: routes between microservices. Path routing: /api/users → User Service (ECS), /api/restaurants → Restaurant Service (ECS), /api/orders → Order Service (ECS), /api/delivery → Delivery Service (ECS), /api/payments → Payment Service (ECS). WebSocket API Gateway: for real-time order tracking (delivery partner GPS updates). Add: WAF on API Gateway for DDoS protection, CloudFront in front for caching restaurant menus.

**4.** When API Gateway throttles: (1) Client receives HTTP 429 (Too Many Requests) with `Retry-After` header, (2) Default limits: 10,000 requests/second, 5,000 burst, (3) You can set per-stage, per-method, per-API-key throttling, (4) Usage plans allow different tiers (free: 100/day, premium: 10,000/day), (5) Throttled requests are NOT forwarded to backend — protecting your services, (6) Client should implement exponential backoff retry.

**5.** ALB terminates the TCP connection and creates a new one to the backend — the backend sees ALB's IP, not the client's. To get client IP, use `X-Forwarded-For` header. NLB operates at Layer 4 — it passes through the original TCP connection, so backend sees the actual client IP in the socket. This matters for: (1) IP-based rate limiting/blocking — if you see ALB's IP, you can't rate-limit individual clients, (2) Logging and analytics — need real client IP, (3) IP allowlisting — security rules based on source IP, (4) Geo-routing — need client location from IP. Solution with ALB: always read `X-Forwarded-For` header in your application code.

</details>

---

*Next: [05-s3-cloudfront.md](./05-s3-cloudfront.md)*
