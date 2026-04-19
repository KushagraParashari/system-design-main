# ⚡ gRPC & Protocol Buffers

---

## 1. Simple Explanation

gRPC is a high-performance RPC framework that uses HTTP/2 for transport and Protocol Buffers (protobuf) for serialization. It's **2-10x faster than REST+JSON** and is the standard for service-to-service communication at Google, Netflix, and most microservice architectures.

```
REST + JSON:   Text-based, human-readable, universal
gRPC + Proto:  Binary, machine-optimized, typed, streaming

REST: {"userId":"123","name":"Alice","age":30}  ← 47 bytes
Proto: <binary>                                  ← 12 bytes (4x smaller!)
```

---

## 2. Real-World Analogy

| Concept | Analogy |
|---|---|
| REST + JSON | Speaking in complete English sentences — anyone understands, but verbose |
| gRPC + Protobuf | Using radio codes — compact, fast, but both sides must know the codebook |
| .proto file | The codebook — shared upfront, auto-generates translators |
| Streaming | Walkie-talkie — continuous communication, not one-at-a-time |

---

## 3. Technical Deep Dive

### Protocol Buffers — The Schema

```protobuf
// user.proto — The shared contract
syntax = "proto3";

package myapp;

// Define the data structures
message User {
  string id = 1;              // Field number (NOT value) — wire format identifier
  string name = 2;
  string email = 3;
  int32 age = 4;
  repeated string roles = 5;  // Array
  Address address = 6;        // Nested message
  
  enum Status {
    UNKNOWN = 0;
    ACTIVE = 1;
    SUSPENDED = 2;
  }
  Status status = 7;
}

message Address {
  string street = 1;
  string city = 2;
  string country = 3;
}

// Define the service (like REST endpoints)
service UserService {
  rpc GetUser (GetUserRequest) returns (User);           // Unary
  rpc ListUsers (ListUsersRequest) returns (stream User); // Server streaming
  rpc CreateUsers (stream User) returns (CreateResponse); // Client streaming
  rpc Chat (stream Message) returns (stream Message);     // Bidirectional
}

message GetUserRequest { string id = 1; }
message ListUsersRequest { 
  int32 limit = 1; 
  string cursor = 2; 
}
message CreateResponse { int32 created_count = 1; }
message Message { string text = 1; string sender = 2; }
```

### Four Communication Modes

```
┌──────────────────────────────────────────────────────────┐
│              gRPC COMMUNICATION MODES                     │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  1. UNARY (like REST request-response)                    │
│     Client ──Request──→ Server                           │
│     Client ←─Response── Server                           │
│     Use: Most API calls (GetUser, CreateOrder)            │
│                                                          │
│  2. SERVER STREAMING                                      │
│     Client ──Request──→ Server                           │
│     Client ←─Response 1── Server                         │
│     Client ←─Response 2── Server                         │
│     Client ←─Response N── Server                         │
│     Use: Real-time feeds, large result sets, log tailing  │
│                                                          │
│  3. CLIENT STREAMING                                      │
│     Client ──Msg 1──→ Server                             │
│     Client ──Msg 2──→ Server                             │
│     Client ──Msg N──→ Server                             │
│     Client ←─Response── Server                           │
│     Use: File upload, bulk data ingestion                 │
│                                                          │
│  4. BIDIRECTIONAL STREAMING                               │
│     Client ←→ Server (both send independently)            │
│     Use: Chat, collaborative editing, gaming              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Why gRPC is Faster

```
1. Binary Serialization (Protobuf vs JSON):
   JSON:  {"name":"Alice","age":30}  = 27 bytes + parsing overhead
   Proto: [binary encoding]          = 9 bytes + near-zero parse time
   
2. HTTP/2 Multiplexing:
   Multiple RPCs on ONE TCP connection (no head-of-line blocking)
   
3. Header Compression (HPACK):
   Repeated headers compressed — huge saving for chatty services
   
4. Strongly Typed / Code Generation:
   No runtime validation needed — compiler catches type errors
   
5. Built-in Features:
   ├── Deadlines (timeout propagation)
   ├── Cancellation (cancel downstream when upstream cancels)
   ├── Flow control (backpressure)
   └── Interceptors (middleware for auth, logging, tracing)
```

### Backward Compatibility Rules

```
SAFE CHANGES (non-breaking):
  ✅ Adding new fields (with new field numbers)
  ✅ Adding new RPC methods
  ✅ Adding new enum values
  ✅ Removing fields (old clients ignore new; new clients get default)
  ✅ Renaming fields (wire format uses numbers, not names)

BREAKING CHANGES:
  ❌ Changing field numbers (wire format breaks)
  ❌ Changing field types (int32 → string)
  ❌ Removing RPC methods that clients call
  ❌ Changing field from optional to required

RULE: NEVER reuse deleted field numbers. Mark as reserved:
  message User {
    reserved 4, 8;          // These field numbers are retired
    reserved "old_field";   // This name is retired
  }
```

---

## 4. Where Used in Real Systems?

| Company | gRPC Usage |
|---|---|
| **Google** | All internal services (created gRPC). Stubby was the predecessor |
| **Netflix** | Inter-service communication, replacing REST internally |
| **Uber** | Core platform services, high-performance internal APIs |
| **Square** | Payment processing (latency-critical) |
| **Dropbox** | Migrated from REST to gRPC — 50% latency reduction |

---

## 5. Practical Example

```javascript
// Server implementation
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('user.proto', {
  keepCase: true,
  longs: String,
  enums: String,
  defaults: true,
});
const proto = grpc.loadPackageDefinition(packageDef).myapp;

const server = new grpc.Server();

server.addService(proto.UserService.service, {
  // Unary
  GetUser: async (call, callback) => {
    const user = await db.getUser(call.request.id);
    if (!user) {
      return callback({ code: grpc.status.NOT_FOUND, message: 'User not found' });
    }
    callback(null, user);
  },
  
  // Server streaming
  ListUsers: async (call) => {
    const cursor = call.request.cursor;
    const users = await db.listUsers({ cursor, limit: call.request.limit });
    for (const user of users) {
      call.write(user);
    }
    call.end();
  },
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  console.log('gRPC server on port 50051');
});

// Client usage
const client = new proto.UserService('localhost:50051', grpc.credentials.createInsecure());

// Unary call with deadline
const deadline = new Date(Date.now() + 5000); // 5s timeout
client.GetUser({ id: '123' }, { deadline }, (err, user) => {
  if (err) console.error(err.message);
  else console.log(user);
});
```

---

## 6. Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Using gRPC for public/browser APIs | Use REST for browsers, gRPC for service-to-service |
| Reusing deleted field numbers | Mark as `reserved` — reuse causes wire format conflicts |
| No deadlines on gRPC calls | Always set deadlines — prevents resource leaks |
| Huge proto messages (>1MB) | Stream large data instead of single large messages |
| Not using interceptors | Use interceptors for auth, logging, metrics (like middleware) |

---

## 7. Quick Summary

```
┌──────────────────────────────────────────────────┐
│  gRPC = HTTP/2 + Protobuf (binary, fast, typed)  │
│  2-10x faster than REST + JSON                   │
│  4 modes: unary, server/client/bidi streaming    │
│  Code generation from .proto files               │
│  Built-in: deadlines, cancellation, interceptors │
│  Use for: service-to-service (not browser APIs)  │
│  Backward compat: never change field numbers     │
└──────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. **When would you choose REST over gRPC even for internal services?**
2. **How does gRPC handle timeouts differently from REST?**
3. **You need to remove a field from a protobuf message. What's the safe way?**

---

## 9. Answer Key

<details>
<summary>Click to reveal answers</summary>

**1.** REST over gRPC when: (1) Team is small and doesn't need the performance, (2) Debugging ease matters more (JSON is human-readable), (3) Services use many different languages without good gRPC support, (4) You need browser-direct access without a proxy, (5) Rapid prototyping where schema definition is overhead.

**2.** gRPC has built-in deadlines that propagate across service calls. If Service A calls B with a 5s deadline, and B calls C, C automatically gets the remaining time (e.g., 3s if 2s already elapsed). In REST, each service sets independent timeouts — no propagation. gRPC also cancels downstream calls when the deadline expires.

**3.** Remove the field from code but add `reserved 4;` (the field number) and `reserved "field_name";` to prevent future reuse. Old clients sending the field — it's ignored. New clients not sending it — old servers use default value. Never reuse the field number for a different field.

</details>

---

*Next: [04-graphql-patterns.md](./04-graphql-patterns.md)*
