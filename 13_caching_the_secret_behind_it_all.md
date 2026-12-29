---
title: "13. Caching, the secret behind it all"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=estH64OkwxU"
video_id: estH64OkwxU
published: 2025-03-05
duration: "1:04:22"
tags: [caching, redis, cdn, dns, memcached, performance, rate-limiting, backend]
---

# 13. Caching, the Secret Behind It All

> **Core idea:** Store a **hot subset** of primary data in a closer, faster tier (edge PoP, DNS cache, CPU cache, RAM) to cut latency and computational effort whenever workloads hit **heavy computation** or **heavy data delivery** [[00:03](https://www.youtube.com/watch?v=estH64OkwxU&t=3s), [14:24](https://www.youtube.com/watch?v=estH64OkwxU&t=864s)].

## Mental Model

```mermaid
graph TD
    C["Caching Layers (Backend Context)"] --> N["Network Level"]
    C --> H["Hardware Level"]
    C --> S["Software-Based (Key-Value In-Memory)"]
    N --> CDN["CDN (Edge PoPs + Origin)"]
    N --> DNS["DNS (OS / Browser / Resolver / Auth)"]
    H --> CPU["CPU Caches (L1 / L2 / Shared L3)"]
    H --> RAM["RAM / Main Memory (Fast, Volatile)"]
    S --> Tools["Redis / Valkey / Memcached / ElastiCache"]
    Tools --> Strat["Strategies: Cache-Aside & Write-Through"]
    Tools --> Evict["Eviction: noeviction / LRU / LFU / TTL"]
    Tools --> Use["Use Cases: DB Queries, Sessions, 3rd-Party APIs, Rate Limiting"]
```

```mermaid
sequenceDiagram
    participant Client
    participant Server as "App / Edge Server"
    participant Cache as "Cache (RAM / PoP / Resolver)"
    participant Origin as "DB / Origin / Auth Server"

    Client->>Server: Request resource
    Server->>Cache: Lookup key
    alt Cache Hit
        Cache-->>Server: Return cached value
        Server-->>Client: Low-latency response
    else Cache Miss
        Cache-->>Server: Not found
        Server->>Origin: Compute / fetch primary data
        Origin-->>Server: Fresh result
        Server->>Cache: Store subset (with TTL)
        Server-->>Client: Response
    end
```

## 1. Core Definition & When Caching Applies

- **Definition:** Caching stores a **subset** (never all) of primary data—selected by access frequency, recency, and next-use probability—in a faster, lower-effort storage tier [[00:19](https://www.youtube.com/watch?v=estH64OkwxU&t=19s)]. Critical for systems tracking latency in two-digit `µs` or `ms` [[01:42](https://www.youtube.com/watch?v=estH64OkwxU&t=102s)].
- **Cache Hit vs. Cache Miss:** Hit = requested entry exists in cache and returns immediately [[04:25](https://www.youtube.com/watch?v=estH64OkwxU&t=265s)]; Miss = falls back to primary workflow/storage, then populates cache for future callers [[05:12](https://www.youtube.com/watch?v=estH64OkwxU&t=312s)].
- **Why not cache everything:** Cache memory/edge storage is more expensive and smaller than disk; caching everything defeats the purpose [[11:58](https://www.youtube.com/watch?v=estH64OkwxU&t=718s)].
- **Two recurring triggers:** Caching enters whenever you want to avoid repeating (1) **heavy computation** or (2) **heavy data transfer** [[14:24](https://www.youtube.com/watch?v=estH64OkwxU&t=864s)].

| Real-World Example | Bottleneck Avoided | Caching Mechanism | What Gets Cached |
| --- | --- | --- | --- |
| **Google Search** [[01:51](https://www.youtube.com/watch?v=estH64OkwxU&t=111s)] | Crawling, indexing, ranking billions of pages per query | Globally distributed in-memory cache [[03:27](https://www.youtube.com/watch?v=estH64OkwxU&t=207s)] | Ranked results for hot queries (e.g., `"weather today"`) |
| **Netflix** [[05:51](https://www.youtube.com/watch?v=estH64OkwxU&t=351s)] | Streaming hundreds/thousands of TB globally from US origin; buffering & origin overload | CDN edge locations near users [[08:29](https://www.youtube.com/watch?v=estH64OkwxU&t=509s)] | Regional subset of encoded video resolutions (`1080p`, `720p`, `480p`) selected via trend/ML analysis [[06:20](https://www.youtube.com/watch?v=estH64OkwxU&t=380s), [11:29](https://www.youtube.com/watch?v=estH64OkwxU&t=689s)] |
| **X / Twitter** (also FB, LinkedIn, YouTube) [[12:19](https://www.youtube.com/watch?v=estH64OkwxU&t=739s)] | Re-analyzing millions/billions of tweets with ML/GPUs on every page load | Periodic batch recompute (e.g., every few min) → in-memory KV store (Redis) [[15:55](https://www.youtube.com/watch?v=estH64OkwxU&t=955s)] | Slow-changing regional trending topics (stable for hours/days) [[14:54](https://www.youtube.com/watch?v=estH64OkwxU&t=894s)] |

## 2. Three Levels of Caching

Back-end engineers primarily interact with three levels (software-based caches still rely on hardware RAM underneath; they are labeled "software-based" because you interact via a client library/service) [[18:16](https://www.youtube.com/watch?v=estH64OkwxU&t=1096s)]:

| Level | Primary Components | Goal |
| --- | --- | --- |
| **Network** [[19:04](https://www.youtube.com/watch?v=estH64OkwxU&t=1144s)] | CDN, DNS | Reduce geographic round-trips, origin load, and repeated name resolution |
| **Hardware** [[35:00](https://www.youtube.com/watch?v=estH64OkwxU&t=2100s)] | CPU L1/L2/L3 caches, RAM | Speed up CPU computation and eliminate mechanical disk access |
| **Software-Based** [[41:16](https://www.youtube.com/watch?v=estH64OkwxU&t=2476s)] | Redis, Valkey, Memcached, AWS ElastiCache | Expose fast in-memory key-value NoSQL operations to application code |

## 3. Network-Level Caching: CDN

A **Content Delivery Network (CDN)** caches videos, images, and static web assets (`HTML`, `CSS`, `JS` — e.g., Vercel's edge network) on servers geographically close to end users [[09:48](https://www.youtube.com/watch?v=estH64OkwxU&t=588s), [19:55](https://www.youtube.com/watch?v=estH64OkwxU&t=1195s)].

- **Edge Server / Edge Node:** Server deployed close to end users rather than inside the origin data center [[20:08](https://www.youtube.com/watch?v=estH64OkwxU&t=1208s)].
- **PoP (Point of Presence):** A regional cluster containing multiple edge servers [[21:55](https://www.youtube.com/watch?v=estH64OkwxU&t=1315s)].
- **Request flow:**
  1. User enters resource URL; browser sends DNS query to resolve domain → IP [[20:53](https://www.youtube.com/watch?v=estH64OkwxU&t=1253s)].
  2. CDN's DNS routes the request to the nearest **PoP** based on **geographic location** and **network conditions** (e.g., degraded network may route to a PoP holding lower-resolution formats to reduce buffering) [[22:45](https://www.youtube.com/watch?v=estH64OkwxU&t=1365s)].
  3. Edge server checks local cache [[24:03](https://www.youtube.com/watch?v=estH64OkwxU&t=1443s)]:
     - **Hit:** Serves cached copy directly.
     - **Miss:** Fetches from the **originating server**, serves user, and caches copy locally [[24:44](https://www.youtube.com/watch?v=estH64OkwxU&t=1484s)].
- **TTL (Time To Live):** Expiration window controlling how long a PoP keeps cached content (e.g., a few hours) before re-fetching fresh bytes from origin and resetting TTL [[25:34](https://www.youtube.com/watch?v=estH64OkwxU&t=1534s)].

## 4. Network-Level Caching: DNS

Because full DNS resolution walks multiple remote server tiers, caching is applied at every layer to avoid repeating recursive lookups [[26:20](https://www.youtube.com/watch?v=estH64OkwxU&t=1580s), [32:04](https://www.youtube.com/watch?v=estH64OkwxU&t=1924s)].

### Resolution Chain (on Cache Miss)

| Step | Actor | Returns |
| --- | --- | --- |
| 1 [[27:19](https://www.youtube.com/watch?v=estH64OkwxU&t=1639s)] | **Recursive Resolver** (ISP like Jio/ACT/Airtel, or public DNS like Google/Cloudflare) | Checks local cache; on miss, recursively queries hierarchy below |
| 2 [[29:58](https://www.youtube.com/watch?v=estH64OkwxU&t=1798s)] | **Root Server** (~13–14 globally) | Referral to the **TLD server** (does *not* know the final IP) |
| 3 [[30:53](https://www.youtube.com/watch?v=estH64OkwxU&t=1853s)] | **TLD Server** (`.com`, `.co`, `.in`, ...) | Referral to the domain's **authoritative name server** |
| 4 [[31:13](https://www.youtube.com/watch?v=estH64OkwxU&t=1873s)] | **Authoritative Name Server** (e.g., for `example.com`) | Actual IP address for the domain |

### DNS Caching Layers

Layers highlighted in the video (walked before issuing full recursive queries):

1. **OS cache** — Windows, macOS, and Linux maintain a local DNS cache [[32:28](https://www.youtube.com/watch?v=estH64OkwxU&t=1948s)].
2. **Browser cache** — Chrome, Firefox, etc., store their own local DNS cache [[33:11](https://www.youtube.com/watch?v=estH64OkwxU&t=1991s)] *(in practice, browsers typically check their in-process cache before calling the OS resolver)*.
3. **Recursive resolver cache** — ISP / Google / Cloudflare resolvers cache IP mappings to skip walking root → TLD → authoritative [[33:56](https://www.youtube.com/watch?v=estH64OkwxU&t=2036s)].
4. **Authoritative name server cache** — Some authoritative servers also cache records to avoid extra downstream lookups [[34:42](https://www.youtube.com/watch?v=estH64OkwxU&t=2082s)].

## 5. Hardware-Level Caching & Why RAM Is Fast

### Memory Hierarchy

- **CPU Caches:** `L1` and `L2` caches per CPU unit; `L3` is shared across CPU units [[35:34](https://www.youtube.com/watch?v=estH64OkwxU&t=2134s)].
- **Prefetching example (Arrays):** Sequential traversal of `[1, 2, 3, 4, 5]` triggers CPU predictive algorithms to pull the contiguous block into L1/L2 cache, making sequential reads very fast [[36:17](https://www.youtube.com/watch?v=estH64OkwxU&t=2177s)].
- **Main Memory (RAM)** vs. **Secondary Storage (HDD/SSD)** [[37:11](https://www.youtube.com/watch?v=estH64OkwxU&t=2231s)]:

| Dimension | RAM (Primary / Main Memory) | HDD / Secondary Storage |
| --- | --- | --- |
| **Access Mechanism** | Electrical signals directly addressing capacitors; **almost constant-time** random access [[37:57](https://www.youtube.com/watch?v=estH64OkwxU&t=2277s)] | Mechanical read/write head revolving over disk (HDD) [[37:47](https://www.youtube.com/watch?v=estH64OkwxU&t=2267s)] |
| **Speed** | Very fast (ns-scale access) | Much slower |
| **Capacity & Cost** | Limited, expensive [[38:46](https://www.youtube.com/watch?v=estH64OkwxU&t=2326s)] | High capacity, cheaper [[12:13](https://www.youtube.com/watch?v=estH64OkwxU&t=733s)] |
| **Volatility** | **Volatile** — cleared on power loss [[38:53](https://www.youtube.com/watch?v=estH64OkwxU&t=2333s)] | **Persistent** (non-volatile) [[39:39](https://www.youtube.com/watch?v=estH64OkwxU&t=2379s)] |
| **Role** | Speed layer — *not* a replacement for DBs [[39:22](https://www.youtube.com/watch?v=estH64OkwxU&t=2362s)] | System of record & backing persistence |

- **How in-memory caches survive restarts:** Technologies like Redis/Memcached trade non-volatility and capacity for speed during reads/writes, and optionally back persistence to secondary storage so data can be reloaded into RAM on restart [[39:13](https://www.youtube.com/watch?v=estH64OkwxU&t=2353s), [40:15](https://www.youtube.com/watch?v=estH64OkwxU&t=2415s)].

## 6. Software-Based In-Memory Caches

- **Stack:** **Redis**, **Valkey** (open-source Redis alternative [[1:04:05](https://www.youtube.com/watch?v=estH64OkwxU&t=3845s)]), **Memcached**, managed **AWS ElastiCache** [[41:16](https://www.youtube.com/watch?v=estH64OkwxU&t=2476s)].
- **Category:** **In-memory, key-value, NoSQL** databases [[41:38](https://www.youtube.com/watch?v=estH64OkwxU&t=2498s)]:
  - *In-memory:* Primary data lives in RAM rather than disk.
  - *Key-value:* No strict SQL tables/schemas/joins; map a key → string, number, list, JSON, etc. (varies by engine) [[42:06](https://www.youtube.com/watch?v=estH64OkwxU&t=2526s)].
  - *Client usage:* Simple `get(key)` / `set(key, value)` via language SDK (e.g., Node.js `node-redis`) [[50:33](https://www.youtube.com/watch?v=estH64OkwxU&t=3033s)].

## 7. Caching Strategies

| Strategy | Read / Write Flow | Pros | Cons / Trade-offs | Best For |
| --- | --- | --- | --- | --- |
| **Lazy Caching (Cache-Aside)** [[43:00](https://www.youtube.com/watch?v=estH64OkwxU&t=2580s)] | Read checks cache → on miss, queries DB, writes result to cache, returns. No proactive pre-population. | Only caches actually requested data; minimal write overhead; very common default | First request pays cache-miss latency; cached data can go stale until TTL/invalidation | Read-heavy, unpredictable access patterns |
| **Write-Through** [[44:11](https://www.youtube.com/watch?v=estH64OkwxU&t=2651s)] | Every `POST`/`PUT`/`PATCH` updates **DB and cache together** inside the same API call | Cache is **always fresh** (never serves stale data) | Higher write overhead (dual write per mutation) | Workflows requiring immediate cache freshness after writes |

## 8. Eviction Policies

Because RAM (and managed cache tiers like ElastiCache) is bounded, caches must decide what to drop once memory fills up [[45:30](https://www.youtube.com/watch?v=estH64OkwxU&t=2730s)].

| Policy | Rule When Memory Is Full | Example (`[1, 2, 3, 4]` full, insert `5`) |
| --- | --- | --- |
| **No Eviction (`noeviction`)** [[46:51](https://www.youtube.com/watch?v=estH64OkwxU&t=2811s)] | No policy configured; new writes fail with an out-of-memory error | Insert `5` → **error** |
| **LRU (Least Recently Used)** [[47:10](https://www.youtube.com/watch?v=estH64OkwxU&t=2830s)] | Tracks *last access timestamp*; evicts the oldest-accessed key | `1,2,3` accessed today, `4` yesterday → evict **`4`**, insert `5` |
| **LFU (Least Frequently Used)** [[48:23](https://www.youtube.com/watch?v=estH64OkwxU&t=2903s)] | Tracks *access count*; evicts the key with the lowest total hits | Counts `1:5, 2:10, 3:6, 4:23` → evict **`1`**, insert `5` |
| **TTL-Based** [[49:38](https://www.youtube.com/watch?v=estH64OkwxU&t=2978s)] | Evicts keys expiring soonest (lowest remaining TTL); keys also auto-expire at TTL = 0 | Key with shortest remaining TTL → evicted, insert `5` |

## 9. Practical Backend Use Cases

| Use Case | Problem Without Cache | Caching Pattern | Key Detail |
| --- | --- | --- | --- |
| **DB Query Caching** [[51:30](https://www.youtube.com/watch?v=estH64OkwxU&t=3090s)] | Heavy multi-join/aggregation SQL across millions of rows called on landing/dashboard pages overloads DB | Cache query output with TTL (e.g., `1h`); invalidate/delete/update on write [[52:25](https://www.youtube.com/watch?v=estH64OkwxU&t=3145s)] | Ideal for **read-heavy, write-rare** data: e-commerce product details/prices/inventory during sales (Amazon) [[53:19](https://www.youtube.com/watch?v=estH64OkwxU&t=3199s)] & celebrity user profiles [[54:32](https://www.youtube.com/watch?v=estH64OkwxU&t=3272s)] |
| **Session Storage** [[55:51](https://www.youtube.com/watch?v=estH64OkwxU&t=3351s)] | Every authenticated API call hits relational DB to verify session token → latency + DB load | Store auth session tokens in Redis / in-memory store | Sub-ms lookup on every request |
| **External API Caching** [[56:58](https://www.youtube.com/watch?v=estH64OkwxU&t=3418s)] | Calling paid/rate-limited 3rd-party API (e.g., weather) on every frontend request inflates billing & hits limits | Cache response with TTL matching data volatility (e.g., `1h` for weather) | Protects quota and cuts external latency |
| **Rate Limiting** [[58:49](https://www.youtube.com/watch?v=estH64OkwxU&t=3529s)] | Bots/burst traffic exhaust compute; storing per-request counters in Postgres/MySQL adds ~20–30 ms/req & floods DB [[1:02:04](https://www.youtube.com/watch?v=estH64OkwxU&t=3724s)] | Middleware extracts client IP from `X-Forwarded-For` (set by reverse proxy) → increments Redis counter per window | Block excess with HTTP **`429 Too Many Requests`** (e.g., >50 req/min) [[1:00:42](https://www.youtube.com/watch?v=estH64OkwxU&t=3642s), [1:01:39](https://www.youtube.com/watch?v=estH64OkwxU&t=3699s)] |

```http
# Rate limiting middleware flow (Redis counter keyed by client IP)
X-Forwarded-For: 203.0.113.10     # injected by reverse proxy (e.g., Nginx)
# Window: 50 req / 60s -> INCR rl:203.0.113.10 -> EXPIRE 60
# If count > 50:
HTTP/1.1 429 Too Many Requests
```
