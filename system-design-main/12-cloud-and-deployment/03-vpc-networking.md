# 🔒 VPC & Cloud Networking

---

## 1. Simple Explanation (Beginner Level)

A **VPC (Virtual Private Cloud)** is your own private, isolated network inside the cloud. It's like having your own building inside a shared office complex — you control who enters, which rooms connect, and what goes in/out.

```
AWS Cloud (Shared Infrastructure):
┌───────────────────────────────────────────┐
│                                           │
│  ┌─── Your VPC (10.0.0.0/16) ──────┐    │
│  │  Your private isolated network    │    │
│  │  Only YOU control access          │    │
│  │                                   │    │
│  │  ┌─ Public Subnet ─┐             │    │
│  │  │ Web servers      │←── Internet │    │
│  │  └──────────────────┘             │    │
│  │  ┌─ Private Subnet ┐             │    │
│  │  │ Database, Redis  │ (no internet)│   │
│  │  └──────────────────┘             │    │
│  └───────────────────────────────────┘    │
│                                           │
│  ┌─── Other Company's VPC ──────────┐    │
│  │  (completely isolated from yours) │    │
│  └───────────────────────────────────┘    │
└───────────────────────────────────────────┘
```

---

## 2. Real-World Analogy

**Office building:**

| Office Building | VPC |
|---|---|
| Your office floor | VPC |
| Reception desk | Internet Gateway |
| Different departments (HR, Eng) | Subnets |
| Key card access | Security Groups |
| Front desk facing lobby (public) | Public subnet |
| Server room (restricted) | Private subnet |
| Fire exit (outbound only) | NAT Gateway |
| Security guard rules | Network ACLs |

---

## 3. Technical Working (Step-by-Step)

### VPC Architecture

```
┌──── VPC: 10.0.0.0/16 (65,536 IPs) ─────────────────────┐
│                                                          │
│  Region: ap-south-1 (Mumbai)                             │
│                                                          │
│  ┌── AZ: ap-south-1a ──────────────────────────────┐    │
│  │                                                  │    │
│  │  Public Subnet: 10.0.1.0/24 (256 IPs)           │    │
│  │  ┌────────┐  ┌────────┐                         │    │
│  │  │ Web-1  │  │ Web-2  │  ← Internet Gateway     │    │
│  │  │ (EC2)  │  │ (EC2)  │     (public access)     │    │
│  │  └────────┘  └────────┘                         │    │
│  │                                                  │    │
│  │  Private Subnet: 10.0.10.0/24 (256 IPs)         │    │
│  │  ┌────────┐  ┌────────┐                         │    │
│  │  │ DB     │  │ Redis  │  ← NO internet access   │    │
│  │  │ (RDS)  │  │        │     (protected)          │    │
│  │  └────────┘  └────────┘                         │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  ┌── AZ: ap-south-1b (duplicate for HA) ────────────┐   │
│  │  Public Subnet: 10.0.2.0/24                      │   │
│  │  Private Subnet: 10.0.20.0/24                     │   │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Security Groups vs NACLs

```
Security Groups (Instance-level firewall):
┌────────────────────────────────────────────┐
│ Web Server Security Group                  │
│                                            │
│ Inbound:                                   │
│  ├── TCP 80 (HTTP)   from 0.0.0.0/0       │
│  ├── TCP 443 (HTTPS) from 0.0.0.0/0       │
│  └── TCP 22 (SSH)    from 10.0.0.0/16     │
│                                            │
│ Outbound:                                  │
│  └── All traffic     to 0.0.0.0/0         │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│ Database Security Group                    │
│                                            │
│ Inbound:                                   │
│  └── TCP 5432 (PostgreSQL) from sg-web     │
│       (ONLY web servers can connect!)      │
│                                            │
│ Outbound:                                  │
│  └── None (DB doesn't initiate outbound)   │
└────────────────────────────────────────────┘

Security Group: Stateful (return traffic auto-allowed)
NACL: Stateless (must explicitly allow return traffic)
NACL: Subnet-level, Security Group: Instance-level
```

### NAT Gateway

```
Problem: Private subnet servers need to download
         packages (npm install) but should NOT be
         accessible from internet.

Solution: NAT Gateway

Internet ← NAT Gateway ← Private Subnet
  (outbound OK)              (inbound blocked)

Private server: "npm install express"
    │
    ▼ (outbound via NAT)
NAT Gateway (in public subnet)
    │
    ▼
Internet → downloads package → NAT → Private server

Internet → tries to reach private server
    │
    ✗ BLOCKED (NAT only allows outbound)
```

---

## 4. Where Used in Real Systems?

| System | VPC Use |
|---|---|
| **Any production app** | VPC isolates your infrastructure from others |
| **Banking** | Strict private subnets, no internet access for DB |
| **Healthcare** | HIPAA-compliant VPC with encryption everywhere |
| **Multi-tier apps** | Web → public subnet, API → private, DB → private |
| **Microservices** | Service mesh within VPC, internal ALB routing |

---

## 5. Practical Example

### VPC Setup with AWS SDK
```javascript
const AWS = require('aws-sdk');
const ec2 = new AWS.EC2({ region: 'ap-south-1' });

async function createProductionVPC() {
  // 1. Create VPC
  const vpc = await ec2.createVpc({
    CidrBlock: '10.0.0.0/16',
    TagSpecifications: [{ ResourceType: 'vpc', Tags: [{ Key: 'Name', Value: 'production-vpc' }] }],
  }).promise();
  const vpcId = vpc.Vpc.VpcId;

  // 2. Create Internet Gateway
  const igw = await ec2.createInternetGateway({}).promise();
  await ec2.attachInternetGateway({
    InternetGatewayId: igw.InternetGateway.InternetGatewayId,
    VpcId: vpcId,
  }).promise();

  // 3. Create Subnets
  const publicSubnet = await ec2.createSubnet({
    VpcId: vpcId, CidrBlock: '10.0.1.0/24', AvailabilityZone: 'ap-south-1a',
  }).promise();

  const privateSubnet = await ec2.createSubnet({
    VpcId: vpcId, CidrBlock: '10.0.10.0/24', AvailabilityZone: 'ap-south-1a',
  }).promise();

  // 4. Security Group for web servers
  const webSG = await ec2.createSecurityGroup({
    GroupName: 'web-sg', Description: 'Web servers', VpcId: vpcId,
  }).promise();

  await ec2.authorizeSecurityGroupIngress({
    GroupId: webSG.GroupId,
    IpPermissions: [
      { IpProtocol: 'tcp', FromPort: 443, ToPort: 443, IpRanges: [{ CidrIp: '0.0.0.0/0' }] },
      { IpProtocol: 'tcp', FromPort: 80, ToPort: 80, IpRanges: [{ CidrIp: '0.0.0.0/0' }] },
    ],
  }).promise();

  // 5. Security Group for DB (only accessible from web-sg)
  const dbSG = await ec2.createSecurityGroup({
    GroupName: 'db-sg', Description: 'Database', VpcId: vpcId,
  }).promise();

  await ec2.authorizeSecurityGroupIngress({
    GroupId: dbSG.GroupId,
    IpPermissions: [{
      IpProtocol: 'tcp', FromPort: 5432, ToPort: 5432,
      UserIdGroupPairs: [{ GroupId: webSG.GroupId }], // Only web servers!
    }],
  }).promise();

  console.log('VPC created:', vpcId);
  return { vpcId, publicSubnet: publicSubnet.Subnet.SubnetId, privateSubnet: privateSubnet.Subnet.SubnetId };
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Database in public subnet | Always put DB in private subnet |
| SSH open to 0.0.0.0/0 | SSH only from VPN/bastion host IP |
| One big subnet for everything | Separate public/private subnets per AZ |
| Security Group allowing all inbound | Least privilege — only needed ports |
| No NAT Gateway for private instances | Private servers need NAT for outbound (updates, packages) |

---

## 7. Quick Summary

```
┌─────────────────────────────────────────────────────────┐
│            VPC & CLOUD NETWORKING                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  VPC = Your isolated private network in the cloud       │
│                                                         │
│  Public Subnet: Internet-facing (web servers, LB)       │
│  Private Subnet: No internet (DB, Redis, internal API)  │
│                                                         │
│  Security Groups: Instance-level firewall (stateful)    │
│  NACLs: Subnet-level firewall (stateless)               │
│  NAT Gateway: Outbound internet for private subnet      │
│  Internet Gateway: Inbound/outbound for public subnet   │
│                                                         │
│  Rule: DB should NEVER be in public subnet              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Why should databases ALWAYS be in a private subnet?**
2. **What's the difference between Security Groups and NACLs?**
3. **Your private server needs to run `npm install`. How does it access the internet?**
4. **Design a VPC architecture for a 3-tier app (web, API, database) across 2 AZs.**
5. **How does VPC Peering work and when would you use it?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** Databases contain your most sensitive data. Public subnet = publicly routable IP = any attacker on the internet can attempt to connect. Even with strong passwords, you're exposing attack surface (port scanning, brute force, zero-day exploits). Private subnet: DB has no public IP, only accessible from within the VPC. Even if someone knows the IP, they can't reach it from outside.

**2.** Security Groups: (1) Instance-level, (2) Stateful — if you allow inbound, return traffic auto-allowed, (3) Only allow rules (no deny), (4) Evaluated together. NACLs: (1) Subnet-level, (2) Stateless — must explicitly allow return traffic, (3) Support allow AND deny rules, (4) Rules processed in order. Best practice: Use Security Groups for fine-grained control, NACLs as a secondary defense layer.

**3.** NAT Gateway: Place it in a public subnet. Route table for private subnet: 0.0.0.0/0 → NAT Gateway. The NAT translates the private IP to its public IP for outbound traffic, and routes responses back. The private server can download packages, but nothing from the internet can initiate a connection to it.

**4.** 3-tier VPC:
```
VPC: 10.0.0.0/16
AZ-a:  Public 10.0.1.0/24 (ALB, NAT)
       Private 10.0.10.0/24 (API servers)
       Private 10.0.100.0/24 (DB primary)
AZ-b:  Public 10.0.2.0/24 (ALB, NAT)
       Private 10.0.20.0/24 (API servers)
       Private 10.0.200.0/24 (DB replica)
Internet → ALB (public) → API (private) → DB (private)
```

**5.** VPC Peering: Connects two VPCs (even across accounts/regions) so they can communicate using private IPs. Use cases: (1) Microservices in separate VPCs for isolation, (2) Shared services VPC (logging, monitoring) connected to all app VPCs, (3) Multi-account setup (dev VPC ↔ shared services VPC). Traffic stays on AWS backbone, never touches public internet.

</details>

---

*Next: [06-ddos-protection.md](./06-ddos-protection.md)*
