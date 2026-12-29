---
title: "8. Authentication and authorization for backend engineers"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=A95rliroC8Q"
video_id: A95rliroC8Q
published: 2024-12-23
duration: "1:35:56"
tags: [authentication, authorization, sessions, jwt, cookies, oauth2, oidc, api-keys, rbac, security, mfa]
---

# Authentication & Authorization for Backend Engineers

> **Core idea:** **Authentication** answers *"Who are you?"* by assigning an identity to a subject in a context; **authorization** answers *"What can you do?"* by enforcing permissions/capabilities for that identity ([00:24](https://www.youtube.com/watch?v=A95rliroC8Q&t=24s), [01:00](https://www.youtube.com/watch?v=A95rliroC8Q&t=60s)).

## Mental Model

```mermaid
graph TD
    AA["Identity & Access"] --> AuthN["Authentication ('Who are you?')"]
    AA --> AuthZ["Authorization ('What can you do?')"]

    AuthN --> Stateful["Stateful (Session ID + Redis/DB + HttpOnly Cookie)"]
    AuthN --> Stateless["Stateless (Signed JWT + Authorization Header)"]
    AuthN --> APIKey["API Key (Machine-to-Machine / Scoped Access)"]
    AuthN --> OIDC["OAuth 2.0 + OIDC (Delegation + ID Token)"]
    AuthN --> MFA["MFA (Know + Have + Are)"]

    AuthZ --> RBAC["RBAC (Roles -> Permissions -> Resources)"]
    AuthZ --> Scopes["OAuth Scopes (Delegated Least Privilege)"]
```

```mermaid
sequenceDiagram
    participant C as "Client (Browser / App)"
    participant AS as "Auth Server / Middleware"
    participant S as "Session Store (Redis/DB)"
    participant R as "Protected Resource Handler"

    C->>AS: "1. Credentials (Login) or Token / Cookie"
    AS->>AS: "2. Verify Identity (Constant-Time Hash / JWT Sig)"
    opt "Stateful Auth or Hybrid Blacklist"
        AS->>S: "3. Lookup Session ID or Blacklist"
        S-->>AS: "User Data + Role + Expiry"
    end
    AS->>AS: "4. Attach Identity & Role to Request Context"
    AS->>R: "5. Authorize Role / Permission"
    alt "Allowed"
        R-->>C: "200 OK (Resource)"
    else "Denied"
        R-->>C: "403 Forbidden (or Generic 401 Auth Failed)"
    end
```

---

## 1. Historical Evolution & Cryptographic Foundations

Implicit human trust did not scale beyond small communities, driving the shift to explicit, cryptographic, and multi-factor proofs ([01:54](https://www.youtube.com/watch?v=A95rliroC8Q&t=114s)).

| Era | Mechanism | Auth Factor / Basis | Core Problem / Milestone |
| :--- | :--- | :--- | :--- |
| **Pre-industrial** ([02:16](https://www.youtube.com/watch?v=A95rliroC8Q&t=136s)) | Elder vouching & handshake | Implicit human trust | Failed to scale beyond familiar circles ([03:11](https://www.youtube.com/watch?v=A95rliroC8Q&t=191s)) |
| **Medieval** ([04:05](https://www.youtube.com/watch?v=A95rliroC8Q&t=245s)) | Wax seals → watermarks, encrypted codes | Possession (*something you have*) | Early auth tokens; seal forgery = first **bypass attack** ([05:41](https://www.youtube.com/watch?v=A95rliroC8Q&t=341s)) |
| **Industrial / Telegraph** ([06:36](https://www.youtube.com/watch?v=A95rliroC8Q&t=396s)) | Pre-agreed static pass phrases | Knowledge (*something you know*) | Early shared secrets / static passwords |
| **1961 — Mainframes** ([08:52](https://www.youtube.com/watch?v=A95rliroC8Q&t=532s)) | MIT Project MAC CTSS multi-user passwords | Plaintext file → **Hashing** | Plaintext password file got printed → genesis of secure storage ([09:42](https://www.youtube.com/watch?v=A95rliroC8Q&t=582s)) |
| **1970s — Cryptography** ([11:42](https://www.youtube.com/watch?v=A95rliroC8Q&t=702s)) | Diffie-Hellman, PKI, **Kerberos** | Asymmetric crypto & tickets | Shared secret over untrusted medium; trusted third-party ticket precursor to tokens ([12:30](https://www.youtube.com/watch?v=A95rliroC8Q&t=750s)) |
| **1990s — Internet** ([13:05](https://www.youtube.com/watch?v=A95rliroC8Q&t=785s)) | **MFA** & biometrics | Multi-factor combination | Defeated simple brute-force & dictionary attacks against password-only auth |
| **21st Century** ([15:01](https://www.youtube.com/watch?v=A95rliroC8Q&t=901s)) | OAuth 2.0, OIDC, JWT, Zero Trust, WebAuthn | Federated / passwordless | Built for cloud, mobile, and API-driven architectures |

**Core cryptographic primitives & principles:**
- **Hashing** ([10:25](https://www.youtube.com/watch?v=A95rliroC8Q&t=625s)): One-way (irreversible) transformation producing a **fixed-length** deterministic digest for any input length (3 chars or 100 chars → same output length; same input → same hash under the same algorithm/key).
- **CIA Triad** ([11:34](https://www.youtube.com/watch?v=A95rliroC8Q&t=694s)): **Confidentiality**, **Integrity**, and **Availability**.
- **Asymmetric Cryptography & PKI** ([11:55](https://www.youtube.com/watch?v=A95rliroC8Q&t=715s)): Public/private key infrastructure enabling secure key exchange over untrusted networks — backbone of modern auth protocols.
- **Kerberos** ([12:30](https://www.youtube.com/watch?v=A95rliroC8Q&t=750s)): Trusted third party issues tickets verifying both user and service identity.
- **Passwordless (WebAuthn)** ([16:12](https://www.youtube.com/watch?v=A95rliroC8Q&t=972s)): Eliminates passwords using hardware-backed public/private key pairs.
- **Emerging directions** ([16:39](https://www.youtube.com/watch?v=A95rliroC8Q&t=999s)): Decentralized identity (blockchain), behavioral biometrics, and **post-quantum cryptography** (protecting against quantum computers breaking RSA and current asymmetric schemes; [17:09](https://www.youtube.com/watch?v=A95rliroC8Q&t=1029s)).

---

## 2. Multi-Factor Authentication (MFA)

Introduced as password-only auth fell to **brute-force** and **dictionary attacks** ([13:17](https://www.youtube.com/watch?v=A95rliroC8Q&t=797s)). Combines distinct factor categories so compromising one layer is insufficient:

| Factor Category | Meaning | Examples |
| :--- | :--- | :--- |
| **Knowledge** ([13:46](https://www.youtube.com/watch?v=A95rliroC8Q&t=826s)) | Something you **know** | Passwords, pass phrases, PINs |
| **Possession** ([13:49](https://www.youtube.com/watch?v=A95rliroC8Q&t=829s)) | Something you **have** | Smart cards, hardware tokens, OTP generators |
| **Inherence** ([13:54](https://www.youtube.com/watch?v=A95rliroC8Q&t=834s)) | Something you **are** | Biometrics (fingerprints, retina scans) |

- **Biometric caveats** ([14:46](https://www.youtube.com/watch?v=A95rliroC8Q&t=886s)): Not a silver bullet — prone to **false positives**, **false negatives**, and **template security** risks (if a biometric template leaks, unlike a password, you can't rotate your fingerprint).

---

## 3. Core Building Blocks: Sessions, JWTs & Cookies

Three primitives underpin nearly every modern auth flow ([18:34](https://www.youtube.com/watch?v=A95rliroC8Q&t=1114s)).

### 3.1 Sessions (Stateful Context on Stateless HTTP)
HTTP is **stateless** — every request is isolated with no memory of prior exchanges ([19:09](https://www.youtube.com/watch?v=A95rliroC8Q&t=1149s)). Dynamic apps (shopping carts, persistent logins) required server-side memory ([20:33](https://www.youtube.com/watch?v=A95rliroC8Q&t=1233s)).

1. **Creation** ([21:50](https://www.youtube.com/watch?v=A95rliroC8Q&t=1310s)): After login, server generates a unique **session ID** and stores it alongside user data (ID, role, cart items, auth status) in a persistent store.
2. **Transmission** ([22:42](https://www.youtube.com/watch?v=A95rliroC8Q&t=1362s)): Server returns the session ID in a browser **cookie**; browser attaches it on every subsequent request so the server can look up session state.
3. **Expiration** ([23:38](https://www.youtube.com/watch?v=A95rliroC8Q&t=1418s)): Sessions are short-lived (e.g., **15 min** TTL). After expiry, the lookup fails and the user re-authenticates / gets a new session.

| Session Store Evolution | Characteristics | Trade-off |
| :--- | :--- | :--- |
| **File-based** ([24:09](https://www.youtube.com/watch?v=A95rliroC8Q&t=1449s)) | Stored in local server files | Simple, but does not scale across users or instances |
| **Database-backed** ([24:26](https://www.youtube.com/watch?v=A95rliroC8Q&t=1466s)) | Persistent disk DB | Handles large user bases; survives server restarts |
| **Distributed in-memory** ([24:52](https://www.youtube.com/watch?v=A95rliroC8Q&t=1492s)) | **Redis** / **Memcached** (RAM) | Much faster lookups than disk DB; standard in modern apps |

### 3.2 Cookies (Automated Browser Transport)
A cookie is a server-initiated key/value string stored in the user's browser ([38:22](https://www.youtube.com/watch?v=A95rliroC8Q&t=2302s)):
- **Domain isolation** ([39:13](https://www.youtube.com/watch?v=A95rliroC8Q&t=2353s)): Browser security restricts access — only the issuing server receives its own cookies; other origins cannot read them.
- **Automatic attachment** ([39:31](https://www.youtube.com/watch?v=A95rliroC8Q&t=2371s)): Browser automatically attaches matching cookies to every subsequent HTTP request to that server (carrying either a session ID or a JWT).
- **`HttpOnly` flag** ([43:27](https://www.youtube.com/watch?v=A95rliroC8Q&t=2607s)): Blocks client-side JavaScript from reading the cookie value — critical protection for session IDs / auth tokens.
- **Cross-domain limit** ([31:38](https://www.youtube.com/watch?v=A95rliroC8Q&t=1898s)): A cookie issued by one server domain cannot automatically be sent to microservices on different domains.

### 3.3 JSON Web Tokens (JWTs)
Formalized in **2015** ([27:37](https://www.youtube.com/watch?v=A95rliroC8Q&t=1657s)) to solve two scaling bottlenecks of stateful sessions in globally distributed systems ([26:12](https://www.youtube.com/watch?v=A95rliroC8Q&t=1572s)):
1. **Memory cost**: Maintaining session state for millions/billions of active users.
2. **Replication latency & consistency**: Synchronizing session state across servers in different geographic regions.

A JWT is a **stateless, self-contained, Base64-encoded** string of three dot-separated parts (`header.payload.signature`) for transferring signed claims ([28:07](https://www.youtube.com/watch?v=A95rliroC8Q&t=1687s), [28:36](https://www.youtube.com/watch?v=A95rliroC8Q&t=1716s)):

```json
// 1. Header — token metadata (signing algorithm, type)
{ "alg": "HS256", "typ": "JWT" }

// 2. Payload — claims (user identity & metadata; NOT encrypted by default)
{
  "sub": "user_123",     // Subject: user ID (DB ID or auth provider ID)
  "iat": 1734912000,     // Issued At timestamp
  "name": "Alice",       // Optional custom claim
  "role": "admin"        // Optional custom claim (admin/member/editor/viewer)
}

// 3. Signature — verifies token integrity & issuer authenticity using server secret key
HMACSHA256(base64Url(header) + "." + base64Url(payload), "<SECRET>")
```

| JWT Dimension | Details |
| :--- | :--- |
| **Pros** ([31:12](https://www.youtube.com/watch?v=A95rliroC8Q&t=1872s)) | **Stateless** (zero server session storage) · **Scalable** (multiple microservices/instances verify independently using shared secret) · **Portable** (lightweight, URL-friendly Base64 — works in `Authorization` header, cookies, mobile apps) |
| **Storage warning** ([32:36](https://www.youtube.com/watch?v=A95rliroC8Q&t=1956s)) | **Do NOT store JWTs in `localStorage`** — prefer `HttpOnly` cookies on browsers |
| **Cons** ([32:54](https://www.youtube.com/watch?v=A95rliroC8Q&t=1974s)) | **Token theft**: Anyone holding the token can impersonate the user until expiry · **No individual revocation**: Rotating the signing secret invalidates **every** user's token and forces global logout ([33:44](https://www.youtube.com/watch?v=A95rliroC8Q&t=2024s)) |

### 3.4 Hybrid JWT + Blacklist Pattern (and Trade-off Critique)
To support revoking a compromised JWT before expiry, servers add a **token blacklist** in Redis/Memcached/DB checked *after* signature verification ([34:33](https://www.youtube.com/watch?v=A95rliroC8Q&t=2073s), [36:03](https://www.youtube.com/watch?v=A95rliroC8Q&t=2163s)):
- **The paradox** ([36:39](https://www.youtube.com/watch?v=A95rliroC8Q&t=2199s)): If every request hits persistent storage to check a blacklist, statelessness is already lost — **prefer stateful sessions in the first place** for stricter control and simplicity.
- **Pragmatic industry advice** ([37:08](https://www.youtube.com/watch?v=A95rliroC8Q&t=2228s)): Build auth once to learn the trade-offs; for medium-to-complex **production** systems, delegate to a managed auth provider (e.g., **Auth0**, **Clerk**) to offload hashing, salting, token lifecycle, and security edge cases.

---

## 4. The Four Authentication Strategies Compared

| Strategy | Transport | Server State | Revocation | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Stateful** ([42:03](https://www.youtube.com/watch?v=A95rliroC8Q&t=2523s)) | `HttpOnly` cookie (session ID) | Redis / DB lookup per request | **Instant** (delete session) | Browser web apps, SaaS platforms, strict session control |
| **Stateless (JWT)** ([44:35](https://www.youtube.com/watch?v=A95rliroC8Q&t=2675s)) | `Authorization` header (or cookie) | None (verify signature locally) | **Hard** (wait for expiry / rotate secret / blacklist) | Distributed APIs, microservices, mobile apps |
| **API Key** ([50:24](https://www.youtube.com/watch?v=A95rliroC8Q&t=3024s)) | Request header (implementation-defined) | Key record + scopes + quota + expiry | **Instant** (revoke key in UI/DB) | Machine-to-machine (M2M), server-to-server, programmatic APIs |
| **OAuth 2.0 / OIDC** ([58:01](https://www.youtube.com/watch?v=A95rliroC8Q&t=3481s)) | Bearer `access_token` + JWT `id_token` | Auth server manages grants/tokens | **Scoped** (revoke grant/app) | Third-party integrations & "Sign in with X" |

### 4.1 Stateful Flow ([42:10](https://www.youtube.com/watch?v=A95rliroC8Q&t=2530s))
1. Client sends credentials (username/email + password).
2. Server validates credentials, generates cryptographically random **session ID** (or token), bundles user data, stores in **Redis** (preferred for speed) or DB.
3. Server sets `HttpOnly` cookie containing the session ID.
4. Client browser auto-sends the cookie on every subsequent request; server verifies ID existence, expiry, and loads user data.

### 4.2 Stateless Flow ([44:38](https://www.youtube.com/watch?v=A95rliroC8Q&t=2678s))
1. Client sends credentials (username/email + password).
2. Server validates credentials, signs a **JWT** (user ID, role, `iat`, etc.) with its secret key, returns it to client.
3. Client sends JWT on subsequent requests via header:
   ```http
   Authorization: <JWT>
   ```
4. Server verifies signature using the secret key and extracts user ID/role (no DB/Redis lookup). Invalid/missing token → `401 Unauthorized` or `403 Forbidden`.

### 4.3 Hybrid Architecture by Client Type ([49:40](https://www.youtube.com/watch?v=A95rliroC8Q&t=2980s))
- **Main browser web app** → **Stateful** (session ID in `HttpOnly` cookie; centralized real-time visibility & instant logout).
- **Mobile apps & third-party API integrations** → **Stateless** (JWT; no cookie dependency, simpler distributed scaling).

---

## 5. API Key Authentication

Built for **programmatic / machine-to-machine (M2M)** access where no human interacts with a login form or UI ([50:24](https://www.youtube.com/watch?v=A95rliroC8Q&t=3024s), [54:28](https://www.youtube.com/watch?v=A95rliroC8Q&t=3268s)).

- **Example (ChatGPT / OpenAI)** ([51:31](https://www.youtube.com/watch?v=A95rliroC8Q&t=3091s)): Web UI is human-to-server; your backend calling OpenAI to summarize text is **server-to-server** using an API key stored in environment variables / secure storage.
- **Lifecycle**: User generates a **cryptographically safe random string** in the provider's UI → configured with **permissions (scopes)** and **expiry date** → attached on API calls.
- **Server-side tracking** ([56:20](https://www.youtube.com/watch?v=A95rliroC8Q&t=3380s)): Maps key → identity, subscription plan, remaining **quota**, and allowed operations.

---

## 6. OAuth 2.0 & OpenID Connect (OIDC)

### 6.1 The Delegation Problem ([59:43](https://www.youtube.com/watch?v=A95rliroC8Q&t=3583s))
Apps needed programmatic access to another platform's data (e.g., travel app scanning Gmail for flight tickets; social app importing Google contacts).
- **Password fatigue & reuse** ([58:57](https://www.youtube.com/watch?v=A95rliroC8Q&t=3537s)): One breach compromised multiple accounts.
- **Why password sharing failed** ([1:01:28](https://www.youtube.com/watch?v=A95rliroC8Q&t=3688s)): Granted **full account access** (no least-privilege scoping) and made revocation impossible without changing passwords everywhere.
- **OAuth (2007) solution** ([1:02:59](https://www.youtube.com/watch?v=A95rliroC8Q&t=3779s)): Share **scoped, revocable tokens** instead of passwords (e.g., read Google Contacts only — cannot delete contacts or access Photos/Calendar).

### 6.2 OAuth Roles ([1:05:02](https://www.youtube.com/watch?v=A95rliroC8Q&t=3902s))

| Role | Meaning | Example |
| :--- | :--- | :--- |
| **Resource Owner** | User who owns the data | You |
| **Client** | App requesting delegated access | Facebook / Note-taking app |
| **Resource Server** | Hosts the protected resources | Google API (Contacts / Keep) |
| **Authorization Server** | Authenticates user & issues tokens | Google Auth Server |

### 6.3 OAuth 1.0 → OAuth 2.0 (2010) ([1:06:17](https://www.youtube.com/watch?v=A95rliroC8Q&t=3977s), [1:07:51](https://www.youtube.com/watch?v=A95rliroC8Q&t=4071s))
- **OAuth 1.0 limitations**: Complex to implement; relied on **error-prone cryptographic signatures**.
- **OAuth 2.0 changes**:
  - Replaced signed requests with **Bearer tokens** (simpler to implement, though **more vulnerable** if leaked) ([1:08:31](https://www.youtube.com/watch?v=A95rliroC8Q&t=4111s)).
  - Added specialized **grant flows** per client type ([1:09:15](https://www.youtube.com/watch?v=A95rliroC8Q&t=4155s)):

| OAuth 2.0 Flow | Target Client | Status / Notes |
| :--- | :--- | :--- |
| **Authorization Code** ([1:09:15](https://www.youtube.com/watch?v=A95rliroC8Q&t=4155s)) | Server-side web apps | Standard; exchanges short-lived code for tokens server-side |
| **Implicit** ([1:09:24](https://www.youtube.com/watch?v=A95rliroC8Q&t=4164s)) | Browser-based apps | **Discouraged** due to security risks |
| **Client Credentials** ([1:09:31](https://www.youtube.com/watch?v=A95rliroC8Q&t=4171s)) | Machine-to-machine (server ↔ server) | No user/browser involvement |
| **Device Code** ([1:09:46](https://www.youtube.com/watch?v=A95rliroC8Q&t=4186s)) | Input-constrained devices (e.g., Smart TVs) | Devices lacking keyboard/mouse |

> **Crucial distinction** ([1:10:19](https://www.youtube.com/watch?v=A95rliroC8Q&t=4219s)): **OAuth 2.0 solves *authorization* (delegation), NOT *authentication*.**

### 6.4 OpenID Connect (OIDC, 2014) ([1:10:59](https://www.youtube.com/watch?v=A95rliroC8Q&t=4259s))
Identity layer built on top of OAuth 2.0 that powers **"Sign in with Google / Facebook / Discord"**.
- Introduces the **ID Token** ([1:11:28](https://www.youtube.com/watch?v=A95rliroC8Q&t=4288s)): A **JWT** containing user identity claims — user ID (`sub`), login time (`iat`), issuing authority, name, email, profile picture.
- **Access Token vs ID Token**: **ID Token** proves *who the user is* to the client; **Access Token** grants scoped permission to call the *Resource Server* on the user's behalf.

```mermaid
sequenceDiagram
    participant U as "User"
    participant C as "Client (Note-Taking App)"
    participant AS as "Auth Server (Google)"
    participant RS as "Resource Server (Google Keep)"

    U->>C: "1. Click 'Sign in with Google'"
    C-->>U: "2. Redirect to Auth Server"
    U->>AS: "3. Log in & approve scopes (email, profile, Keep notes)"
    AS-->>C: "4. Authorization Code (+ optional ID Token)"
    C->>AS: "5. Exchange Authorization Code"
    AS-->>C: "6. Access Token + ID Token (JWT)"
    C->>RS: "7. Request Google Keep notes with Access Token"
    RS-->>C: "8. Scoped resources returned"
```

---

## 7. Quick Decision Guide: Which Auth Method?

Rule of thumb ([1:17:20](https://www.youtube.com/watch?v=A95rliroC8Q&t=4640s)):

- **Stateful (session ID + Redis/DB + `HttpOnly` cookie)** → Browser web apps / SaaS where server holds session context and instant revocation matters.
- **Stateless (signed JWT)** → Distributed global APIs, microservices, mobile apps (no cookies).
- **OAuth 2.0 / OIDC** → Third-party resource delegation and external social login providers.
- **API Keys** → Server-to-server / M2M or single-purpose programmatic API clients.

*(In practice, backend engineers spend most of their time on **stateful** and **stateless** auth; [1:18:51](https://www.youtube.com/watch?v=A95rliroC8Q&t=4731s).)*

---

## 8. Authorization & RBAC

Authentication establishes identity; **authorization** enforces what that identity can do on each resource ([1:19:10](https://www.youtube.com/watch?v=A95rliroC8Q&t=4750s)).

- **Why ad-hoc "god mode" secrets fail** ([1:21:54](https://www.youtube.com/watch?v=A95rliroC8Q&t=4914s)): Sending a hardcoded admin string in API calls creates catastrophic blast radius if intercepted and cannot cleanly scale when delegating partial privileges to teammates or operators.
- **Multi-tenant example** ([1:24:06](https://www.youtube.com/watch?v=A95rliroC8Q&t=5046s)): Org admins grant some members `read + write` and others `read-only` access.

### Role-Based Access Control (RBAC) ([1:24:46](https://www.youtube.com/watch?v=A95rliroC8Q&t=5086s))
Assign users to **roles**; bind granular **permissions** per resource to each role (supports custom roles):

| Role | `notes` Resource | `dead_zone` (Soft-Deleted 30d+) |
| :--- | :--- | :--- |
| **`user`** | `read`, `write`, `delete` | Denied (`403 Forbidden`) |
| **`moderator`** | `read`, `write` | Denied (`403 Forbidden`) |
| **`admin`** | `read`, `write`, `delete` | Allowed |

**Request enforcement lifecycle** ([1:25:53](https://www.youtube.com/watch?v=A95rliroC8Q&t=5153s)):
1. At signup, assign a default role (e.g., `user`, or `admin` per use case).
2. On each request, entry **auth middleware** verifies session ID / JWT, resolves user role (from token claim or DB lookup), and attaches identity + role to the request context.
3. Downstream handler checks required role/permission for the target resource.
4. Insufficient permission → return **`403 Forbidden`** ([1:27:26](https://www.youtube.com/watch?v=A95rliroC8Q&t=5246s)).

---

## 9. Backend Security Rules & Timing Attacks

### 9.1 Never Leak Specific Auth Errors ([1:28:01](https://www.youtube.com/watch?v=A95rliroC8Q&t=5281s))
Helpful error messages guide attacker enumeration and brute-force targeting.

| Bad (Leaks Intel) | What Attackers Learn | Good (Always Use) |
| :--- | :--- | :--- |
| `"User not found"` | Email does not exist — skip to next target | **`"Authentication failed"`** |
| `"Incorrect password"` | Email **is valid** — run brute-force/dictionary on password | **`"Authentication failed"`** |
| `"Account locked (too many attempts)"` | Confirms account exists & reveals lockout policy | **`"Authentication failed"`** |

- **Scope** ([1:30:25](https://www.youtube.com/watch?v=A95rliroC8Q&t=5425s)): Keep errors generic specifically in **authentication flows**; friendly validation errors are fine in non-auth endpoints.

### 9.2 Defend Against Timing Attacks ([1:30:34](https://www.youtube.com/watch?v=A95rliroC8Q&t=5434s))
**Password verification baseline:** Never store plaintext passwords; hash on signup, then on login hash the submitted password (with same algorithm/key) and compare against the stored DB hash ([1:31:43](https://www.youtube.com/watch?v=A95rliroC8Q&t=5503s)).

**The vulnerability** ([1:33:01](https://www.youtube.com/watch?v=A95rliroC8Q&t=5581s)):
1. Step 1: Look up user → if missing, **early exit** (fast response).
2. Step 2: Check account lock status.
3. Step 3: Hash submitted password & compare to stored hash (slow — e.g., **+200 ms**).

Attackers measure response latency to deduce whether the **username** failed (fast) or the **password** failed (slow), defeating generic error messages.

**Defenses** ([1:34:32](https://www.youtube.com/watch?v=A95rliroC8Q&t=5672s)):
- **Constant-time comparison**: Use cryptographically secure constant-time comparison functions when comparing password hashes so execution time never varies with input similarity.
- **Equalized response delay**: On early-exit paths (e.g., user not found), simulate an equivalent delay (e.g., `setTimeout` in Node.js, `time.Sleep` in Go, ~200 ms matching hash cost) so invalid usernames and invalid passwords have indistinguishable latency.
