---
title: "24. Object Storage - Everything You Need to Know: Part - 2"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=iWrVCxexUWY"
video_id: iWrVCxexUWY
published: 2026-08-27
duration: "49:37"
tags: [object-storage, s3, multipart-upload, cdn, range-requests, hls, egress]
---

# Object Storage — Everything You Need to Know (Part 2)

> **Core idea:** Large uploads use **multipart upload** (parallel, retryable, resumable chunks with dynamic sizing and lifecycle abort rules); downloads **never** proxy through your server—use **CDN + private bucket**, HTTP **range requests (`206`)**, and segmented streaming (HLS/DASH) while designing around storage, request, and **egress** costs ([04:30](https://www.youtube.com/watch?v=iWrVCxexUWY&t=270s), [25:27](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1527s), [43:12](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2592s)).

## Mental Model

```mermaid
graph TD
    A["Object Storage at Scale"] --> B["Large Uploads (Multipart)"]
    A --> C["Fast Cheap Downloads"]
    A --> D["Cost Drivers"]
    B --> B1["Create → UploadPart (4–6 parallel) → Complete / Abort"]
    B --> B2["Lifecycle: abort incomplete > 7d"]
    C --> C1["Public / CDN-fronted private bucket"]
    C --> C2["Signed URL / CDN Signed Cookies"]
    C --> C3["Range (206) & HLS/DASH segments"]
    D --> D1["Storage (GB/mo) + Ops (writes ~10× reads) + Egress"]
```

```mermaid
sequenceDiagram
    participant C as Browser
    participant API as Backend API
    participant DB as Database
    participant S3 as Object Storage
    C->>API: 1. POST /uploads/init (name, size, type)
    API->>S3: 2. CreateMultipartUpload
    S3-->>API: UploadId
    API->>DB: 3. Insert row (status="pending", UploadId)
    API-->>C: 4. UploadId, partSize, batch of pre-signed part URLs
    par 4–6 concurrent PUTs
        C->>S3: 5. PUT part 1..N (File.slice lazy Blob)
        S3-->>C: 200 OK + ETag header (exposed via CORS)
    end
    C->>API: 6. POST /uploads/complete (UploadId, [{part, ETag}])
    API->>S3: 7. CompleteMultipartUpload (metadata-only)
    API->>S3: 8. HeadObject (verify size & Content-Type)
    API->>DB: 9. Update status="completed" (+ emit file.uploaded)
```

---

## 1. Why a Single PUT Breaks on Large Files

Four independent limits ([00:00](https://www.youtube.com/watch?v=iWrVCxexUWY&t=0s)):

| # | Limit | Impact |
| --- | --- | --- |
| **1** | **Hard 5 GB cap** ([00:22](https://www.youtube.com/watch?v=iWrVCxexUWY&t=22s)) | Enforced by the S3 API itself — CAD files, drone footage, DB dumps >5 GB fail outright |
| **2** | **All-or-nothing** ([01:10](https://www.youtube.com/watch?v=iWrVCxexUWY&t=70s)) | Network blip at 4.8 GB of 5 GB restarts from 0 (common on 20–30 min mobile uploads) |
| **3** | **Single TCP throughput** ([02:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=148s)) | Bounded by `window_size / RTT`; one lost packet collapses congestion window (e.g., 200–500 Mbps link stuck at ~30 Mbps). Multiple streams = independent congestion windows |
| **4** | **Poor UX** ([04:07](https://www.youtube.com/watch?v=iWrVCxexUWY&t=247s)) | Coarse progress, no pause/resume across tab closes or drops |

---

## 2. Multipart Upload Protocol

The protocol has 3 core calls plus 1 critical cleanup call ([04:30](https://www.youtube.com/watch?v=iWrVCxexUWY&t=270s), [13:42](https://www.youtube.com/watch?v=iWrVCxexUWY&t=822s)):

| Call | Inputs | Key Behavior |
| --- | --- | --- |
| **1. `CreateMultipartUpload`** ([04:38](https://www.youtube.com/watch?v=iWrVCxexUWY&t=278s)) | Bucket, key, `Content-Type` | Returns `UploadId` (staging area, like `git` staging). Object **does not exist yet** — `GET` returns `404` |
| **2. `UploadPart`** ([05:50](https://www.youtube.com/watch?v=iWrVCxexUWY&t=350s)) | `UploadId`, `PartNumber`, bytes | Independent HTTP requests: upload in **parallel**, **any order**, **retry individually**. Returns an `ETag` per part — save all of them |
| **3. `CompleteMultipartUpload`** ([06:55](https://www.youtube.com/watch?v=iWrVCxexUWY&t=415s)) | `UploadId`, ordered list of `(PartNumber, ETag)` | **Metadata-only operation:** records part order without physically copying bytes — constant speed even for 50 GB objects |
| **4. `AbortMultipartUpload`** ([13:42](https://www.youtube.com/watch?v=iWrVCxexUWY&t=822s)) | `UploadId` | Deletes staged parts so you stop paying for them |

---

## 3. Part Sizing & the 10,000-Part Cap

- **Hard cap:** Maximum **10,000 parts** per multipart upload ([08:17](https://www.youtube.com/watch?v=iWrVCxexUWY&t=497s)).
- **Default trap:** Fixed `5 MB` parts cap uploads at `5 MB × 10,000 = 50 GB` — a 60 GB upload fails at part **10,001** after wasting 50 GB of transfer ([08:41](https://www.youtube.com/watch?v=iWrVCxexUWY&t=521s)).
- **Dynamic formula** ([09:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=568s)):

```text
partSize = max(defaultFloor, ceil(fileSize / 10000))
```

- **Sweet spot:** `16 MB – 64 MB` (`16–32 MB` floor handles up to **160–320 GB** before dynamic scaling even kicks in) ([10:34](https://www.youtube.com/watch?v=iWrVCxexUWY&t=634s)).
- **Why not huge parts (e.g., 500 MB)?** Part size is your **retry granularity** — one glitch on mobile forces re-sending the entire 500 MB part ([10:55](https://www.youtube.com/watch?v=iWrVCxexUWY&t=655s)).

---

## 4. Two Critical Multipart Gotchas

### The ETag Integrity Trap ([11:46](https://www.youtube.com/watch?v=iWrVCxexUWY&t=706s))

| Upload Type | `ETag` Formula |
| --- | --- |
| Single `PUT` | `MD5(file_bytes)` |
| Multipart upload | `MD5(concat(binary_MD5(part_1), ..., binary_MD5(part_N))) + "-<N>"` (e.g., `...-42`) |

- **Never compare multipart ETag to local file MD5.**
- **Proper integrity checks** ([12:56](https://www.youtube.com/watch?v=iWrVCxexUWY&t=776s)):
  - Use S3's native **checksum feature** (`CRC32C` or `SHA-256` per part + full-object checksum verification in modern AWS SDKs).
  - Or compute client-side **`SHA-256`**, send as user metadata, verify in a background job after upload (**bonus:** free deduplication).

### Invisible Abandoned Uploads ([13:42](https://www.youtube.com/watch?v=iWrVCxexUWY&t=822s))

- If a client closes the tab after 300 × 32 MB (~10 GB) without calling Complete or Abort, staged parts are **billed monthly forever**.
- **Invisible in standard listing:** Demo showed console/ListObjects reporting **1 object (184 MB)**, while `aws s3api list-multipart-uploads` revealed **3 stale incomplete uploads totaling ~460 MB** ([14:40](https://www.youtube.com/watch?v=iWrVCxexUWY&t=880s)).
- **Day-one mandatory fix:** Add a bucket **lifecycle rule** on *every* production bucket: **abort incomplete multipart uploads after 7 days** ([15:41](https://www.youtube.com/watch?v=iWrVCxexUWY&t=941s)).

---

## 5. Production Pre-signed Multipart Architecture

Full flow combining pre-signed URLs + multipart ([16:25](https://www.youtube.com/watch?v=iWrVCxexUWY&t=985s)):

1. `POST /uploads/init` (filename, size, type) → auth check → compute `partSize` → `CreateMultipartUpload` → DB row (`status="pending"`, `UploadId`) → return `UploadId`, `partSize`, pre-signed part URLs.
2. Browser sends **N parallel `PUT`s** straight to bucket domain, saving each `ETag`.
3. `POST /uploads/complete` (`UploadId`, `[{partNumber, ETag}]`) → backend calls `CompleteMultipartUpload` → `HeadObject` (verify size, type, existence) → DB `pending → completed` → emit queue event (e.g., `file.uploaded`) for audit logs / WebSocket UI update.

### Four Implementation Notes & Resumable Uploads ([19:21](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1161s))

1. **Batch pre-signing:** Don't sign 10,000 URLs upfront (multi-MB JSON init response) — sign in batches (e.g., **100 URLs**) as the client progresses.
2. **Concurrency sweet spot:** **4–6 parallel `PUT`s** from the browser. Higher values cause local bandwidth contention across devices/tabs.
3. **Lazy slicing memory:** `file.slice(start, end)` returns a lazy `Blob` — browser RAM usage is **`partSize × concurrency`**, never full file size.
4. **CORS `ExposeHeaders: ["ETag"]`:** Without this, browser JS cannot read the `ETag` response header and cannot call Complete.

- **Resumable uploads (nearly free)** ([21:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1288s)): On refresh/reconnect, client asks backend for an in-progress upload → backend finds `pending` DB row → calls **`ListParts(UploadId)`** to see what S3 already holds → returns fresh pre-signed URLs **only for missing parts**.
- **Demo reference** ([22:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1348s)): 2 GB file → **125 × 16 MB** parts, **5 concurrent** PUTs directly to bucket; progress/rate/ETA computed locally from finished vs. remaining parts (smooth, non-jumping bar).

---

## 6. Download Patterns & CDN Caching

**Rule #1:** Never proxy/relay downloads through your backend — ties up workers for full transfer duration, incurs double/app-server bandwidth egress fees, and serves from 1–3 regions instead of global CDN edges ([25:27](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1527s)).

| Pattern | When to Use | Caching / Egress | Notes |
| --- | --- | --- | --- |
| **1. Public bucket or CDN + private bucket** ([27:39](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1659s)) | Public assets (images, CSS, product photos) | **Best** — max cache hits, cheapest & fastest | Prefer **private bucket readable only by CDN** + long `Cache-Control` + **content-addressed keys** (hash of file bytes → new content = new URL) |
| **2. Pre-signed `GET` (5–15 min)** ([28:58](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1738s)) | Private files authorized by backend | **Kills CDN cache (0% hit rate)** | Every request has a unique timestamp + signature → CDN treats each URL as a distinct object → full origin egress billed |
| **2a. Rounded expiry fix** ([30:52](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1852s)) | Low-budget private caching | High hit rate within window | Sign until top of next hour so all users in that hour share 1 URL (trades expiry precision for cache hits) |
| **2b. CDN signed URLs / signed cookies** ([31:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1888s)) | Production scale & **video streaming** | **Full CDN caching** | Auth runs at **edge**; **signed cookies** authorize hundreds/thousands of video segments without signing each URL |

---

## 7. HTTP Range Requests

Standard HTTP semantics supported natively by S3/MinIO/R2 ([32:47](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1967s)):

```http
GET /video.mp4 HTTP/1.1
Range: bytes=1000000-3000000
```

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 1000000-3000000/50000000
```

- Invalid/out-of-bounds range → **`416 Range Not Satisfiable`**.
- **Three capabilities unlocked** ([34:58](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2098s)):
  1. **Video seeking:** Scrubbing to 30:00 maps time → byte offset in file index, fetches only from that offset onward.
  2. **Resumable downloads:** Reconnect after byte 400M → request `Range: bytes=400000000-`.
  3. **Parallel downloads:** Open e.g. 6 connections requesting disjoint byte ranges (how download managers like IDM saturate links).
- **Header sniffing / MinIO demo** ([37:04](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2224s)): Request first 8 bytes piped to `xxd` → inspect PNG magic bytes without downloading the whole image; kill & resume `curl` mid-download using range header.

---

## 8. Segmented Video Streaming (HLS / DASH)

Range requests still serve **one single version/resolution** of a file ([39:05](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2345s)). Streaming platforms (Netflix, YouTube) use **Adaptive Bitrate (ABR)** via **HLS** or **DASH**:

1. **Transcode** source video into multiple quality tiers (low → 4K).
2. **Segment** each tier into small few-second chunks.
3. Write a **manifest file** listing available qualities and chunk mappings.
4. Player downloads manifest first, fetches segments one by one, measures segment download speed, and dynamically switches quality up/down.

- **What changes on storage side? Nothing.** Segments and manifest are plain objects served via **Object Storage + CDN** ([41:34](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2494s)).
- **Where the hard engineering actually lives:** The async **transcoding pipeline** (queues, background workers triggered on upload).
  - *Video is a minor feature* → use managed service (**Mux**, **BunnyCDN**) ([42:34](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2554s)).
  - *Video is 90% of product* → build pipeline yourself to make unit economics work.

---

## 9. Cost Model

Pricing directly shapes architecture ([43:12](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2592s)). Check current provider pricing pages for exact numbers.

| Cost Dimension | Unit | Key Rule |
| --- | --- | --- |
| **Storage** | GB / month | Clean up `pending/` prefixes (24h) and incomplete multipart uploads (7d) |
| **Operations** | Per request | **Writes (`PUT`, mutations, `DELETE`) ≈ 10× more expensive than reads (`GET`)** |
| **Egress** | GB leaving cloud provider | Often the largest surprise bill. Put a CDN in front, or pick zero-egress providers like **Cloudflare R2** ([44:28](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2668s)) |

---

## 10. Two-Part Recap ([45:12](https://www.youtube.com/watch?v=iWrVCxexUWY&t=2712s))

- **Keys:** Server-generated, high entropy first, ownership encoded (`<tenant>/<user>/<id>`), metadata set at write time (immutable).
- **Durability vs. backup:** Enable **versioning** + **cross-account replication** for critical buckets.
- **No `LIST` on request path:** Track file metadata & ownership in your **database**.
- **Uploads:** Stream small files with body limits; direct **pre-signed POST policy** (`content-length-range`) for single uploads; **pre-signed multipart** (`max(16–32 MB, ceil(size/10000))`, 4–6 parallel, batched signing, `ETag` CORS exposure) for large files; record `pending` DB row first, verify with `HeadObject` on completion.
- **Multipart hygiene:** Never trust multipart `ETag` as file MD5 (use `CRC32C`/`SHA-256` checksums); set **7-day abort incomplete multipart** lifecycle rule on every bucket from day one.
- **Downloads:** Never proxy through app server; CDN + private bucket + content-addressed keys for public assets; rounded expiry or CDN signed URLs/cookies for private assets; range requests (`206`) for seek/resume; HLS/DASH for ABR video.
