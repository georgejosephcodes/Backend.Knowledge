---
title: "6. What is Routing in Backend? How Requests Find Their Way Home"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=SubuU1iOC2s"
video_id: SubuU1iOC2s
published: 2024-12-09
duration: "24:03"
tags: [backend, routing, http, rest, api-design, versioning]
---

# What Is Routing in Backend?

> **Core idea:** HTTP methods express the **what** (intent/action) and routes express the **where** (target resource); routing maps the `(method, URL path)` pair to a server-side handler that runs business logic and returns a response ([00:00](https://www.youtube.com/watch?v=SubuU1iOC2s&t=0s), [01:31](https://www.youtube.com/watch?v=SubuU1iOC2s&t=91s)).

## Mental Model

```mermaid
graph TD
    Req["Incoming HTTP Request"] --> Key["Composite Key: (Method + Route Path)"]
    Key --> Static["Static Route<br/>/api/books"]
    Key --> Dynamic["Dynamic Route<br/>/api/users/:id"]
    Key --> Nested["Nested Route<br/>/api/users/:id/posts/:postId"]
    Key --> Versioned["Versioned Route<br/>/api/v1/products vs /api/v2/products"]
    Key --> CatchAll["Catch-All Fallback<br/>/*"]
    Dynamic --> Query["+ Query Params<br/>?query=val&page=2"]
```

```mermaid
graph LR
    Client["Client (React App)"] -->|"GET /api/users/123?page=2"| Matcher["Route Matcher"]
    Matcher -->|"1. Check Method (GET)"| Path["2. Match Path Pattern"]
    Path -->|"Match Found"| Handler["Route Handler (Business Logic / DB)"]
    Path -->|"No Match"| Fallback["Catch-All Handler (/*)"]
    Handler -->|"Response"| Client
    Fallback -->|"User-Friendly Not Found"| Client
```

## 1. Method + Route = Unique Handler Key

- **Method = "What" (intent):** Declares the action on a resource — fetch (`GET`), add (`POST`), update, or delete ([00:13](https://www.youtube.com/watch?v=SubuU1iOC2s&t=13s)).
- **Route = "Where" (address):** Identifies the target resource path (e.g., `/users`, `/api/books`) ([00:34](https://www.youtube.com/watch?v=SubuU1iOC2s&t=34s), [02:35](https://www.youtube.com/watch?v=SubuU1iOC2s&t=155s)).
- **No collisions across methods:** The server concatenates method and route as the lookup key, so identical paths with different HTTP methods route to distinct handlers ([03:37](https://www.youtube.com/watch?v=SubuU1iOC2s&t=217s), [04:01](https://www.youtube.com/watch?v=SubuU1iOC2s&t=241s)):

| Method | Route Path | Composite Key / Behavior | Timestamp |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/books` | Fetches all books (read-only) | [02:17](https://www.youtube.com/watch?v=SubuU1iOC2s&t=137s) |
| `POST` | `/api/books` | Creates a new book and returns updated list | [03:19](https://www.youtube.com/watch?v=SubuU1iOC2s&t=199s) |

- **Request flow:** Client sends `(method, route)` → server matches handler → runs auth/business logic/DB ops → returns response ([01:41](https://www.youtube.com/watch?v=SubuU1iOC2s&t=101s), [03:11](https://www.youtube.com/watch?v=SubuU1iOC2s&t=191s)).

## 2. Static vs Dynamic Routes

| Dimension | Static Route | Dynamic Route |
| :--- | :--- | :--- |
| **Example** | `GET /api/books` ([04:35](https://www.youtube.com/watch?v=SubuU1iOC2s&t=275s)) | `GET /api/users/123` ([05:32](https://www.youtube.com/watch?v=SubuU1iOC2s&t=332s)) |
| **Pattern** | Constant literal string; never changes ([04:54](https://www.youtube.com/watch?v=SubuU1iOC2s&t=294s)) | Contains variable slot using `:param` (e.g., `r.get("/api/users/:id")`) ([06:24](https://www.youtube.com/watch?v=SubuU1iOC2s&t=384s), [07:07](https://www.youtube.com/watch?v=SubuU1iOC2s&t=427s)) |
| **Use case** | Collection endpoints or fixed resources | Fetching/acting on one specific entity by identifier ([05:43](https://www.youtube.com/watch?v=SubuU1iOC2s&t=343s)) |
| **Return shape** | Same kind of data on every call ([05:12](https://www.youtube.com/watch?v=SubuU1iOC2s&t=312s)) | Entity-specific data extracted via parameter ([05:52](https://www.youtube.com/watch?v=SubuU1iOC2s&t=352s)) |

- **Industry convention (`:id`):** Prefixing a segment with a colon (`:id`) marks a dynamic route parameter across Node.js, Python, Java, Go, and Rust servers ([07:18](https://www.youtube.com/watch?v=SubuU1iOC2s&t=438s)).
- **Always parsed as strings:** Numbers and special characters in URL path segments are converted to **strings** inside the parameter slot (e.g., `123` arrives as `"123"`) ([07:59](https://www.youtube.com/watch?v=SubuU1iOC2s&t=479s)).
- **Terminology:** Dynamic segments after `/` are called **path parameters** (or **route parameters**) because they are part of the route path itself ([08:45](https://www.youtube.com/watch?v=SubuU1iOC2s&t=525s), [08:58](https://www.youtube.com/watch?v=SubuU1iOC2s&t=538s)).

```text
r.get("/api/users/:id")
       ^^^^^^^^^^ ^^^
       static     dynamic path param (always string)
```

## 3. Query Parameters vs Path Parameters

- **Query syntax:** Appended after `?` as `key=value` pairs (e.g., `/api/search?query=some+value`) ([09:32](https://www.youtube.com/watch?v=SubuU1iOC2s&t=572s), [10:15](https://www.youtube.com/watch?v=SubuU1iOC2s&t=615s)).
- **Why query params exist:** `POST`/`PUT` carry payloads in the request body, whereas `GET` requests in REST do **not** use a body ([10:29](https://www.youtube.com/watch?v=SubuU1iOC2s&t=629s), [10:47](https://www.youtube.com/watch?v=SubuU1iOC2s&t=647s)).
- **Route matching uses only the path:** Server matches on `(GET, /api/search)`; the query string passes extra metadata rather than defining a new route ([09:55](https://www.youtube.com/watch?v=SubuU1iOC2s&t=595s), [12:22](https://www.youtube.com/watch?v=SubuU1iOC2s&t=742s)).

| Aspect | Path Parameters (`/users/:id`) | Query Parameters (`?key=value`) |
| :--- | :--- | :--- |
| **Position** | Part of URL path after `/` ([09:00](https://www.youtube.com/watch?v=SubuU1iOC2s&t=540s)) | After `?` as key-value pairs ([10:18](https://www.youtube.com/watch?v=SubuU1iOC2s&t=618s)) |
| **Semantic role** | Identifies *which* resource (human-readable REST hierarchy) ([11:04](https://www.youtube.com/watch?v=SubuU1iOC2s&t=664s)) | Passes optional request metadata/modifiers ([12:22](https://www.youtube.com/watch?v=SubuU1iOC2s&t=742s)) |
| **Anti-pattern** | Putting free-text search in path (`/api/search/some value`) — hard to maintain, breaks REST semantics ([11:39](https://www.youtube.com/watch?v=SubuU1iOC2s&t=699s), [11:51](https://www.youtube.com/watch?v=SubuU1iOC2s&t=711s)) | — |
| **Common uses** | User ID, post ID ([05:43](https://www.youtube.com/watch?v=SubuU1iOC2s&t=343s), [16:28](https://www.youtube.com/watch?v=SubuU1iOC2s&t=988s)) | Search, pagination, filtering, sorting (`asc`/`desc`) ([12:31](https://www.youtube.com/watch?v=SubuU1iOC2s&t=751s), [14:47](https://www.youtube.com/watch?v=SubuU1iOC2s&t=887s)) |

- **Pagination pattern:** First request hits `/api/books` (default page 1, default limit e.g. `20`); server returns data + metadata so client requests subsequent pages via query params ([12:53](https://www.youtube.com/watch?v=SubuU1iOC2s&t=773s), [14:17](https://www.youtube.com/watch?v=SubuU1iOC2s&t=857s)):

```json
{
  "data": ["...20 books..."],
  "total": 100,
  "limit": 20,
  "currentPage": 1,
  "totalPages": 5
}
```
Next request: `GET /api/books?page=2` ([14:20](https://www.youtube.com/watch?v=SubuU1iOC2s&t=860s)).

## 4. Nested Routes

- **Practice, not a separate routing type:** Composes static segments and multiple dynamic path params to express parent-child resource ownership ([15:09](https://www.youtube.com/watch?v=SubuU1iOC2s&t=909s), [15:39](https://www.youtube.com/watch?v=SubuU1iOC2s&t=939s)).
- **Every prefix depth can be its own distinct route** mapped to a separate handler ([16:33](https://www.youtube.com/watch?v=SubuU1iOC2s&t=993s)):

| Route Pattern | Semantic Meaning | Handler Output | Timestamp |
| :--- | :--- | :--- | :--- |
| `GET /api/users` | All users (static) | List of all users | [16:38](https://www.youtube.com/watch?v=SubuU1iOC2s&t=998s) |
| `GET /api/users/:id` | Single user (`123`) | Details for user `123` | [16:57](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1017s) |
| `GET /api/users/:id/posts` | Collection owned by user `123` | All posts by user `123` | [17:25](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1045s) |
| `GET /api/users/:id/posts/:postId` | Specific post (`456`) of user `123` | Single post `456` for user `123` | [18:00](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1080s) |

## 5. Route Versioning and Deprecation

- **Problem:** Introducing breaking schema changes (e.g., serving a new mobile client like React Native/Android/Flutter while existing web apps still expect the old shape) ([20:32](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1232s)).
- **Pattern:** Prefix routes with version segment (`/v1`, `/v2`) instead of inventing ad-hoc names like `/api/new-products` ([19:13](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1153s), [20:49](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1249s)).

| Endpoint | Response Item Shape | Timestamp |
| :--- | :--- | :--- |
| `GET /api/v1/products` | `{ "id", "name", "price" }` | [19:53](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1193s) |
| `GET /api/v2/products` | `{ "id", "title", "price" }` | [20:09](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1209s) |

- **Deprecation workflow:**
  1. Ship `/api/v2/...` alongside `/api/v1/...` without breaking existing clients ([21:04](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1264s)).
  2. Notify client/frontend engineers that `v1` is deprecated and give them a migration window ([21:27](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1287s), [21:45](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1305s)).
  3. Once clients migrate, retire `v1` completely (avoiding permanent duplicate routes) ([21:53](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1313s)).

## 6. Catch-All Routes (`/*`)

- **Placement matters:** Register `/*` **last**, after every concrete route and method matcher ([22:51](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1371s)).
- **Behavior:** Any unmatched request (e.g., `GET /api/v3/products`) falls through to `/*` and receives a clean, user-friendly "route not found" message instead of a default empty/null response ([22:39](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1359s), [23:13](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1393s), [23:23](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1403s)).

## Quick Rules Checklist

- **Pair method + path** semantically (`GET /users/:id`, `POST /books`) — never duplicate intent in the URL when HTTP methods already cover it ([04:01](https://www.youtube.com/watch?v=SubuU1iOC2s&t=241s)).
- **Treat all path params as strings** — convert/parse explicitly if you need integers or other types ([07:59](https://www.youtube.com/watch?v=SubuU1iOC2s&t=479s)).
- **Use path params for identity, query params for options** (search, filter, sort, pagination) ([11:04](https://www.youtube.com/watch?v=SubuU1iOC2s&t=664s), [14:47](https://www.youtube.com/watch?v=SubuU1iOC2s&t=887s)).
- **Version breaking changes** (`/v1` → `/v2`) with a clear deprecation window instead of renaming endpoints (`/new-products`) ([20:51](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1251s), [21:27](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1287s)).
- **Always define a trailing catch-all (`/*`)** so unknown endpoints fail gracefully ([23:00](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1380s)).
