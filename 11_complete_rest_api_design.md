---
title: "11. Complete REST API Design"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=RG6q57DwV8Y"
video_id: RG6q57DwV8Y
published: 2025-02-08
duration: "2:03:34"
tags: [rest, api-design, http, crud, pagination, idempotency, openapi, backend]
---

# Complete REST API Design

> **Core idea:** REST APIs are designed—not coded—by standardizing resources, plural hierarchical URLs, HTTP method semantics, status codes, and consistent JSON contracts so consumers never have to guess behavior or read source code [`[03:11]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=191s) [`[48:56]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2936s) [`[2:01:59]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7319s).

## Mental Model

```mermaid
graph TD
    REST["REST Architectural Style (Roy Fielding, 2000)"]
    REST --> C1["1. Client-Server (UI vs Data/Logic)"]
    REST --> C2["2. Uniform Interface"]
    REST --> C3["3. Layered System (Proxies, LBs)"]
    REST --> C4["4. Cache (Cacheable vs Non-Cacheable)"]
    REST --> C5["5. Stateless (Self-Contained Requests)"]
    REST --> C6["6. Code on Demand (Optional)"]

    C2 --> U1["Resource Identification (URI)"]
    C2 --> U2["Manipulation via Representations (JSON/XML/HTML)"]
    C2 --> U3["Self-Descriptive Messages"]
    C2 --> U4["HATEOAS (Hypermedia State Engine)"]
```

```mermaid
flowchart LR
    W["Wireframes / Requirements (Figma)"] --> R["Identify Resources (Nouns)"]
    R --> DB["Design DB Schema (Tables)"]
    DB --> A["List Actions (CRUD + Custom)"]
    A --> I["Design API Interface (Insomnia / OpenAPI)"]
    I --> C["Implement Business Logic"]
```

---

## 1. Origins, Standards Gap & Why REST Exists

- **Historical Context [`[04:51]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=291s):**
  - **1990 — Tim Berners-Lee** created the World Wide Web to share knowledge globally, inventing 6 core pieces within ~1 year: **URI**, **HTTP**, **HTML**, the first web server, the first web browser, and the first WYSIWYG HTML editor.
  - **1993 — Scalability crisis:** Exponential user growth outpaced the original design [`[07:02]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=422s). **Roy Fielding** (Apache HTTP Server co-founder) proposed architectural constraints to scale the web [`[08:11]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=491s).
  - **HTTP/1.1 & 2000 dissertation:** Fielding and Berners-Lee co-wrote the **HTTP/1.1** specification; in 2000, Fielding formalized the web's architectural style as **REST** (Representational State Transfer) in his PhD dissertation [`[13:19]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=799s).
- **Why developers still get confused [`[02:11]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=131s):**
  - Original HTTP/REST conventions were shaped during the **MPA** (Multi-Page Application) era.
  - Modern clients are mostly **SPAs** (Single-Page Applications) that download JS on first load, route client-side, and exchange JSON—creating recurring ambiguity around plural vs. singular paths, `PUT` vs. `PATCH`, custom actions, and status codes.
- **API paradigm scope [`[00:26]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=26s):** Alternatives include **RPC** and **GraphQL**; REST remains the most widely used HTTP API standard.
- **Payoff of strict standards [`[47:14]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2834s):** Without conventions, consumers must either read your source code or trial-and-error every endpoint. Following ~80%+ of REST standards eliminates guesswork, cuts integration time, reduces bugs, and minimizes sync calls.

---

## 2. The 6 REST Architectural Constraints

| # | Constraint | Core Rule | Architectural Benefit | Timestamp |
|---|---|---|---|---|
| 1 | **Client-Server** | Separate UI/UX (client) from data storage & business logic (server) | Both evolve independently; improves scalability | [`[08:50]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=530s) |
| 2 | **Uniform Interface** | Standardize how all web components communicate (4 sub-constraints below) | Consistent, predictable interface across all services | [`[09:23]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=563s) |
| 3 | **Layered System** | Hierarchical layers; each layer interacts only with the immediate layer below | Insert load balancers, proxies, security layers transparently | [`[10:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=608s) |
| 4 | **Cache** | Server must explicitly label responses as cacheable or non-cacheable | Lower server load, better network efficiency, faster UX | [`[10:42]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=642s) |
| 5 | **Stateless** | Every request contains **all** context needed to understand & process it; server stores no client context between requests | Reliability, visibility, horizontal scaling behind any round-robin LB node | [`[11:17]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=677s) |
| 6 | **Code on Demand** *(optional)* | Server may temporarily extend client behavior by sending executable code (e.g., JS) | On-demand client extensibility (rarely emphasized in REST API design) | [`[12:39]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=759s) |

**Uniform Interface — 4 Sub-Constraints [`[09:42]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=582s):**
1. **Resource Identification** — uniquely identify resources (via URIs).
2. **Resource Manipulation Through Representations** — clients modify resources by sending representations.
3. **Self-Descriptive Messages** — each message carries enough metadata to describe how to process it.
4. **HATEOAS** *(Hypermedia as the Engine of Application State)* — drive application state transitions through hypermedia links.

---

## 3. What "Representational State Transfer" Means

| Term | Definition | Concrete Example | Timestamp |
|---|---|---|---|
| **Representational** | Same underlying resource serialized in different formats depending on client needs (`JSON`, `XML`, `HTML`) | A `User` DB record returned as `JSON` for server-to-server APIs or `HTML` for a browser | [`[15:34]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=934s) |
| **State** | Current attributes/condition of a resource at a point in time, driven by its representation | E-commerce shopping cart state: items, quantities, and total price | [`[17:43]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1063s) |
| **Transfer** | Movement of resource representations between client and server over **HTTP** using standard methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`) | Client issues `GET` to transfer an HTML/JSON representation from server to client | [`[18:52]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1132s) |

---

## 4. URL Anatomy & Route Conventions

### Standard URL Structure [`[21:53]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1313s)

```text
https://api.example.com/v1/books/harry-potter?status=active#chapter-2
\___/   \_____________/\__/\____/\___________/\____________/\________/
scheme  authority/      ver collection  item   query params  fragment
        subdomain+domain    (plural)    slug   (filters)     (browser scroll)
```

| Part | Role in REST APIs | Timestamp |
|---|---|---|
| **Scheme** | `http` (local dev) or `https` (encrypted production standard) | [`[22:02]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1322s) |
| **Subdomain / Domain** | Industry standard: dedicated `api.` subdomain (e.g., `api.example.com`) | [`[23:44]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1424s) |
| **Version prefix** | Route-based API versioning (e.g., `/v1`, `/v2`) right after the host | [`[24:20]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1460s) |
| **Path / Resource** | Hierarchical resource segments; `/` always denotes parent → child hierarchy | [`[22:22]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1342s) |
| **Query parameters** | Key-value pairs (primarily on `GET`) for pagination, sorting, filtering | [`[22:41]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1361s) |
| **Fragment (`#...`)** | Client/browser anchor for scrolling to a page section (not sent to API server) | [`[23:01]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1381s) |

### Non-Negotiable Route Rules

- **Always use plural nouns [`[25:15]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1515s):**
  - Collection: `GET /v1/books` — plural.
  - Single resource: `GET /v1/books/123` — **still plural** (`books`, not `book`). Common beginner mistake is switching to singular for single-item endpoints [`[26:50]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1610s).
- **Hierarchy via forward slash (`/`) [`[29:51]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1791s):** `/books/{id}` means "inside the `books` collection, access one specific book."
- **Lowercase only, hyphens over spaces/underscores [`[27:51]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1671s):**
  - URLs cross heterogeneous servers, clients, and OSes—avoid case mismatches.
  - Never put spaces or underscores in paths/slugs.
  - **Slug transformation rule [`[28:30]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1710s):** `"Harry Potter"` → lowercase → replace spaces with `-` → `/books/harry-potter`.
- **Same route, different method = different controller [`[1:02:07]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3727s):**
  - Collection route (`/organizations`) handles **List** (`GET`) and **Create** (`POST`).
  - Item route (`/organizations/{id}`) handles **Get** (`GET`), **Update** (`PATCH`/`PUT`), and **Delete** (`DELETE`).

---

## 5. HTTP Methods, Semantics & Idempotency

> **Idempotency [`[31:00]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1860s):** Performing the same client request **1 time or 1,000 times** causes the **same server-side effect** (state change). Another client mutating data in between does *not* make `GET` non-idempotent—idempotency measures the side effect caused by repeating *your* request [`[34:15]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2055s).

### Core Methods Matrix [`[32:28]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1948s)

| Method | Purpose | Idempotent? | Typical Success Status | Body? | Timestamp |
|---|---|---|---|---|---|
| `GET` | Fetch resource(s); read-only, zero side effects | **Yes** | `200 OK` | No (use query params) | [`[33:34]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2014s) |
| `POST` | Create new resource **OR** trigger custom non-CRUD action | **No** *(creates duplicate entities with new IDs)* | `201 Created` (create/clone) or `200 OK` (action) | Yes | [`[40:41]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2441s) |
| `PUT` | **Full replacement** of resource representation | **Yes** (`A→B`, then `B→B`) | `200 OK` | Yes (all fields) | [`[35:33]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2133s) |
| `PATCH` | **Partial update** of specific fields | **Yes** (`name: A→B`, then `B→B`) | `200 OK` | Yes (changed fields only) | [`[35:22]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2122s) |
| `DELETE` | Remove resource (1st call deletes; repeats return `404` with no extra side effect) | **Yes** | `204 No Content` (empty body) | No | [`[38:53]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2333s) |
| `HEAD` | Fetch response headers only (no body) | — | — | No | [`[33:04]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1984s) |
| `OPTIONS` | CORS preflight (check allowed origins/methods) | — | — | No | [`[33:10]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1990s) |

### Decision Rules

- **`PATCH` vs. `PUT` [`[35:10]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2110s) [`[1:23:51]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5031s):**
  - Use **`PATCH`** for modern JSON/SPA APIs when updating a subset of fields (e.g., `{"status": "active"}`).
  - Use **`PUT`** only when replacing the entire resource object (client must send `id`, `name`, `createdAt`, etc.).
  - Public APIs must follow this strictly—using `PUT` for partial updates breaks consumer expectations [`[36:42]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2202s).
- **Why `POST` is open-ended [`[44:02]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2642s):**
  - When an operation does not map cleanly to `GET`/`PATCH`/`PUT`/`DELETE` (e.g., sending an email, archiving with cascading effects, cloning a project), REST assigns it to **`POST`**.
- **Delete idempotency nuance [`[39:17]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2357s):**
  - Call 1: `DELETE /users/1` → deletes user (`204`).
  - Call 2..N: `DELETE /users/1` → server returns `404 Not Found` (different status code, **zero new side effects** → still idempotent).

---

## 6. Design-First Workflow

Never jump straight into writing controllers or code. Run a language-agnostic API design session first [`[46:45]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2805s) [`[2:02:49]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7369s):

1. **Start from UI wireframes & requirements** (Figma, user stories, product discussions) — understand how *end users* interact with data, not just backend internals [`[50:12]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3012s).
2. **Extract resources (nouns)** — e.g., for a Jira/Linear-style project management SaaS: `organizations`, `projects`, `tasks`, `users`, `tags` [`[52:23]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3143s).
3. **Design database schema** — map entities and relationships (e.g., `Organization` → `Project` → `Task`) [`[55:46]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3346s).
4. **Enumerate client actions** — start with CRUD template (`list`, `get`, `create`, `update`, `delete`), then add domain custom actions (`archive`, `clone`) [`[57:10]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3430s).
5. **Prototype the interface** in an API client (**Insomnia** as a lightweight Postman alternative, or **Swagger / OpenAPI** playground) before writing production code [`[58:00]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3480s) [`[2:02:21]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7341s).

---

## 7. Reference Endpoint Catalog (Project Management SaaS)

Base URL: `http://localhost:3000` (dev) → `https://api.example.com/v1` (prod) [`[1:00:05]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3605s).

### Organizations Resource [`[59:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3548s)

| Action | Method & Route | Request Body | Success Status | Response Body | Timestamp |
|---|---|---|---|---|---|
| List all | `GET /organizations` | — (query params) | `200 OK` | Paginated envelope (`data`, `total`, `page`, `totalPages`) | [`[59:51]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3591s) |
| Create | `POST /organizations` | `name`, `status` (optional default), `description` (optional) | `201 Created` | Newly created organization (with server-generated `id`, `createdAt`) | [`[1:01:40]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3700s) |
| Get single | `GET /organizations/:id` | — | `200 OK` *(or `404`)* | Single organization object | [`[1:27:16]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5236s) |
| Partial update | `PATCH /organizations/:id` | Subset of mutable fields (e.g., `status`) | `200 OK` | Updated organization object | [`[1:23:44]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5024s) |
| Delete | `DELETE /organizations/:id` | — | `204 No Content` | **Empty body** | [`[1:28:33]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5313s) |
| Archive *(custom)* | `POST /organizations/:id/archive` | Optional | `200 OK` | Archived organization object | [`[1:36:13]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5773s) |

### Projects Resource [`[1:39:35]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5975s)

| Action | Method & Route | Request Body | Success Status | Response Body | Timestamp |
|---|---|---|---|---|---|
| Create | `POST /projects` | `name`, `organizationId`, `status`, `description` | `201 Created` | Newly created project | [`[1:40:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6008s) |
| List all | `GET /projects` | — (`limit`, `page`, `sortBy`, `sortOrder`, filters) | `200 OK` | Paginated envelope | [`[1:43:22]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6202s) |
| Get single | `GET /projects/:id` | — | `200 OK` *(or `404`)* | Single project | [`[1:49:34]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6574s) |
| Partial update | `PATCH /projects/:id` | Subset of fields (e.g., `description`) | `200 OK` | Updated project | [`[1:50:27]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6627s) |
| Delete | `DELETE /projects/:id` | — | `204 No Content` | **Empty body** | [`[1:51:38]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6698s) |
| Clone *(custom)* | `POST /projects/:id/clone` | Optional overrides | **`201 Created`** | Cloned project (new ID) | [`[1:53:46]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6826s) |

> **Server-managed fields rule [`[1:02:57]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3777s) [`[1:41:12]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6072s):** Never accept `id`, `createdAt`, or `updatedAt` in client `POST` payloads—these are generated exclusively by the server/database.

### Custom Actions Pattern [`[1:33:21]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5601s)

**Route shape:** `POST /{collection}/{id}/{action}` (e.g., `/organizations/:id/archive`, `/projects/:id/clone`).

- **Why `archive` is NOT `PATCH { status: "archived" }` [`[1:34:05]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5645s):**
  - Archiving triggers hidden server-side side effects: deleting/archiving child projects and tasks, notifying or emailing members. Updating a raw column fails to model the domain workflow.
- **Why `clone` is NOT `POST /projects` [`[1:52:44]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6764s):**
  - Cloning may duplicate child tasks, trigger emails to the owner, or run server-side logic unknown to the client.
- **Status code depends on server outcome, NOT method [`[1:38:30]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5910s) [`[1:55:02]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6902s):**
  - `POST /organizations/:id/archive` → mutates existing resource → **`200 OK`**.
  - `POST /projects/:id/clone` → creates a brand-new resource → **`201 Created`**.
  - `POST /send-email` → performs side-effect action → **`200 OK`** [`[44:48]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=2688s).

---

## 8. List APIs: Pagination, Sorting & Filtering

### Why Paginate [`[1:05:29]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3929s)
- Returning 1,000+ rows in one request makes JSON serialization/deserialization CPU-heavy, saturates the network, and adds seconds of perceived UI latency even though users only view 10–20 items at a time.

### Pagination Query Params & Response Envelope [`[1:09:21]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4161s) [`[1:12:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4328s)

```http
GET /organizations?page=2&limit=2&sortBy=name&sortOrder=asc&status=active
```

```json
{
  "data": [
    { "id": "...", "name": "Org 3", "status": "active", "createdAt": "..." },
    { "id": "...", "name": "Org 2", "status": "active", "createdAt": "..." }
  ],
  "total": 5,
  "page": 2,
  "totalPages": 3
}
```

| Field / Param | Purpose | Default Value | Timestamp |
|---|---|---|---|
| `limit` *(query)* | Max items returned per response | `10` or `20` | [`[1:12:23]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4343s) |
| `page` *(query)* | 1-indexed slice of data requested | `1` | [`[1:12:38]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4358s) |
| `sortBy` *(query)* | Resource field to sort by (`name`, `status`, `id`, `createdAt`) | `createdAt` | [`[1:16:44]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4604s) |
| `sortOrder` *(query)* | Direction (`asc` or `desc`) | `desc` (latest first) | [`[1:17:14]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4634s) |
| `<field>` *(query)* | Exact filter matching resource field (e.g., `?status=archived&name=org-4`) | No filter | [`[1:22:20]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4940s) |
| `data` *(response)* | Current page's slice of resources (`[]` when empty) | — | [`[1:09:26]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4166s) |
| `total` *(response)* | Total count across entire DB (independent of current page) for UI counts like `"10 of 50"` | — | [`[1:09:33]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4173s) |
| `page` *(response)* | Page number represented by this response | — | [`[1:10:19]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4219s) |
| `totalPages` *(response)* | Total pages (`ceil(total / limit)`); infinite scroll stops when `page === totalPages` | — | [`[1:10:50]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4250s) |

> **Why default sorting is mandatory [`[1:18:38]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4718s):** Databases do not guarantee row ordering without an explicit `ORDER BY`. Without a default sort (`createdAt desc`), repeated list calls return rows in arbitrary order.

---

## 9. HTTP Status Codes & Error Semantics

| Status Code | Meaning | When to Return | Body Expectation | Timestamp |
|---|---|---|---|---|
| `200 OK` | Request succeeded | `GET` (list or single), `PATCH`/`PUT` update, `POST` custom action that doesn't create a resource | Entity or paginated envelope | [`[1:05:00]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3900s) [`[1:26:57]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5217s) |
| `201 Created` | New resource created | `POST` create (or custom action like `/clone` that creates a new entity) | Newly created resource | [`[1:04:14]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=3854s) [`[1:55:28]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6928s) |
| `204 No Content` | Success, nothing to return | `DELETE` on an existing resource | **Empty** | [`[1:29:17]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5357s) |
| `404 Not Found` | Targeted resource ID does not exist | `GET`/`PATCH`/`DELETE`/`POST` action on a specific `:id` that doesn't exist | Error message (e.g., `"organization not found"`) | [`[1:30:26]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5426s) |

### Crucial Rule: `404` vs. Empty `200` on Lists [`[1:31:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=5468s)

```json
// GET /organizations?status=nonexistent  →  HTTP 200 OK (NEVER 404)
{
  "data": [],
  "total": 0,
  "page": 1,
  "totalPages": 0
}
```
- **Single-resource request** (client passed an `:id` that doesn't exist) → **`404 Not Found`**.
- **List/collection request** (no rows or filter matches nothing) → **`200 OK`** with empty `data: []`.

---

## 10. Payload Conventions & API Best Practices

| Practice | Rule | Example / Anti-Pattern | Timestamp |
|---|---|---|---|
| **JSON casing** | Use **`camelCase`** for all JSON keys in both request bodies and responses | `organizationId`, `createdAt`, `totalPages` | [`[1:42:08]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6128s) |
| **Cross-resource consistency** | Reuse identical field names, URL pluralization, query params, and payload shapes across every resource | Use `description` everywhere—never `description` in `/organizations` and `desc` in `/projects` | [`[1:44:55]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=6295s) [`[1:57:32]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7052s) |
| **Sane defaults (`GET` & `POST`)** | Never force clients to send obvious values; require only strictly necessary fields on `POST` | `GET`: `page=1`, `limit=10/20`, `sortBy=createdAt`, `sortOrder=desc`. `POST /organizations`: default `status="active"` so only `name` is required | [`[1:17:30]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=4650s) [`[1:58:30]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7110s) |
| **No abbreviations** | Keep payload fields & query params full, readable words—consumers lack your internal context | `description` (not `desc`) | [`[2:00:33]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7233s) |
| **Interactive API docs** | Integrate & continuously update **OpenAPI / Swagger** from initial planning for both testing and consumer onboarding | Interactive playground alongside route design | [`[1:56:45]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7005s) |
| **Design-first discipline** | Dedicate a separate design session (Swagger / Insomnia / Postman) before writing Go/Node/any backend code | Interface design → consumer validation → implementation | [`[2:01:59]`](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=7319s) |
