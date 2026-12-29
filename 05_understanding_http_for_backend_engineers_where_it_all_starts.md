---
title: "5. Understanding HTTP for backend engineers, where it all starts"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=a3C1DMswClQ"
video_id: a3C1DMswClQ
published: 2024-09-27
duration: "1:18:13"
tags: [http, backend, cors, caching, headers, status-codes, tls, https, compression, streaming]
---

# Understanding HTTP for Backend Engineers

> **Core idea:** HTTP is a stateless, client-initiated, application-layer (OSI L7) request-response protocol where **headers carry extensible metadata**, **methods declare intent**, **status codes standardize outcomes**, and cross-cutting concerns (CORS, caching, negotiation, compression, keep-alive, streaming, TLS) compose on top without changing the message format ([00:15](https://www.youtube.com/watch?v=a3C1DMswClQ&t=15s)).

## Mental Model

```mermaid
graph TD
    HTTP["HTTP (OSI Layer 7 / Application)"]
    HTTP --> Core["Core Principles"]
    Core --> SL["Stateless (Self-Contained Requests)"]
    Core --> CS["Client-Server (Client Always Initiates)"]
    HTTP --> Trans["Transport & Security"]
    Trans --> V1["HTTP/1.0-1.1 (TCP, Text)"]
    Trans --> V2["HTTP/2 (TCP, Binary, Multiplexed)"]
    Trans --> V3["HTTP/3 (QUIC / UDP, No HOL Blocking)"]
    Trans --> TLS["HTTPS (HTTP over TLS 1.3)"]
    HTTP --> Msg["Message Anatomy"]
    Msg --> Req["Request (Method, URL, Version, Headers, Body)"]
    Msg --> Res["Response (Version, Status Code, Headers, Body)"]
    HTTP --> Sub["Protocol Mechanisms"]
    Sub --> CORS["CORS / OPTIONS (Same-Origin Policy)"]
    Sub --> Cache["Caching (ETag, Last-Modified, 304)"]
    Sub --> Neg["Negotiation & Compression (Accept*, gzip)"]
    Sub --> Large["Large Payloads (multipart, SSE/Chunks)"]
```

```mermaid
sequenceDiagram
    participant C as Client / Browser
    participant S as Server / API
    Note over C,S: Connection setup (TCP 3-way handshake + TLS, reused via Keep-Alive)
    opt Cross-origin non-simple request (CORS Preflight)
        C->>S: OPTIONS /resource (Origin, Access-Control-Request-Method/Headers)
        S-->>C: 204 No Content (Allow-Origin, Allow-Methods, Allow-Headers, Max-Age)
    end
    C->>S: GET/POST/PATCH/PUT/DELETE (Headers, Auth, Accept*, If-None-Match)
    alt Resource unchanged (ETag / Last-Modified match)
        S-->>C: 304 Not Modified (no body)
    else Resource fetched or mutated
        S-->>C: 200/201/204 + Headers (ETag, Content-Encoding: gzip) + Body
    end
```

---

## 1. Core Principles & Transport Layer

- **Statelessness** ([00:39](https://www.youtube.com/watch?v=a3C1DMswClQ&t=39s)): Every request is self-contained; the server retains zero memory of prior requests and treats each arrival as a new, unrelated event. Auth/session context (cookies, tokens, headers) must be resent on every call.
  - **Simplicity:** Servers avoid in-memory session storage and recovery logic ([01:36](https://www.youtube.com/watch?v=a3C1DMswClQ&t=96s)).
  - **Scalability & resilience:** Any server instance can serve any request; a server crash loses no in-flight interaction state.
  - **State layer:** App continuity (logins, shopping carts) is built *on top* using cookies, sessions, or tokens.
- **Client-Server model** ([02:31](https://www.youtube.com/watch?v=a3C1DMswClQ&t=151s)): Communication is **always initiated by the client** (browser, mobile app, API consumer). The client supplies URL, method, headers, and optional body; the server hosts resources and returns responses.
- **Transport reliability** ([04:13](https://www.youtube.com/watch?v=a3C1DMswClQ&t=253s)): HTTP does not mandate a connection-oriented transport—only a *reliable* one that doesn't silently drop messages. On the internet, HTTP/1.x and HTTP/2 use **TCP** (connection-based, 3-way handshake ([05:39](https://www.youtube.com/watch?v=a3C1DMswClQ&t=339s))) over UDP because TCP guarantees reliability.
- **OSI placement** ([04:45](https://www.youtube.com/watch?v=a3C1DMswClQ&t=285s)): Backend engineers work primarily at **Layer 7 (Application)**. TCP handshakes and TLS encryption operate beneath it. HTTP and HTTPS share the same application semantics; HTTPS layers TLS encryption and certificates underneath ([03:35](https://www.youtube.com/watch?v=a3C1DMswClQ&t=215s)).

---

## 2. Evolution of HTTP

| Version | Transport | Format | Key Additions | Primary Limitation / Fix |
|---|---|---|---|---|
| **HTTP/1.0** ([05:54](https://www.youtube.com/watch?v=a3C1DMswClQ&t=354s)) | TCP | Text | Baseline request/response | New TCP connection opened & closed per request (high latency/overhead) |
| **HTTP/1.1** ([06:07](https://www.youtube.com/watch?v=a3C1DMswClQ&t=367s)) | TCP | Text | **Persistent connections** (default), chunked transfer encoding, improved caching | Multiple concurrent requests still stall sequentially on one connection |
| **HTTP/2** ([06:29](https://www.youtube.com/watch?v=a3C1DMswClQ&t=389s)) | TCP | **Binary framing** | **Multiplexing** over one connection, **HPACK** header compression, server push | Still suffers TCP-level **head-of-line (HOL) blocking** on packet loss |
| **HTTP/3** ([06:47](https://www.youtube.com/watch?v=a3C1DMswClQ&t=407s)) | **QUIC (over UDP)** | Binary | Faster connection setup, lower latency, better packet-loss handling, multiplexing | Eliminates TCP HOL blocking |

---

## 3. HTTP Message Anatomy

Messages are structured text (in HTTP/1.x) divided by a **mandatory blank line** separating headers from the body ([07:31](https://www.youtube.com/watch?v=a3C1DMswClQ&t=451s), [08:32](https://www.youtube.com/watch?v=a3C1DMswClQ&t=512s)):

```http
POST /api/users HTTP/1.1              # Start line: Method, URL, Version
Host: api.example.com                 # Target server domain
Content-Type: application/json        # Headers (key: value metadata)
Authorization: Bearer <TOKEN>
                                      # Blank line = end of headers
{"name": "Alice"}                     # Optional request body
```

```http
HTTP/1.1 200 OK                       # Status line: Version, Status Code, Reason
Content-Type: application/json        # Response headers
Content-Length: 27
                                      # Blank line = end of headers
{"id": 1, "name": "Alice"}            # Optional response body
```

- **Request start line:** Method + resource path + HTTP version ([07:45](https://www.youtube.com/watch?v=a3C1DMswClQ&t=465s)).
- **Response status line:** HTTP version + 3-digit status code + reason phrase ([08:48](https://www.youtube.com/watch?v=a3C1DMswClQ&t=528s)).

---

## 4. HTTP Headers

**Why headers exist (parcel analogy):** Just as shipping addresses sit on the *outside* of a box so couriers can route it without opening the package, headers keep routing, auth, caching, and encoding metadata outside the body for fast inspection ([09:07](https://www.youtube.com/watch?v=a3C1DMswClQ&t=547s), [09:53](https://www.youtube.com/watch?v=a3C1DMswClQ&t=593s)).

### Header Categories ([11:13](https://www.youtube.com/watch?v=a3C1DMswClQ&t=673s))

| Category | Scope | Purpose | Key Examples |
|---|---|---|---|
| **Request** ([11:24](https://www.youtube.com/watch?v=a3C1DMswClQ&t=684s)) | Client → Server | Client environment, credentials, preferences | `User-Agent`, `Authorization` (`Bearer <TOKEN>`), `Accept`, `Accept-Language`, `Accept-Encoding` |
| **General** ([12:07](https://www.youtube.com/watch?v=a3C1DMswClQ&t=727s)) | Both | Message-level metadata (not body representation) | `Date`, `Cache-Control` (`no-cache`, `max-age`), `Connection` (`keep-alive`, `close`) |
| **Representation** ([12:34](https://www.youtube.com/watch?v=a3C1DMswClQ&t=754s)) | Request or Response | Describes the transmitted body payload | `Content-Type`, `Content-Length` (bytes), `Content-Encoding` (`gzip`, `deflate`), `ETag` |
| **Security** ([13:15](https://www.youtube.com/watch?v=a3C1DMswClQ&t=795s)) | Mostly Server → Client | Constrains browser behavior & hardens transport | See table below |

### Security Headers

| Header | Effect | Mitigates |
|---|---|---|
| `Strict-Transport-Security` (**HSTS**) | Forces HTTPS-only communication | Protocol downgrade attacks |
| `Content-Security-Policy` (**CSP**) | Restricts allowed JS/CSS/image sources | Cross-site scripting (**XSS**) |
| `X-Frame-Options` | Blocks page embedding inside `<iframe>` | Clickjacking |
| `X-Content-Type-Options` | Disables MIME type guessing (`nosniff`) | MIME-type sniffing attacks |
| `Set-Cookie` (`HttpOnly`, `Secure`) | Blocks JS access (`HttpOnly`); HTTPS-only (`Secure`) | Cookie theft via XSS / plaintext sniffing |

### Two Core Header Properties
- **Extensibility** ([14:19](https://www.youtube.com/watch?v=a3C1DMswClQ&t=859s)): New capabilities (HSTS, content negotiation, custom `X-*` headers) ship purely by adding metadata without altering the HTTP protocol itself.
- **Remote control** ([15:09](https://www.youtube.com/watch?v=a3C1DMswClQ&t=909s)): Headers let one side instruct the other—clients dictate format (`Accept`) and auth (`Authorization`); servers dictate caching (`Cache-Control`, `Expires`).

---

## 5. HTTP Methods & Idempotency

Methods define the **semantic intent** of a request ([16:22](https://www.youtube.com/watch?v=a3C1DMswClQ&t=982s)).

| Method | Intent | Request Body | Idempotent? | Notes |
|---|---|---|---|---|
| `GET` ([16:55](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1015s)) | Fetch resource (read-only) | No | **Yes** | Must not mutate server state |
| `POST` ([17:00](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1020s)) | Create resource | Yes | **No** ([19:22](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1162s)) | Calling twice creates two distinct resources |
| `PATCH` ([17:12](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1032s)) | Partial / selective update | Yes | Context-dependent | Append or update specific fields (e.g., name only) |
| `PUT` ([17:22](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1042s)) | **Complete** replacement | Yes | **Yes** | Overwriting with the same payload repeatedly yields the same state |
| `DELETE` ([17:56](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1076s)) | Remove resource | Usually no | **Yes** | Resource can only be deleted once; repeats leave it deleted |
| `OPTIONS` ([20:08](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1208s)) | Query server capabilities | No | **Yes** | Used automatically by browsers for CORS preflight |
| `HEAD` | Referenced as a simple CORS method ([21:44](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1304s)) | No | **Yes** | Qualifies for simple cross-origin requests alongside `GET`/`POST` |

- **Idempotent vs non-idempotent** ([18:03](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1083s)): An idempotent method produces the **same server result** whether called once or *N* times (`GET`, `PUT`, `DELETE`). Non-idempotent (`POST`) produces different side effects per call (e.g., creating duplicate notes).
- **Rule of thumb — `PATCH` vs `PUT`** ([17:51](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1071s)): Developers frequently misuse `PUT` for partial edits. **Default to `PATCH` unless you specifically intend full-resource replacement.**

---

## 6. OPTIONS, Same-Origin Policy & CORS

- **Same-Origin Policy (SOP)** ([20:50](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1250s)): Browser-enforced rule restricting web pages from reading responses from a different origin (different domain **or different port**, e.g., `localhost:5173` → `localhost:3000` ([31:57](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1917s))).
- **CORS** (Cross-Origin Resource Sharing): Browser-enforced opt-in protocol allowing servers to declare which cross-origin clients, methods, and headers are permitted.

### Simple Request vs Preflighted Request

| Aspect | Simple Request ([21:44](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1304s)) | Preflighted Request ([24:11](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1451s)) |
|---|---|---|
| **When used** | Cross-origin + meets *none* of the preflight triggers | Cross-origin + meets **ANY ONE** of the 3 triggers below |
| **Extra round trip?** | No (direct request sent with `Origin` header) | Yes (`OPTIONS` sent first; actual request sent only if approved) |
| **Browser check** | Response must contain `Access-Control-Allow-Origin` matching `Origin` or `*` | Preflight must return `204` (success) + matching Allow-* headers |
| **On missing header** | Browser blocks JS from reading the response (CORS error) ([23:25](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1405s)) | Browser blocks the original request entirely ([33:43](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2023s)) |

### 3 Preflight Trigger Conditions (OR Logic) ([24:42](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1482s))
A cross-origin request triggers an `OPTIONS` preflight if **any one** holds:
1. **Non-simple method:** Anything other than `GET`, `POST`, or `HEAD` (e.g., `PUT`, `DELETE`).
2. **Non-simple headers:** Anything beyond standard/general headers (e.g., `Authorization` or custom headers).
3. **Non-simple `Content-Type`:** Anything other than `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` ([25:37](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1537s)).
   - **Real-world gotcha:** Because modern APIs send `Content-Type: application/json`, **most cross-origin API calls are preflighted** even for `POST`.

### Preflight Wire Flow ([26:20](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1580s), [27:47](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1667s))

```http
# 1. Browser sends preflight (no body)
OPTIONS /api/resource HTTP/1.1
Host: api.example.com
Origin: https://example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type

# 2. Server approves capabilities
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.com     # exact origin or *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: content-type, authorization
Access-Control-Max-Age: 86400                        # cache preflight 24h (0 disables)
Content-Length: 0
```

- **Caching preflights:** `Access-Control-Max-Age: 86400` tells the browser to reuse the preflight result for 24 hours, avoiding repeated `OPTIONS` round trips and saving bandwidth ([28:52](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1732s)).
- **Burp Suite inspection tips** ([29:46](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1786s), [30:33](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1833s)):
  - Set `Access-Control-Max-Age: 0` during local testing so browsers don't suppress `OPTIONS` preflights ([37:48](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2268s)).
  - Disable browser caching when verifying removed CORS headers.
  - Note: Even a different local port (`:5173` vs `:3000` / `:3001`) counts as cross-origin.

---

## 7. Response Status Codes

Three-digit standardized codes communicating outcome without parsing the response body ([38:50](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2330s), [41:12](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2472s)).

| Range | Class | Meaning |
|---|---|---|
| **1xx** | Informational | Interim protocol-level signal |
| **2xx** | Success | Request received, understood, accepted |
| **3xx** | Redirection | Further action / alternate URL / cache reuse |
| **4xx** | Client Error | Invalid request, auth, permissions, or rate limit |
| **5xx** | Server Error | Server/proxy failure or timeout |

### Essential Codes Reference

| Code | Name | When to Return / Meaning |
|---|---|---|
| `100` ([41:37](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2497s)) | Continue | Headers accepted; client may send large request body |
| `101` ([42:01](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2521s)) | Switching Protocols | Upgrading protocol (e.g., HTTP → WebSocket) |
| `200` ([42:34](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2554s)) | OK | Standard success (e.g., `GET` returning data) |
| `201` ([42:50](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2570s)) | Created | Resource created (e.g., `POST` form/record creation) |
| `204` ([43:06](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2586s)) | No Content | Success with empty body (`OPTIONS` preflight, `DELETE`) |
| `301` ([43:47](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2627s)) | Moved Permanently | Route permanently relocated (e.g., `/user` → `/person`); use new URL |
| `302` ([44:31](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2671s)) | Found (Temp Redirect) | Temporary detour (e.g., short campaign); keep calling original URL |
| `304` ([45:13](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2713s)) | Not Modified | Conditional `GET` matched; reuse cached copy (no body sent) |
| `400` ([46:10](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2770s)) | Bad Request | Malformed/invalid payload (wrong type, missing required field, invalid email) |
| `401` ([46:46](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2806s)) | Unauthorized | Missing, invalid, or expired authentication (e.g., JWT/cookie) → client logs user out |
| `403` ([47:17](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2837s)) | Forbidden | **Authenticated**, but lacks permission (e.g., User A deleting User B's resource) |
| `404` ([47:44](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2864s)) | Not Found | Wrong URL or resource deleted/unavailable |
| `405` ([48:04](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2884s)) | Method Not Allowed | Valid route, unsupported HTTP method (e.g., `PUT` on a `GET`/`POST`-only endpoint) |
| `409` ([48:34](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2914s)) | Conflict | State collision (e.g., duplicate unique folder name) |
| `429` ([49:14](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2954s)) | Too Many Requests | Rate limit exceeded (e.g., >60 req/s per client) |
| `500` ([49:49](https://www.youtube.com/watch?v=a3C1DMswClQ&t=2989s)) | Internal Server Error | Unhandled exception or unexpected server crash |
| `501` ([50:22](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3022s)) | Not Implemented | Method/feature not supported yet (planned for future) |
| `502` ([50:48](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3048s)) | Bad Gateway | Proxy/load balancer (e.g., Nginx) received an **invalid** response from upstream |
| `503` ([51:13](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3073s)) | Service Unavailable | Temporarily overloaded or under maintenance; retry later |
| `504` ([51:36](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3096s)) | Gateway Timeout | Proxy/load balancer got **no response** from upstream before timeout |

- **Key distinctions:**
  - `401` (who are you? — unauthenticated / expired token) vs `403` (you can't do that — authenticated, denied permission).
  - `502` (upstream returned invalid response) vs `504` (upstream timed out). Typically emitted by reverse proxies like Nginx, not app handlers.
- **Security rule for `500`:** Return a generic message (`Internal Server Error`) — never leak stack traces or internal details to clients ([54:58](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3298s)).

---

## 8. HTTP Caching & Conditional Requests

Stores response copies for reuse to cut load time, bandwidth, and server load ([55:19](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3319s)).

| Header | Direction | Role |
|---|---|---|
| `Cache-Control: max-age=10` | Response | Max freshness duration in seconds (e.g., cache 10s) |
| `ETag` | Response | Content hash / version identifier (e.g., `3141` → `2943`) |
| `Last-Modified` | Response | Timestamp of last resource change |
| `If-None-Match` | Request | Client sends cached `ETag`; server returns `304` if unchanged |
| `If-Modified-Since` | Request | Client sends cached `Last-Modified`; server returns `304` if unchanged |

### Revalidation Lifecycle
1. **Initial `GET`** ([56:41](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3401s)): Server sends `200 OK` + body + `Cache-Control: max-age=10`, `ETag: 3141`, `Last-Modified: <date>`.
2. **Repeat `GET` (unchanged)** ([58:09](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3489s)): Client attaches `If-None-Match: 3141` and `If-Modified-Since: <date>`. Server matches → returns **`304 Not Modified`** (empty body); client reuses cached copy.
3. **Update resource** ([59:46](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3586s)): Mutation changes the server copy and produces a new `ETag: 2943`.
4. **Next `GET` (stale cache):** Client still sends old `If-None-Match: 3141`. Mismatch → server returns **`200 OK`** + fresh body + `ETag: 2943`.
5. **Subsequent `GET`:** Client sends `If-None-Match: 2943` → matches → **`304 Not Modified`**.

- **Production pitfall** ([1:01:36](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3696s)): Manually maintaining ETags is error-prone—if a mutation forgets to rotate the ETag, clients remain stuck on stale cached data. HTTP caching works well for simple cases, while complex apps often prefer **client-side caching libraries** (e.g., React Query) for fine-grained refetch/invalidation control.

---

## 9. Content Negotiation & Compression

Mechanism for client and server to agree on the best representation of a resource ([1:02:29](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3749s)).

| Dimension | Request Header | Response Header | Example Values |
|---|---|---|---|
| **Media type** ([1:03:20](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3800s)) | `Accept` | `Content-Type` | `application/json`, `application/xml`, `text/html` |
| **Language** | `Accept-Language` | — | `en`, `es` (English → Spanish demo [1:04:29](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3869s)) |
| **Encoding / Compression** | `Accept-Encoding` | `Content-Encoding` | `gzip`, `deflate`, `br`, `zstd` ([1:05:15](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3915s)) |

- **Compression impact (demo)** ([1:06:54](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4014s), [1:08:09](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4089s)):

| 11,000-entry JSON payload | `Content-Encoding` | Transfer Size |
|---|---|---|
| Compressed | `gzip` | **3.8 MB** |
| Uncompressed | *(none)* | **26 MB** (~6.8× larger) |

Server compresses large payloads; client decompresses transparently using `Content-Encoding`.

---

## 10. Persistent Connections & Keep-Alive

- **Problem in HTTP/1.0** ([1:08:51](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4131s)): Opening and tearing down a TCP connection for every request/response pair is slow and resource-intensive.
- **HTTP/1.1 defaults** ([1:09:51](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4191s)): Connections are **persistent by default**—multiple requests/responses reuse the same TCP connection until closed.

| Header | Effect |
|---|---|
| `Connection: keep-alive` | Explicitly requests reusing the connection (default in HTTP/1.1) |
| `Keep-Alive: timeout=..., max=...` | Controls max idle time (`timeout`) and max request count (`max`) before closing |
| `Connection: close` | Closes TCP connection immediately after response (HTTP/1.0 default; optional override in HTTP/1.1) |

---

## 11. Large Payloads: Multipart & Streaming

Standard JSON bodies are poorly suited for large binary uploads or huge responses ([1:11:05](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4265s)).

### Client → Server: `multipart/form-data` ([1:11:43](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4303s))
- Used for uploading files (images, video, audio, binary data) in delimited parts.
- **`Content-Type: multipart/form-data; boundary=<DELIMITER>`** ([1:12:26](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4346s)): The `boundary` token marks the start and end of each binary part inside the `POST` body, paired with `Content-Length`.

### Server → Client: Streaming / Chunked Transfer ([1:13:35](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4415s))
- Streams large payloads incrementally so the client appends chunks as they arrive instead of waiting for the full body.
- Key response headers shown ([1:14:22](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4462s)):
  - `Content-Type: text/event-stream` (Server-Sent Events streaming)
  - `Connection: keep-alive` (holds the connection open until all chunks finish)

---

## 12. SSL, TLS & HTTPS

| Term | Status | Role ([1:15:18](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4518s)) |
|---|---|---|
| **SSL** | **Deprecated** | Original encryption protocol; retired due to security vulnerabilities |
| **TLS** | **Current standard (TLS 1.3)** ([1:16:00](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4560s), [1:16:30](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4590s)) | Modern successor to SSL; uses **certificates** to authenticate servers and encrypts data in transit against eavesdropping/tampering |
| **HTTPS** | **Standard** ([1:16:34](https://www.youtube.com/watch?v=a3C1DMswClQ&t=4594s)) | HTTP layered over TLS — identical HTTP semantics, protecting credentials and payloads in transit |
