---
title: "9. Validations and transformations for backend engineers"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=qedj_JjjL-U"
video_id: qedj_JjjL-U
published: 2025-01-12
duration: "42:47"
tags: [backend, validation, transformation, api-design, security, architecture]
---

# Validations and Transformations

> **Core idea:** Run a unified validation-and-transformation pipeline at the server entry point — after route matching and before business logic — to enforce data integrity, security, and clean `400` errors instead of letting malformed inputs leak into services/DB and trigger `500`s ([03:50](https://www.youtube.com/watch?v=qedj_JjjL-U&t=230s), [04:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=273s), [13:14](https://www.youtube.com/watch?v=qedj_JjjL-U&t=794s)).

## Mental Model

```mermaid
graph TD
    Inputs["Untrusted Inputs<br/>(JSON Body, Query Params, Path Params, Headers)"] --> Pipeline["Validation & Transformation Pipeline<br/>(Middleware / Utility + Schema)"]
    Pipeline --> Validations["Validations (Reject -> 400)"]
    Pipeline --> Transforms["Transformations (Normalize / Cast)"]
    Validations --> Syn["Syntactic (email, phone, date format)"]
    Validations --> Sem["Semantic (future DOB, age <= 120)"]
    Validations --> Typ["Type (string, number, boolean, array<T>)"]
    Validations --> Cmp["Complex (cross-field & conditional)"]
    Transforms --> Cast["Type Casting (query '2' -> 2)"]
    Transforms --> Norm["Normalization (lowercase email, prefix '+', date format)"]
```

```mermaid
sequenceDiagram
    participant C as Client (Web / Postman / Insomnia)
    participant R as Route Matcher
    participant VP as Validation & Transform Pipeline
    participant Ctrl as Controller Layer (HTTP)
    participant Svc as Service Layer (Business Logic)
    participant Repo as Repository Layer (DB / Redis)
    C->>R: HTTP Request
    R->>VP: Matched route payload
    alt Invalid input
        VP-->>C: 400 Bad Request + structured field errors
    else Valid & transformed
        VP->>Ctrl: Clean, typed input
        Ctrl->>Svc: Invoke service method
        Svc->>Repo: Query / persist data
        Repo-->>Svc: Result
        Svc-->>Ctrl: Domain output
        Ctrl-->>C: 200 OK (HTTP response)
    end
```

## 1. Layered Backend Architecture & Exact Placement

| Layer | Responsibility | Knows About HTTP? | Timestamp |
| :--- | :--- | :--- | :--- |
| **Controller** | Handles incoming client data, status codes (`200`/`400`/`500`), response formatting; calls service | Yes | [01:48](https://www.youtube.com/watch?v=qedj_JjjL-U&t=108s), [02:34](https://www.youtube.com/watch?v=qedj_JjjL-U&t=154s) |
| **Service** | Business logic, orchestrating repo calls, emails, notifications, webhooks | No | [00:59](https://www.youtube.com/watch?v=qedj_JjjL-U&t=59s), [01:13](https://www.youtube.com/watch?v=qedj_JjjL-U&t=73s) |
| **Repository** | Database connections, CRUD queries, persistent storage (SQL, Redis, etc.) | No | [00:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=33s), [00:47](https://www.youtube.com/watch?v=qedj_JjjL-U&t=47s) |

- **Exact placement:** Immediately **after route matching** and **before** controller logic invokes the service layer or repository ([04:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=273s), [04:46](https://www.youtube.com/watch?v=qedj_JjjL-U&t=286s)).
- **Scope of inputs to validate:** **Everything** from the client — JSON request body, query parameters, path parameters, and headers ([05:26](https://www.youtube.com/watch?v=qedj_JjjL-U&t=326s), [05:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=339s)).
- **Implementation pattern:** A reusable **middleware or utility function** accepting a per-endpoint schema ([07:29](https://www.youtube.com/watch?v=qedj_JjjL-U&t=449s), [07:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=459s)).

## 2. Why Entry-Point Validation Matters (`400` vs `500`)

- **Failure cascade without validation:** Sending `{"name": 0}` for a book name bypasses the controller/service and hits a PostgreSQL `books` table where `name` is `TEXT NOT NULL` → DB rejects the insert → server returns **`500 Internal Server Error`** (poor UX, exposes unexpected state) ([09:56](https://www.youtube.com/watch?v=qedj_JjjL-U&t=596s), [11:44](https://www.youtube.com/watch?v=qedj_JjjL-U&t=704s), [12:27](https://www.youtube.com/watch?v=qedj_JjjL-U&t=747s)).
- **With entry-point validation:** Reject immediately with **`400 Bad Request`** and actionable field-level messages so the client knows what to fix ([13:16](https://www.youtube.com/watch?v=qedj_JjjL-U&t=796s), [13:24](https://www.youtube.com/watch?v=qedj_JjjL-U&t=804s)).
- **Progressive validation order (example `name` field):**
  1. **Presence:** Does key `name` exist? If missing → required error ([07:47](https://www.youtube.com/watch?v=qedj_JjjL-U&t=467s)).
  2. **Type:** Is value a `string` (not array/boolean/number)? If not → type mismatch error ([08:04](https://www.youtube.com/watch?v=qedj_JjjL-U&t=484s)).
  3. **Constraint:** Is length within `5..100` chars? If too short/long → length error ([08:35](https://www.youtube.com/watch?v=qedj_JjjL-U&t=515s)).
- **Bonus — self-documenting APIs:** Hitting an endpoint with an empty `{}` payload returns an array of required fields and constraints, doubling as fallback documentation when docs are unavailable ([27:25](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1645s), [27:49](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1669s)).

## 3. Types of Validations

| Type | What It Checks | Examples from Demos | Failure Example → Error |
| :--- | :--- | :--- | :--- |
| **Syntactic** | Conforms to a known structural/string pattern ([15:58](https://www.youtube.com/watch?v=qedj_JjjL-U&t=958s)) | Email (`local@domain.tld`), phone (country code + digits), date (`YYYY-MM-DD`) ([16:25](https://www.youtube.com/watch?v=qedj_JjjL-U&t=985s), [17:04](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1024s), [17:35](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1055s)) | Random string for email → invalid email format; number for phone → expected string ([14:40](https://www.youtube.com/watch?v=qedj_JjjL-U&t=880s), [15:08](https://www.youtube.com/watch?v=qedj_JjjL-U&t=908s)) |
| **Semantic** | Value makes real-world/domain sense ([17:58](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1078s)) | DOB not in future; human age in `1..120` ([18:27](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1107s), [29:52](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1792s)) | Future DOB (`2026-...`) → cannot be in the future; age `430` → must be `<= 120` ([29:10](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1750s), [29:46](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1786s)) |
| **Type** | Matches expected data type recursively ([19:36](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1176s)) | `string`, `number`, `boolean`, `array`, nested JSON object; element-level type (`array<string>`) ([19:45](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1185s), [36:49](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2209s)) | `[1, 2]` where `string[]` expected → element `0` expected string ([36:34](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2194s), [36:49](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2209s)) |
| **Complex** | Cross-field equality or conditional requirements ([32:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1953s)) | `password` min length 8 + must equal `passwordConfirmation`; `partner` required iff `married === true` ([31:10](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1870s), [31:30](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1890s), [32:04](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1924s)) | Mismatched passwords → passwords don't match; `married: true` without `partner` → partner name required ([31:23](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1883s), [32:07](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1927s)) |

### Validation Demo Endpoint Summary

- **Syntactic (`POST /api/valid/syntactic`)** ([13:58](https://www.youtube.com/watch?v=qedj_JjjL-U&t=838s)): Requires `email` (valid email format), `phone` (string, not number), `date` (`YYYY-MM-DD`).
- **Semantic** ([28:06](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1686s)–[30:06](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1806s)): Requires `dob` (valid past date; `1995-06-12` passes, `2026` rejected) and `age` (`1..120`; `43` passes, `365`/`430` rejected).
- **Complex** ([30:18](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1818s)–[32:58](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1978s)): `password` (`>= 8` chars) + `passwordConfirmation` (exact match) + `married` (`boolean`); `partner` is optional when `married: false`, required when `married: true`.
- **Type** ([35:23](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2123s)–[37:21](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2241s)): Enforces `stringField`, `numberField`, `arrayField` (with per-element `string` validation), `booleanField`.

## 4. Data Transformations

- **Definition:** Operations executed on incoming client data to convert/normalize it into the format required for validation or the service layer ([21:21](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1281s), [25:38](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1538s)).
- **Ordering:** Can run **before** validation (e.g., casting query strings to numbers so numeric range checks can execute) or **after** validation (e.g., formatting validated fields for downstream services) ([25:11](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1511s), [25:28](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1528s)).
- **Keep together:** Co-locate validation and transformation in **one pipeline** so every input rule lives in a single place rather than scattered across handlers ([25:46](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1546s), [26:12](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1572s)).

### Common Transformation Patterns

| Pattern | Input | Transformed Output | Why | Timestamp |
| :--- | :--- | :--- | :--- | :--- |
| **Type casting (query params)** | `?page=2&limit=20` (arrives as `"2"`, `"20"`) | `page: 2`, `limit: 20` (numbers) | All HTTP query param values are strings by default; casting is server's job before numeric checks (`0 < page < 500`, `0 < limit < 10000`) | [22:34](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1354s), [23:17](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1397s), [24:43](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1483s) |
| **Case normalization** | Mixed-case email (`TeSt@...`) | All lowercase (`test@...`) | Consistent storage and downstream lookups | [33:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2019s), [34:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2073s) |
| **Prefix formatting** | Phone without `+` | Phone prefixed with `+` | Standardized format expected by service layer | [34:06](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2046s), [34:49](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2089s) |
| **Date reformatting** | Raw client date string | Service-expected date format | Uniform internal representation | [34:58](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2098s) |

## 5. Frontend vs Backend Validation

> **Golden rule:** **Always implement both.** Never treat frontend validation as a substitute for backend validation ([37:30](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2250s), [38:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2319s)).

| Dimension | Frontend (Client-Side) | Backend (Server-Side) |
| :--- | :--- | :--- |
| **Primary purpose** | **UX** — immediate inline feedback before firing network request ([38:50](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2330s), [41:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2493s)) | **Security & data integrity** — mandatory enforcement ([39:20](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2360s), [42:21](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2541s)) |
| **Bypassable?** | Yes — API clients (Postman, Insomnia, curl) talk straight to the API with zero form validation ([39:45](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2385s), [39:52](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2392s)) | No — every request passes through the server pipeline ([40:25](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2425s)) |
| **Design posture** | Helpful and fast; reduces wasted round-trips ([39:02](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2342s)) | As strict and specific as possible, independent of client behavior ([40:28](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2428s)) |

## Quick Rules Checklist

- **Validate at the boundary** (body + query + path + headers) before calling services or databases ([04:33](https://www.youtube.com/watch?v=qedj_JjjL-U&t=273s), [05:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=339s)).
- **Return `400` for bad input**, never let schema/type mismatches fall through to DB constraints and return `500` ([12:34](https://www.youtube.com/watch?v=qedj_JjjL-U&t=754s), [13:16](https://www.youtube.com/watch?v=qedj_JjjL-U&t=796s)).
- **Cast query params explicitly** — they always arrive as strings ([23:17](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1397s), [24:54](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1494s)).
- **Combine validation + transformation in one pipeline** per route schema ([25:46](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1546s)).
- **Never skip server-side checks** even when the web form already validates ([38:39](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2319s), [40:10](https://www.youtube.com/watch?v=qedj_JjjL-U&t=2410s)).
