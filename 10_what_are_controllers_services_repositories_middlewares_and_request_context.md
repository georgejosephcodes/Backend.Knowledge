---
title: "10. What are controllers, services, repositories, middlewares and request context?"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=hyc-7w3pee8"
video_id: hyc-7w3pee8
published: 2025-01-16
duration: "59:57"
tags: [backend, architecture, controllers, services, repositories, middleware, request-context, http]
---

# Controllers, Services, Repositories, Middlewares & Request Context

> **Core idea:** Inside an HTTP server, requests flow through ordered **middlewares** (cross-cutting concerns), a **controller/handler** (HTTP boundary & data formats), a **service** (pure business logic & orchestration), and a **repository** (single-purpose DB queries), all linked by a request-scoped **context** that shares state and cancellation signals without tight coupling ([01:52](https://www.youtube.com/watch?v=hyc-7w3pee8&t=112s), [24:04](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1444s), [52:38](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3158s)).

## Mental Model

```mermaid
graph TD
    Entry["OS Socket -> Server Entry Point (Port)"] --> PreMW["Pre-Routing Middlewares (CORS, Logging, Request ID)"]
    PreMW --> Router["Router (Path/Method Matching)"]
    Router --> PostMW["Post-Routing Middlewares (Auth, Rate Limit, Parsing)"]
    PostMW --> Ctrl["Handler / Controller (HTTP Boundary)"]
    Ctrl --> Svc["Service Layer (Pure Business Logic)"]
    Svc --> Repo["Repository Layer (DB Queries)"]
    Svc --> Ext["External APIs / Email / Notifications"]
    Ctrl --> ErrMW["Global Error Handler (Last)"]
    Ctx["Request Context (Key-Value State & Signals)"] -.-> PreMW
    Ctx -.-> PostMW
    Ctx -.-> Ctrl
    Ctx -.-> ErrMW
```

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware Chain
    participant H as Controller / Handler
    participant S as Service
    participant R as Repository / DB
    C->>M: HTTP Request (JSON)
    alt Early Rejection (Auth/Rate Limit/CORS)
        M-->>C: 401 / 429 (Short-circuit)
    else Valid Request
        M->>M: Attach userId/role/requestId to Context, call next()
        M->>H: Forward (req, res)
        H->>H: Bind/Deserialize + Validate + Transform
        alt Invalid Input
            H-->>C: 400 Bad Request
        else Valid Input
            H->>S: Call with native data + auth context
            S->>R: Execute single-purpose DB query(ies)
            R-->>S: Raw DB result
            S-->>H: Processed domain result
            H-->>C: HTTP Response (200/201/204/4xx/5xx)
        end
    end
```

---

## 1. Internal Server Request Lifecycle

- **External vs. internal lifecycle:** Client-to-server transport ends when the OS forwards an incoming HTTP request to the server's listening port (e.g., `3000`, `4000`); the internal lifecycle spans from that entry point until the response is written back ([01:52](https://www.youtube.com/watch?v=hyc-7w3pee8&t=112s), [02:17](https://www.youtube.com/watch?v=hyc-7w3pee8&t=137s)).
- **Routing:** The router matches static and dynamic paths (e.g., `/users`, `/users/123`) and dispatches the request to the mapped handler function ([02:54](https://www.youtube.com/watch?v=hyc-7w3pee8&t=174s)).
- **Not a hard runtime requirement:** Splitting code into Controller → Service → Repository is a **design pattern**, not a language mandate. Everything *can* live in one handler, but separation makes codebases scalable, maintainable, easier to extend, and easier to debug ([03:38](https://www.youtube.com/watch?v=hyc-7w3pee8&t=218s)).

---

## 2. Layer Responsibilities & Strict Boundaries

| Layer | Knows About HTTP? | Primary Job | Allowed Calls | Must NOT Do |
| :--- | :---: | :--- | :--- | :--- |
| **Middleware** ([29:35](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1775s)) | Yes (`req, res, next`) | Cross-cutting concerns (CORS, auth, rate limits, logging, errors, compression) | Read/mutate `req`/`res`/context; call `next()` or respond early | Endpoint-specific business logic or DB queries |
| **Handler / Controller** ([04:21](https://www.youtube.com/watch?v=hyc-7w3pee8&t=261s)) | Yes (`req, res`) | Input extraction, binding/deserialization, validation, transformation, response formatting & status codes | Read request context; call service layer | Business orchestration or direct DB query construction |
| **Service** ([18:53](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1133s)) | **No** | Core business logic, orchestration, merging multi-repo data, emails/notifications, external API calls | Call 0..N repository methods, external APIs, utilities | Inspect `req`/`res`, pick HTTP status codes, validate transport payloads |
| **Repository** ([21:07](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1267s)) | **No** | Construct DB query from inputs, execute DB operation, return raw result | Database driver / ORM | Business rules, HTTP concepts, returning mixed entity/collection shapes |

**One-line boundary rule:** Handlers own **input/output data formats**, services own **actual processing**, and repositories own **database calls** ([24:04](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1444s)).

---

## 3. Handler / Controller Layer

The runtime/framework automatically passes at least two objects to every handler: **`req`** (read incoming request) and **`res`** (write headers, status codes, body) in Go, Node.js/Express, Python, etc. ([04:21](https://www.youtube.com/watch?v=hyc-7w3pee8&t=261s)).

### The 4 Sequential Responsibilities

1. **Extract & Deserialize (Binding)** ([07:09](https://www.youtube.com/watch?v=hyc-7w3pee8&t=429s), [08:09](https://www.youtube.com/watch?v=hyc-7w3pee8&t=489s), [11:00](https://www.youtube.com/watch?v=hyc-7w3pee8&t=660s))
   - Pull inputs based on HTTP method:
     - `GET` → query parameters (and path params)
     - `POST` / `PUT` / `PATCH` / `DELETE` → request body (and path params)
   - Deserialize wire format (typically JSON) into the language's **native data structure** (also called **binding**):
     - **Node.js / Express:** Often pre-parsed upstream via a JSON body-parser middleware ([09:39](https://www.youtube.com/watch?v=hyc-7w3pee8&t=579s)).
     - **Go / Rust / Python:** Bound explicitly into a native `struct`, `dict`, or `class` ([10:02](https://www.youtube.com/watch?v=hyc-7w3pee8&t=602s)).
   - **On failure:** Immediately return `400 Bad Request` and terminate execution ([11:00](https://www.youtube.com/watch?v=hyc-7w3pee8&t=660s)).

2. **Validate & Transform** ([11:51](https://www.youtube.com/watch?v=hyc-7w3pee8&t=711s), [14:16](https://www.youtube.com/watch?v=hyc-7w3pee8&t=856s))
   - **Validate everything** entering from an external client: path params, query params, and request body. Verify mandatory fields exist, types/formats match expectations, and no malicious values slip through; be as specific as possible ([12:07](https://www.youtube.com/watch?v=hyc-7w3pee8&t=727s), [13:50](https://www.youtube.com/watch?v=hyc-7w3pee8&t=830s)).
   - **Transform (optional normalization):** Adjust validated data so downstream layers receive a predictable shape without defensive branching ([14:16](https://www.youtube.com/watch?v=hyc-7w3pee8&t=856s), [17:11](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1031s)).
   - **API design rule & default example:** Try to make **all query parameters optional** ([14:33](https://www.youtube.com/watch?v=hyc-7w3pee8&t=873s)):
     ```http
     GET /books                # passes validation (sort is optional)
     GET /books?sort=name      # sort = "name"
     GET /books?sort=date      # sort = "date"
     ```
     In transformation, if `sort` is omitted, set the default (`sort = "date"` or `"name"`) so the service/repository never has to branch on `missing vs present` ([16:47](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1007s)).

3. **Delegate to Service Layer** ([18:24](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1104s))
   - Pass clean, validated, transformed native data **plus** required request-context metadata (e.g., `userId`, permissions) as plain arguments.

4. **Send HTTP Response & Choose Status Code** ([24:47](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1487s))
   - Controllers control data flow in both directions and map service outcomes to HTTP responses:

| Outcome | Status Code | Body Convention |
| :--- | :--- | :--- |
| Fetch / update succeeded | `200 OK` | JSON payload (e.g., array of books) ([26:16](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1576s)) |
| Resource created | `201 Created` | Created resource / metadata ([25:45](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1545s)) |
| RESTful `DELETE` succeeded | `204 No Content` | **Empty body** ([06:48](https://www.youtube.com/watch?v=hyc-7w3pee8&t=408s)) |
| Bind / validation / client error | `400 Bad Request` | Structured client error ([11:00](https://www.youtube.com/watch?v=hyc-7w3pee8&t=660s), [25:54](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1554s)) |
| Server / unhandled failure | `500 Internal Server Error` | Structured server error ([26:00](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1560s)) |

---

## 4. Service Layer

- **HTTP-blind rule (litmus test):** By reading a service function alone, you should **not** be able to tell it is called by an HTTP API ([19:22](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1162s)). No `req`/`res`, no status codes, no transport validation.
- **Orchestration role:** One service method can invoke **multiple** repository methods, merge/project fields from different results, and return the combined object to the controller ([23:02](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1382s)).
- **Non-database services:** A service does not have to call a repository—for example, an email service takes an address, sends the email, and returns `{ success: true }` ([20:18](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1218s)).
- **External side effects:** External API calls, emails, and notifications belong in the service layer ([23:49](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1429s)).

---

## 5. Repository (Database) Layer

- **Single purpose:** Receive insert/update payloads or filter/sort criteria → construct DB query → return DB result ([21:07](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1267s), [21:48](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1308s)).
- **One method = one data shape rule:** Never overload a single repository method with an optional parameter that toggles its return shape ([22:14](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1334s)):
  ```text
  # ❌ Anti-pattern: optional param toggles return shape
  getBooks(bookId?) -> Book | Book[]

  # ✅ Good: single responsibility per method
  getAllBooks(sort)  -> Book[]
  getBookById(id)    -> Book
  ```
- Keep repository methods focused on a single DB operation (fetch, insert, update, delete) so services can freely compose them ([23:37](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1417s)).

---

## 6. Middlewares

Middlewares are **optional** functions placed at execution boundaries—before routing, after routing (before handlers), and after handlers (before sending the response) ([27:19](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1639s), [31:04](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1864s)).

### Signature & Capabilities

- Receives **`(req, res, next)`** from the runtime ([29:35](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1775s), [31:19](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1879s)).
- **`next()`** hands execution to the next processing context in the pipeline (next middleware, router, or handler) ([31:22](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1882s)).
- **Short-circuiting:** Because it holds `res`, a middleware can inspect/modify `req`, mutate `res` headers, **or** immediately send a response and terminate the request without hitting downstream handlers ([32:23](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1943s)).

### Why Use Middleware Instead of Calling Helper Functions in Handlers?

- **Eliminates duplication** across hundreds/thousands of endpoints (even calling a shared helper in every handler repeats the call site everywhere) ([33:12](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1992s), [34:44](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2084s)).
- **Saves server resources** by rejecting invalid/unauthorized/rate-limited traffic before handlers or DB queries execute ([35:58](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2158s)).
- **Use a middleware when** logic (1) must run on every/many requests and (2) needs access to `req` and/or `res` ([40:39](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2439s)).

### Standard Middleware Types

| Middleware | Behavior | On Failure / Mismatch |
| :--- | :--- | :--- |
| **CORS** ([37:33](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2253s)) | Reads `Origin`; if it matches an allowed frontend origin, attaches CORS response headers and calls `next()` | Omit CORS headers so the browser blocks access under Same-Origin Policy |
| **Security Headers** ([41:27](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2487s)) | Adds headers such as `Content-Security-Policy` (CSP) to every response, then calls `next()` | N/A |
| **Authentication** ([41:50](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2510s)) | Extracts token (JWT / session ID) from headers/payload, verifies credentials; on success writes `userId`, `role`, `permissions` to **request context** and calls `next()` | Return `401 Unauthorized` immediately; stop chain |
| **Rate Limiting** ([43:45](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2625s)) | Tracks requests per IP within a window (e.g., >30 calls in 2 seconds) | Return `429 Too Many Requests` immediately |
| **Logging & Monitoring** ([44:58](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2698s)) | Records path, HTTP method, query params, and request body to terminal/log file for debugging & auditing | N/A |
| **Global Error Handler** ([45:47](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2747s)) | Catches unstructured errors from any layer, classifies client (`400`) vs. server (`500`), returns structured `{ message, code/id, status }` for frontend UX | Always sends structured error response |
| **Compression** ([48:36](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2916s)) | Compresses large JSON responses (e.g., gzip) in transit; modern browsers decompress automatically | N/A |
| **Data Parsing / Validation** ([49:20](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2960s)) | Optionally delegates serialization/deserialization, binding, or validation/transformation out of handlers | `400 Bad Request` |

### Ordering Rules (Critical)

Execution flows **one way** along the `next()` chain, so middleware order changes behavior ([36:20](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2180s), [48:03](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2883s)):

```text
Recommended Order:
1. CORS                  -> reject/tag disallowed origins as early as possible (49:54)
2. Request ID / Logging  -> capture every request (including later rejections)
3. Auth & Rate Limiting  -> populate context & terminate bad traffic before handlers
4. Routing -> Handlers -> Services -> Repositories
5. Global Error Handler  -> MUST BE LAST to catch errors from any upstream step
```

- **Pitfall:** Placing the global error middleware in the middle means any error thrown downstream (e.g., in a handler) bypasses it completely because execution flows forward only ([48:03](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2883s)).

---

## 7. Request Context

A **request context** is an in-memory **key-value store / state** scoped strictly to **one single HTTP request** ([50:57](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3057s), [53:24](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3204s)). Concrete implementations vary across Go, Node.js, and Python, but the mental model is identical ([51:23](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3083s)).

- **Why it exists:** Avoids tightly coupling middlewares and handlers via long explicit parameter chains while letting every boundary for that request read/update shared metadata ([53:36](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3216s)).
- **Scope:** Created per request across hundreds/thousands of concurrent client requests—never shared globally between different requests ([52:07](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3127s)).

### Common Context Fields & Uses

| Context Field / Signal | Set Where | Read / Forwarded Where | Purpose |
| :--- | :--- | :--- | :--- |
| `userId` ([54:52](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3292s)) | Auth middleware (post-verification) | Downstream middlewares, handlers, DB inserts | Trusted identity of caller |
| `role` ([54:56](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3296s)) | Auth middleware | RBAC / permission checks | e.g., `user`, `admin`, `sales` |
| `permissions` ([55:34](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3334s)) | Auth middleware | Authorization checks | Fine-grained `read` / `write` gates |
| `requestId` (UUID) ([58:12](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3492s)) | Upstream middleware | Logs + outbound `X-Request-ID` header | End-to-end tracing across microservices |
| **Cancellation / Abort / Deadline** ([59:31](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3571s)) | Request lifecycle / runtime | Downstream external service calls | Prevent services from hanging perpetually |

### Critical Security Rule: Never Trust Client Identity Fields

- On `POST /books`, always take `userId` from the **authenticated request context**, **never** from the request JSON payload ([56:25](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3385s)).
- Reading `userId` from client input lets a malicious client supply someone else's ID and perform unauthorized operations on their behalf ([57:09](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3429s)).

### Distributed Tracing Pattern

1. Upstream middleware generates a unique `requestId` (UUID) and stores it in request context ([58:19](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3499s)).
2. Logging middleware/handlers read `requestId` from context for every log line ([58:43](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3523s)).
3. Outbound microservice calls forward it in a header (e.g., `X-Request-ID`), letting you trace where a request started and every service it touched during debugging/audits ([58:48](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3528s)).

---

## 8. Quick Anti-Pattern Checklist

- **Anti-pattern:** Passing `req`/`res` or returning HTTP status codes inside a Service ([18:53](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1133s)). → **Fix:** Pass plain native data; map outcomes to HTTP codes in the Controller.
- **Anti-pattern:** Repository method with optional param returning either one record or a list ([22:14](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1334s)). → **Fix:** Split into `getBookById(id)` and `getAllBooks(sort)`.
- **Anti-pattern:** Required query parameters forcing downstream null checks ([14:56](https://www.youtube.com/watch?v=hyc-7w3pee8&t=896s), [16:47](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1007s)). → **Fix:** Make query params optional and apply defaults in transformation.
- **Anti-pattern:** Calling CORS/auth/logging helpers manually inside every handler ([35:01](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2101s)). → **Fix:** Extract into ordered middlewares.
- **Anti-pattern:** Registering global error middleware before handlers ([48:03](https://www.youtube.com/watch?v=hyc-7w3pee8&t=2883s)). → **Fix:** Register it **last**.
- **Anti-pattern:** Taking `userId` from request body instead of verified auth context ([56:48](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3408s)). → **Fix:** Always read trusted identity from request context.
- **Anti-pattern:** Omitting cancellation/abort/deadline propagation on downstream calls ([59:31](https://www.youtube.com/watch?v=hyc-7w3pee8&t=3571s)). → **Fix:** Propagate request context signals so calls cannot hang perpetually.
