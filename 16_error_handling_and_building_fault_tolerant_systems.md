---
title: "16. Error Handling and Building Fault Tolerant Systems"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=8NaM_9aKS24"
video_id: 8NaM_9aKS24
published: 2025-07-09
duration: "1:09:25"
tags: [error-handling, fault-tolerance, backend, reliability, security, global-error-handler]
---

# Error Handling and Building Fault Tolerant Systems

> **Core idea:** Errors are inevitable in backend systems—database queries fail, external APIs time out, users send bad data, and logic hits edge cases ([00:25](https://www.youtube.com/watch?v=8NaM_9aKS24&t=25s)). The best error handling starts **before** errors happen via proactive checks, startup validation, observability, controlled propagation, and a centralized global error handler that never leaks internals ([24:53](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1493s), [41:48](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2508s)).

## Mental Model

```mermaid
graph TD
    Root["Backend Error Landscape"]
    Root --> T["Error Types"]
    Root --> P["Prevention & Detection"]
    Root --> R["Response & Recovery"]
    Root --> G["Global Error Handler"]
    Root --> S["Security Hygiene"]

    T --> T1["Logic Errors (Silent Corruption)"]
    T --> T2["Database Errors (Pool/Constraint/Query/Deadlock)"]
    T --> T3["External Service (Network/Auth/429/Outage)"]
    T --> T4["Input Validation (Format/Range/Required)"]
    T --> T5["Configuration Errors (Env Drift)"]

    P --> P1["Startup Config Validation (Fail Fast)"]
    P --> P2["Deep Health Checks (DB/Ext/Core)"]
    P --> P3["Observability (Errors + Perf + Business)"]

    R --> R1["Recoverable: Retry + Backoff"]
    R --> R2["Non-Recoverable: Containment + Fallbacks"]
    R --> R3["Recovery: Auto / Manual Runbooks / Data"]
    R --> R4["Boundaries: Processes + Timeouts + Queues"]

    G --> G1["Middleware Final Safety Net"]
    G --> G2["Layer Bubbling (Repo -> Service -> Handler)"]

    S --> S1["No Internal/Schema Leaks (Generic 500)"]
    S --> S2["Generic Auth Errors (Stop Enumeration)"]
    S --> S3["Log Hygiene (user_id + correlation_id)"]
```

```mermaid
flowchart LR
    Req["HTTP Request"] --> Route["Routing Layer"]
    Route --> Handler["Handler (Deserialize, Validate, Bind)"]
    Handler --> Service["Service (Orchestrate)"]
    Service --> Repo["Repository (Unit DB Query)"]
    Repo -->|"Custom Error / err"| Service
    Service -->|"Wrap + Context"| Handler
    Handler -->|"Validation / App Error"| MW["Global Error Handler Middleware"]
    MW -->|"400 / 404 / Generic 500"| Resp["Sanitized JSON Response"]
    MW -->|"No PII / No Secrets"| Logs["Structured JSON Logs (Grafana / Loki)"]
```

---

## 1. Error Taxonomy: Five Core Backend Error Types

| Error Type | Severity / Failure Mode | Root Causes | Primary Defense | HTTP Signal |
|---|---|---|---|---|
| **Logic** ([02:00](https://www.youtube.com/watch?v=8NaM_9aKS24&t=120s)) | **Most dangerous** — app runs without crashing, silently produces wrong results | Misunderstood requirements, algorithm bugs, unhandled edge cases | Business metric monitoring, thorough requirement checks & testing | Usually `200` (silent) |
| **Database** ([05:25](https://www.youtube.com/watch?v=8NaM_9aKS24&t=325s)) | Can take entire app down; bubbles to `500` if unhandled | Network down, overloaded DB, pool exhaustion, constraint violations, malformed SQL, deadlocks | Pooling hygiene, strong validation, proper DB error mapping, timeouts | `400` / `404` / `500` |
| **External Service** ([10:40](https://www.youtube.com/watch?v=8NaM_9aKS24&t=640s)) | Outside direct control; every dependency is a failure point | Network partitions, DNS failures, timeouts, auth rejection, rate limits, outages/maintenance | Retries + exponential backoff, fallbacks, timeouts, isolation | `429` / `5xx` / timeout |
| **Input Validation** ([17:23](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1043s)) | Easiest to expect and handle; user-driven bad payloads | Invalid format, out-of-range numbers/lengths, missing required fields | Strict validation at backend entry point (first line of defense) | `400 Bad Request` |
| **Configuration** ([20:08](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1208s)) | Blocks startup or triggers surprise runtime `500`s | Env var / parameter store drift across dev, staging, production | Fail-fast validation of all required config before server starts | Startup crash (preferred) or `500` |

### 1.1 Logic Errors ([02:00](https://www.youtube.com/watch?v=8NaM_9aKS24&t=120s))
- **Silent impact:** No crash, no stack trace — e.g., an e-commerce store applies a discount twice, causing negative shipping costs and losing money on every order for weeks or months ([02:34](https://www.youtube.com/watch?v=8NaM_9aKS24&t=154s)).
- **Three common triggers:** ([03:29](https://www.youtube.com/watch?v=8NaM_9aKS24&t=209s))
  1. **Misunderstood requirements:** Ambiguous sprint/PM/client discussion implemented verbatim and shipped without verification ([03:52](https://www.youtube.com/watch?v=8NaM_9aKS24&t=232s)).
  2. **Flawed algorithms:** Subtle miscalculation in multi-branch rules (e.g., tier/history-based discount workflows) ([04:27](https://www.youtube.com/watch?v=8NaM_9aKS24&t=267s)).
  3. **Missed edge cases:** Unexpected user activity/behavior in payments or discount flows ([04:53](https://www.youtube.com/watch?v=8NaM_9aKS24&t=293s)).
- **Highest blast radius:** Payments/money, security, and long-term silent data corruption ([05:09](https://www.youtube.com/watch?v=8NaM_9aKS24&t=309s)).

### 1.2 Database Errors ([05:25](https://www.youtube.com/watch?v=8NaM_9aKS24&t=325s))

| Subtype | Mechanism | Example | Handling Rule |
|---|---|---|---|
| **Connection Errors** ([05:45](https://www.youtube.com/watch?v=8NaM_9aKS24&t=345s)) | App cannot reach DB (network down, overloaded server, exhausted **connection pool**) | Open TCP connections in pool run dry; avoids per-request TCP handshake cost but fails under saturation ([06:03](https://www.youtube.com/watch?v=8NaM_9aKS24&t=363s)) | Monitor pool exhaustion; treat transient scarcity as recoverable (with backpressure care) |
| **Unique Constraint Violation** ([07:02](https://www.youtube.com/watch?v=8NaM_9aKS24&t=422s)) | Insert/update breaks uniqueness rule | Registering an email that already exists | Cannot be prevented purely by validation (only DB knows uniqueness) — map to user-friendly error ([09:12](https://www.youtube.com/watch?v=8NaM_9aKS24&t=552s)) |
| **Foreign Key Violation** ([07:55](https://www.youtube.com/watch?v=8NaM_9aKS24&t=475s)) | Referencing a missing parent row | Inserting into `orders` with non-nullable `customer_id` absent from `customers` | Strengthen validation layer; still map DB FK error cleanly in global handler |
| **Query Errors** ([09:36](https://www.youtube.com/watch?v=8NaM_9aKS24&t=576s)) | Malformed SQL or excessive execution time | Table typo in `SELECT * FROM ...` or overly complex query timing out | Catch syntax/typo issues before prod; bound complex queries with timeouts |
| **Deadlocks** ([10:19](https://www.youtube.com/watch?v=8NaM_9aKS24&t=619s)) | Circular wait across concurrent DB operations | Multiple transactions each waiting on a lock held by the other | Detect, avoid circular lock ordering, handle safely without corrupting state |

### 1.3 External Service Errors ([10:40](https://www.youtube.com/watch?v=8NaM_9aKS24&t=640s))
- **Typical dependencies:** Payment processors, email providers (e.g., Resend), object storage (S3), caches (Redis), auth providers (Auth0, Clerk), AI APIs (OpenAI) ([10:53](https://www.youtube.com/watch?v=8NaM_9aKS24&t=653s), [13:41](https://www.youtube.com/watch?v=8NaM_9aKS24&t=821s)). Abandoning them isn't practical — design assuming each will fail ([11:21](https://www.youtube.com/watch?v=8NaM_9aKS24&t=681s)).

| Failure Mode | Details | Strategy |
|---|---|---|
| **Network** ([11:55](https://www.youtube.com/watch?v=8NaM_9aKS24&t=715s)) | Connection timeouts, DNS failures, routing-induced **network partitions** across HTTP/TCP/WebSockets | Expect drops; enforce timeouts and safe retries |
| **Authentication** ([12:41](https://www.youtube.com/watch?v=8NaM_9aKS24&t=761s)) | Rejected requests due to bad credentials, expired tokens, insufficient permissions | Delegating auth to Clerk/Auth0 does **not** make your backend automatically safe — never leak sensitive user data in backend logs |
| **Rate Limiting** ([13:33](https://www.youtube.com/watch?v=8NaM_9aKS24&t=813s)) | Triggered by traffic spikes or logic loops hammering APIs → **HTTP `429 Too Many Requests`** ([14:47](https://www.youtube.com/watch?v=8NaM_9aKS24&t=887s)) | **Exponential backoff**: wait (e.g., 1 min → 2 min → 4 min, doubling per `429`) until success ([15:11](https://www.youtube.com/watch?v=8NaM_9aKS24&t=911s)) |
| **Service Outage / Maintenance** ([16:00](https://www.youtube.com/watch?v=8NaM_9aKS24&t=960s)) | Cloud provider (AWS/GCP) or SaaS vendor downtime is inevitable | **Fallbacks** (e.g., Redis down → in-memory cache or secondary Redis node) so core flows (payments, orders) survive ([16:56](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1016s)) |

### 1.4 Input Validation Errors ([17:23](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1043s))
- **First line of defense:** Reject bad or malicious inputs at the entry point with **HTTP `400 Bad Request`** ([17:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1070s), [19:21](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1161s)).
- **Three standard rule classes:**
  - **Format validation:** Email, phone number, date, or strict custom formats (allowlist only expected format) ([18:18](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1098s)).
  - **Range validation:** Numeric min/max, string min/max length, array min/max item count (e.g., 3–100 items) ([18:47](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1127s)).
  - **Required field validation:** Mandatory fields must be present before executing business logic ([19:06](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1146s)).

### 1.5 Configuration Errors ([20:08](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1208s))
- **Classic drift bug:** Add `OPENAI_API_KEY` to local `.env`, merge PR, forget to add it to prod parameter store/secret manager ([20:37](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1237s)).

| Approach | What Happens on Missing/Corrupt Config | Verdict |
|---|---|---|
| **Fail fast at startup** ([21:14](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1274s)) | App refuses to start with a clear operator message; with **blue-green deployments**, the previous healthy version stays live ([21:59](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1319s)) | **Best practice** — zero user impact |
| **Lazy/runtime lookup** ([22:40](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1360s)) | Deployment looks green until a real user hits the handler calling OpenAI → runtime `500` error | **Worst case** — broken production |

---

## 2. Proactive Error Detection ([24:53](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1493s))

> **Rule:** *"The best error handling starts before errors happen."* ([24:53](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1493s))

A shallow ping returning `200 OK` only proves the process is alive—not that it is doing its job ([26:00](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1560s)). Layer health checks from process to dependency:

| Health Check Layer | What to Verify | Concrete Check |
|---|---|---|
| **HTTP / Liveness** ([25:09](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1509s)) | Process responds | Expose `/health` or `/status`; **HTTP status code** matters (`200` healthy vs `400`/`500` unhealthy), not response body |
| **Database** ([26:27](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1587s)) | Connectivity, query latency regression, data integrity | Run a representative query and track duration (e.g., flag jump from `500ms` to `4–5s`) |
| **External Services** ([27:15](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1635s)) | End-to-end reachability & functional validity | Payments: periodic test transactions · Email: test message to internal address · Auth: generate & validate test token |
| **Core Functionality** ([28:21](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1701s)) | Startup readiness & consistency | Verify all required config loaded (fail with actionable message), critical caches populated, internal data structures consistent |

---

## 3. Monitoring & Observability ([29:39](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1779s))

- **Don't track error rates alone:** Performance degradation is the earliest leading indicator before a system breaks ([30:34](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1834s)).
- **Cover all four signal dimensions:**

| Signal Category | What to Track | Why It Matters |
|---|---|---|
| **Error coverage** ([31:14](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1874s)) | HTTP errors, DB errors, external service failures, business logic errors | Avoid blind spots across layers |
| **Performance metrics** ([31:42](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1902s)) | Response times, resource usage, throughput | Catches imminent failure before spikes in `5xx` |
| **Business metrics** ([31:51](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1911s)) | Sudden drops in successful transactions or successful authentications | Detects silent/logic failures even when technical error rates look flat |
| **Structured logs** ([32:25](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1945s)) | JSON logs with rich metadata sent to aggregators (e.g., **Grafana**, **Loki**) | Machine-parseable, searchable dashboards and external retention |

---

## 4. Handling Errors Gracefully: Response, Recovery & Boundaries

### 4.1 Immediate Error Response ([33:32](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2012s))

| Classification | Examples | Immediate Strategy | Critical Pitfall |
|---|---|---|---|
| **Recoverable** ([33:54](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2034s)) | Async email delivery (Resend), transient network errors, temporary DB pool exhaustion | **Retry with exponential backoff** (acceptable when sub-ms latency isn't required) | **Retry amplification:** don't overwhelm an already stressed system ([34:54](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2094s)) |
| **Non-Recoverable** ([35:20](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2120s)) | Hard outage or unrecoverable state | **Containment & graceful degradation**: serve cached data, disable non-essential features, switch to backup/fallback | Letting failure bleed into core flows (payments, orders) |

### 4.2 Error Recovery Strategies ([36:22](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2182s))

- **Automatic recovery** ([36:35](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2195s)): Auto-restart unresponsive processes/services, purge corrupted caches, fail over to backups. Design carefully via testing/trial-and-error — poorly tuned auto-recovery can amplify incidents ([37:15](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2235s)).
- **Manual recovery** ([37:38](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2258s)): Reserved for failures requiring human judgment. Document runbooks so every team member/new hire knows the steps, and **test them ahead of time** so execution is fast under incident stress ([37:52](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2272s)).
- **Data recovery (highest priority)** ([38:29](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2309s)): Code and services are replaceable; **data is the only tangible asset**. Protect integrity with key-point backups, tested restores, transaction log replay, and dedicated recovery tools.

### 4.3 Propagation Control & Error Boundaries ([39:09](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2349s))
- **Intentional bubbling:** Don't swallow/handle every error at the exact line it occurs — higher layers hold the business context needed to log properly, format responses, or trigger recovery ([39:11](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2351s)).
- **Wrap with context:** Catch low-level exceptions, attach context, and propagate up the hierarchy (`try/catch` + stack traces in JS/Python; explicit error returns in Go) ([39:48](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2388s), [48:05](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2885s)).
- **Error boundaries (service isolation)** ([40:55](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2455s)): Stop failures in one service from cascading into others using:
  - **Separate processes** instead of co-locating unrelated workloads
  - **Timeouts** guarding service-level boundaries
  - **Message queues** (e.g., **RabbitMQ**) for async decoupling between services

---

## 5. Global Error Handling: The Final Safety Net ([41:48](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2508s))

A one-time middleware investment that intercepts every error emerging from any backend layer and translates it into a consistent, safe client response ([42:05](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2525s), [47:24](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2844s)).

### 5.1 Layered Architecture & Error Origins ([42:57](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2577s))

| Layer | Responsibility | Typical Errors Thrown / Returned |
|---|---|---|
| **Routing** ([43:03](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2583s)) | Dispatches request to matching handler | Route/method mismatches |
| **Handler** ([43:13](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2593s)) | Payload extraction, deserialization, validation, binding | Validation / custom request errors |
| **Service** ([43:34](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2614s)) | Orchestrates 1+ repository calls & business logic | Internal / domain errors |
| **Repository** ([43:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2630s)) | Leaf unit executing a single DB query (e.g., `getUserById`) | DB errors (`unique`, `foreign_key`, `no_rows`) |
| **Global Error Middleware** ([47:42](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2862s)) | Access to request & response; classifies custom errors | Formats HTTP code + safe user JSON |

- **Language mechanics:** JS/Python `throw` custom errors caught by middleware; Go returns `error` values up `repo → service → handler → middleware` ([48:05](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2885s)).

### 5.2 Standard Error Translation Table (Book Management API Walkthrough)

| Scenario | Layer | Raw Error | Global Handler Output |
|---|---|---|---|
| Book `name` > 500 chars ([45:57](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2757s)) | Handler | Validation error | `400` + field-level validation messages ([49:16](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2956s)) |
| Duplicate book `name` ([46:35](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2795s)) | Repository | Postgres unique constraint violation | `400` — `"book already exists"` ([50:22](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3022s)) |
| `GET /books/123` missing ([51:31](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3091s)) | Repository | SQL driver `no rows` error ([53:17](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3197s)) | `404` — `"book with ID 123 does not exist"` ([54:35](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3275s)) |
| Create book with bad `author_id` ([55:02](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3302s)) | Repository | Foreign key violation | `404` — `"author ID does not exist"` ([56:31](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3391s)) |
| Any unrecognized error ([1:02:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3770s)) | Any | Unclassified / unexpected error | `500` — generic `"something went wrong"` / `"internal server error"` |

Standard JSON error envelope ([50:55](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3055s)):
```json
{
  "code": 400,
  "message": "Book already exists",
  "errors": [{ "field": "name", "reason": "Must not exceed 500 characters" }]
}
```

### 5.3 Two Core Advantages ([57:13](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3433s))
1. **More robust & consistent:** Eliminates forgotten checks in individual repo methods that otherwise leak raw errors or fall through to unhelpful `500`s ([57:37](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3457s)).
2. **Reduced redundancy:** Defines unique/FK/`no_rows`/validation mapping once in one file instead of duplicating error switches across every SQL query and layer ([58:58](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3538s)).

---

## 6. Security Implications of Error Handling ([1:00:10](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3610s))

### 6.1 Never Leak Internal Details ([1:01:07](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3667s))
- **Risk:** Passing raw DB errors straight into response `message` leaks **table names, indexes, and constraint names** — reconnaissance attackers use to craft targeted SQL injection and bypass defenses ([1:01:26](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3686s)).
- **Rule:** Craft explicit user-facing messages for known error types; for the fallback `500` branch, always return a generic string (`"something went wrong"` / `"internal server error"`), never the raw lower-layer message ([1:02:31](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3751s)).

### 6.2 Authentication Errors & Account Enumeration ([1:03:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3830s))
- Follow the **OWASP Cheat Sheet** guidance for auth endpoints ([1:04:45](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3885s)).
- **Anti-pattern (two-step brute-force attack):** ([1:05:57](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3957s))
  1. Attacker sprays emails with one password → `"user with this email does not exist"` confirms misses; `"incorrect password"` confirms a **valid registered email**.
  2. Attacker then password-sprays only the confirmed email until compromised.
- **Fix:** Always return the same generic error on failed login — `"invalid email or password"` (or `"invalid username or password"`) — regardless of whether the email exists ([1:05:27](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3927s)).

### 6.3 Logging Hygiene ([1:07:29](https://www.youtube.com/watch?v=8NaM_9aKS24&t=4049s))
- **Why "internal logs" aren't safe:** High-traffic backends generate hundreds of GBs/day and ship logs to external storage, observability, and analysis vendors — breaches frequently expose leaked logs ([1:08:02](https://www.youtube.com/watch?v=8NaM_9aKS24&t=4082s)).

| Never Log | Log Instead |
|---|---|
| Emails, passwords, API keys, credit card numbers ([1:07:38](https://www.youtube.com/watch?v=8NaM_9aKS24&t=4058s)) | `user_id` + `correlation_id` for full debugging context without PII/secret exposure ([1:08:51](https://www.youtube.com/watch?v=8NaM_9aKS24&t=4131s)) |

---

## 7. Quick Production Rules

| Principle | Rule |
|---|---|
| **Startup config** | Validate all required env vars/secrets before accepting traffic; prefer startup crash under blue-green over runtime `500`s ([21:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1310s)) |
| **Deep health checks** | Verify DB queries + latency, external service test calls, and populated caches—not just HTTP `200` pings ([26:00](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1560s)) |
| **Observability** | Alert on error rates **plus** performance regressions and business metric drops; emit structured JSON logs ([30:34](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1834s), [32:25](https://www.youtube.com/watch?v=8NaM_9aKS24&t=1945s)) |
| **Retry discipline** | Use exponential backoff only on recoverable errors (e.g., `429`, async email, transient DB pool limits); never hammer stressed systems ([34:54](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2094s)) |
| **Containment** | Isolate service boundaries with separate processes, timeouts, and message queues (e.g., RabbitMQ); degrade gracefully with fallbacks ([40:55](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2455s)) |
| **Centralize mapping** | Bubble custom errors to one global error middleware; map `validation`/`unique` → `400`, `no_rows`/`FK` → `404`, unknown → generic `500` ([48:56](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2936s)) |
| **Data first** | Treat data as the irreplaceable asset—maintain backups, tested restores, and transaction log replay ([38:29](https://www.youtube.com/watch?v=8NaM_9aKS24&t=2309s)) |
| **Security by default** | Sanitize `500` messages, unify auth failure text, and log `user_id` + `correlation_id` instead of PII/secrets ([1:02:50](https://www.youtube.com/watch?v=8NaM_9aKS24&t=3770s), [1:08:51](https://www.youtube.com/watch?v=8NaM_9aKS24&t=4131s)) |
