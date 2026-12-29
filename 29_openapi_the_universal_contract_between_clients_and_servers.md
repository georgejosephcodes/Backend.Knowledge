---
title: "28. OpenAPI: The universal contract between clients and servers"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=CwKsU84jIWs"
video_id: CwKsU84jIWs
published: 2026-09-05
duration: "43:55"
tags: [openapi, swagger, api-design, contract-first, codegen, validation, rest]
---

# OpenAPI: The Universal Contract Between Clients and Servers

> **Core idea:** OpenAPI gives a remote HTTP call the same compile-time contract protection a local function signature provides inside a codebase — one language-agnostic JSON/YAML file acts as the single source of truth for docs, mocks, client/server codegen, validation, and contract testing ([05:13](https://www.youtube.com/watch?v=CwKsU84jIWs&t=313s)).

## Mental Model

```mermaid
graph TD
    Contract["openapi.yaml / openapi.json (Single Source of Truth)"]
    Contract --> Docs["Interactive Docs (Swagger UI, Redoc, Scalar)"]
    Contract --> Mock["Mock Server (Prism)"]
    Contract --> Client["Client Types & SDKs (openapi-typescript, openapi-fetch)"]
    Contract --> Server["Server Interfaces & Validation (oapi-codegen)"]
    Contract --> Test["Contract Testing (Schemathesis)"]
    Contract --> Lint["Linting (Spectral)"]
```

```mermaid
graph LR
    Spec["1. Write OpenAPI Spec"] --> Lint["2. Lint (Spectral)"]
    Lint --> Mock["3. Mock (Prism)"]
    Mock --> FE["4a. Frontend Builds Against Mock + Generated Types"]
    Lint --> BE["4b. Backend Implements Generated Interface"]
    FE --> Verify["5. Test Real Server vs Spec (Schemathesis)"]
    BE --> Verify
    Verify --> Publish["6. Render Docs (Scalar / Swagger UI / Redoc)"]
```

---

## 1. Why API Knowledge Drifts

Without a shared contract, the knowledge of an endpoint (e.g., `POST /api/move` with `{ task_id, to, actor }`, returning `200` / `400` / `404` / `502`) lives in **three separate places** ([01:05](https://www.youtube.com/watch?v=CwKsU84jIWs&t=65s)):

| Copy | Location | Enforced? |
|---|---|---|
| Handling point | Backend handler code (reads body, sets status codes) | Yes (authoritative runtime behavior) |
| Calling point | Frontend `fetch` / Axios calls | Only via runtime errors if mismatched |
| Prose docs | Wiki / Markdown spec | **No** — goes stale when fields change |

- **Classic failure mode:** An engineer renames `to` → `column`, updates backend + frontend, and forgets the doc ([01:54](https://www.youtube.com/watch?v=CwKsU84jIWs&t=114s)). Weeks later, another engineer integrates the endpoint from the stale doc, sends `to`, and hits a runtime validation error ([02:34](https://www.youtube.com/watch?v=CwKsU84jIWs&t=154s)).
- **Local vs. remote boundary:** Inside a single Go/typed codebase, changing a function signature or struct field breaks every caller at **compile time** ([03:25](https://www.youtube.com/watch?v=CwKsU84jIWs&t=205s)). Crossing an HTTP network boundary removes the signature — renames and type changes only surface at **runtime** unless you freeze the signature in a machine-readable contract ([04:41](https://www.youtube.com/watch?v=CwKsU84jIWs&t=281s)).

---

## 2. Definition, Terminology & History

**OpenAPI Specification definition** ([11:13](https://www.youtube.com/watch?v=CwKsU84jIWs&t=673s)): a **language-agnostic** interface description allowing **humans and computers** to discover and understand a service's capabilities **without access to source code, documentation, or network traffic inspection**.

| Term | Abbreviation | Meaning |
|---|---|---|
| **OpenAPI Specification** | OAS | The formal set of rules defining allowed fields and semantics ([12:51](https://www.youtube.com/watch?v=CwKsU84jIWs&t=771s)) |
| **OpenAPI Description** | OAD | Your actual `openapi.json` / `openapi.yaml` file conforming to OAS ([13:02](https://www.youtube.com/watch?v=CwKsU84jIWs&t=782s)) |
| **OpenAPI Initiative** | OAI | Linux Foundation consortium maintaining OAS ([13:18](https://www.youtube.com/watch?v=CwKsU84jIWs&t=798s)) |
| **Swagger** | — | Original name for OAS (now refers to tooling like **Swagger UI**) ([13:38](https://www.youtube.com/watch?v=CwKsU84jIWs&t=818s)) |

- **JSON vs. YAML:** Fully interchangeable with identical features; YAML is a superset of JSON and preferred by humans because it supports comments ([14:20](https://www.youtube.com/watch?v=CwKsU84jIWs&t=860s)).
- **Origin & versions:**
  - **2010 (Wordnik, Tony Tam):** 6-engineer startup needed SDKs + docs in Python, PHP, JS — *"we often code faster than we can document"* ([06:44](https://www.youtube.com/watch?v=CwKsU84jIWs&t=404s)). Built a JSON server description + UI, named **Swagger** ([14:58](https://www.youtube.com/watch?v=CwKsU84jIWs&t=898s)).
  - **2011:** Swagger 1.0 open-sourced ([15:24](https://www.youtube.com/watch?v=CwKsU84jIWs&t=924s)). **2014:** Swagger 2.0 drove adoption ([15:27](https://www.youtube.com/watch?v=CwKsU84jIWs&t=927s)).
  - **2015–Jan 2016:** SmartBear acquired Swagger, donated it to the Linux Foundation (founding members: Google, Microsoft, IBM, PayPal), and renamed **Swagger 2.0 → OpenAPI 2.0** with identical content ([15:35](https://www.youtube.com/watch?v=CwKsU84jIWs&t=935s)).
  - **Practical version target:** Even though **3.2.0** is published, teams commonly target **3.1.x** because most ecosystem tooling supports 3.1 ([16:06](https://www.youtube.com/watch?v=CwKsU84jIWs&t=966s)).

**Why one structured file beats prose** ([08:53](https://www.youtube.com/watch?v=CwKsU84jIWs&t=533s)):
- Renders read-only or interactive docs (**Swagger UI**, **Scalar**, **Redoc**).
- Generates typed client SDKs in any language.
- Generates server interfaces / boilerplate that stay in sync with the contract.
- Enables automatic request validation (query, path, headers, body) without hand-written validation code.

---

## 3. Document Structure

### Minimum Valid Document & Root Fields

```yaml
openapi: 3.1.1          # Required: OAS rulebook version
info:                   # Required: API metadata
  title: Task Board API
  version: 1.0.0        # Your backend's API version (NOT the OAS version!)
paths: {}               # Must include at least one of: paths, components, webhooks
```

- **Two `version` fields** ([17:47](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1067s)): top-level `openapi` = specification version (`3.1.1`); `info.version` = your API's internal release version.

| Root Field | Required? | Purpose |
|---|---|---|
| `openapi` | Yes | OAS version targeted by this document ([17:01](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1021s)) |
| `info` | Yes | Title, API version, description, contact metadata ([17:26](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1046s)) |
| `paths` | One of 3 | Map of endpoint paths (must start with `/`) → Path Item objects ([19:31](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1171s)) |
| `components` | One of 3 | Reusable schemas, security schemes, parameters ([18:17](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1097s)) |
| `webhooks` | One of 3 | Outgoing webhook callback definitions ([18:17](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1097s)) |
| `servers` | No | List of base URLs (local, staging, production) so paths omit the host ([18:46](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1126s)) |
| `security` | No | Authentication requirements applied to endpoints ([18:30](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1110s)) |
| `tags` | No | Metadata for grouping operations in rendered docs ([18:35](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1115s)) |

### `paths`, Path Items & Operations

- Each key in `paths` starts with `/`; dynamic path segments use **curly braces**: `/api/tasks/{id}` ([20:05](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1205s)).
- A **Path Item** maps HTTP methods (`get`, `post`, `put`, `patch`, `delete`, `head`, `options`) to **Operation** objects ([19:38](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1178s)).

| Operation Field | Purpose | Rule / Best Practice |
|---|---|---|
| `summary` | Short one-line label | Scannable endpoint title ([20:51](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1251s)) |
| `description` | Long-form behavior notes | Supports **Markdown** (tables, edge cases, defaults) ([20:55](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1255s)) |
| `tags` | Grouping list (e.g., `["tasks"]`) | Drives sidebar organization in doc UIs ([21:07](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1267s)) |
| `operationId` | Globally unique operation name | **Format as a function name** (e.g., `getBoard`) — codegen turns it into the actual SDK/client method ([21:17](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1277s)) |
| `parameters` | Non-body inputs (`path`, `query`, `header`, `cookie`) | Specified via `in` field ([22:25](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1345s)) |
| `requestBody` | Payload for `POST`/`PUT`/`PATCH` | Map of MIME media type → `schema` ([24:00](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1440s)) |
| `responses` | Map of quoted status codes → response definitions | Quote codes (`"200"`, `"400"`, `"404"`, `"502"`) ([25:41](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1541s)) |

### Parameters & Request Bodies

| Input Location (`in`) | Example | Key Rule |
|---|---|---|
| `path` | `/api/tasks/{id}` | **Always `required: true`** — optional path segments create distinct URLs ([23:45](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1425s)) |
| `query` | `?since=42` (`integer`) | Last sequence number for polling endpoint ([23:00](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1380s)) |
| `header` | `Last-Event-ID` | Browser reconnect cursor for SSE events endpoint ([23:11](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1391s)) |
| `cookie` | Session cookies | Supported as standard parameter location ([22:44](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1364s)) |

- **Common `requestBody.content` media types** ([24:11](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1451s)):
  - `application/json` — standard JSON APIs
  - `multipart/form-data` — file uploads
  - `application/x-www-form-urlencoded` — classic HTML form submissions

```yaml
# Example: POST /api/move
requestBody:
  required: true
  content:
    application/json:
      schema:
        type: object
        required: [task_id, to]
        properties:
          task_id: { type: string }
          to: { type: string }
          actor: { type: string, default: guest } # Optional; backend defaults to "guest"
responses:
  "200": { description: Event data returned }     # Status codes MUST be quoted strings
  "400": { description: Validation error }
  "404": { description: Task not found }
  "502": { description: Move persisted, failed to publish to message bus }
```

### Schema Object

Describes every field recursively ([27:04](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1624s)):

| `type` | Common Constraints / Keywords |
|---|---|
| `string` | `minLength`, `maxLength`, `pattern` (regex), `enum` (allowed fixed set, e.g., `active`/`inactive`/`deleted`) |
| `number` / `integer` | `minimum`, `maximum` |
| `boolean` / `null` | Exact primitive / nullable typing |
| `array` | `items` (nested Schema Object) |
| `object` | `properties` (string keys → nested Schema Objects), `required` |

---

## 4. Code-First vs. Design-First

| Dimension | Code-First | Design-First (Contract-First) |
|---|---|---|
| Order | Write handlers → derive `openapi.json` ([29:13](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1753s)) | Write OpenAPI contract → implement server & client ([29:48](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1788s)) |
| Role of file | Byproduct of code | **Single source of truth** |
| How generated | Handler comments/annotations, framework types (**FastAPI**), or code contracts (**ts-rest** + **Zod**) ([31:56](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1916s)) | Authored directly in YAML/JSON (or contract DSL emitting `openapi.json`) |
| Parallelism | Frontend waits for backend | Frontend & backend (or parallel AI agents) build **simultaneously** against the contract ([31:06](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1866s)) |
| Best for | Retrofitting existing backends | New projects, multi-team/agentic workflows ([30:41](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1841s)) |

- **Code-first flavors:** Comment-annotation generators are fragile and easy to drift; typed/DSL approaches (**FastAPI** native parsing at [34:13](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2053s), or **Zod + ts-rest** defining paths/inputs/responses and emitting `openapi.json` served by Go at [32:08](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1928s)) avoid hand-writing raw JSON while keeping types enforced.
- **Note from Swagger's creators:** Started code-first (retrofitting an existing API), later concluded contract-first is better ([30:12](https://www.youtube.com/watch?v=CwKsU84jIWs&t=1812s)).

---

## 5. The 5-Stage Design-First Pipeline

| Stage | Tool | Input → Output | What It Catches / Enables |
|---|---|---|---|
| **1. Lint** | **Spectral** | `openapi.yaml` → errors/warnings | Missing `info.contact`, missing operation descriptions/IDs, missing response schemas ([35:04](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2104s)) |
| **2. Mock** | **Prism** | `openapi.yaml` → fake HTTP server | Returns documented example payloads so frontend builds before backend exists ([36:04](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2164s)) |
| **3. Client gen** | **openapi-typescript** + **openapi-fetch** | `openapi.yaml` → TS types + typed fetch client | Compile-time errors for misspelled fields or wrong types ([37:14](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2234s)) |
| **4. Server gen** | **oapi-codegen** (Go) | `openapi.yaml` → Go interfaces | Build fails if handler doesn't satisfy the updated contract ([38:03](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2283s)) |
| **5. Docs** | **Swagger UI** / **Redoc** / **Scalar** | `openapi.yaml` → interactive UI | Human-readable & testable docs (*Scalar* preferred for clean modern UI) ([39:20](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2360s)) |

### Closing the Loop: Testing Server Against Contract

- **Schemathesis** ([40:01](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2401s)): reads `openapi.yaml`, generates both **valid and invalid** requests from the schemas, hits the **real running server**, and flags any response that violates the contract.
- **Spec diffing:** Compare two versions of the OpenAPI file to catch contract drift/breaking changes ([40:46](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2446s)).

---

## 6. Industry Adoption & Modern Uses

- **Canonical public specs** ([41:51](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2511s)):
  - **GitHub:** ~344,000 lines of OpenAPI description
  - **Stripe:** ~171,000 lines of OpenAPI description
- **Additional consumers** ([41:42](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2502s), [42:43](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2563s)): API gateways (request validation), client SDK generators, and **AI agents** (tool definitions generated directly from the OpenAPI file).
