# 🔐 Authorization System Design — Google Zanzibar

---

## 1. Simple Explanation (Beginner Level)

**Authentication** = "WHO are you?" (login, identity)
**Authorization** = "WHAT can you do?" (permissions, access control)

**Google Zanzibar** = Google's global authorization system used by YouTube, Drive, Cloud, Calendar, and Maps. It answers one question billions of times per day: "Does user X have permission Y on resource Z?"

```
Simple question:
  "Can Keshav edit document-123?"

Zanzibar checks:
  1. Is Keshav the owner of document-123? → YES → allow
  2. Is Keshav in a group that has edit access? → check group membership
  3. Does document-123's parent folder grant edit to Keshav? → check inheritance
  
  Answer in <10ms, even with billions of relationships
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| **Authorization** | Office building security — your badge decides which rooms you can enter |
| **RBAC (Role-Based)** | Your job title (Manager) gives you access to specific rooms |
| **ReBAC (Relationship-Based)** | Your relationship matters — "You can enter because you're on the project team" |
| **Zanzibar** | A global security system for all of Google's buildings |
| **ACL (Access Control List)** | A list on each room's door: "Allowed: Keshav, Priya, Team-Alpha" |
| **Permission inheritance** | "Access to Floor 5 = access to all rooms on Floor 5" |

---

## 3. Technical Working (Step-by-Step)

### Authorization Models Compared

```
┌──────────────────────────────────────────────────────────┐
│       AUTHORIZATION MODELS                                │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. ACL (Access Control List):                           │
│     Each resource has a list of (user, permission)       │
│     document-123: [(keshav, edit), (priya, view)]        │
│     Simple but doesn't scale                             │
│                                                          │
│  2. RBAC (Role-Based Access Control):                    │
│     Users → Roles → Permissions                          │
│     keshav → admin → [create, read, update, delete]      │
│     priya → viewer → [read]                              │
│     Most common, but rigid for complex relationships     │
│                                                          │
│  3. ABAC (Attribute-Based Access Control):               │
│     Rules based on attributes                            │
│     "IF user.department = 'engineering'                   │
│      AND resource.classification != 'secret'             │
│      AND time.hour BETWEEN 9-18                          │
│      THEN allow"                                         │
│     Flexible but complex to manage                       │
│                                                          │
│  4. ReBAC (Relationship-Based Access Control):           │
│     ← ZANZIBAR uses this                                 │
│     Permissions based on RELATIONSHIPS between entities  │
│     "keshav is OWNER of document-123"                    │
│     "team-alpha is VIEWER of folder-456"                 │
│     "keshav is MEMBER of team-alpha"                     │
│     → keshav can VIEW folder-456 (via team membership)   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Zanzibar Architecture

```
┌──────────────────────────────────────────────────────────┐
│       GOOGLE ZANZIBAR ARCHITECTURE                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Tuple Store (the core data model):                      │
│  ┌─────────────────────────────────────────────────┐     │
│  │  (object, relation, user/userset)               │     │
│  │                                                  │     │
│  │  Examples:                                       │     │
│  │  (doc:123, owner, user:keshav)                   │     │
│  │  (doc:123, viewer, group:team-alpha#member)      │     │
│  │  (folder:456, parent, doc:123)                   │     │
│  │  (group:team-alpha, member, user:keshav)         │     │
│  │  (group:team-alpha, member, user:priya)          │     │
│  └─────────────────────────────────────────────────┘     │
│                                                          │
│  Permission Check Flow:                                  │
│  ┌────────────┐                                          │
│  │ "Can keshav│                                         │
│  │  view      │                                         │
│  │  doc:123?" │                                         │
│  └─────┬──────┘                                          │
│        │                                                 │
│        ▼                                                 │
│  ┌─────────────┐  Direct check:                          │
│  │ Check direct│  (doc:123, viewer, user:keshav)?        │
│  │ tuples      │  → Not found                            │
│  └─────┬───────┘                                         │
│        │                                                 │
│        ▼                                                 │
│  ┌─────────────┐  Expand groups:                         │
│  │ Check group │  (doc:123, viewer, group:team-alpha)?    │
│  │ membership  │  → Found! Is keshav in team-alpha?      │
│  └─────┬───────┘  (group:team-alpha, member, keshav)     │
│        │          → YES!                                 │
│        ▼                                                 │
│  ┌─────────────┐  Also check implied permissions:        │
│  │ Check       │  owner implies viewer                   │
│  │ implied     │  (doc:123, owner, user:keshav)?         │
│  │ permissions │  → Also YES!                            │
│  └─────┬───────┘                                         │
│        │                                                 │
│        ▼                                                 │
│     ALLOWED ✅                                           │
│                                                          │
│  Performance:                                            │
│  ├── p50 latency: 5ms                                    │
│  ├── p99 latency: 50ms                                   │
│  ├── 10+ million permission checks per second            │
│  └── Geographically distributed (global consistency)     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Namespace Configuration (Schema)

```
┌──────────────────────────────────────────────────────────┐
│       ZANZIBAR NAMESPACE CONFIG                           │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  name: "document"                                        │
│  relations:                                              │
│    owner:     user                                       │
│    editor:    user | group#member                        │
│    viewer:    user | group#member                        │
│    parent:    folder                                     │
│                                                          │
│  permissions:                                            │
│    can_edit:   owner | editor                            │
│    can_view:   can_edit | viewer | parent->can_view      │
│    can_delete: owner                                     │
│    can_share:  owner | editor                            │
│                                                          │
│  This means:                                             │
│  ├── Owners can do everything                            │
│  ├── Editors can edit, view, and share                   │
│  ├── Viewers can only view                               │
│  ├── can_view INHERITS from parent folder's can_view     │
│  └── If you can edit, you can also view (implied)        │
│                                                          │
│  name: "folder"                                          │
│  relations:                                              │
│    owner:     user                                       │
│    editor:    user | group#member                        │
│    viewer:    user | group#member                        │
│  permissions:                                            │
│    can_view:  owner | editor | viewer                    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Where Used in Real Systems?

| System | Authorization Approach |
|---|---|
| **Google Drive** | Zanzibar (ReBAC) — sharing, folder inheritance |
| **AWS IAM** | ABAC + RBAC (policies with conditions) |
| **GitHub** | RBAC (owner, admin, write, read roles per repo) |
| **Slack** | RBAC (workspace admin, member, guest) |
| **Notion** | ReBAC-like (page-level sharing, workspace inheritance) |

Open-source Zanzibar implementations:
- **SpiceDB** (AuthZed) — most mature
- **OpenFGA** (Auth0/Okta) — by the creators of Auth0
- **Keto** (Ory) — Go-based

---

## 5. Practical Example

### Authorization System with SpiceDB Pattern (Node.js)
```javascript
// ========== ZANZIBAR-STYLE AUTHORIZATION ==========

// In production, use SpiceDB or OpenFGA. This is the concept.

const { Pool } = require('pg');
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

// ========== SCHEMA ==========

async function setupAuthZ() {
  await pool.query(`
    -- Relationship tuples (core of Zanzibar)
    CREATE TABLE IF NOT EXISTS tuples (
      id SERIAL PRIMARY KEY,
      object_type VARCHAR(50) NOT NULL,    -- 'document', 'folder', 'group'
      object_id VARCHAR(100) NOT NULL,      -- 'doc-123'
      relation VARCHAR(50) NOT NULL,        -- 'owner', 'editor', 'viewer', 'member'
      subject_type VARCHAR(50) NOT NULL,    -- 'user', 'group'
      subject_id VARCHAR(100) NOT NULL,     -- 'user-keshav', 'group-alpha'
      subject_relation VARCHAR(50),         -- 'member' (for group#member)
      created_at TIMESTAMP DEFAULT NOW(),
      UNIQUE(object_type, object_id, relation, subject_type, subject_id, subject_relation)
    );
    
    CREATE INDEX idx_tuples_object ON tuples(object_type, object_id, relation);
    CREATE INDEX idx_tuples_subject ON tuples(subject_type, subject_id);
  `);
}

// ========== WRITE RELATIONSHIPS ==========

async function addRelationship(objectType, objectId, relation, subjectType, subjectId, subjectRelation = null) {
  await pool.query(
    `INSERT INTO tuples (object_type, object_id, relation, subject_type, subject_id, subject_relation)
     VALUES ($1, $2, $3, $4, $5, $6)
     ON CONFLICT DO NOTHING`,
    [objectType, objectId, relation, subjectType, subjectId, subjectRelation]
  );
}

async function removeRelationship(objectType, objectId, relation, subjectType, subjectId) {
  await pool.query(
    `DELETE FROM tuples 
     WHERE object_type = $1 AND object_id = $2 AND relation = $3 
     AND subject_type = $4 AND subject_id = $5`,
    [objectType, objectId, relation, subjectType, subjectId]
  );
}

// ========== PERMISSION CHECK ==========

// Schema: defines which relations imply which permissions
const permissionSchema = {
  document: {
    can_view: ['owner', 'editor', 'viewer'],    // These relations grant view
    can_edit: ['owner', 'editor'],               // These relations grant edit
    can_delete: ['owner'],                       // Only owner can delete
    can_share: ['owner', 'editor'],
  },
  folder: {
    can_view: ['owner', 'editor', 'viewer'],
    can_edit: ['owner', 'editor'],
    can_delete: ['owner'],
  },
};

async function checkPermission(userId, permission, objectType, objectId) {
  const allowedRelations = permissionSchema[objectType]?.[permission];
  if (!allowedRelations) return false;
  
  // Step 1: Check direct user relationships
  const directCheck = await pool.query(
    `SELECT 1 FROM tuples 
     WHERE object_type = $1 AND object_id = $2 
     AND relation = ANY($3)
     AND subject_type = 'user' AND subject_id = $4
     LIMIT 1`,
    [objectType, objectId, allowedRelations, userId]
  );
  
  if (directCheck.rows.length > 0) return true;
  
  // Step 2: Check group memberships
  // Find all groups that have access to this object
  const groupAccess = await pool.query(
    `SELECT subject_id FROM tuples 
     WHERE object_type = $1 AND object_id = $2 
     AND relation = ANY($3)
     AND subject_type = 'group'`,
    [objectType, objectId, allowedRelations]
  );
  
  for (const row of groupAccess.rows) {
    const groupId = row.subject_id;
    // Check if user is member of this group
    const memberCheck = await pool.query(
      `SELECT 1 FROM tuples 
       WHERE object_type = 'group' AND object_id = $1 
       AND relation = 'member'
       AND subject_type = 'user' AND subject_id = $2
       LIMIT 1`,
      [groupId, userId]
    );
    if (memberCheck.rows.length > 0) return true;
  }
  
  // Step 3: Check parent folder inheritance
  const parentCheck = await pool.query(
    `SELECT subject_id FROM tuples 
     WHERE object_type = $1 AND object_id = $2 
     AND relation = 'parent'
     AND subject_type = 'folder'`,
    [objectType, objectId]
  );
  
  for (const row of parentCheck.rows) {
    const parentFolderId = row.subject_id;
    // Recursively check permission on parent
    const hasParentAccess = await checkPermission(userId, permission, 'folder', parentFolderId);
    if (hasParentAccess) return true;
  }
  
  return false;
}

// ========== MIDDLEWARE ==========

function authorize(permission, getResource) {
  return async (req, res, next) => {
    const userId = req.user.id;
    const { objectType, objectId } = getResource(req);
    
    const allowed = await checkPermission(userId, permission, objectType, objectId);
    
    if (!allowed) {
      return res.status(403).json({ error: 'Forbidden: insufficient permissions' });
    }
    
    next();
  };
}

// ========== API USAGE ==========

const express = require('express');
const app = express();

// Share a document
app.post('/api/documents/:docId/share', async (req, res) => {
  const { docId } = req.params;
  const { userId: targetUser, role } = req.body;
  const requesterId = req.user.id;
  
  // Check if requester can share
  const canShare = await checkPermission(requesterId, 'can_share', 'document', docId);
  if (!canShare) return res.status(403).json({ error: 'Cannot share' });
  
  // Add relationship
  await addRelationship('document', docId, role, 'user', targetUser);
  
  res.json({ success: true, message: `${targetUser} is now ${role} of ${docId}` });
});

// View document (with auth middleware)
app.get('/api/documents/:docId',
  authorize('can_view', (req) => ({ objectType: 'document', objectId: req.params.docId })),
  async (req, res) => {
    // If we reach here, user has view permission
    res.json({ document: { id: req.params.docId, content: '...' } });
  }
);

// ========== SETUP EXAMPLE DATA ==========

async function seedData() {
  await setupAuthZ();
  
  // Keshav owns document-123
  await addRelationship('document', 'doc-123', 'owner', 'user', 'keshav');
  
  // Team-alpha can view document-123
  await addRelationship('document', 'doc-123', 'viewer', 'group', 'team-alpha');
  
  // Priya is member of team-alpha
  await addRelationship('group', 'team-alpha', 'member', 'user', 'priya');
  
  // Document-123 is inside folder-456
  await addRelationship('document', 'doc-123', 'parent', 'folder', 'folder-456');
  
  // Raj can view folder-456
  await addRelationship('folder', 'folder-456', 'viewer', 'user', 'raj');
  
  // Test permissions
  console.log('Keshav edit doc-123:', await checkPermission('keshav', 'can_edit', 'document', 'doc-123')); // true (owner)
  console.log('Priya view doc-123:', await checkPermission('priya', 'can_view', 'document', 'doc-123'));   // true (via group)
  console.log('Priya edit doc-123:', await checkPermission('priya', 'can_edit', 'document', 'doc-123'));   // false
  console.log('Raj view doc-123:',   await checkPermission('raj', 'can_view', 'document', 'doc-123'));     // true (via parent folder)
}
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Hardcoding permissions in application code | Use a centralized auth system (SpiceDB, OpenFGA) |
| Checking permissions in the frontend only | Always enforce on the backend (API level) |
| N+1 permission queries (check each item separately) | Batch permission checks: "Which of these 50 docs can user view?" |
| Not handling permission inheritance | Implement parent-child relationship traversal |
| Mixing authentication and authorization logic | Keep them separate: auth (who) → authz (what) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────────────┐
│       AUTHORIZATION SYSTEM DESIGN                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Models: ACL → RBAC → ABAC → ReBAC (Zanzibar)           │
│                                                          │
│  Zanzibar Core:                                          │
│  ├── Tuple: (object, relation, subject)                  │
│  ├── Schema: defines relations and implied permissions   │
│  ├── Check: traverse tuples to verify access             │
│  └── Expand: resolve group memberships, inheritance      │
│                                                          │
│  Open-source Zanzibar:                                   │
│  ├── SpiceDB (most mature)                               │
│  ├── OpenFGA (by Auth0)                                  │
│  └── Ory Keto (Go-based)                                │
│                                                          │
│  Best Practice: centralized authz service,               │
│  relationship-based, with caching + batch checks         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **Compare RBAC vs ReBAC — when would you choose each?**
2. **How does Zanzibar handle permission inheritance across nested folders?**
3. **Design the authorization system for Google Drive.**
4. **What is the "new enemy" problem in Zanzibar and how is it solved?**
5. **How would you scale a Zanzibar-like system to handle 10M permission checks/second?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** RBAC: Best for simple hierarchical access. Examples: admin/user/viewer roles in an admin panel, SaaS tiers (free/pro/enterprise). Pros: simple to understand, easy to audit ("who is admin?"), works for most apps. Cons: role explosion (editor-of-project-X, viewer-of-folder-Y creates hundreds of roles), can't express relationships like "owner of THIS document." ReBAC: Best for resource-level sharing, collaborative apps. Examples: Google Drive (per-document sharing), GitHub (per-repo teams), Notion (per-page access). Pros: fine-grained, handles inheritance naturally, scales to billions of relationships. Cons: more complex to implement, permission checks require graph traversal. Rule: Start with RBAC. Switch to ReBAC when you need per-resource permissions or nested sharing.

**2.** Zanzibar inheritance via parent relation: Tuple: (doc:123, parent, folder:456). Schema: document.can_view = owner | editor | viewer | parent->can_view. When checking if user can view doc:123: (1) Check direct tuples on doc:123, (2) Find parent: folder:456, (3) Check if user can view folder:456, (4) folder:456 might also have a parent → recursive check. Optimization: (1) Cache resolved permissions (invalidate on change), (2) Limit depth (max 10 levels of nesting), (3) Materialize common paths (precompute permission for hot resources). The "parent" relation creates a directed acyclic graph (DAG) — Zanzibar traverses this graph during permission checks.

**3.** Google Drive authorization: Objects: files, folders, shared drives. Relations: owner (1 per file), editor, commenter, viewer, parent (folder structure). Groups: Google Groups as subjects. Schema: file.can_view = owner | editor | commenter | viewer | parent->can_view. file.can_edit = owner | editor | parent->can_edit. file.can_comment = owner | editor | commenter | parent->can_comment. Sharing: "Share with link" → create tuple (file:X, viewer, user:anyone). Inherited sharing: put file in shared folder → inherits folder's permissions. Revoking: delete the tuple, cascade check if any derived access still exists. Scale: billions of tuples, cached with Zookie tokens for consistency.

**4.** "New enemy" problem: Scenario: User A shares doc with User B. Then A removes B's access. But B has cached permission result. Between removal and cache expiry, B can still access the doc — B is now an "enemy" with stale access. Zanzibar solution: Zookies (consistency tokens). Each write returns a Zookie (opaque token encoding the write timestamp). The application stores this Zookie. On next permission check, pass the Zookie → Zanzibar guarantees it reads data at least as fresh as that write. This provides "causal consistency" — if you removed access, the next check reflects that removal, even across distributed replicas. Trade-off: Using Zookies may route the request to a specific replica (slightly higher latency) instead of any replica (lower latency but possibly stale).

**5.** Scaling to 10M checks/sec: (1) Cache aggressively: most permissions don't change frequently. Redis cache with TTL. Cache key: hash(user, permission, object) → boolean. (2) Batch API: instead of 50 individual checks, send 1 batch request "which of these 50 docs can user view?" — reduces network round trips. (3) Geo-distributed replicas: Zanzibar uses Spanner for globally consistent reads. For lower consistency needs, use read replicas in each region. (4) Precompute: for hot resources (public documents, org-wide folders), precompute and cache the permission result. (5) Denormalize: maintain a materialized view of expanded permissions (update on relationship change). (6) Limit graph depth: cap recursion at 10 levels. (7) Rate limit per user: most users don't need 1000 permission checks per second. (8) Horizontal sharding: partition tuples by object_type + object_id.

</details>

---

*Next: [03-rate-limiter.md](./03-rate-limiter.md)*
