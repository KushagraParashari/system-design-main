# 📴 Offline-First Architecture

---

## 1. Simple Explanation

Offline-first design means your application **works without an internet connection** and syncs data when connectivity returns. Instead of treating offline as an error state, it's treated as the default state.

```
ONLINE-FIRST (traditional):      OFFLINE-FIRST:
  No internet → error screen       No internet → works normally
  "Please check connection"         Read/write to local store
  Zero functionality offline        Sync when connection returns
```

---

## 2. Real-World Analogy

**Field notebook**: A geologist takes notes in a physical notebook while hiking in remote areas (offline). When back at camp with WiFi, they upload their notes to the shared database (sync). If a colleague also edited the same section, they merge both versions (conflict resolution). The notebook always works — no internet required.

---

## 3. Technical Deep Dive

### Offline-First Architecture

```
┌─────────────────────────────────────────────────┐
│  Application                                     │
│  ┌─────────────────────────────────────────────┐ │
│  │           UI / Business Logic                │ │
│  └─────────────────┬───────────────────────────┘ │
│                    │                              │
│  ┌─────────────────▼───────────────────────────┐ │
│  │         Local Database                       │ │
│  │    (IndexedDB / SQLite / PouchDB)            │ │
│  └─────────────────┬───────────────────────────┘ │
│                    │ sync when online             │
│  ┌─────────────────▼───────────────────────────┐ │
│  │         Sync Engine                          │ │
│  │  (conflict detection, queue management)      │ │
│  └─────────────────┬───────────────────────────┘ │
└────────────────────┬────────────────────────────┘
                     │ Internet
              ┌──────▼───────┐
              │ Cloud Server │
              │ (source of   │
              │  truth)      │
              └──────────────┘
```

### Sync Strategies

```
1. LAST-WRITE-WINS (simplest)
   Each change has a timestamp. Higher timestamp wins.
   ✅ Simple implementation
   ❌ Loses one conflicting edit silently

2. OPERATIONAL TRANSFORM
   Track operations (insert, delete) not state.
   Transform conflicting ops to be compatible.
   ✅ Precise merging for text editing
   ❌ Complex, requires central ordering server

3. CRDT (Conflict-free Replicated Data Types)
   Data structures that merge automatically without conflicts.
   ✅ Fully decentralized, no coordination needed
   ❌ Limited data types (counters, sets, text)

4. MANUAL CONFLICT RESOLUTION
   Show both versions to user, let them choose.
   ✅ Never loses data
   ❌ Poor UX at scale (too many conflicts)
```

### Service Worker for Web Apps

```
Service Worker = programmable proxy between browser and network

CACHING STRATEGY:
  Cache-first:
    Check cache → if hit, return immediately
    → Also fetch from network to update cache (stale-while-revalidate)
    Best for: static assets, rarely changing data

  Network-first:
    Try network → if fail (offline), fall back to cache
    Best for: dynamic content that should be fresh when possible

  Cache-only:
    Only serve from cache (PWA app shell)
    Best for: app bundle, offline-capable UI

SYNC QUEUE:
  User creates data while offline → store in IndexedDB
  Register Background Sync event
  When online → service worker replays queued operations
```

---

## 4. Real Systems

| App | Offline-First Strategy |
|-----|----------------------|
| **Google Docs** | Local edits sync via Operational Transform when online |
| **Notion** | Local SQLite database, background sync to cloud |
| **Figma** | CRDTs for collaborative offline design editing |
| **Spotify** | Downloaded music in local SQLite, playlists sync when online |
| **PouchDB/CouchDB** | Built specifically for offline-first sync (bidirectional replication) |

---

## 5. Practical Code

```javascript
// Service Worker: cache-first with background sync
self.addEventListener('fetch', event => {
  if (event.request.method === 'GET') {
    // Cache-first for reads
    event.respondWith(
      caches.match(event.request).then(cached => {
        const fetchPromise = fetch(event.request).then(response => {
          const cache = caches.open('app-v1');
          cache.then(c => c.put(event.request, response.clone()));
          return response;
        }).catch(() => cached); // Network failed → use cache

        return cached || fetchPromise; // Cache first, network fallback
      })
    );
  }
});

// Queue writes for background sync
self.addEventListener('sync', event => {
  if (event.tag === 'sync-pending-writes') {
    event.waitUntil(syncPendingWrites());
  }
});

async function syncPendingWrites() {
  const db = await openDB('offline-store');
  const pending = await db.getAll('pending-writes');

  for (const write of pending) {
    try {
      await fetch(write.url, {
        method: write.method,
        headers: write.headers,
        body: JSON.stringify(write.body),
      });
      await db.delete('pending-writes', write.id);
    } catch (err) {
      // Still offline — will retry on next sync event
      break;
    }
  }
}

// Client-side: queue writes when offline
async function saveNote(note) {
  // Always write to local DB first
  await localDB.put('notes', note);

  if (navigator.onLine) {
    await fetch('/api/notes', { method: 'POST', body: JSON.stringify(note) });
  } else {
    // Queue for background sync
    await localDB.put('pending-writes', {
      id: crypto.randomUUID(),
      url: '/api/notes',
      method: 'POST',
      body: note,
    });
    await navigator.serviceWorker.ready.then(sw => sw.sync.register('sync-pending-writes'));
  }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Treating offline as an error | Users in elevators, planes, rural areas → frustrated | Design offline as the default state |
| No conflict resolution strategy | Two devices edit the same data offline → data loss | Choose: LWW, CRDT, or manual merge |
| Unbounded offline queue | User generates 10,000 writes offline → sync overwhelms server | Rate-limit sync, batch operations, use delta sync |
| No version tracking | Can't detect conflicts or determine which data is newer | Use version vectors or sequence numbers per document |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Offline-first: works without internet by default       │
│  Local DB: IndexedDB (web), SQLite (mobile)             │
│  Sync when online: queue operations, replay on connect  │
│  Conflict resolution: LWW, CRDTs, OT, or manual        │
│  Service Worker: programmable proxy for caching + sync   │
│  Background Sync API: replay queued writes when online   │
│  Always write to local first, sync to cloud second       │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. A user edits a document on their laptop (offline) and phone (also offline). Both go online. How do you merge the changes?
2. Why is "local-first, sync later" better than "fail if offline" for mobile apps?
3. Design the sync protocol for a note-taking app. Handle: create, update, delete, and conflicts.

---

## 9. Answer Key

1. **Conflict merge**: (a) **Detect conflict**: compare version vectors. Laptop: [L:3, P:1], Phone: [L:1, P:2]. Neither dominates → concurrent edits → conflict! (b) **Resolve**: For text → use CRDT (Yjs, Automerge) to auto-merge character-by-character. For non-text → LWW (latest timestamp wins) or show both versions to user. (c) **Converge**: after merge, both devices get the merged version with a new version vector [L:4, P:3].

2. **Local-first benefits**: (a) Instant response — UI never waits for network. (b) Works in elevators, planes, rural areas — 30% of mobile time has poor connectivity. (c) Resilient — server outage doesn't break the app. (d) Better UX — "working" feels better than "loading..." or "error". Cost: complexity of sync and conflict resolution, but users strongly prefer responsive offline-capable apps.

3. **Sync protocol**: Each note has: `{id, content, version, deleted, lastModified}`. **Create**: generate UUID locally, write to local DB, queue sync. **Update**: increment version, update local, queue sync. **Delete**: set `deleted=true` (soft delete), don't remove (tombstone). **Sync**: send all changes since last sync. Server compares versions: if server version > client → client gets server's version. If client version > server → server accepts. If equal versions but different content → conflict → merge or LWW. Delete tombstones cleaned up after 30 days.
