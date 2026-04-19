# 🏰 Zero Trust Architecture

---

## 1. Simple Explanation

Zero Trust means **"never trust, always verify"**. Traditional security puts a firewall around the network (castle-and-moat). Zero Trust assumes the network is already compromised — every request must prove its identity and authorization, regardless of where it comes from.

```
TRADITIONAL (Castle & Moat):    ZERO TRUST:
  Outside = untrusted            Everything = untrusted
  Inside firewall = trusted      Every request must authenticate
  VPN = you're "inside"          No implicit trust from location
```

---

## 2. Real-World Analogy

**Traditional**: Airport security is at the entrance. Once you're past security, you can go anywhere in the terminal. **Zero Trust**: Every gate checks your boarding pass AND ID again. Even if you're already in the terminal, you prove who you are at every step.

---

## 3. Technical Deep Dive

### Core Principles

```
1. VERIFY EXPLICITLY
   Authenticate and authorize every request.
   Use all available signals: identity, device, location, behavior.

2. LEAST PRIVILEGE ACCESS
   Grant minimum permissions needed, just-in-time.
   Short-lived access (not permanent API keys).

3. ASSUME BREACH
   Design as if attackers are already inside.
   Minimize blast radius. Micro-segment the network.
   Encrypt everything (even internal traffic).
```

### Implementation Components

```
IDENTITY:
  Every service has a cryptographic identity (SPIFFE/SPIRE).
  Service A proves it IS Service A before talking to Service B.
  Not just "am I on the right network" → "am I the right service?"

mTLS EVERYWHERE:
  All service-to-service traffic uses mutual TLS.
  Both sides present certificates. No plaintext internal traffic.

MICRO-SEGMENTATION:
  Traditional: one flat network, everything can talk to everything.
  Zero Trust: each service can only talk to explicitly allowed services.
  
  Payment Service → can talk to: Database, Stripe API
  Payment Service → CANNOT talk to: User Service, Email Service

CONTEXT-AWARE ACCESS:
  Access decisions based on:
  - Who is requesting? (service identity)
  - What device? (managed vs personal)
  - From where? (office vs home vs suspicious country)
  - What's the risk level? (unusual behavior?)
```

### Google's BeyondCorp

```
Google's implementation of Zero Trust (2014):

BEFORE: Employees use VPN → access internal apps.
AFTER:  No VPN. Every app is on the internet.
        Access based on: user identity + device health + context.

COMPONENTS:
  Device Trust: is this a managed device? Updated? Encrypted disk?
  User Identity: authenticated via SSO + MFA
  Access Proxy: every request goes through a proxy that checks policy
  
ACCESS DECISION:
  Alice on managed laptop + MFA + from office = full access
  Alice on personal phone + password only + from Russia = denied
```

---

## 4. Real Systems

| Company | Implementation |
|---------|----------------|
| **Google** | BeyondCorp — no VPN, all apps internet-accessible with identity-based access |
| **Netflix** | SPIFFE for service identity, mTLS between all microservices |
| **Microsoft** | Azure AD Conditional Access, assumes breach model |
| **Cloudflare** | Cloudflare Access — Zero Trust proxy for internal applications |

---

## 5. Practical Code

```javascript
// Zero Trust middleware — verify every request
async function zeroTrustMiddleware(req, res, next) {
  // 1. Verify service identity (mTLS certificate)
  const clientCert = req.socket.getPeerCertificate();
  if (!clientCert || !clientCert.subject) {
    return res.status(401).json({ error: 'No client certificate' });
  }

  // 2. Verify the calling service is allowed
  const callerService = clientCert.subject.CN; // Common Name
  const allowedCallers = getAllowedCallers(req.path);
  if (!allowedCallers.includes(callerService)) {
    return res.status(403).json({ error: `${callerService} not authorized for ${req.path}` });
  }

  // 3. Verify user token (if user-initiated request)
  if (req.headers.authorization) {
    const user = await verifyToken(req.headers.authorization);
    req.user = user;
    
    // Context-aware: check device trust, location
    if (user.riskScore > 0.8) {
      return res.status(403).json({ error: 'High risk request blocked' });
    }
  }

  // 4. Log everything for audit
  logger.info('Zero trust check passed', {
    caller: callerService,
    userId: req.user?.id,
    path: req.path,
    traceId: req.headers['x-trace-id'],
  });

  next();
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| "We have a firewall, we're secure" | Once inside the perimeter, attacker has full access | Zero Trust: verify every request regardless of network location |
| Internal services communicate in plaintext | Attacker on the network sees everything | mTLS for ALL internal service communication |
| VPN = trusted user | VPN just puts you on the network, doesn't verify intent | Identity-based access with MFA + device health checks |
| Static API keys for service-to-service | Keys are long-lived, easily leaked | Short-lived certificates (SPIFFE) with automatic rotation |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Never trust, always verify — even inside the network   │
│  Every service needs cryptographic identity (SPIFFE)    │
│  mTLS for all internal communication                    │
│  Micro-segmentation: explicit allow-lists between services│
│  Context-aware: identity + device + location + behavior │
│  BeyondCorp (Google): no VPN, identity-based access     │
│  Assume breach: encrypt everything, minimize blast radius│
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why is a VPN insufficient for security? What does Zero Trust provide that a VPN doesn't?
2. How does SPIFFE provide service identity? Why is this better than IP-based allow-listing?
3. Explain Google's BeyondCorp model. How do employees access internal tools without a VPN?

---

## 9. Answer Key

1. **VPN weakness**: VPN authenticates the user to the NETWORK, not to individual applications. Once on the VPN, the user (or attacker who stole VPN creds) can access everything. **Zero Trust addition**: each application independently verifies identity, checks device health, evaluates risk context. Even if VPN is compromised, each app is its own security boundary.

2. **SPIFFE (Secure Production Identity Framework)**: Each service gets a SPIFFE Verifiable Identity Document (SVID) — a short-lived X.509 certificate. SPIRE (the runtime) automatically issues and rotates these certificates. **Better than IP-based**: IPs change (auto-scaling, containers), can be spoofed, and don't prove identity. SPIFFE identities are cryptographic — they PROVE the service is who it claims to be, regardless of IP or network location.

3. **BeyondCorp**: All internal apps are exposed to the internet (no "internal network"). Access controlled by an access proxy that checks: (a) User identity via SSO + MFA, (b) Device is managed, encrypted, updated, (c) Context is normal (location, time, behavior). Decision engine combines all signals into allow/deny. **Result**: employees can work from anywhere (no VPN needed), but access is strictly controlled. Compromised credentials alone aren't enough — need managed device + MFA + normal behavior pattern.
