---
title: "29. Webhooks: how the server calls you"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=eWM0CVReP04"
video_id: eWM0CVReP04
published: 2026-09-07
duration: "56:06"
tags: [webhooks, hmac, idempotency, outbox, ssrf, retries, event-driven, security]
---

# Webhooks: How the Server Calls You

> **Core idea:** A webhook flips service-to-service communication into a reverse API call — an HTTP `POST` sent by a provider when an event occurs — which requires HMAC verification over raw bytes, replay/SSRF defenses, idempotent transactional ingestion, a thin ack-fast receiver, and a transactional outbox + backoff dispatcher when sending ([05:21](https://www.youtube.com/watch?v=eWM0CVReP04&t=321s)).

## Mental Model

```mermaid
graph TD
    WH["Webhooks (Server-to-Server HTTP POST)"]
    WH --> Recv["Receiver Side (Consumer)"]
    WH --> Send["Sender Side (Provider)"]
    Recv --> R1["Raw-Byte HMAC Verify + Constant-Time Equal"]
    Recv --> R2["Timestamp Check (Anti-Replay)"]
    Recv --> R3["Tx: Insert delivery_id (UNIQUE) + Enqueue Work"]
    Recv --> R4["Return 2xx Fast (3s-10s Deadline)"]
    Send --> S1["Tx: Mutate Domain Row + Insert Outbox Row"]
    Send --> S2["Per-Endpoint Queue Dispatcher"]
    Send --> S3["SSRF Guard on Every Send (No Redirects)"]
    Send --> S4["Sign + POST + Record + Exp. Backoff w/ Jitter"]
```

```mermaid
sequenceDiagram
    participant P as "Provider (e.g. Stripe / GitHub)"
    participant R as "Your Webhook Endpoint"
    participant DB as "Postgres (Idempotency + Queue)"
    participant W as "Background Worker"
    P->>R: "POST /hooks/stripe (signed raw body + delivery ID)"
    R->>R: "Read raw bytes, verify HMAC (timing-safe) & timestamp"
    R->>DB: "BEGIN; INSERT delivery_id UNIQUE; INSERT job; COMMIT"
    R-->>P: "200 / 202 (fast, well before 3-10s timeout)"
    W->>DB: "Pop job & process side effects asynchronously"
```

---

## 1. Why Webhooks Exist (vs. Polling & Browser Callbacks)

- **Server-to-server, no browser in the middle** ([00:39](https://www.youtube.com/watch?v=eWM0CVReP04&t=39s)): When an event completes inside another backend (e.g., Stripe payment succeeds), you **cannot** rely on the user's browser callback:
  - **Reliability:** User's network drops, tab closes, or device crashes → signal lost ([02:21](https://www.youtube.com/watch?v=eWM0CVReP04&t=141s)).
  - **Security:** Client-side state can be tampered with — unlocking a paid plan must trust only server-to-server truth ([02:57](https://www.youtube.com/watch?v=eWM0CVReP04&t=177s)).
- **Polling vs. Webhook** ([03:21](https://www.youtube.com/watch?v=eWM0CVReP04&t=201s)):

| Approach | Latency | Wasted Traffic | Provider Scale Impact |
|---|---|---|---|
| Polling every 1s | ~0.5s avg | Every `pending` response | 10k merchants × 1 req/s = 10k RPS → aggressive rate limits (forced to 60s poll = **30s avg delay**) |
| **Webhook (push)** | Immediate on event | Zero | One `POST` per actual state change |

- **Origin & analogy:** Coined in **2007** by **Jeff Lindsay** as user-defined HTTP callbacks analogous to **Unix pipes** (piping stdout of one service into another). In 2009 Google built **PubSubHubbub** on the same pattern ([06:29](https://www.youtube.com/watch?v=eWM0CVReP04&t=389s)).

### Terminology

| Term | Meaning |
|---|---|
| **Provider / Sender** | System where the event originates (Stripe, GitHub) ([07:26](https://www.youtube.com/watch?v=eWM0CVReP04&t=446s)) |
| **Consumer / Receiver** | Your backend receiving the `POST` ([07:31](https://www.youtube.com/watch?v=eWM0CVReP04&t=451s)) |
| **Endpoint** | Your exposed HTTPS URL registered with the provider ([07:34](https://www.youtube.com/watch?v=eWM0CVReP04&t=454s)) |
| **Event** | Domain occurrence (e.g., `payment_intent.succeeded`, `task.moved`) ([07:42](https://www.youtube.com/watch?v=eWM0CVReP04&t=462s)) |
| **Delivery** | **One attempt** to send an event — one event can have **multiple deliveries** ([07:54](https://www.youtube.com/watch?v=eWM0CVReP04&t=474s)) |
| **Subscription** | Registration linking your URL + secret + subscribed event types ([08:19](https://www.youtube.com/watch?v=eWM0CVReP04&t=499s)) |

---

## 2. Anatomy of a Delivery, Registration & Handshakes

### Example Incoming Request (GitHub) ([09:56](https://www.youtube.com/watch?v=eWM0CVReP04&t=596s))

```http
POST /hooks/github HTTP/1.1
Content-Type: application/json
X-GitHub-Event: push
X-GitHub-Delivery: 72d3162e-cc78-11e3-81ab-4c9367dc0958
X-Hub-Signature-256: sha256=<HEX_HMAC>

{ ...JSON event payload... }
```

- **Success criteria:** Any **`2xx`** status (`200` or `202`) **within the provider's timeout**. `3xx`, `4xx`, `5xx`, or timeouts count as failures ([10:32](https://www.youtube.com/watch?v=eWM0CVReP04&t=632s)).

| Provider | Response Timeout | Retry Behavior |
|---|---|---|
| **GitHub** | **10 s** ([11:03](https://www.youtube.com/watch?v=eWM0CVReP04&t=663s)) | **0 retries** — manual redeliver button or API script ([36:27](https://www.youtube.com/watch?v=eWM0CVReP04&t=2187s)) |
| **Shopify** | **5 s** ([11:11](https://www.youtube.com/watch?v=eWM0CVReP04&t=671s)) | Provider-specific schedule |
| **Slack** | **3 s** ([11:16](https://www.youtube.com/watch?v=eWM0CVReP04&t=676s)) | Provider-specific schedule |
| **Microsoft Graph** | **3 s** ([11:18](https://www.youtube.com/watch?v=eWM0CVReP04&t=678s)) | Provider-specific schedule |
| **Stripe** | Fast ack required | Exponential backoff up to **3 days**; disables endpoint + emails on exhaustion ([35:02](https://www.youtube.com/watch?v=eWM0CVReP04&t=2102s)) |
| **Svix** (WaaS) | Fast ack required | Immediate, 5s, 5m, 30m, 2h, 5h, 10h, ... ([36:05](https://www.youtube.com/watch?v=eWM0CVReP04&t=2165s)) |

- **One URL per provider:** Use `/hooks/github` and `/hooks/stripe`, **never** a generic `/hooks/callback` — headers, signature schemes, and retry rules differ per provider ([11:54](https://www.youtube.com/watch?v=eWM0CVReP04&t=714s)).
- **Registration handshakes** (prevent DDoS amplification by registering a victim's URL) ([12:53](https://www.youtube.com/watch?v=eWM0CVReP04&t=773s)):
  - **Microsoft Graph:** Echo validation token in plain text.
  - **Discord:** Receive `ping` → reply `pong`.
  - **Amazon SNS:** Receive confirmation message with URL to visit and confirm.
- **Local development:** Consumer routers block inbound internet traffic and `localhost` is meaningless externally — expose your local port over HTTPS via **ngrok** or **Cloudflare Tunnel** ([14:12](https://www.youtube.com/watch?v=eWM0CVReP04&t=852s)).

---

## 3. Security: Authenticating the Sender

**Threat:** Webhook endpoints are public URLs with predictable names (`/hooks`, `/webhooks`). Anyone can `POST` a fake `payment.succeeded` payload. **HTTPS alone does NOT solve this** — TLS encrypts bytes in transit, not *who* sent them ([15:25](https://www.youtube.com/watch?v=eWM0CVReP04&t=925s)).

### Five Authentication Approaches ([16:52](https://www.youtube.com/watch?v=eWM0CVReP04&t=1012s))

| # | Method | Strength / Trade-off |
|---|---|---|
| 1 | **Secret token in URL** | Weakest — leaks into app/proxy logs (CloudWatch, Elasticsearch, etc.) |
| 2 | **IP allowlist** | Firewall accepts only provider's published IPs (e.g., GitHub, Stripe, Polar); good defense-in-depth, **insufficient alone** |
| 3 | **Mutual TLS (mTLS)** | Provider presents a client certificate |
| 4 | **HMAC signature** *(~65–80% of providers)* | Shared secret signs request bytes with HMAC-SHA256; **industry standard** |
| 5 | **Asymmetric public-key signature** | Provider signs with private key, you verify with public key (e.g., **Discord**) |

### What Exactly Gets Signed (Check Provider Docs!) ([20:24](https://www.youtube.com/watch?v=eWM0CVReP04&t=1224s))

| Provider / Spec | Signed String | Why Extra Fields? |
|---|---|---|
| **GitHub** | `<raw_body>` | Payload integrity only |
| **Stripe** | `<timestamp>.<raw_body>` (`t=...,v1=...`, may contain multiple `v1`) | Timestamp binds time → prevents replay |
| **Standard Webhooks** | `<webhook-id>.<timestamp>.<raw_body>` | Protects delivery ID + time + payload |
| **Twilio** | `<full_url>` + sorted form fields (HMAC-SHA1) | Binds exact target URL + params |

### Three Non-Negotiable Verification Rules

1. **Raw-body trap — Read bytes → Verify → Parse** ([21:11](https://www.youtube.com/watch?v=eWM0CVReP04&t=1271s)):
   - Framework middleware like `express.json()` parses and re-serializes JSON. Changing whitespace (e.g., space after colon) changes the bytes → completely different HMAC → valid webhooks fail verification.
   - Always capture raw request bytes, compute HMAC on those exact bytes, verify, and **only then** parse JSON. Wrong secret or mutated bytes → return **`401 Unauthorized`**.
2. **Anti-replay timestamp window** ([22:52](https://www.youtube.com/watch?v=eWM0CVReP04&t=1372s)):
   - A captured valid request + valid signature will pass HMAC forever unless timestamped.
   - Include the timestamp inside the signed payload and reject requests older than a short window (e.g., Stripe rejects **> 5 minutes**).
3. **Constant-time signature comparison** ([23:58](https://www.youtube.com/watch?v=eWM0CVReP04&t=1438s)):
   - Standard `==` short-circuits on the first mismatched byte, leaking timing side channels that allow byte-by-byte forgery over many requests.
   - Always use:
     - **Go:** `hmac.Equal(macA, macB)`
     - **Node.js:** `crypto.timingSafeEqual(bufA, bufB)`
     - **Python:** `hmac.compare_digest(a, b)`

---

## 4. Security (Provider Side): SSRF Defense

**Threat:** You `POST` to a customer-supplied URL from your own network. An attacker registers a cloud metadata IP (e.g., `http://169.254.169.254/...`) or internal admin hostname to steal credentials or probe private services (**Server-Side Request Forgery**) ([25:16](https://www.youtube.com/watch?v=eWM0CVReP04&t=1516s)).

- **Why registration-time checks fail:** Attacker DNS can resolve to a public IP during registration, then switch to a private IP later (DNS rebinding) or return a `302` redirect to an internal address ([26:02](https://www.youtube.com/watch?v=eWM0CVReP04&t=1562s)).
- **Required defenses** ([26:25](https://www.youtube.com/watch?v=eWM0CVReP04&t=1585s), [48:01](https://www.youtube.com/watch?v=eWM0CVReP04&t=2881s)):
  - **Resolve DNS on every send** and block loopback/private IP ranges.
  - **Never follow `3xx` redirects** — treat any non-`2xx` status as failure.
  - Send webhooks from an isolated network through an **egress proxy** (e.g., Stripe's open-source **Smokescreen**).

---

## 5. At-Least-Once Delivery: Idempotency & Ordering

If your handler commits work and returns `200`, that `200` can still drop in transit (LB restart, connection reset). The provider treats it as a failure and retries → **webhooks are always at-least-once, never exactly-once** ([27:39](https://www.youtube.com/watch?v=eWM0CVReP04&t=1659s)).

### Idempotency via Unique Delivery ID ([29:05](https://www.youtube.com/watch?v=eWM0CVReP04&t=1745s))

- Every retry carries the same event/delivery ID: `X-GitHub-Delivery` (GitHub header), `event.id` (Stripe body), `webhook-id` (Standard Webhooks).
- Store processed IDs in a DB table with a **`UNIQUE` constraint** on `delivery_id`.
- **CRITICAL — Single Transaction Rule** ([30:25](https://www.youtube.com/watch?v=eWM0CVReP04&t=1825s)):
  - *Work first, then store ID:* crash in between → retry **duplicates side effects**.
  - *Store ID first, then work:* work fails → retry sees ID and **silently drops event**.
  - **Always** `INSERT delivery_id` + perform side-effect/enqueue in **one DB transaction**.

### Out-of-Order Delivery ([32:12](https://www.youtube.com/watch?v=eWM0CVReP04&t=1932s))

- If `created` fails and retries 5 min later while `deleted` succeeds immediately, you receive `deleted` → `created` (resurrecting a deleted row!).
- Note: Second-level timestamps collide when two events happen within the same second ([33:08](https://www.youtube.com/watch?v=eWM0CVReP04&t=1988s)).

| Ordering Strategy | How It Works | Trade-off |
|---|---|---|
| **Fetch current state** | Treat webhook as a ping; `GET` authoritative state from provider API | Immune to order; costs +1 API call ([33:24](https://www.youtube.com/watch?v=eWM0CVReP04&t=2004s)) |
| **Version / `updated_at` guard** | Apply event in a tx only if newer than stored version | Fast, no extra call; requires monotonic version ([33:48](https://www.youtube.com/watch?v=eWM0CVReP04&t=2028s)) |
| **Event buffer** | Hold events until earlier ones arrive | Unpredictable latency/stalls ([34:00](https://www.youtube.com/watch?v=eWM0CVReP04&t=2040s)) |
| **Strict-order tier** | Provider guarantees ordering | Usually costs extra ([34:16](https://www.youtube.com/watch?v=eWM0CVReP04&t=2056s)) |

---

## 6. Thin Receiver Pattern (Handling Bursts & Retries)

Missed deadlines turn into retries, amplifying load on top of bursts (e.g., 1st-of-month billing renewals, 500k email delivery receipts) ([36:58](https://www.youtube.com/watch?v=eWM0CVReP04&t=2218s)).

**Do ONLY these 4 steps synchronously in the HTTP handler** ([38:17](https://www.youtube.com/watch?v=eWM0CVReP04&t=2297s)):
1. Read raw body bytes.
2. Verify HMAC signature (constant-time) + timestamp.
3. In one DB transaction: store `delivery_id` (`UNIQUE`) + enqueue job.
4. Return `200` / `202` immediately; let a **background worker** drain the queue asynchronously.

---

## 7. Building Your Own Sender: Outbox + Dispatcher

### Why Direct `http.Post` in the Handler Fails ([40:10](https://www.youtube.com/watch?v=eWM0CVReP04&t=2410s))

1. **Latency coupling:** Slow/down customer endpoint stalls your API response.
2. **DB commit then POST:** Crash after commit → event silently lost forever.
3. **POST then DB commit:** DB rollback/crash → customer notified of a change that **never happened**.

### Transactional Outbox Pattern ([41:46](https://www.youtube.com/watch?v=eWM0CVReP04&t=2506s))

Same principle as a database **WAL**: write intent durably inside the same transaction as the state change, then dispatch asynchronously ([42:35](https://www.youtube.com/watch?v=eWM0CVReP04&t=2555s)).

| Table | Purpose |
|---|---|
| `endpoints` | Customer webhook URL + signing secret + enabled flag ([43:11](https://www.youtube.com/watch?v=eWM0CVReP04&t=2591s)) |
| `outbox` | Durable event row inserted inside the **same tx** as the domain write (e.g., `task.moved`) |
| `deliveries` | One audit row per attempt: HTTP status code, **first 2 KB** of response body, timestamp, next retry time ([44:40](https://www.youtube.com/watch?v=eWM0CVReP04&t=2680s)) |

### Dispatcher Loop Per Delivery ([44:01](https://www.youtube.com/watch?v=eWM0CVReP04&t=2641s))

1. **SSRF guard** on send (resolve DNS, reject private/loopback IPs, disable redirects).
2. **Sign** `<id>.<timestamp>.<body>` with endpoint secret (**Standard Webhooks** format).
3. **`POST`** with a timeout (e.g., **10 s** default).
4. **Record attempt** (status code, first 2 KB of response, timestamp).
5. **Decide next state:**
   - `2xx` → mark **delivered**.
   - Otherwise → schedule next retry using **exponential backoff** (e.g., 5s → 5m → 15m → 1h) + **random jitter** (prevents thundering herd where 1,000 retries fire at the exact same second) ([44:59](https://www.youtube.com/watch?v=eWM0CVReP04&t=2699s)).
   - **Honor `Retry-After`** header when the receiver sends one ([46:18](https://www.youtube.com/watch?v=eWM0CVReP04&t=2778s)).
   - After final attempt → mark **exhausted**. After **10 consecutive failures** → auto-disable endpoint + email owner ([46:41](https://www.youtube.com/watch?v=eWM0CVReP04&t=2801s)).
6. **One queue per endpoint** — one dead/slow customer URL never stalls deliveries to healthy endpoints ([46:51](https://www.youtube.com/watch?v=eWM0CVReP04&t=2811s)).

*(Note: Because building this reliably requires significant engineering, many teams delegate outbound webhooks to a service like **Svix** ([35:19](https://www.youtube.com/watch?v=eWM0CVReP04&t=2119s)).)*

---

## 8. When Webhooks Are the Wrong Tool: State Syncing

- **Right use — Notifications** ([48:43](https://www.youtube.com/watch?v=eWM0CVReP04&t=2923s)): post to chat, trigger CI/CD build, unlock a paid plan.
- **Wrong use — Replicating provider state purely from webhook payloads** (e.g., mirroring **Clerk** users/orgs/roles locally to avoid 500–600 ms API calls vs. 50–60 ms local DB queries) ([49:11](https://www.youtube.com/watch?v=eWM0CVReP04&t=2951s)): raw webhook events suffer from timeouts, replays, and arbitrary ordering, causing silent data drift.

### The Right Way to Sync: Ordered Event Log ([52:54](https://www.youtube.com/watch?v=eWM0CVReP04&t=3174s))

Providers record mutations into an **authoritative, ordered `/events` log** inside their own DB transaction (no distributed ordering problem).

| Sync Strategy | Trigger | Cursor & Behavior | Freshness |
|---|---|---|---|
| **1. Periodic poll of `/events`** | Worker every ~5 min | Persist `last_event_id`; fetch strictly newer events and apply in order ([53:40](https://www.youtube.com/watch?v=eWM0CVReP04&t=3220s)) | Minutes (fine if non-urgent) |
| **2. Webhook-triggered `/events` catch-up** | Subscribe to "new event appended" webhook | Webhook acts only as a **wake-up signal** → worker immediately polls `/events` from `last_event_id` ([54:32](https://www.youtube.com/watch?v=eWM0CVReP04&t=3272s)) | Milliseconds to seconds, **strictly ordered** |
