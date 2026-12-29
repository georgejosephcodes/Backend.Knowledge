---
title: "21.2. Backend Scaling and Performance Engineering: Part-2"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=sOhAopEwjH4"
video_id: sOhAopEwjH4
published: 2025-12-28
duration: "2:18:10"
tags: [backend, scaling, performance, horizontal-scaling, load-balancing, database-sharding, read-replicas, cdn, edge-computing, async-queues, microservices, serverless]
---

# Backend Scaling & Performance Engineering — Part 2

> **Core idea:** Horizontal scaling only works when compute is **stateless** and state is externalized; beyond that, scaling is a sequence of targeted trade-offs across load balancing, database distribution, geo-caching (CDN/edge), async queues, org boundaries (microservices), and burst compute (serverless) — always gated by measurement, not guesswork ([00:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=43s), [2:09:49](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7789s)).

## Mental Model

```mermaid
graph TD
    A["Backend Scaling Toolkit"] --> B["Compute & Traffic"]
    A --> C["Data Layer (Stateful)"]
    A --> D["Geo & Latency"]
    A --> E["Architecture & Ops"]
    B --> B1["Stateless Servers (Externalized State)"]
    B --> B2["Load Balancers & Health Checks"]
    B --> B3["Serverless / FaaS (Burst & Events)"]
    C --> C1["Read Replicas (Scale Reads)"]
    C --> C2["Sharding / Partitioning (Scale Writes & Size)"]
    C --> C3["Distributed DBs (PlanetScale, Neon, CockroachDB)"]
    D --> D1["CDN / PoPs (Cache Static & API)"]
    D --> D2["Edge Computing (Auth, Localization)"]
    D --> D3["Async Queues (Lower Perceived Latency)"]
    E --> E1["Monolith vs Microservices (Org Scaling)"]
    E --> E2["Observability Day 1 (Logs, Metrics, Traces)"]
```

```mermaid
graph LR
    Client["Client Browser"] -->|"2-3 ms RTT"| Edge["CDN / Edge PoP (DDoS + Auth + Cache)"]
    Edge -->|"Cache Miss / Authorized"| LB["Load Balancer (Health Checks + Algo)"]
    LB -->|"Stateless Request"| App["App Instances A / B / C"]
    App -->|"Sessions / Rate Limits"| Redis["Shared Redis / Queue"]
    App -->|"File Blobs"| Obj["Object Storage (S3 / R2 / MinIO)"]
    App -->|"Writes (INSERT/UPDATE/DELETE)"| DBW["Primary DB"]
    App -->|"Reads (SELECT)"| DBR["Read Replicas / Shards"]
    DBW -.->|"Async Replication (~200 ms lag)"| DBR
    Redis -->|"Consume Jobs"| Worker["Background Workers"]
    Worker -->|"Email / Video / Deletes"| Ext["External APIs & DB"]
```

---

## 1. Statelessness: Prerequisite for Horizontal Scaling

**Rule:** Horizontal scaling adds multiple identical machines running the same code ([01:03](https://www.youtube.com/watch?v=sOhAopEwjH4&t=63s)). Unlike vertical scaling (dashboard bump to CPU/RAM), it requires redesigning code, infrastructure, and the entire stack from the ground up ([02:51](https://www.youtube.com/watch?v=sOhAopEwjH4&t=171s)).

- **Stateless definition:** No instance holds data exclusive to itself; deleting instance `B` leaves `A + C + D` behaving identically ([01:55](https://www.youtube.com/watch?v=sOhAopEwjH4&t=115s), [03:48](https://www.youtube.com/watch?v=sOhAopEwjH4&t=228s)).
- **Stateful failure mode:** Instance `A` stores client data locally → next request lands on `B` → `B` lacks context → broken UX or errors ([02:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=128s), [02:46](https://www.youtube.com/watch?v=sOhAopEwjH4&t=166s)).

| State Type | Anti-Pattern (Breaks Horizontal Scaling) | Failure Symptom | Stateless Fix (Centralized Store) |
| :--- | :--- | :--- | :--- |
| **Auth sessions** ([04:28](https://www.youtube.com/watch?v=sOhAopEwjH4&t=268s)) | In-memory array/map on instance `A` | Next request hits `B` → unexpected `401 Unauthorized` ([06:14](https://www.youtube.com/watch?v=sOhAopEwjH4&t=374s)) | Shared **Redis** accessible to all instances ([06:39](https://www.youtube.com/watch?v=sOhAopEwjH4&t=399s)) |
| **File uploads** ([07:18](https://www.youtube.com/watch?v=sOhAopEwjH4&t=438s)) | Local disk / SSD on instance `A` | Next request hits `C` → file not found error ([07:42](https://www.youtube.com/watch?v=sOhAopEwjH4&t=462s)) | Object storage (**S3**, **Cloudflare R2**, on-prem **MinIO**) ([07:59](https://www.youtube.com/watch?v=sOhAopEwjH4&t=479s)) |
| **Database** ([08:47](https://www.youtube.com/watch?v=sOhAopEwjH4&t=527s)) | Embedded local **SQLite** file per server | Divergent data across instances | Centralized DB (**Postgres**, **RDS**, centralized SQLite) ([08:54](https://www.youtube.com/watch?v=sOhAopEwjH4&t=534s)) |

---

## 2. Load Balancers, Algorithms & Health Checks

A **Load Balancer (LB)** is the mandatory entry middleman for horizontal scaling ([09:23](https://www.youtube.com/watch?v=sOhAopEwjH4&t=563s), [10:31](https://www.youtube.com/watch?v=sOhAopEwjH4&t=631s)): all client requests terminate at the LB, which selects a target instance, forwards the request, and returns the response on the same HTTP connection ([11:28](https://www.youtube.com/watch?v=sOhAopEwjH4&t=688s)).

### Load Balancing Algorithms

| Algorithm | Routing Logic | Best When | Pitfall / Blind Spot |
| :--- | :--- | :--- | :--- |
| **Round Robin** ([12:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=728s)) | Strict rotation: `A → B → C → A` | Identical server specs (e.g., 4 GB / 2 cores) & uniform request cost ([12:51](https://www.youtube.com/watch?v=sOhAopEwjH4&t=771s)) | Blind to cost; burst of heavy requests can overload & crash one node ([15:29](https://www.youtube.com/watch?v=sOhAopEwjH4&t=929s)) |
| **Weighted Round Robin** ([16:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=964s)) | Proportional rotation by capacity (e.g., `A`: 8 GB/4c gets 2× vs `B, C`: 4 GB/2c) | Heterogeneous instance sizes ([16:06](https://www.youtube.com/watch?v=sOhAopEwjH4&t=966s)) | Still blind to per-request cost ([16:55](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1015s)) |
| **Least Connections** ([17:11](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1031s)) | Routes to node with fewest **active HTTP/TCP connections** ([18:12](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1092s)) | Mixed cheap vs expensive requests (long ops hold connections open) ([19:12](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1152s)) | Random tie-breaking when all start at 0; connection closing/multiplexing differs across HTTP/1.1 vs HTTP/2 & HTTP/3 ([18:39](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1119s)) |
| **Weighted Least Connections** ([21:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1262s)) | Least connections scaled by server capacity weights | Mixed request cost + heterogeneous hardware | Slightly more config/state than plain round robin |
| **Least Response Time** ([21:35](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1295s)) | Favors instances returning responses fastest | Avoiding degraded/struggling nodes dynamically | Depends on accurate response latency tracking |
| **Resource-Based** ([21:57](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1317s)) | Routes to nodes with lowest live CPU / RAM usage | Compute- or memory-heavy workloads | Requires agent/telemetry reporting from servers |

- **Why request skew breaks Round Robin:** A light `SELECT` (~200–300 ms) vs a heavy request making an external HTTP call (e.g., Elasticsearch/email) + indexed table write (~2 s) creates asymmetric load ([13:32](https://www.youtube.com/watch?v=sOhAopEwjH4&t=812s), [14:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=842s), [15:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=904s)). Writes are extra costly because **every index on the table must be updated** on `INSERT`/`UPDATE` ([14:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=883s)).
- **Least Connections walkthrough:** `Req 1` (heavy, 2 s) → `A`; `Req 2` (light, 200 ms) → `B`; `Req 3` (light, 200 ms) → `C`. When `Req 4` arrives, `A` still holds 1 active connection while `B`/`C` dropped back to 0 → `Req 4` routes to `B`/`C` ([19:31](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1171s), [20:15](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1215s)).

### Health Checks ([24:17](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1457s))

Without health checks, a crashed node `A` keeps receiving its share of traffic, causing intermittent `502`/`503` errors for users ([23:32](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1412s)).

- **Mechanism:** LB sends a lightweight probe (e.g., `GET /health` every `1 s`) alongside real traffic ([24:42](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1482s)). Endpoint does no heavy work so probe load is negligible ([25:21](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1521s)).
- **Healthy:** Expects `2xx` (practice: `200 OK`) ([25:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1502s)).
- **Unhealthy:** Any non-`2xx` (e.g., `502`) immediately **blacklists** the instance from user traffic ([25:45](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1545s), [25:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1556s)).
- **Recovery:** LB keeps probing blacklisted nodes; once `200 OK` returns, the node rejoins rotation ([26:27](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1587s), [26:44](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1604s)).

---

## 3. Database Scaling: Read Replicas, Sharding & Distributed DBs

Compute scales linearly once stateless; **databases are stateful** (disk-backed data that must remain consistent across instances), making them the hardest tier to scale ([28:58](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1738s), [29:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1759s)).

### 3.1 Read Replicas (Primary–Replica Topology) ([30:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1802s))

| Role | Aliases | Allowed Operations | Placement Example |
| :--- | :--- | :--- | :--- |
| **Primary** ([31:27](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1887s)) | Master, Parent | Writes (`INSERT`, `UPDATE`, `DELETE`) + critical reads | US region ([32:28](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1948s)) |
| **Read Replicas** ([31:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1903s)) | Secondary, Child, Slave | **Read-only** (`SELECT`); writes forbidden ([31:58](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1918s)) | India, China, Japan ([32:34](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1954s)) |

- **Why it works:** Typical SaaS workloads are **70%–90% reads** (conservative 70/30 split → primary drops from 100% load to **30%** writes) ([33:31](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2011s), [34:06](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2046s)). Co-locating replicas with regional app servers also cuts read latency ([32:45](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1965s), [33:05](https://www.youtube.com/watch?v=sOhAopEwjH4&t=1985s)).
- **Core trade-off — Replication Lag & Stale Reads:** Undersea fiber distance between US primary and India replica incurs ~`200–300 ms` replication lag (cannot beat physics) ([36:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2216s), [37:33](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2253s)).
  - **Read-after-write bug:** User updates profile name `A → AB` (writes to US primary) → SPA/SSR immediately fires `GET` → hits India replica before `200 ms` elapses → returns stale `A` ([35:42](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2142s), [38:13](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2293s), [38:53](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2333s)). Serious risk for payments/invoices ([39:05](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2345s)).

| Mitigation for Replication Lag | How It Works | Trade-Off |
| :--- | :--- | :--- |
| **Route post-write reads to primary** ([39:46](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2386s)) | After writing entity `users`, send follow-up read for that interaction to primary | Slightly higher load/latency on primary |
| **Lag-aware read blocking** ([40:12](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2412s)) | Track replication lag; hold/block reads until replica catches up | Adds wait latency (~200–250 ms) |
| **Planned frontend delay** ([40:49](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2449s)) | Defer refetch timer (e.g., wait `300 ms` before issuing `GET`) | Fragile if lag spikes past delay |

- Native replication exists in Postgres, MySQL, SQLite; managed providers (**AWS RDS**, **Google Cloud SQL**) expose replicas as toggles/config flags ([36:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2168s), [41:48](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2508s)).

### 3.2 Sharding / Partitioning ([42:38](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2558s))

Splits a single huge table (e.g., `orders` with billions of rows) **physically across separate DB instances** ([45:12](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2712s), [47:32](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2852s)).

- **Problems solved:** (1) Query latency degrades on billions of rows even when indexed (`SELECT * FROM orders WHERE user_id = 5`); (2) A single DB hits resource/RPS limits ([43:14](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2594s), [43:42](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2622s), [44:00](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2640s), [44:10](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2650s)).
- **Shard key:** The criterion deciding which instance stores a row (hardest design decision) ([45:27](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2727s)).
  - Example: `order_date` → Shard 1 (`Jan–Jun`, 5B rows), Shard 2 (`Jun–Dec`, 5B rows), or one shard per month ([45:55](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2755s), [46:57](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2817s)).
- **Routing layer:** Backend/DB router inspects the shard key before executing the query and routes only to the owning shard ([47:09](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2829s)).

| Dimension | Read Replicas | Sharding / Partitioning |
| :--- | :--- | :--- |
| **Data per node** | Full copy of primary | Disjoint subset (e.g., Jan–Jun vs Jul–Dec) |
| **Primary bottleneck solved** | Read throughput & geo-latency | Write/storage scale & per-table row count |
| **Key challenge** | Replication lag / consistency | Choosing shard key & cross-shard routing |

### 3.3 Modern Distributed Databases & Pragmatic Rule ([48:16](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2896s))

| Provider | Engine / Notes |
| :--- | :--- |
| **PlanetScale** ([48:21](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2901s)) | Built on **Vitess** (**MySQL**) |
| **Neon** ([48:29](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2909s)) | Serverless **PostgreSQL**, written in Rust |
| **CockroachDB** ([48:40](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2920s)) | Distributed SQL (auto-sharding, replication, distributed txns) |
| **YugabyteDB** ([48:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2923s)) | Distributed SQL |

- **Operational rule:** **Never roll your own DB infrastructure** without deep DBA expertise — replication, sharding, distributed transactions, and multi-location backups are brutal ([49:18](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2958s), [49:32](https://www.youtube.com/watch?v=sOhAopEwjH4&t=2972s)). Learn the concepts so you can **configure** managed consoles (backup frequency, replica regions, sharding plans) ([50:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3030s)).

---

## 4. Content Delivery Networks (CDNs)

Data-center caches (Redis) don't solve geography. **CDNs** cache content globally at **Points of Presence (PoPs) / edge locations** close to users ([51:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3086s), [56:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3416s)).

### Physics Floor & Request Latency Breakdown

- **Fiber optic speed limit:** `~200,000 km/s` through undersea cables (slower than light in vacuum) ([52:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3150s), [53:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3188s)).
- **Formula:** `RTT_min = Round-Trip Distance / 200,000 km/s`
  - **Tokyo ↔ US East (`us-east-1`, North Virginia):** `~20,000 km / 200,000 km/s = ~100 ms` physics floor ([53:11](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3191s), [53:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3223s)).
  - **Tokyo ↔ Tokyo PoP:** `~100–200 km` → **`~2–3 ms`** RTT ([57:11](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3431s), [57:18](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3438s)).
- **Why 100 ms snowballs** ([54:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3270s), [56:16](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3376s)):

```text
Tokyo -> us-east-1 RTT:     ~100 ms  (physics floor)
+ Routing (regex):          negligible
+ JSON deserialization:     depends on payload size (JS obj / Go struct)
+ Same-region DB query:     ~50–100 ms (mid-to-complex query)
+ External API call:        ~200 ms
= Total response time:      ~500–800 ms
```

### CDN Benefits, Content Types & Purging

| Benefit / Feature | How It Helps |
| :--- | :--- |
| **Lower latency** ([57:53](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3473s)) | Serves from nearby PoPs (Tokyo, Mumbai, Singapore): `100 ms → 2–3 ms` |
| **Lower origin load** ([57:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3476s)) | Offloads ~`50%` of traffic from primary server, delaying horizontal scaling ([58:48](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3528s)) |
| **DDoS protection** ([1:01:58](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3718s)) | Botnets (e.g., 20,000 malware bots) crash origins or trigger autoscaling bills (`~$50,000/day`) ([1:02:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3739s), [1:03:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3784s)). Cloudflare absorbs TBs–PBs across its network & challenges suspicious users with **CAPTCHAs** ([1:04:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3844s), [1:04:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3870s)) |
| **Static assets** ([59:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3559s)) | JS/CSS/HTML SPA bundles (React), static blogs, images, videos, fonts |
| **Cacheable APIs** ([1:00:31](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3631s)) | Rarely changing reads (e.g., e-commerce product catalogs) |
| **Tag-based purging** ([1:00:49](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3649s)) | Attach cache tags (e.g., `user_id`); on update, purge all matching entries in Cloudflare so fresh data is fetched & re-cached ([1:01:10](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3670s)) |

---

## 5. Edge Computing

- **Terminology split:** **Edge nodes** = ISP-colocated CDN servers at the first network hop (serving static files with zero logic) ([1:05:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3902s), [1:06:16](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3976s)). **Edge computing** = executing lightweight compute/logic directly on those edge nodes ([1:05:41](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3941s), [1:06:37](https://www.youtube.com/watch?v=sOhAopEwjH4&t=3997s)).
- **Why edge beats origin for small checks:** Far more PoPs exist than full cloud data centers (built in collaboration with ISPs like Airtel/ACT) ([1:06:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4016s), [1:11:07](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4267s)). Processing takes the same time, but RTT drops dramatically.

| Ideal Edge Use Cases | Why Not Run Everything at the Edge? (Constraints) |
| :--- | :--- |
| **Auth gatekeeping** ([1:08:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4088s)): reject bad session cookie with `401` in **2–3 ms** instead of 100 ms origin hop; protects origin from unauthorized spam ([1:09:22](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4162s)) | **Hardware limits** ([1:12:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4324s)): ISP primary role is routing → edge nodes carry ~`1 GB RAM / 1 CPU core` vs `8–16 GB` origin servers |
| **Geo / language localization** ([1:09:53](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4193s)): detect Tokyo/Japanese header and return localized content immediately | **Runtime limits** ([1:12:25](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4345s)): Cloudflare Workers run on **V8 Isolates** — **no filesystem access**, **no raw TCP sockets** ([1:12:49](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4369s)) |
| **Validation & smart routing** ([1:13:29](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4409s)): reject malformed requests or choose target origin server | **Role:** Complements primary data center servers; cannot replace them ([1:13:03](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4383s)) |

---

## 6. Asynchronous Processing & Background Jobs

**Rule:** Unlike horizontal scaling (applied after crossing a traffic threshold), adopt async processing **from day one** to cut **perceived latency** ([1:14:03](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4443s), [1:14:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4459s)).

- **Sync-required behavior:** Operations whose result the user *must* see immediately after response (e.g., profile name update `A → B` must commit to DB before returning `200`) ([1:15:13](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4513s)).
- **Async-eligible behavior:** Operations where immediate completion isn't expected (emails, notifications, media transcoding, bulk deletion) ([1:23:20](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5000s), [1:30:18](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5418s)).

### Queue Architecture & Tooling

```text
API Server (Producer) ──push job──► Queue (Redis / RabbitMQ / Kafka) ──pull──► Worker (Consumer)
   │                                                                               │
   └── return 200 OK immediately                                   execute slow I/O / DB / external API
```

- **Worker deployment:** Can run inside the same codebase as a separate worker process, or in a **separate codebase** for independent horizontal scaling ([1:22:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4928s)).
- **Pragmatic stack:** Managed Redis (e.g., **Upstash**) + **BullMQ** (Node.js library on Redis pub/sub) for production error handling, retries, and rate limiting ([1:29:41](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5381s), [1:29:45](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5385s)).

### Worked Latency Wins

| Scenario | Synchronous Flow (Before) | Asynchronous Flow (After) | Latency Drop |
| :--- | :--- | :--- | :--- |
| **Team invite** ([1:16:31](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4591s)) | DB validation + insert `invites` (`pending`) (~100 ms) + external email API (Mailchimp/SendGrid/Resend, ~200–300 ms) ([1:19:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4759s)) | DB write + enqueue `send_email` job → return `200 OK` | **`400 ms → 100 ms`** ([1:20:29](https://www.youtube.com/watch?v=sOhAopEwjH4&t=4829s)) |
| **Video upload** (YouTube) ([1:23:39](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5019s)) | User keeps tab open for raw byte upload | Post-upload enqueue: thumbnails, HD encoding, subtitles (parallel or sequential) ([1:24:17](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5057s)) | User closes tab; **`10–20 min`** background OK ([1:24:44](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5084s)) |
| **Account deletion** ([1:25:20](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5120s)) | Transactional `DELETE` across ~8 FK-linked tables with millions of rows (`categories`, `schedules`, `todos`, `profile`, `users` last) (~4 s DB + overhead) ([1:27:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5263s)) | Validate auth/user (~50–80 ms) + enqueue `delete_user(id)` → log user out ([1:28:32](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5312s), [1:28:59](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5339s)) | **`~8 s → ~100 ms`** spinner ([1:27:54](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5274s), [1:28:48](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5328s)) |

---

## 7. Microservices vs Monolith

- **Monolith:** All modules (auth, orders, notifications, payments, webhooks) live in one repo and deploy as a **single deployable unit / process** — easy to develop, test, refactor, deploy, and still horizontally scalable as a whole ([1:31:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5516s), [1:32:57](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5577s), [1:33:34](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5614s)).
- **Core reality:** Microservices primarily scale **teams (humans)**, not machines ([1:33:47](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5627s), [1:34:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5644s)). Default prerequisite: large org (**~100–200+ to 500–1,000 developers**) ([1:34:23](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5663s), [1:36:16](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5776s)).

| Dimension | Advantages of Microservices | Costs / Trade-Offs (Why Monolith Wins by Default) |
| :--- | :--- | :--- |
| **Deployments** | Avoid main-branch coupling when one module isn't ready ([1:34:35](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5675s)) *(small teams can solve with feature flags / git hygiene)* ([1:35:20](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5720s)) | **Network overhead & failure modes** ([1:40:37](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6037s)): in-process function call → HTTP/gRPC call; adds latency, retries, timeouts, partial failures ([1:41:01](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6061s), [1:41:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6086s)) |
| **Scaling** | Scale heavy services (payments/orders) independently of light ones (notifications) ([1:36:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5790s)) | **Distributed debugging** ([1:41:40](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6100s)): one request spans LB → router → order → payment → notification → requires **distributed tracing** ([1:42:19](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6139s)) |
| **Tech Stack** | Polyglot per service — e.g., Node.js/Python for markdown libs vs **Go/Rust** for CPU-bound image resizing (**`500 ms → 50 ms`**) ([1:37:48](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5868s), [1:39:23](https://www.youtube.com/watch?v=sOhAopEwjH4&t=5963s)) | **Data consistency** ([1:42:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6150s)): database-per-service reintroduces replication lag & cross-DB consistency issues ([1:43:06](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6186s)) |

- **When to adopt:** Only when you clearly have (1) large team with crisp boundaries, (2) divergent scaling profiles, and/or (3) hard polyglot runtime needs ([1:43:20](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6200s)). Otherwise, distributed complexity outweighs the wins ([1:43:59](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6239s)).

---

## 8. Serverless Computing

### Why Traditional VMs & Autoscaling Fall Short

Traditional VMs (e.g., EC2 running Ubuntu, Nginx, Docker) have fixed specs (e.g., 4 GB RAM, 2 cores, 30 GB SSD, 1 TB/mo) requiring upfront **capacity planning** ([1:45:23](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6323s), [1:46:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6416s), [1:47:20](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6440s)):

- **Underprovision:** Spike → `3–4 s` latency, crashes, user churn ([1:47:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6476s), [1:48:22](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6502s)).
- **Overprovision:** Paying for idle capacity (e.g., `32 GB` @ `20%` util = `$5,000/wk` vs `8 GB` = `$500/wk`) ([1:49:09](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6549s), [1:49:51](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6591s)).

**Traditional autoscaling drawbacks** ([1:50:24](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6624s)):

1. **Slow boot time:** Provision VM → boot OS → pull/build code → register with LB = **seconds to minutes** (misses `3–4 s` bursts) ([1:51:08](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6668s), [1:52:01](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6721s)).
2. **Min/Max bounds:** Max too low (e.g., 10) = underprovisioned; max too high (e.g., 1,000) = runaway bill (`$100,000/day` on attack or Black Friday) ([1:52:22](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6742s), [1:53:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6806s)).
3. **Reactive, not proactive:** Only triggers after crossing threshold (e.g., `70%` RAM) → already overloaded during scale-up ([1:53:33](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6813s), [1:53:56](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6836s)).
4. **Always-on floor:** Minimum instances run & bill 24/7 even at `0 RPS` ([1:54:33](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6873s), [1:55:00](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6900s)).

### How Serverless Works

Servers still exist, but the provider owns OS/VM/scaling; you supply only **functions** and **events** ([1:55:59](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6959s), [1:56:46](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7006s)). An **API Gateway** maps HTTP routes to function invocations ([1:57:14](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7034s)).

- **Lifecycle:** Deploy code with 0 provisioned VMs → first request spins up an execution environment → after response, stays warm briefly (`~3–30 s`) in a pool for reuse before teardown ([1:58:44](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7124s), [1:59:28](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7168s)).
- **Pricing:** Pay strictly per ms of CPU/memory execution time — zero idle 24/7 charge ([1:59:44](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7184s), [2:00:16](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7216s)).

### Core Serverless Trade-Offs

1. **Cold starts** ([2:00:41](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7241s)): Caused by (a) OS/VM boot + (b) language runtime init ([2:02:23](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7343s)).
   - *Keep-warm pings* (automated requests every few seconds) reduce cold starts, but overdoing them keeps VMs alive 24/7 and defeats serverless savings ([2:01:29](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7289s), [2:02:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7324s)).
   - **AWS Firecracker** (KVM microVM powering **Lambda**) shrinks VM boot overhead ([2:03:07](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7387s)).
   - **Cloudflare Workers V8 Isolates:** `~0–1 ms` isolate boot, `~5 ms` cold start total ([2:03:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7406s), [2:03:42](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7422s), [2:04:39](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7479s)).
   - *Runtime choice:* Interpreted languages (JS/Python) cold-start much faster than JVM/compiled runtimes (Java) ([2:03:54](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7434s)). Still never beats always-on servers for cold start ([2:04:47](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7487s)).
2. **Execution limits** ([2:05:07](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7507s)): e.g., AWS Lambda caps execution at **`15 min`** — a `30 min` job fails midway ([2:05:13](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7513s)).
3. **Statelessness & connection churn** ([2:05:33](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7533s)): Ephemeral instances break long-lived **TCP DB connections** and **WebSockets**, forcing connection redesigns / serverless databases ([2:05:50](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7550s), [2:07:35](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7655s)).

### Serverful vs Serverless Decision Matrix

| Choose Traditional / Serverful When | Choose Serverless When |
| :--- | :--- |
| Predictable, steady 24/7 traffic (most SaaS apps) ([1:55:13](https://www.youtube.com/watch?v=sOhAopEwjH4&t=6913s)) | Irregular, bursty jobs (video processing, image resizing) ([2:07:45](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7665s)) |
| Latency-sensitive paths (banking, payments) ([2:07:00](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7620s)) | Event-driven triggers (queue messages, file uploads, DB changes) ([2:08:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7706s)) |
| Long-running HTTP calls (`>15 min`) or persistent WebSockets ([2:07:17](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7637s)) | Zero-idle-cost requirement for sporadic endpoints |
| Heavy persistent DB connection pools ([2:07:26](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7646s)) | Paired with serverless-native DBs/APIs |

*(Verdict: Powerful tool for targeted workloads, overhyped as a universal replacement for servers ([2:08:51](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7731s)).)*

---

## 9. Five Scaling Rules & Mental Models

| # | Rule | Actionable Practice |
| :--- | :--- | :--- |
| **1** | **Start with the problem & measure first** ([2:09:49](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7789s)) | Pinpoint the exact bottleneck (e.g., missing index vs need for sharding) before applying fixes. Avoid premature optimization and fixing the wrong bottleneck ([2:11:02](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7862s), [2:11:41](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7901s)). Stack: **Prometheus + Grafana** or **New Relic** ([2:11:14](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7874s), [2:11:24](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7884s)). |
| **2** | **Prefer simple solutions** ([2:12:28](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7948s)) | Every component adds failure surface, monitoring, and ops cost ([2:14:03](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8043s)). Default order: vertical scaling > horizontal day 1; DB indexing > Redis; monolith > microservices; skip Kubernetes until genuinely needed ([2:13:04](https://www.youtube.com/watch?v=sOhAopEwjH4&t=7984s), [2:13:30](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8010s), [2:13:40](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8020s), [2:13:53](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8033s)). |
| **3** | **Scale for the problems you have** ([2:14:36](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8076s)) | Don't engineer for 1M users on day 1; keep reasonable headroom and ignore blind copying of Netflix/Facebook/Google engineering blogs ([2:15:22](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8122s)). |
| **4** | **Observability from day 1** *(only exception to #2)* ([2:15:45](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8145s)) | Ship **logs, metrics, and traces** immediately — never wait for 50k–100k users. Gives early warnings before outages hit ([2:16:01](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8161s), [2:16:41](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8201s)). |
| **5** | **Scaling is a continuous mindset** ([2:16:55](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8215s)) | Don't try to predict every failure; build graceful systems and sharpen the loop of measuring, diagnosing, and resolving fast ([2:17:51](https://www.youtube.com/watch?v=sOhAopEwjH4&t=8271s)). |

