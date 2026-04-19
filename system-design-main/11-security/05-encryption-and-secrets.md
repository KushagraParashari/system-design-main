# 🔒 Encryption & Secrets Management

---

## 1. Simple Explanation

Encryption protects data by making it unreadable without the correct key. Secrets management ensures API keys, passwords, and certificates are stored securely — never hardcoded, never in git.

```
TWO CONTEXTS:
  Encryption at rest:   Data stored on disk is encrypted (database, S3)
  Encryption in transit: Data moving over the network is encrypted (TLS/HTTPS)
```

---

## 2. Real-World Analogy

**Encryption at rest** = storing valuables in a locked safe. Even if someone breaks into your house (server), they can't access the safe (encrypted data) without the combination (encryption key). **Encryption in transit** = sending a sealed envelope instead of a postcard. Anyone who intercepts the mail can't read the contents.

---

## 3. Technical Deep Dive

### Encryption Types

```
SYMMETRIC: Same key for encrypt + decrypt
  AES-256-GCM: standard for data at rest
  Fast, used for bulk data encryption
  Challenge: how to share the key securely?

ASYMMETRIC: Public key encrypts, private key decrypts
  RSA, ECDSA: used for key exchange, signatures
  Slower, used for TLS handshakes, JWTs

ENVELOPE ENCRYPTION (what AWS KMS uses):
  1. Generate a Data Encryption Key (DEK)
  2. Encrypt data with DEK
  3. Encrypt DEK with a Master Key (KEK)
  4. Store encrypted data + encrypted DEK together
  5. Master Key never leaves KMS hardware (HSM)
  
  Why: master key can encrypt millions of DEKs
       Rotating master key = re-encrypt DEKs only (not all data)
```

### TLS (Transport Layer Security)

```
HTTPS = HTTP + TLS

TLS 1.3 HANDSHAKE (simplified):
  Client → Server: "Hello, I support these ciphers"
  Server → Client: "Using AES-256-GCM, here's my certificate"
  Client: verifies certificate chain → trusted CA
  Both: derive shared session key via ECDHE
  All subsequent data encrypted with session key

mTLS (Mutual TLS):
  Both client AND server present certificates.
  Used for service-to-service communication.
  "Not just who am I talking to, but prove who YOU are too."
```

### Secrets Management

```
NEVER DO:
  ✗ Hardcode secrets in source code
  ✗ Commit .env files to git
  ✗ Share secrets via Slack/email
  ✗ Use the same secret across environments

BEST PRACTICES:
  ✓ Use a secrets manager (Vault, AWS Secrets Manager)
  ✓ Rotate secrets automatically (every 90 days)
  ✓ Audit who accessed which secret and when
  ✓ Different secrets per environment (dev/staging/prod)
  ✓ Inject secrets as environment variables at deploy time
```

---

## 4. Real Systems

| Company | Approach |
|---------|----------|
| **Google** | All data encrypted at rest (AES-256), all internal gRPC uses mTLS |
| **AWS** | KMS for key management, envelope encryption, automatic key rotation |
| **HashiCorp** | Vault — industry standard secrets management, dynamic secrets |
| **Stripe** | PCI-DSS compliant, tokenizes all card data, HSMs for key storage |

---

## 5. Practical Code

```javascript
const crypto = require('crypto');

// Symmetric encryption (AES-256-GCM)
function encrypt(plaintext, key) {
  const iv = crypto.randomBytes(12); // Initialization vector
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  let encrypted = cipher.update(plaintext, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const tag = cipher.getAuthTag(); // Authentication tag (prevents tampering)
  return { encrypted, iv: iv.toString('hex'), tag: tag.toString('hex') };
}

function decrypt(encryptedData, key) {
  const decipher = crypto.createDecipheriv('aes-256-gcm', key,
    Buffer.from(encryptedData.iv, 'hex'));
  decipher.setAuthTag(Buffer.from(encryptedData.tag, 'hex'));
  let decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
}

// Password hashing (NEVER encrypt passwords — HASH them)
const bcrypt = require('bcrypt');
async function hashPassword(password) {
  return bcrypt.hash(password, 12); // 12 salt rounds
}
async function verifyPassword(password, hash) {
  return bcrypt.compare(password, hash);
}

// Secrets from environment (injected by Vault/KMS at deploy)
const dbPassword = process.env.DB_PASSWORD; // Never hardcode!
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Encrypting passwords | Encryption is reversible → compromised key = all passwords | Hash passwords (bcrypt, argon2) — irreversible |
| API keys in source code | Committed to git → exposed forever in history | Use environment variables + secrets manager |
| Self-signed certs in production | No trust chain, vulnerable to MITM | Use Let's Encrypt (free) or commercial CA |
| Never rotating secrets | Longer a secret lives, more likely it's compromised | Rotate every 90 days. Automate with Vault. |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  At rest: AES-256-GCM, envelope encryption with KMS    │
│  In transit: TLS 1.3, mTLS for service-to-service      │
│  Passwords: HASH (bcrypt), never encrypt                │
│  Secrets: Vault/KMS, never in code or git               │
│  Key rotation: every 90 days, automated                 │
│  Envelope: DEK encrypts data, KEK encrypts DEK          │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Why should you HASH passwords instead of encrypting them?
2. What is envelope encryption and why does AWS KMS use it?
3. Your team discovers an API key committed to git 6 months ago. What do you do?

---

## 9. Answer Key

1. **Hash vs encrypt**: Encryption is reversible — if the key is compromised, ALL passwords are exposed. Hashing is one-way — even if the hash database is stolen, attacker can't reverse the hashes (must brute-force each one). bcrypt adds salt (unique per password) and is computationally expensive (slow by design), making brute-force impractical.

2. **Envelope encryption**: Instead of encrypting all data with one master key, generate a unique DEK (data encryption key) per object. Encrypt the data with DEK, then encrypt the DEK with the master key (KEK). **Why**: (a) Master key never leaves HSM hardware. (b) Rotating master key only requires re-encrypting the DEKs, not terabytes of data. (c) Each object has a unique key — compromising one DEK doesn't affect other objects.

3. **Leaked API key response**: (a) **Immediately** rotate/revoke the key. (b) Audit usage — check if the key was used maliciously in the last 6 months. (c) Remove from git history using `git filter-branch` or BFG Repo-Cleaner. (d) Add the key pattern to `.gitignore` and pre-commit hooks. (e) Move all secrets to a secrets manager (Vault, AWS Secrets Manager). (f) Postmortem — how did it get committed? Add automated scanning (trufflehog, git-secrets).
