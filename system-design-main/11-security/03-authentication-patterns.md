# 🔐 Authentication Patterns

---

## 1. Simple Explanation

Authentication answers: **"Who are you?"** It verifies a user's identity before granting access. The two dominant approaches are **session-based** (server stores state) and **token-based** (client carries proof).

```
SESSION-BASED:                    TOKEN-BASED (JWT):
Login → Server creates session    Login → Server creates token
     → Stores session in DB/Redis      → Signs token with secret
     → Returns session ID cookie        → Returns token to client
     
Request → Send cookie             Request → Send Authorization header
       → Server looks up session          → Server validates signature
       → "It's Alice"                     → "It's Alice" (no DB lookup!)
```

---

## 2. Real-World Analogy

**Session = hotel key card**: Front desk (server) creates a card linked to your room in their system. Every time you use the card, the door checks with the hotel system. **JWT = passport**: The government (server) issues a signed document. Any border agent (any server) can verify the signature without calling the government. But you can't "revoke" a passport instantly — it's valid until expiry.

---

## 3. Technical Deep Dive

### JWT (JSON Web Token) Structure

```
HEADER.PAYLOAD.SIGNATURE

Header:  {"alg": "RS256", "typ": "JWT"}
Payload: {"sub": "user-123", "name": "Alice", "role": "admin", 
          "iat": 1705312200, "exp": 1705315800}
Signature: RS256(base64(header) + "." + base64(payload), private_key)

VERIFICATION:
  Any service with the PUBLIC key can verify the signature.
  No database lookup needed → stateless!
  
RISKS:
  Can't revoke a JWT before expiry (it's self-contained).
  Solution: short-lived access tokens (15 min) + refresh tokens (7 days).
```

### OAuth 2.0 Flows

```
AUTHORIZATION CODE FLOW (most secure, for web apps):
  User → App → Auth Server (login page)
  Auth Server → App (authorization code)
  App → Auth Server (code + client_secret → tokens)
  
  ✅ Tokens never exposed to browser
  ✅ Client secret stays on server

PKCE FLOW (for SPAs and mobile, no client secret):
  App generates code_verifier + code_challenge
  User → Auth Server (login + code_challenge)
  Auth Server → App (authorization code)
  App → Auth Server (code + code_verifier → tokens)

  ✅ No client secret needed
  ✅ PKCE prevents authorization code interception
```

### MFA (Multi-Factor Authentication)

```
FACTORS:
  Something you know:  password, PIN
  Something you have:  phone (TOTP), security key (FIDO2)
  Something you are:   fingerprint, face recognition

TOTP (Time-based One-Time Password):
  Shared secret → HMAC-SHA1(secret, floor(time/30)) → 6-digit code
  Changes every 30 seconds.
  Used by: Google Authenticator, Authy

FIDO2/WebAuthn (strongest):
  Public key stored on server, private key on physical device
  Phishing-resistant (bound to origin domain)
  Used by: YubiKey, Touch ID, Windows Hello
```

---

## 4. Real Systems

| Company | Auth Pattern |
|---------|-------------|
| **Google** | OAuth 2.0 provider, FIDO2 for internal employees, risk-based MFA |
| **Auth0/Okta** | Auth-as-a-Service — OAuth 2.0, SAML, OIDC, passwordless |
| **Slack** | Session-based with rotating tokens, SAML SSO for enterprise |
| **GitHub** | Personal access tokens, OAuth apps, GitHub Apps with JWTs |

---

## 5. Practical Code

```javascript
const jwt = require('jsonwebtoken');

// Token pair: short-lived access + long-lived refresh
function generateTokens(user) {
  const accessToken = jwt.sign(
    { sub: user.id, role: user.role },
    process.env.JWT_SECRET,
    { expiresIn: '15m' }  // Short-lived!
  );

  const refreshToken = jwt.sign(
    { sub: user.id, type: 'refresh' },
    process.env.REFRESH_SECRET,
    { expiresIn: '7d' }
  );

  return { accessToken, refreshToken };
}

// Middleware: verify JWT
function authenticate(req, res, next) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'No token' });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch (err) {
    if (err.name === 'TokenExpiredError')
      return res.status(401).json({ error: 'Token expired' });
    return res.status(401).json({ error: 'Invalid token' });
  }
}

// Refresh token endpoint
app.post('/auth/refresh', async (req, res) => {
  const { refreshToken } = req.body;
  try {
    const payload = jwt.verify(refreshToken, process.env.REFRESH_SECRET);
    // Check if refresh token is revoked (blacklist check)
    const isRevoked = await redis.get(`revoked:${refreshToken}`);
    if (isRevoked) return res.status(401).json({ error: 'Token revoked' });

    const user = await db.findUser(payload.sub);
    const tokens = generateTokens(user);
    res.json(tokens);
  } catch (err) {
    res.status(401).json({ error: 'Invalid refresh token' });
  }
});
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Long-lived JWTs (24hr+) | Can't revoke a stolen token for 24 hours | 15-minute access tokens + refresh token rotation |
| Storing JWTs in localStorage | XSS attack can steal the token | HttpOnly cookie for refresh token, memory for access token |
| No refresh token rotation | Stolen refresh token = permanent access | Issue new refresh token on each use, revoke old one |
| Password-only auth for admin accounts | Single factor = single compromise away | Require MFA for all privileged accounts |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Sessions: server-side state, easy revocation           │
│  JWTs: stateless, scalable, can't revoke easily         │
│  Access token: 15 min, refresh token: 7 days            │
│  OAuth 2.0: Authorization Code + PKCE for SPAs          │
│  MFA: TOTP (good) → FIDO2/WebAuthn (best)               │
│  Store refresh in HttpOnly cookie, access in memory      │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why should JWTs have a short expiry (15 min)? What happens if a JWT with 24-hour expiry is stolen?
2. Explain OAuth 2.0 Authorization Code flow. Why is it more secure than Implicit flow?
3. A user logs out. How do you invalidate their JWT? Why is this harder than invalidating a session?

---

## 9. Answer Key

1. **Short expiry limits damage**: stolen 15-min JWT = attacker has 15 minutes max. Stolen 24-hour JWT = 24 hours of unauthorized access. Since JWTs are self-contained (no server lookup), you CAN'T revoke them before expiry. Short-lived tokens + refresh token rotation is the standard mitigation.

2. **Auth Code flow**: User is redirected to auth server → logs in → auth server sends authorization code to your app's backend → backend exchanges code + client_secret for tokens. **More secure because**: (a) tokens never pass through the browser, (b) client_secret stays server-side, (c) authorization code is single-use and short-lived. **Implicit flow** returned tokens directly in the URL fragment → exposed to browser history, logs, and referrer headers.

3. **JWT invalidation**: You can't — that's the trade-off of statelessness. **Workarounds**: (a) Short expiry (15 min) — user is effectively logged out soon. (b) Token blacklist in Redis — check if token is revoked on each request (re-introduces state, defeats purpose). (c) Refresh token revocation — revoke the refresh token so no new access tokens are issued. After 15 min the access token expires naturally. **Sessions are easier**: just delete the session from Redis/DB → immediately invalidated.
