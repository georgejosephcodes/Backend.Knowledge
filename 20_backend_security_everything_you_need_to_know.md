---
title: "20. Backend Security: Everything You Need to Know"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=xB1C1xZZW4k"
video_id: xB1C1xZZW4k
published: 2025-12-14
duration: "2:50:02"
tags: [security, injection, sqli, auth, passwords, sessions, jwt, authorization, bola, bfla, xss, csrf, headers, rate-limiting]
---

# Backend Security: Everything You Need to Know

> **Core idea:** Every backend vulnerability occurs when untrusted data crosses a boundary (language, privilege, user, or origin) and breaks an unverified developer assumption — security is defense-in-depth paranoia, not a checklist of fancy features ([05:25](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=325s), [2:41:18](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9678s)).

## Mental Model

```mermaid
graph TD
  S["Backend Security Surface"] --> B["Trust Boundaries"]
  S --> D["Defense in Depth"]

  B --> B1["Language Boundary (Code vs Data)"]
  B --> B2["Identity Boundary (AuthN)"]
  B --> B3["Privilege & Owner Boundary (AuthZ)"]
  B --> B4["Origin & Browser Boundary"]
  B --> B5["Environment & Config Boundary"]

  B1 --> V1["SQLi / NoSQLi / Command Injection / XSS"]
  B2 --> V2["Plaintext / Weak Hash / Session Hijack / Brute Force"]
  B3 --> V3["BOLA (IDOR) / BFLA / Enumeration"]
  B4 --> V4["CSRF / Clickjacking / Script Exfiltration"]
  B5 --> V5["Leaked Secrets / Debug Logs / Missing Headers"]

  D --> D1["1. Strict Input Validation"]
  D --> D2["2. Parameterized APIs & Escaping"]
  D --> D3["3. AuthZ at Point of Access"]
  D --> D4["4. Browser & Security Headers"]
  D --> D5["5. Audit Logs, Alerts & Monitoring"]
```

```mermaid
sequenceDiagram
  participant U as "Browser / Attacker"
  participant R as "Router & Middleware"
  participant H as "Handler & Validation"
  participant S as "Service Layer"
  participant DB as "Repository / DB / OS"

  U->>R: "HTTP Request (Cookie / JWT / Input)"
  R->>R: "Rate Limit (IP / Account / Global) + AuthN + Role Check"
  R->>H: "Authenticated Context (user_id, role)"
  H->>H: "Validate Schema & Sanitize Markup"
  H->>S: "Typed, Validated Data"
  S->>DB: "Parameterized Query + WHERE user_id = ctx.user_id"
  DB-->>U: "Response + CSP / X-Frame-Options / HttpOnly Secure SameSite"
```

---

## 1. Security Scope & Attacker Mindset

No application is ever "truly secure" as languages and libraries evolve ([03:15](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=195s)). Scope is narrowed to backend application code, distinct from adjacent domains ([00:46](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=46s)):

| Domain | Focus |
|---|---|
| **Browser security** | HTML, cookies, `localStorage`, DOM execution ([00:52](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=52s)) |
| **Network security** | HTTP/HTTPS, TLS encryption, compression in transit ([01:00](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=60s)) |
| **Server / OS security** | Host OS hardening around the running backend process ([01:12](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=72s)) |
| **Backend security (scope)** | Vulnerabilities introduced by your own application code ([01:47](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=107s)) |

- **The attacker's single question:** *"Where did the developer make an assumption?"* ([05:25](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=325s))
- **Fatal happy-path assumptions** ([05:51](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=351s)): input from frontend is clean; user is who they claim to be; request came from your UI; nobody opens DevTools Network tab to tamper with parameters ([06:14](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=374s)).
- **Always ask at every boundary** ([2:42:27](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9747s)):
  1. *Where is data crossing a boundary?*
  2. *What assumptions am I making about this data?*
  3. *What happens if those assumptions are wrong?*

---

## 2. Injection Attacks (Code vs Data Confusion)

Your backend speaks **multiple languages** in different contexts — **SQL** (database), **HTML/CSS/JS** (browser), and **Shell** (OS) — each with its own grammar and control characters ([08:28](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=508s)). Injection occurs whenever untrusted **data** crosses into another language and gets interpreted as **code** ([10:40](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=640s), [30:14](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1814s)).

### 2.1 SQL Injection (SQLi)

**Vulnerable pattern** — string concatenation inside quotes ([12:30](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=750s)):
```sql
-- Template:
SELECT * FROM users WHERE email = '<user_input>';

-- Happy path (alice@gmail.com):
SELECT * FROM users WHERE email = 'alice@gmail.com';
```

| Attack Type | Payload | Resulting Query & Impact |
|---|---|---|
| **Tautology / auth & filter bypass** ([14:39](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=879s)) | `' OR '1'='1'--` | `WHERE email = '' OR '1'='1'--'` — closes string, adds always-true condition, `--` comments out trailing quote → dumps entire table ([18:51](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1131s)) |
| **Stacked destructive query** ([23:48](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1428s)) | `'; DROP TABLE users;--` | Ends first statement with `;`, runs `DROP TABLE users;` → destroys table on older/permissive drivers ([27:09](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1629s)) |
| **Advanced extraction / RCE** ([27:36](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1656s)) | `UNION`, DB file funcs | Exfiltrate other tables (e.g., payments), read server files, or execute OS commands depending on DB config |

**Tautology trace (`' OR '1'='1'--`):** ([19:08](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1148s))
- Opening `'` closes the template's string literal → `WHERE email = ''` (false; emails are non-empty).
- `OR '1'='1'` compares string `'1'` to `'1'` (always `TRUE`), making the entire `WHERE` clause `TRUE` and effectively running `SELECT * FROM users` ([22:23](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1343s)).
- `--` comments out the server's trailing `'`, avoiding a SQL syntax error ([20:48](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1248s)).

**SQL special syntax abused:** `'` (string delimiter), `;` (statement separator), `--` (line comment), keywords (`OR`, `DROP`, `WHERE`, `UNION`) ([28:36](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1716s)).

**Mitigations:**
- **Parameterized queries / prepared statements (primary fix)** ([30:29](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1829s)): send query structure and runtime values separately — values bound to `$1` slots are treated strictly as data, never parsed as SQL syntax ([35:30](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2130s)).
  ```js
  const statement = "SELECT * FROM users WHERE email = $1";
  await db.execute(statement, [userInput]);
  ```
- **ORMs & modern drivers:** parameterize queries and block stacked multi-statement execution by default; only deliberate raw string concatenation bypasses them ([26:38](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1598s), [38:11](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2291s)).
- **Least-privilege DB credentials:** app connection user should have **DML** permissions only (`INSERT`, `UPDATE`, `DELETE`, `SELECT`) — **never DDL** (`DROP`, `ALTER`) ([25:20](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=1520s)).
- **Input validation upstream:** reject malformed formats (e.g., non-email strings) before the query layer; treat parameterization as the safety net behind validation ([37:33](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2253s)).

### 2.2 NoSQL Injection (MongoDB)

Document DBs are **not** immune ([39:23](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2363s)). Query objects support `$`-prefixed operator keys (`$ne` not equal, `$gt` greater than, `$exists`) ([39:56](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2396s)).
- **Risk:** passing raw user JSON directly into a query object lets attackers control query **structure** (e.g., passing an operator object instead of a plain string) ([40:19](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2419s)).
- **Fix:** strictly validate expected scalar types and never pass unvalidated JSON objects straight to query builders.

### 2.3 OS Command Injection

Same root cause targeting the **operating system shell** instead of the DB (e.g., calling `ffmpeg` with user-controlled output filename) ([40:58](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2458s), [42:28](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2548s)):
```bash
# Vulnerable string interpolated into shell:
ffmpeg -h 120 -w 220 -o <user_filename>

# Attacker sends: ; rm -rf /
ffmpeg -h 120 -w 220 -o ; rm -rf /
```
- **Other shell metacharacters:** pipes `|` (chain/redirect to worse command), ampersands `&` (run spyware/background jobs); each shell (`bash`, `zsh`, `fish`) has its own escape rules ([44:21](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2661s)).
- **Fix:** pass command and **argument array** as separate parameters via OS execution APIs (Node, Go, Python) so arguments go straight to the process and **bypass the shell interpreter** ([44:58](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2698s)).

### 2.4 Universal Injection Rule

| Sink / Context | Unsafe Pattern | Safe Pattern |
|---|---|---|
| SQL | String concatenation / template strings | Parameterized queries / prepared statements (`$1`) |
| NoSQL | Passing raw user JSON into query objects | Strict type validation (strings, not `$` operator objects) |
| OS / CLI | Shell command string interpolation | Separate executable + argument array (no shell) |
| HTML / XML / LDAP / etc. | Mixing user input with control syntax ([46:59](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2819s)) | Context-aware escaping / sanitization / parameterized APIs |

---

## 3. Authentication Security

Authentication verifies **identity** (which row in `users` matches the caller) ([48:47](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2927s)). Getting it wrong enables account takeover, impersonation, data theft, and financial loss ([49:11](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2951s)).

### 3.1 Buy vs Build (Auth Providers)

- **Default production advice:** use a managed auth provider (e.g., Clerk) rather than rolling full auth yourself ([49:51](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=2991s), [55:49](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3349s)).
- **Why DIY hurts in production:** stateful sessions across DB/Redis, timeouts & multi-device revocation, RBAC, OAuth social logins (Google, GitHub) with redirects, and **account linking** when an email/password user later clicks "Sign in with Google" ([51:50](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3110s), [54:47](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3287s)).
- **When to migrate off:** only once scale/revenue justifies it (e.g., auth bills reaching $10k–$20k/mo with dedicated dev bandwidth) ([57:07](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3427s)).
- **Best learning reference:** Lucia Auth docs (now a security guidance resource rather than a library) ([1:11:21](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4281s)).

### 3.2 Password Storage Evolution

| Stage | Practice | Threat Defeated | Remaining Vulnerability |
|---|---|---|---|
| **1. Plaintext** ([59:01](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3541s)) | Store raw password in DB | None | DB breach leaks all passwords (>70% reuse across sites → credential stuffing); developers/DBAs can read them ([1:00:50](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3650s), [1:01:58](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3718s)) |
| **2. Unsalted hash** ([1:02:34](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3754s)) | One-way, deterministic, fixed-length output | Exposing raw passwords directly | **Rainbow table attacks:** precomputed maps of common passwords (`12345`, `password`) → reverse-lookup identical hashes ([1:06:58](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4018s)) |
| **3. Salted fast hash** ([1:09:51](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4191s)) | Append per-user CSPRNG salt (stored in DB) before hashing | Rainbow tables ("sameness" problem) | **Offline GPU brute force:** single GPU runs **billions** of MD5/SHA-256 hashes/sec against leaked DB + salt ([1:15:53](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4553s)) |
| **4. Salted slow KDF** ([1:17:13](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4633s)) | **Argon2id** (current standard), **bcrypt**, or **scrypt** + cost/work factor | Offline brute force | Deliberately slow (~400ms imperceptible to users, drops attacker from billions/sec to ~4–5/sec → decades/centuries) ([1:18:39](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4719s), [1:19:22](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4762s)) |

- **Never use MD5 or SHA-256 for passwords** — they are fast general-purpose hashes meant for file integrity, not password storage ([1:16:39](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4599s)).
- **Salt generation:** always use a **CSPRNG** (e.g., OpenSSL) unique per user; storing the salt alongside the hash in the DB is expected and safe ([1:13:08](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4388s), [1:13:52](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4432s)).
- **Verify flow:** fetch stored hash → hash login attempt with same salt/cost → compare hashes ([1:05:36](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=3936s)).

---

## 4. Session Management & Cookie Security

### 4.1 Stateful Sessions (Login Flow — 3 Server Steps)

1. **Generate opaque session ID:** CSPRNG random string, **128–256 bits/characters** (more possibilities than atoms in the universe — unguessable) ([1:20:34](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4834s), [1:21:21](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4881s)).
2. **Persist server-side:** store ID + metadata in **Redis** (fast lookup) or **Postgres/MySQL**: `user_id`, `created_at`, `expires_at` (e.g., 7 days), `ip_address`, `user_agent` (device/browser dashboard & revocation) ([1:21:36](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4896s)).
3. **Send via Cookie:** browser attaches it automatically on subsequent requests; server looks up ID in store to resolve user ([1:23:04](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=4984s)).

### 4.2 Mandatory Cookie Flags

| Flag | Setting | Protection | Threat Mitigated |
|---|---|---|---|
| `HttpOnly` ([1:24:34](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5074s)) | `true` | Blocks JS (`document.cookie`) from reading cookie | Token theft via **XSS** (why `localStorage` is unsafe) |
| `Secure` ([1:26:01](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5161s)) | `true` | Sends cookie over **HTTPS/TLS only** | Sniffing on public Wi-Fi, rogue routers, malicious ISPs (e.g., Wireshark) |
| `SameSite` ([1:27:19](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5239s)) | `Strict` (best) or `Lax` | Controls cross-origin cookie transmission | **CSRF** (embedded `<img>`, `<iframe>`, cross-site forms) |

`SameSite` values ([1:27:33](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5253s)):
- **`Strict`:** sent only for requests originating from your own site; not even sent when clicking an external link to your site.
- **`Lax`:** sent on top-level navigation links (default in modern browsers), **blocked** on embedded `<img>`/`<iframe>` triggers — use when frontend/backend live across domains ([2:34:01](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9241s)).
- **`None`:** sent on all cross-site requests; requires `Secure=true` — **avoid** for session cookies ([1:29:11](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5351s)).

```http
Set-Cookie: session_id=<128-256_CSPRNG_TOKEN>; HttpOnly; Secure; SameSite=Strict
```

---

## 5. JWT & Stateless Authentication

A JWT moves session data **to the client** as three dot-separated segments ([1:30:48](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5448s), [1:31:57](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5517s)):

| Part | Contents | Security Property |
|---|---|---|
| **Header** | Token metadata & signing algorithm ([1:32:17](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5537s)) | Readable by anyone |
| **Payload (Claims)** | Standard (`sub` = user ID, `iat` = issued-at) + custom claims (e.g., `name`, `admin`) ([1:32:27](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5547s)) | **Base64-encoded, NOT encrypted** — anyone can decode; **never store secrets** ([1:42:08](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6128s)) |
| **Signature** | `Header` + `Payload` signed with server env secret ([1:34:08](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5648s)) | Tamper-evident — any payload edit fails server `verify()` ([1:42:59](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6179s)) |

Logical anatomy (`header.payload.signature`, decoded payload example from jwt.io walkthrough) ([1:32:00](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5520s)):
```json
// Header: algorithm metadata
// Payload (Base64-encoded — publicly readable):
{
  "sub": "<user_id>",
  "name": "John Doe",
  "admin": false,
  "iat": "<issued_at_timestamp>"
}
// Signature: signed(header + payload, <JWT_SECRET_ENV>)
```
*(Changing even one character in the decoded payload, e.g., `"John Doe"` → `"John Do"`, re-encoding, and substituting it causes signature verification to fail immediately ([1:42:38](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6158s)).)*

**Stateful Sessions vs JWT:**

| Dimension | Stateful Sessions (Preferred) | Stateless JWT |
|---|---|---|
| **State storage** | Server-side (Redis / Postgres) | Client-side (carried in `Authorization` header or cookie) |
| **Scaling** | Requires shared store (Redis solves horizontal scaling easily) ([1:45:08](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6308s)) | Zero DB/cache lookup per request ([1:36:41](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5801s)) |
| **Instant revocation** | Trivial — delete row from DB/Redis ([1:37:29](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5849s)) | **Hard** — cannot delete tokens from client devices ([1:37:21](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5841s)) |
| **Password handling** | Still hashed + salted with Argon2id/bcrypt ([1:34:48](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5688s)) | Same |

**JWT hardening workarounds (if you must use JWTs)** ([1:39:06](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5946s), [1:45:56](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6356s)):
- **Token blacklist** in Redis/DB for compromised tokens (ironically reintroduces server state).
- **Short access token + refresh token rotation:** access token lives **5–10 min**; refresh token stored server-side lives **1–7 days**. On `401 Unauthorized`, client exchanges valid refresh token for a fresh pair ([1:39:41](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5981s), [1:40:37](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6037s)).
- **Storage:** store in **`HttpOnly` cookies**, **not `localStorage`** (XSS can read `localStorage`) ([1:43:45](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6225s)).

---

## 6. Rate Limiting Strategies

Mandatory against **brute-force credential guessing** and **DoS/server exhaustion** ([1:46:25](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6385s)). Make **auth endpoints far stricter** than general API endpoints ([1:47:42](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6462s)).

| Layer | Example Rule | Stops | Bypass / Edge Case |
|---|---|---|---|
| **1. Per-IP** ([1:48:19](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6499s)) | `10 attempts / min` per IP | Single-source bots | False positives on shared NAT (offices/universities); bypassed by botnets, proxies, VPNs, IP rotation |
| **2. Per-Account** ([1:49:26](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6566s)) | `5 failures / 15 min` → `24h lock` (until support reset) | Targeted account guessing across rotating IPs | Bypassed by **password spraying** (trying `12345` once on every account) ([1:49:56](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6596s)) |
| **3. Global** ([1:50:28](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6628s)) | `100 attempts / min` system-wide → alert, IP blocks, CAPTCHA | Distributed password spraying & traffic floods | Last-resort threshold; needs monitoring & alerting |

---

## 7. Authorization Vulnerabilities (BOLA / IDOR / BFLA)

Authorization verifies **what an authenticated user is allowed to do** ([1:52:34](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6754s)). Vulnerabilities stem from **false sense of security** after router middleware passes (`requireAuth` + entity-level `read:books`), forgetting resource ownership deeper in the service/repository layer ([1:53:29](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6809s), [1:54:45](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=6885s)).

### 7.1 Horizontal vs Vertical Authorization Attacks

| Category | Scope Widening | Classic Names | Example | Fix |
|---|---|---|---|---|
| **Horizontal** ([2:13:17](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7997s)) | User A accesses **User B's** records | **BOLA** (Broken Object Level AuthZ), **IDOR** ([2:13:52](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8032s)) | `GET /books?id=5` or `/invoices/102` returns another user's row | Scope **every** DB query (`SELECT`, `UPDATE`, `DELETE`, `INSERT`) with `AND user_id = ctx.user_id` ([2:06:10](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7570s)) |
| **Vertical** ([2:14:01](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8041s)) | Regular `member` calls **admin-only** function | **BFLA** (Broken Function Level AuthZ) ([2:06:40](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7600s)) | Calling hidden `/admin/invoices` URL (no role check — security through obscurity) ([2:09:15](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7755s)) | Enforce explicit **role middleware** (`role === 'admin'`) alongside permission check (`read:invoices`) ([2:10:43](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7843s)) |

### 7.2 Anti-Enumeration: `404` vs `403` & Sequential IDs vs UUIDs

- **Return `404 Not Found` instead of `403 Forbidden` for unauthorized object lookups** ([2:01:49](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7309s), [2:04:59](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7499s)):
  ```sql
  -- Bad: fetch by id, then compare user_id → returns 403 (leaks existence!)
  -- Good: single scoped query → 0 rows → returns 404 (hides existence!)
  SELECT * FROM invoices WHERE id = $1 AND user_id = $2;
  ```
  `403` confirms the record exists, enabling attackers to enumerate valid IDs for follow-up/social-engineering attacks ([2:03:47](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7427s)).
- **UUIDs vs sequential integer IDs:** sequential IDs (`/invoices/101`, `102`, `103`) are trivially predictable and enumerable. Use **UUIDs** as primary/external keys to prevent guessing — note the minor DB performance trade-off ([2:11:22](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7882s), [2:12:32](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=7952s)).

### 7.3 Four Pillars of AuthZ Defense ([2:14:42](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8082s))

1. **Centralize authorization logic** — single maintained layer, never scattered checks that get forgotten ([2:14:51](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8091s)).
2. **Default deny** — reject anything not explicitly allowed so new routes/resources are protected automatically ([2:15:23](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8123s)).
3. **Automated AuthZ tests in CI/CD** — explicitly test negative paths: User A cannot read User B, `member` cannot call `admin`, unauthenticated cannot hit protected routes ([2:16:11](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8171s)).
4. **Audit logging** — log every sensitive/admin endpoint access AND flag failed cross-user AuthZ attempts as breach/probe events ([2:17:46](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8266s)).

---

## 8. Cross-Site Scripting (XSS)

XSS occurs when an attacker gets arbitrary **JavaScript** executed in a victim's browser in your app's origin/context — same code-vs-data root cause as SQLi, shifted to the browser ([2:18:58](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8338s), [2:26:52](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8812s)).

- **Blast radius** ([2:19:31](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8371s)): read all on-page sensitive data; steal non-`HttpOnly` cookies & `localStorage`; make API calls impersonating the victim; redirect to phishing sites; deface/alter page content.

| XSS Variant | Delivery Vector |
|---|---|
| **Stored XSS** ([2:20:43](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8443s)) | Malicious `<script>` inside markdown/comment HTML saved to DB → executes for every viewer (e.g., unsafe `dangerouslySetInnerHTML` / custom markdown-to-HTML pipeline) |
| **Reflected XSS** ([2:26:27](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8787s)) | Script payload embedded in URL and rendered back in response |
| **DOM-based XSS** ([2:26:35](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8795s)) | Client JS unsafely writes user input into `innerHTML` |

- **Primary prevention — sanitize before storing/rendering:** strip dangerous tags (`<script>`) server-side on all user-supplied markup; rely on safe markdown libraries (e.g., `remark`/`rehype` ecosystems) and treat React's `dangerouslySetInnerHTML` as a red flag ([2:23:01](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8581s), [2:24:12](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8652s), [2:25:03](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8703s)).
- **Last line of defense — `Content-Security-Policy` (CSP) header** ([2:28:42](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=8922s)): instructs the browser which domains may run scripts/load images and can **block all inline scripts**. **CSP is damage limitation, NOT primary prevention** — fix root sanitization first ([2:30:23](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9023s)).

---

## 9. Cross-Site Request Forgery (CSRF)

Exploits the browser automatically attaching cookies to cross-site requests ([2:31:46](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9106s)): victim logged into `bank.com` visits `evil.com`, which triggers an auto-submitted form or `<img>` request to `bank.com` — browser attaches the `bank.com` cookie, and the server treats it as genuine ([2:32:17](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9137s)).

- **Why less critical in modern apps** ([2:31:21](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9081s), [2:33:49](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9229s)):
  - **`SameSite=Strict` or `Lax`** cookie attribute blocks cross-site requests (`Lax` is now the modern browser default; only `None` leaves you exposed).
  - **CORS** acts as a secondary check (not a true security mechanism) by blocking cross-origin responses when the origin isn't allowlisted ([2:34:17](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9257s)).
- Still relevant in **legacy systems** using outdated cookie/framework defaults ([2:31:32](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9092s)).

---

## 10. Security Misconfiguration

| Area | Misconfiguration | Hardened Practice |
|---|---|---|
| **Secrets management** ([2:35:32](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9332s)) | Hardcoding API keys, DB passwords, encryption/JWT/auth secrets in source code & git | Store in env vars, **AWS Parameter Store**, or **HashiCorp Vault**. If committed once, deleting isn't enough (still in git history) — **rotate/revoke immediately** ([2:36:53](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9413s)) |
| **Debug mode & logs** ([2:37:22](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9442s)) | Running `debug` log level in production (leaks stack traces, file/function names, raw SQL queries, DB configs, PII) | Set prod log level to **`info`** (never `debug`); keep distinct configs for local, staging, and prod ([2:38:18](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9498s)) |
| **Security headers** ([2:39:32](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9572s)) | Omitting response headers (e.g., missing `X-Frame-Options` allows iframe embedding → **clickjacking** / phishing overlays) | Enable framework security middleware (1-line config in Express, Go Echo/Gin, Django) to set `CSP`, `X-Frame-Options`, and standard headers automatically ([2:40:40](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9640s)) |

---

## 11. Defense-in-Depth Layers & Resources

No single defense is infallible; attackers must bypass **all** layers together ([2:42:56](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9776s)):

| Layer | Purpose |
|---|---|
| **1. Input validation** ([2:43:05](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9785s)) | Strictly validate shape, type, and format at entry so handlers see no surprises |
| **2. Parameterized operations** ([2:43:42](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9822s)) | Prepared SQL queries, OS argument arrays, safe escaping — never concatenate |
| **3. AuthZ at point of access** ([2:44:06](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9846s)) | Enforce ownership in the DB query itself, not just upstream middleware |
| **4. Headers & policies** ([2:44:40](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9880s)) | `CSP`, `X-Frame-Options`, `CORS`, `HttpOnly`/`Secure`/`SameSite` limit blast radius |
| **5. Monitoring & logging** ([2:45:10](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9910s)) | Log suspicious activity, failed AuthZ probes, admin actions; raise alerts |

**Further study** ([2:46:05](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9965s)):
- **PortSwigger Web Security Academy** (free labs by the Burp Suite team) — SQLi, XSS, CSRF, clickjacking, SSRF, OS command injection, OAuth & JWT attacks ([2:46:13](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=9973s)).
- **OWASP Top 10 & Cheat Sheet Series** — real-world severity rankings (Broken Access Control, Security Misconfiguration, Injection) and domain-specific best practices (Authentication, Session Management, CSPRNG) ([2:47:25](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=10045s)).
