---
title: "21.1. Backend Scaling and Performance Engineering: Part-1"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=z7kt_p44rjs"
video_id: z7kt_p44rjs
published: 2025-12-14
duration: "1:47:31"
tags: [backend, scaling, performance, latency, percentiles, throughput, utilization, profiling, tracing, n-plus-1, indexing, connection-pooling, caching, vertical-scaling, horizontal-scaling]
---

# Backend Scaling and Performance Engineering (Part 1)

> **Core idea:** Performance engineering starts by measuring tail latency (`P95`/`P99`), throughput, and utilization headroom rather than guessing from averages; only after locating the real bottleneck with profiling and distributed tracing should you fix database patterns (N+1, missing indexes, unpooled connections), add tiered caching, and choose between vertical and horizontal scaling trade-offs ([00:00](https://www.youtube.com/watch?v=z7kt_p44rjs&t=0s), [36:31](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2191s)).

## Mental Model

```mermaid
graph TD
    A["Backend Performance & Scaling"] --> B["1. Core Metrics"]
    A --> C["2. Bottleneck Discovery"]
    A --> D["3. Database Optimization"]
    A --> E["4. Caching Layer"]
    A --> F["5. Scaling Capacity"]

    B --> B1["Latency (P50 / P90 / P95 / P99)"]
    B --> B2["Throughput (RPS / RPM)"]
    B --> B3["Utilization (60-80% target)"]

    C --> C1["CPU Profilers & Flame Graphs"]
    C --> C2["Distributed Tracing (I/O-bound)"]

    D --> D1["Eliminate N+1 Queries"]
    D --> D2["B-Tree, Composite & Covering Indexes"]
    D --> D3["Connection Pooling (Internal vs PgBouncer)"]

    E --> E1["Invalidation (TTL vs Event-based)"]
    E --> E2["Placement (Local / Distributed / Tiered)"]
    E --> E3["Patterns (Cache-aside / Write-through / Write-behind)"]
    E --> E4["Cache Hit Ratio"]

    F --> F1["Vertical (Scale Up: CPU/RAM/Disk/NIC)"]
    F --> F2["Horizontal (Scale Out: Replicas + LB)"]
```

```mermaid
graph LR
    Req["User Action"] --> Meas["Measure Percentiles & RPS"]
    Meas --> Trace["Trace Request Spans"]
    Trace --> IsCPU{"CPU-bound or I/O-bound?"}
    IsCPU -->|"CPU-bound"| Prof["Profiler + Flame Graph"]
    IsCPU -->|"I/O-bound"| IO{"Where is wait time?"}
    IO -->|"DB Query"| DBFix["Fix N+1 -> EXPLAIN ANALYZE -> Index -> Pool"]
    IO -->|"Non-DB (e.g. Sync Logging / Payload)"| FixIO["Fix Async / Serialization / Payload Size"]
    DBFix --> StillSlow{"DB Still Bottleneck?"}
    StillSlow -->|"Yes"| Cache["Add Cache + Track Hit Ratio"]
    Cache --> Cap{"Capacity Ceiling?"}
    Cap -->|"No"| ScaleUp["Scale Up (Vertical)"]
    Cap -->|"Hard Limit / SPOF / Geo"| ScaleOut["Scale Out (Horizontal + LB)"]
```

---

## 1. Latency & Why Averages Lie

- **Latency definition** ([01:52](https://www.youtube.com/watch?v=z7kt_p44rjs&t=112s)): Total elapsed time from user action (e.g., button click) → browser sends request over internet → server executes business logic + DB queries + external API calls (e.g., Resend email) → JSON response travels back → browser parses JSON/JS and renders UI.
- **Latency is a distribution, not a single number** ([05:17](https://www.youtube.com/watch?v=z7kt_p44rjs&t=317s)): Identical endpoints vary dramatically per request due to:
  - **Cache hits vs misses**: e.g., CDN / Redis hit returns in `50 ms` vs origin + DB query in `200 ms`.
  - **Server contention**: idle server handles a request in `50 ms` vs same server processing `50` concurrent requests taking `200 ms`.
- **Why average latency is misleading** ([07:43](https://www.youtube.com/watch?v=z7kt_p44rjs&t=463s)): Averages hide tail outliers where real users experience severe lag.

### Worked Outlier Example ([08:17](https://www.youtube.com/watch?v=z7kt_p44rjs&t=497s))

| Metric | Value | Reality Behind the Number |
| --- | --- | --- |
| Sample size | `1,000` requests | `99%` finish in `< 50 ms`; `1%` take `5,000 ms` (`5 s`) |
| Mean (average) | `~100 ms` (`0.99×50 + 0.01×5000 ≈ 99.5 ms`) | Looks healthy, completely masks the 5 s cliff |
| At `1,000,000` req/day | `10,000` requests/day | `10,000` real user interactions stare at a spinner for `5 s` |

---

## 2. Percentiles: P50, P90, P95, P99

Percentiles expose the shape of the latency distribution ([10:00](https://www.youtube.com/watch?v=z7kt_p44rjs&t=600s)). Quick mental formula: **`100 - X`% of requests experience latency at or above `PX`**.

| Percentile | Example Value | Exact Meaning | Who It Represents |
| --- | --- | --- | --- |
| **P50** (median) ([10:50](https://www.youtube.com/watch?v=z7kt_p44rjs&t=650s)) | `400 ms` | `50%` of users see `≤ 400 ms`; `50%` see `≥ 400 ms` | Typical / baseline request |
| **P90** ([11:15](https://www.youtube.com/watch?v=z7kt_p44rjs&t=675s)) | `900 ms` | `10%` of users experience `900 ms` (or more); `90%` faster | Slower tail starting to degrade |
| **P95** ([13:03](https://www.youtube.com/watch?v=z7kt_p44rjs&t=783s)) | — | `5%` slowest requests | Heavy workflows / peak contention |
| **P99** ([11:30](https://www.youtube.com/watch?v=z7kt_p44rjs&t=690s)) | `2 s` | `1%` of users experience `2 s`; `99%` finish `< 2 s` | Worst-case tail & complex flows |

- **Why backend engineers prioritize P95 & P99** ([13:03](https://www.youtube.com/watch?v=z7kt_p44rjs&t=783s)):
  - Not just empathy for unhappy users — tail requests are where the **most complex business logic, heaviest DB queries, and external service synchronization** (sending emails, waiting on webhooks, external API calls) run.
  - Those heavy workflows disproportionately belong to **high-value paying customers** (e.g., checkout/payment vs casual browsing).

---

## 3. Throughput & The Latency Relationship

- **Throughput** ([14:51](https://www.youtube.com/watch?v=z7kt_p44rjs&t=891s)): Number of requests a system handles per unit time, measured in **RPS** (requests per second) or **RPM** (requests per minute).
- **Latency ≠ fixed under load** ([15:25](https://www.youtube.com/watch?v=z7kt_p44rjs&t=925s)): A backend running at `150 ms` latency under `10 RPS` can jump to `2 s` latency when pushed to `1,000 RPS`.
- **Capacity questions throughput + latency together answer** ([15:58](https://www.youtube.com/watch?v=z7kt_p44rjs&t=958s)):
  - Can we survive a **Black Friday** spike, sudden **email campaign**, or viral feature/podcast mention?
  - How many concurrent users / RPS can we serve before provisioning more resources?
- **Curve shape** ([17:12](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1032s)): Latency rises slowly as throughput increases, then shoots up dramatically past the saturation knee.

---

## 4. Utilization, Queueing & The Exponential Latency Curve

- **Utilization** ([21:23](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1283s)): Percentage of a system's capacity (CPU, memory, etc.) actively in use (`0%` = idle, `100%` = maxed out / brink of collapse).
- **Why latency explodes even at constant service rate** — Ice cream shop model ([17:58](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1078s)):
  - Worker always takes `2 min` per ice cream (processing speed never drops).
  - At low utilization (empty shop): wait time ≈ `2 min`.
  - At high utilization (lunch rush): requests form a **queue**; total wait time grows with queue length even though worker throughput is unchanged.
- **Highway saturation model** ([23:16](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1396s)) & **Latency vs Utilization curve** ([21:58](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1318s)):
  - Intuitive assumption: linear growth in latency as utilization rises.
  - Reality: **exponential growth** approaching `100%` utilization.

| Utilization | Highway Analogy | Backend Behavior |
| --- | --- | --- |
| **~50%** | Smooth flow, easy lane changes, predictable ETAs | Low queueing, predictable low latency |
| **60–80%** ([26:51](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1611s)) | Minor slowdowns, harder overtaking | **Production target range** (20–40% headroom buffer) |
| **~80–90%** | Unpredictable; one brake triggers a jam ripple | Severe tail spikes; minor jitter stalls queues |
| **100%** | Gridlock, zero movement possible | Complete saturation; timeouts & collapse |

- **Why headroom is mandatory — Traffic is bursty** ([27:12](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1632s)):
  - Real traffic never arrives like a metronome; it arrives in **bursts** (huge wave one minute, zero the next, `1,000` more half an hour later).
  - Even if *average* utilization is `40–50%`, bursts instantly push utilization past `100%` and crash systems without headroom.
  - **Rule:** Never plan to run production resources at `100%` utilization; keep **20–40% buffer** (operate at `60–80%`).

---

## 5. Finding Bottlenecks: Measure, Don't Guess

- **Bottleneck** ([28:53](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1733s)): The specific component causing the delay/slowness.
- **Anti-pattern:** Jumping straight to textbook fixes (slapping Redis in front of the DB, upgrading PostgreSQL 16 → 18, horizontally scaling servers) before proving the bottleneck. You can burn weeks optimizing a component that isn't slow.
- **Case study — The false DB suspect** ([31:19](https://www.youtube.com/watch?v=z7kt_p44rjs&t=1879s)):
  - `GET /products/:productId` felt slow → team blamed DB and spent 1 week adding Redis caching → **still slow**.
  - Added granular timing logs around every step:
    - DB query: `10 ms`
    - Redis cache lookup: `5 ms`
    - **Actual culprit:** Synchronous remote logging call (e.g., to Elasticsearch) blocking the request thread for **`500 ms`**.
- **Other commonly overlooked culprits** ([35:50](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2150s)):
  - JSON / XML serialization overhead.
  - Massive response payload causing network transmission latency (even when server code is fast).
  - External API calls inside a loop.
- **Golden rule** ([36:31](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2191s)): **Never guess — always measure.**

---

## 6. Profiling vs Distributed Tracing

| Tool | What It Measures | Best For | Blind Spot / Trade-off |
| --- | --- | --- | --- |
| **Profiler** ([36:47](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2207s)) | Attaches to running app, samples runtime call stacks & function durations | **CPU-bound tasks**: heavy computation, image processing, ML/matrix math, JSON serialization | Weak at **I/O-bound** waits (DB queries, file I/O, queues, external HTTP calls) |
| **Flame Graph** ([37:56](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2276s)) | Visualizes profiler call stacks over time (**width** = total time, **vertical stack** = caller → callee) | Rapid visual scan of wide hot functions without parsing thousands of raw lines | Same CPU-sampling limitation for waiting I/O |
| **Distributed Tracing** ([40:45](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2445s)) | Follows a single request end-to-end across components, recording enter/exit timestamps per span | **I/O-bound SaaS backends** (most real-world backend bottlenecks): e.g., `GET /products/5` → `2 ms` business code vs `800 ms` DB query | Requires observability instrumentation setup |

- **Practical split** ([39:25](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2365s)): Most typical SaaS/backend performance issues are **I/O-bound** (DB, external APIs, queues, file I/O) — start with **distributed tracing** to isolate the slow span, then use a **CPU profiler + flame graph** when a service span burns CPU.

---

## 7. Database Bottlenecks I: The N+1 Query Problem

- **Why DBs are frequent bottlenecks** ([42:11](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2531s)): They handle durable disk storage, crash safety, consistency guarantees (concurrent reads/writes, locking), and queries across millions/billions of rows. Check the low-hanging fruit before blaming the DB engine.
- **What N+1 is** ([43:29](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2609s)): `1` query fetches `N` parent items, followed by `N` separate queries inside a loop to fetch related details for each item.
  - `20` posts → `1 + 20 = 21` calls
  - `100` posts → `101` calls
  - `1,000` posts → `1,001` calls (**linear `O(N)` growth** in network/query round-trips)
- **Compounded per-query overhead** ([45:57](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2757s)): Network round-trip (app server ↔ DB server) + TCP setup (if unpooled) + query parsing + query planning + execution + result return. Even at `5 ms` per query: **`1,000 × 5 ms = 5,000 ms` (`5 s`)** load time.
- **Where it actually hides** ([49:02](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2942s)): Usually on the **backend server** (your server is the "frontend" to the DB), disguised inside normal-looking ORM loops:

```ts
// BAD: N+1 (1 query for posts + N queries for authors)
const posts = await db.select().from(postsTable);
for (const post of posts) {
  const author = await db.select().from(usersTable).where(eq(usersTable.id, post.authorId));
}
```

- **Fix: Bulk fetch / Joins (`O(1)` queries regardless of `N`)** ([47:25](https://www.youtube.com/watch?v=z7kt_p44rjs&t=2845s)): Collect all `author_id` values and fetch in one batched query (**2 queries total** for `20`, `100`, or `1,000` posts), or fetch together in **1 query via `JOIN`**.

### ORM / SQL Fixes ([50:14](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3014s))

| Stack | Primitive | Notes |
| --- | --- | --- |
| **Raw SQL** | `JOIN` / `LEFT JOIN` / `INNER JOIN` (or `WHERE id IN (...)`) | Single round-trip or 2 batched round-trips |
| **Django ORM** | `select_related` / `prefetch_related` | `select_related` for FK relationships; `prefetch_related` for many-to-many |
| **Ruby on Rails** | `includes` | Eager-loads associations |
| **TypeORM** | `leftJoinAndSelect` | Combines relation loading into SQL join |
| **Prisma / Drizzle / other ORMs** | Built-in relation/bulk fetch APIs | Enable **SQL query logging** in dev ([52:41](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3161s)) to inspect generated queries |

---

## 8. Database Bottlenecks II: Indexes Deep Dive

- **Sequential scan (Full Table Scan)** ([55:46](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3346s)): Without an index, the DB inspects every row one by one to find matches. Repeated queries redo the entire scan from scratch (library with 1M unsorted books and no catalog). Typical cost on a large table: `1–4 s`.
- **Index (B-Tree)** ([57:17](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3437s)): Separate sorted data structure (most commonly **B-tree**; hash indexes also exist) mapping column values → row pointers.
  - **Example gain** ([58:27](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3507s)): Finding all rows for one `author_id` in `1M` rows drops from **`~4 s` → `40–100 ms`**.
- **Costs — Indexes are NOT free** ([58:48](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3528s)):
  1. **Disk/storage space:** Sorted copy + pointers grow with table row count.
  2. **Write amplification (bigger risk):** Every `INSERT`, `UPDATE`, and `DELETE` on the table must update **every** index synchronously to stay consistent. Over-indexing every column slows write latency dramatically.

### Index Strategy & Types

| Index Type | How It Works | Key Rule / Trade-off |
| --- | --- | --- |
| **Primary Key (default)** ([1:01:06](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3666s)) | Auto-indexed by DB (e.g., PostgreSQL `id`) | Do **not** manually re-index `id` |
| **Single-Column (Foreign Key)** ([1:01:23](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3683s)) | Manual index on obvious lookup/join keys (e.g., `books.author_id`) | Add up front for guaranteed queries; wait for telemetry before indexing speculative columns (e.g., `isbn`) |
| **Composite Index** ([1:03:07](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3787s)) | Multi-column sorted key, e.g., `(user_id, created_at)` | **Column order matters (leftmost prefix):** accelerates `(user_id, created_at)` AND `(user_id)` alone, but **NOT** `(created_at)` alone |
| **Covering Index** ([1:04:33](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3873s)) | Stores extra queried columns inside the index itself (e.g., `name` + `id` on a 100-column `departments` table) | Enables index-only reads without fetching the main table row; increases index size — verify ROI |

### Workflow to Decide What to Index ([1:05:47](https://www.youtube.com/watch?v=z7kt_p44rjs&t=3947s))

1. Use **distributed tracing** to find the exact slow SQL query.
2. Prepend **`EXPLAIN ANALYZE`** to inspect the real query execution plan (table scan order, joins, indexes used):
   ```sql
   EXPLAIN ANALYZE
   SELECT ... FROM ... JOIN ... WHERE ... GROUP BY ... HAVING ...;
   ```
3. Look for **`Seq Scan` / Full Table Scan** on tables with thousands or millions of rows.
4. Add the targeted index (also remember indexes accelerate `JOIN` columns).
5. Re-run `EXPLAIN ANALYZE` to **verify** the plan switched from **Sequential Scan → Index Scan**.

---

## 9. Database Bottlenecks III: Connection Pooling

- **Why a new DB connection is expensive** ([1:08:45](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4125s)): Every open connection executes:
  1. **TCP three-way handshake** (`SYN` → `SYN-ACK` → `ACK`)
  2. **Authentication**
  3. **TLS / encryption negotiation** (public/private keys)
  4. **Session state setup**
  5. **Memory allocation** inside DB (several MBs per connection)
- **Two failure modes without pooling** ([1:09:51](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4191s)):
  1. Paying connection setup latency repeatedly on every HTTP request / query.
  2. **Exhausting DB max connections** — typical Postgres limits are **~400–600 connections** (memory/CPU dependent). A traffic spike (`500`–`10,000+` concurrent requests) exhausts connections and crashes the DB.
- **How connection pooling works** ([1:11:34](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4294s)): Pool maintains ready-made open/idle connections; app *borrows* a connection, runs the query, and *returns* it to the pool instead of closing it (reused by subsequent queries).

### Internal vs External Connection Pooling ([1:13:36](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4416s))

| Dimension | Internal Pooling (App/Driver-Level) | External Pooling (e.g., **PgBouncer**) |
| --- | --- | --- |
| **Where it lives** | Inside each backend server's DB driver | Dedicated lightweight proxy in front of DB (open source for Postgres) |
| **Horizontal scaling math** ([1:14:37](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4477s)) | `3` autoscaled instances × `150` conns = **`450` attempted conns** vs `300` DB limit → **DB crash** | All instances connect to one PgBouncer capped at `250–300` DB conns → **never exceeds DB limit** |
| **Production preference** | Simple single-node / small deployments | **Preferred in production** when autoscaling (e.g., Kubernetes) or handling traffic spikes |

---

## 10. Caching: Invalidation, Placement, Patterns & Hit Ratio

Cache sits after query/index/pool optimization when the DB is still the bottleneck ([1:17:42](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4662s)). Store the result of expensive operations (e.g., `800 ms` complex DB query → `~50 ms` Redis cache read).

### 10.1 Cache Invalidation Strategies ([1:19:23](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4763s))

Hard because data may be cached across servers, reverse proxies, CDNs, and browsers.

| Strategy | Mechanism | Pro | Con |
| --- | --- | --- | --- |
| **Time-based (TTL)** ([1:20:47](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4847s)) | Expire entry automatically after fixed duration (e.g., `5–10 min`) | Simple, bounded staleness without touching every write path | Hard to pick optimal TTL (depends on per-endpoint access patterns); stale window exists |
| **Event-based** ([1:21:52](https://www.youtube.com/watch?v=z7kt_p44rjs&t=4912s)) | Explicitly delete/invalidate cache key inside every write handler updating that entity | Zero guesswork; fresh data immediately after update | Miss even **one** write path in code → silently serves stale data forever (without TTL) |

### 10.2 Cache Placement ([1:23:38](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5018s))

| Placement | Implementation | Typical Latency | Trade-off |
| --- | --- | --- | --- |
| **Local (In-Process)** | Map/dict inside each app server's RAM | **`2–3 ms`** (serialization/payload dependent) | Zero network hop, but `10` server replicas = `10` copies → **cache inconsistency** |
| **Distributed (External)** | **Redis**, **Memcached**, **Valkey** | **`~50 ms`** (video's internal-network example) | Single shared source of truth across all replicas, but adds network round-trip |
| **Tiered (Hybrid)** ([1:25:37](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5137s)) | Small local cache (hottest keys via LRU/LFU) → upstream distributed cache → DB | `2–3 ms` hot / `~50 ms` warm | Best balance of speed and consistency across multi-node fleets |

### 10.3 Caching Patterns ([1:26:41](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5201s))

| Pattern | Read Flow | Write Flow | Pro | Con |
| --- | --- | --- | --- | --- |
| **Cache-Aside (Lazy Loading)** ([1:27:24](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5244s)) | Check cache → hit returns immediately; miss reads DB, populates cache, returns | Update DB → explicitly delete/invalidate cache entry | Most common & intuitive; only caches requested data | First read after write/expiry is a cache miss |
| **Write-Through** ([1:28:56](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5336s)) | Reads hit warm cache | Synchronously update **both** DB and cache before returning response | No cache misses on updated records | Higher write latency (must complete both writes) |
| **Write-Behind** ([1:29:46](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5386s)) | Reads hit cache | Update cache immediately → return response → update DB **asynchronously** | Fastest write latency | If async DB write fails → **cache & DB diverge (inconsistency / data loss risk)** |

### 10.4 Cache Hit Ratio ([1:30:53](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5453s))

- **Definition:** Percentage of requests satisfied by the cache without falling back to the DB.
  - **`90%` hit rate:** strong (`10%` reach DB).
  - **`20%` hit rate:** broken caching strategy/pattern that needs investigation.
- **Three primary drivers** ([1:31:58](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5518s)):
  1. **TTL:** Longer TTL boosts hit rate, **but** excessive TTL (e.g., `7 days`) defeats auto-expiry and creates staleness issues.
  2. **Cache size:** More memory holds more keys → more hits.
  3. **Data access patterns:** Caching only pays off when aligned with real endpoint frequency and time-of-day user behavior.

---

## 11. Vertical Scaling vs Horizontal Scaling

When optimizing software and caching still isn't enough for growing capacity ([1:34:43](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5683s)):

- **Vertical Scaling (Scale Up)** ([1:34:51](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5691s)): Upgrade one machine's hardware:
  - **CPU:** more cores (`2 → 4 → 8 → 32`)
  - **RAM:** faster/more primary memory (`2 → 4 → 8 → 16 → 32 → 96 GB`)
  - **Storage:** larger & faster disks (`30 GB → 300 GB → 1 TB`; upgrade to **SSD / NVMe SSD**)
  - **NIC:** higher-bandwidth network cards (e.g., `10 Gbps`)
  - Roughly linear local gains (`2×` CPU ≈ `2×` requests; `2×` RAM ≈ `2×` local cache).
- **Horizontal Scaling (Scale Out)** ([1:41:15](https://www.youtube.com/watch?v=z7kt_p44rjs&t=6075s)): Add more medium-sized server replicas working behind a **load balancer** (theoretically `1` server at `1,000 RPS` → `5` servers = `5,000 RPS`).

| Criterion | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| --- | --- | --- |
| **Architecture / Code Change** | **None** — no statelessness rewrite, no distributed state | High — requires statelessness or state sync across nodes |
| **Unit Cost & Ops Overhead** | Often **cheaper** (`2×` box < two `1×` boxes); fewer backups, patches, security surfaces | Higher infra & ops complexity (fleet management + Load Balancer) |
| **Capacity Ceiling** | **Hard hardware limit** (biggest cloud VM, e.g., AWS/GCP/DigitalOcean max cores) ([1:38:08](https://www.youtube.com/watch?v=z7kt_p44rjs&t=5888s)) | Practically unbounded — keep adding instances |
| **Fault Tolerance** | **Single point of failure (SPOF)** — outage takes app down (mitigated only with standby/failover) | **High redundancy** — dead node's traffic routes to healthy peers |
| **Geographic Latency** | **No geo-distribution** — e.g., US box adds latency for `40%` users in India | **Global placement** — LB routes users to nearest regional server |

### New Distributed Problems Introduced by Horizontal Scaling ([1:43:58](https://www.youtube.com/watch?v=z7kt_p44rjs&t=6238s))

- **Traffic distribution:** Adding a **load balancer** (new component) + selecting a **load-balancing algorithm**.
- **State synchronization:** Keeping updates on Server 1 visible to Server 2.
- **Network partitions:** What happens when inter-server networking fails and nodes make redundant or **conflicting decisions**.
- **Health checking & recovery:** Detecting dead instances, draining traffic to healthy nodes, and safely re-adding instances when they recover.
- **Trade-off principle** ([1:46:46](https://www.youtube.com/watch?v=z7kt_p44rjs&t=6406s)): Distributed systems don't eliminate problems — they **trade one set of problems** (hardware limits, SPOF, geo latency) **for another** (coordination, LB, partial failures). Pick whichever problem set fits your scale.
