---
title: "23. Object Storage - Everything You Need to Know: Part -1"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=Ie0TjKI9cDI"
video_id: Ie0TjKI9cDI
published: 2026-08-26
duration: "1:29:28"
tags: [object-storage, s3, backend, storage, distributed-systems, presigned-urls]
---

# Object Storage — Everything You Need to Know (Part 1)

> **Core idea:** Object storage sacrifices mutability (no in-place edits, folders, atomic renames, or file locks) in exchange for effectively infinite horizontal scale, 11 nines of durability, and a direct HTTP interface—keeping binary files completely off your stateless app servers ([31:26](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1886s), [37:15](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2235s)).

## Mental Model

```mermaid
graph TD
    A["Storage Types"] --> B["Block Storage (EBS / SSD)<br/>Raw fixed-size blocks (512B/4KB), µs latency"]
    A --> C["File Storage (ext4 / NFS)<br/>POSIX tree, locks, atomic rename"]
    A --> D["Object Storage (S3 / R2 / B2)<br/>Flat bucket, HTTP API, immutable"]
    D --> E["Metadata Plane<br/>Distributed B-tree sorted index (strong consistency)"]
    D --> F["Data Plane<br/>Erasure-coded shards (Reed-Solomon, 11 nines)"]
```

```mermaid
sequenceDiagram
    participant C as Browser / Client
    participant API as Backend API
    participant DB as Database
    participant S3 as Object Storage (Private Bucket)
    C->>API: 1. Request upload intent (type, size)
    API->>DB: 2. Insert row (key, status="pending")
    API-->>C: 3. Return uploadId + Pre-signed POST policy
    C->>S3: 4. Direct POST (file bytes bypass API)
    S3-->>C: 5. 200/204 OK (enforces size/type/prefix)
    C->>API: 6. POST /complete (uploadId)
    API->>S3: 7. HeadObject (verify exists, size, type)
    API->>DB: 8. Update status="completed"
```

---

## 1. Why Local Disk Fails in Production

Naive flow: accept `multipart/form-data` → save file to local Linux filesystem (`ext4`) → store path in DB ([00:51](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=51s)). Breaks because binary files have a completely different size, access pattern, and cost profile than JSON ([08:08](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=488s)).

| # | Failure Mode | What Happens in Production | Why It Happens |
| --- | --- | --- | --- |
| **0** | **Memory / OOM kill** ([05:38](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=338s)) | 4 GB video on a 4 GB RAM instance → framework buffers full file → OOM kill → restart wipes local uploads | App frameworks often load uploads into RAM |
| **1** | **Ephemeral disk** ([10:39](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=639s)) | Every container restart or CI/CD redeploy replaces the container instance from the image, wiping all files | Container filesystems are non-persistent |
| **2** | **Horizontal scaling** ([13:51](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=831s)) | Upload hits instance 1; round-robin LB sends GET to instance 3 → `404 Not Found` (`1/N` hit rate) | Local disk breaks statelessness |
| **3** | **Vertical disk cap** ([16:28](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=988s)) | Growing storage requires resizing (detach/copy/reattach downtime) and hits provider ceiling; user files grow monotonically (e.g., 1,000 × 100 MB = 100 GB/mo) | Disks scale vertically, not horizontally |
| **4** | **Durability** ([18:06](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1086s)) | Single drive dies → all files permanently lost | No replication, checksums, or background repair |
| **5** | **Server-relayed downloads** ([20:31](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1231s)) | 50 MB download on 2 Mbps mobile ties up a goroutine/event-loop worker for ~3.5 min doing pure I/O | App server is a slow, expensive fake CDN |
| **6** | **No DB ↔ file transaction** ([22:59](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1379s)) | File-then-DB failure → orphaned file (wasted cost); DB-then-file failure → dangling path (`404`/`500`) | Two independent systems without shared ACID |

- **Persistent volume caveat:** Solves Problem 1 (ephemeral container disk), **not** multi-instance sharing (Problem 2), vertical ceiling (Problem 3), or durability ([12:55](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=775s)).
- **Availability vs. Durability** ([18:42](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1122s)):
  - **Availability:** Can you reach the data right now? Recoverable by waiting/fixing outage.
  - **Durability:** Does at least one copy still exist anywhere? Unrecoverable if lost; only solved by replication/erasure coding + checksums + repair jobs.
- **CPU-bound vs. I/O-bound** ([22:13](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1333s)): Streaming bytes to slow clients is pure I/O-bound waiting — avoid holding app concurrency slots for it.

---

## 2. Block vs. File vs. Object Storage

| Dimension | Block Storage | File Storage | Object Storage |
| --- | --- | --- | --- |
| **Abstraction** | Raw numbered blocks (`512 B` / `4 KB`) ([25:29](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1529s)) | Hierarchy: dirs, files, paths, inodes ([27:31](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1651s)) | Flat bucket of `key → blob + metadata` ([31:26](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1886s)) |
| **Interface** | Read/write block #N | Full **POSIX** (`open`, `seek`, overwrite bytes, `rename`, `flock`) | 4 HTTP ops: `PUT`, `GET`, `DELETE`, `LIST` ([32:07](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1927s)) |
| **Latency** | Microseconds (µs) | Microseconds (local) | Milliseconds to tens of ms (HTTP over network) ([34:37](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2077s)) |
| **Attachment / Share** | **1 machine** at a time ([27:15](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1635s)) | Local or NFS (coordination doesn't scale globally) ([31:08](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1868s)) | Any HTTP client anywhere concurrently ([36:43](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2203s)) |
| **Examples** | SSD, Amazon EBS | ext4, NTFS, NFS | Amazon S3, Cloudflare R2, Backblaze B2, MinIO |
| **Primary Use** | Databases (PostgreSQL, MySQL) | OS, app code, shared mounts | Media, user uploads, backups, logs, WALs |

- **Why POSIX is hard at planet scale:** Atomic `rename`, crash-safe writes (editor temp-file swap pattern), and multi-writer locks require coordination that fails across data centers/continents ([29:06](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1746s)).
- **The Object Storage Trade-off** ([32:29](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=1949s), [35:07](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2107s)):
  - **Given up:** No in-place mutation/append (changing 1 byte of a 1 GB object = download 1 GB, edit, re-upload 1 GB), no POSIX `seek`/partial write, no real folders, no atomic rename (copy + delete = full object cost), no OS file locking, ms latency.
  - **Gained:** Zero coordination needed, no directory tree to lock/rebalance, self-contained stateless HTTP requests, effectively infinite capacity (no provisioning/resizing), **11 nines** durability, direct access from browsers/mobile/players.
- **Distributed systems principle:** Achieving infinite scale almost always means giving up **mutability** (same pattern in caching, stateless servers, immutable deployments) ([37:15](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2235s)).

---

## 3. Anatomy of an Object, Buckets & Keys

An object has **4 parts** inside a **bucket** (named container; `bucket + key` must be globally unique on AWS S3) ([38:15](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2295s)):

1. **Key:** String uniquely identifying the object.
2. **Value:** Raw binary byte array (blob).
3. **System metadata:** Size, `Last-Modified`, `Content-Type`, `ETag`.
4. **User metadata:** Custom key-value pairs attached at write time (e.g., `uploaded-by: <user_id>`).

### Folders Are an Illusion ([39:46](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2386s))

- `uploads/2026/cat.png` is **one flat string key** — `/` has no special operational meaning (`-`, `@`, `#` work identically).
- Console UIs fake folders by calling `LIST` with `Prefix=uploads/` and `Delimiter=/`; the server groups keys sharing the substring up to the next `/` into **`CommonPrefixes`** (a `GROUP BY` on strings) ([42:06](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2526s)).
- **Consequences:**
  - **Moving/renaming a "folder"** of 40,000 objects = 40,000 copy + 40,000 delete operations (slow + billed) ([42:58](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2578s)).
  - **Empty folders cannot exist** (tools fake them with 0-byte objects whose key ends in `/`) ([43:17](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2597s)).

### Key Design Rules ([43:53](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2633s))

| Rule | Bad | Good | Why |
| --- | --- | --- | --- |
| **1. Never use user filenames** ([44:11](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2651s)) | `resumes/resume.pdf` | Server-generated ID; store original name in DB or user metadata | Prevents **silent `PUT` overwrite collisions**, **path traversal** (`../`), and **Unicode/RTL-override/null-byte bugs** |
| **2. High entropy up front** ([46:32](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2792s)) | `uploads/2026-08-26-14/<id>` | `<hash-prefix|uuid|tenant>/<id>` | Index partitions by key prefix; sequential timestamps cause **hot partitions** → `503 SlowDown` |
| **3. Encode ownership** ([48:26](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2906s)) | `<uuid>` (flat) | `<tenantId>/<userId>/<objectId>` | Auth checks become string comparisons + IAM policies can scope credentials to one prefix without a DB hop |

> Even though AWS improved automatic partitioning, putting entropy early costs nothing on day one and avoids migrating keys later ([48:06](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2886s)).

---

## 4. Architecture: The Two Planes

When a `PUT` lands on a stateless S3 frontend node, it recomputes the signature to authenticate, then splits work into two planes ([49:12](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=2952s)):

| Aspect | Data Plane | Metadata Plane |
| --- | --- | --- |
| **Job** | Store raw bytes durably so they survive drive loss | Map `(bucket, key) → shard locations, size, ETag, Content-Type` |
| **Volume / Ops** | Huge volume, simple operations | Small volume, massive ops count |
| **Core Requirement** | Durability + low storage cost | **Strong consistency** + single-digit ms lookup |
| **Engineering Difficulty** | Easier (solved problem for decades) | **Harder** (global strongly consistent sorted index over trillions of keys) ([51:58](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3118s)) |

### Data Plane: Replication vs. Erasure Coding ([52:40](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3160s))

| Strategy | How It Works | Overhead | Failure Tolerance | Trade-off |
| --- | --- | --- | --- | --- |
| **3× Replication** | 3 full copies across 3 failure domains | **3.0×** (200% overhead) | 2 simultaneous failures | Simple, expensive at petabyte/exabyte scale |
| **Erasure Coding (Reed-Solomon)** | Split object into **14 data + 6 parity = 20 shards** across drives/racks/power domains; any 14 reconstruct the whole object | **1.43×** (~half the cost) | **6 simultaneous failures** | Extra CPU for parity math & recovery reads (cheaper than drives) ([54:18](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3258s)) |

### 11 Nines Durability ≠ Backup ([56:35](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3395s))

- **11 nines (`99.999999999%`):** Store 10 million objects → statistically expect to lose 1 object once every **10,000 years** (hardware/drive protection).
- **NOT a backup:** If a bug deletes a prefix or overwrites an object with corrupt bytes, S3 durably preserves that deletion/corruption with 11 nines of confidence ([57:12](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3432s)).
- **Mitigations you must enable explicitly:**
  - **Bucket versioning:** Overwrites/deletes create a new version instead of destroying old data ([58:50](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3530s)).
  - **Cross-account replication:** Replicate to a second bucket in a separate cloud account so compromised credentials can't wipe both ([59:12](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3552s)).

### Metadata Plane & Consistency ([59:38](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3578s))

- Conceptually a **distributed B-tree** sorted index partitioned by key range (explains both hot partitions and instant size lookups without reading data drives).
- **Never call `LIST` on the hot request path:** `LIST` (paginated at 1,000 keys) is a slow distributed range scan. Your **database** is the index of what files a user owns; the bucket only holds bytes ([1:00:56](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3656s)).
- **Why no atomic rename:** Changing a key changes which partition owns it ([1:01:37](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3697s)).
- **Strong read-after-write consistency (since Dec 2020):** Historically S3 was eventually consistent (upload then GET could return `404`). Now immediate reads after `PUT` return `200` — ignore outdated blog posts advising retry/sleep loops ([1:02:04](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3724s)).

---

## 5. Conditional Writes (Compare-and-Swap)

Added by S3 in **2024**, eliminating silent last-writer-wins overwrites and enabling distributed locks, leader election, and write-ahead logs (WAL) directly on S3 ([1:03:12](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=3792s)):

| Header | Semantics | Result if Condition Fails | Use Case |
| --- | --- | --- | --- |
| `If-None-Match: *` | Write **only if key does not exist** | `412 Precondition Failed` | Prevent duplicate-key overwrites, distributed lock acquisition, WAL append |
| `If-Match: <etag>` | Write **only if current ETag matches** what client read | `412 Precondition Failed` | Optimistic concurrency / Compare-and-Swap (protects concurrent updates) |

- **S3-compatible gotcha:** "S3-compatible" means API/SDK protocol compatibility (e.g., Cloudflare R2), **not** guaranteed feature parity. Always check docs — e.g., **Backblaze B2** did not support conditional writes despite being S3-compatible ([1:09:19](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4159s)).

---

## 6. Upload Architectures: Server Relay vs. Pre-signed URLs

### Architecture A: Through Your Server ([1:10:32](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4232s))

- **When acceptable:** Small files (< few MB) where you need inline content scanning/hashing, simple middleware auth, or zero CORS config.
- **Buffering trap:** Helpers like Go's `ParseMultipartForm` or Node default body parsers load the entire file into RAM. 20 concurrent × 100 MB = **2 GB RAM** → container OOM kill (invisible locally with fast net + 16 GB RAM) ([1:11:45](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4305s)).
- **Streaming fix:** Read request body in chunks (e.g., Go multipart reader piped straight to S3 uploader) + **wrap body in a hard size limit** before reading ([1:13:18](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4398s)). `btop` demo: 500 MB upload = +500 MB RAM buffered vs. flat memory streamed (~6.5s both) ([1:14:30](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4470s)).
- **Ceilings you cannot stream past** ([1:15:35](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4535s)):
  - Load balancer idle timeouts (often **60s** default — slow mobile drops).
  - Reverse proxy body caps (Nginx notorious **`413 Request Entity Too Large`**).
  - Serverless / API Gateway hard payload caps (few MB, often non-raisable).

### Architecture B: Pre-signed URLs (Production Standard) ([1:16:43](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4603s))

Keep buckets **private** (public write/read is a major risk) and never send AWS credentials to clients. A **pre-signed URL** grants temporary, single-operation, single-key capability via query params signed with HMAC (`<SECRET>` never leaves your server):

```text
https://<BUCKET>.s3.amazonaws.com/<key>
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=<ACCESS_KEY_ID>/...
  &X-Amz-Date=...
  &X-Amz-Expires=60
  &X-Amz-SignedHeaders=host
  &X-Amz-Signature=<HMAC_SIGNATURE>
```

- S3 rebuilds the canonical string (method, bucket, key, expiry, headers) and recomputes the HMAC. Altering even 1 character or calling after expiry → **`403 Forbidden`** ([1:18:45](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4725s), [1:20:28](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4828s)).

### The Hole in Pre-signed PUT → Pre-signed POST Policies ([1:20:54](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4854s))

- **Bug:** Pre-signed `PUT` covers method, bucket, and key — **NOT body size**. A user requesting a profile-pic upload URL can upload a 300 MB–5 GB file and get `200 OK` ([1:23:09](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4989s)).
- **Fix:** Sign a **POST policy JSON** document containing hard conditions enforced directly by S3:
  - `["content-length-range", 1024, 5242880]` (1 KB – 5 MB; violation → **`400 EntityTooLarge`**, nothing stored).
  - `["starts-with", "$Content-Type", "image/"]`.
  - `["starts-with", "$key", "<tenant>/<user>/"]` (prevents prefix escape; violation → **`403 Forbidden`**).
- **Two mandatory client-side rules** ([1:22:47](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4967s)):
  1. Append the `file` field **last** in `FormData`.
  2. Do **not** manually set `Content-Type` on `fetch` — let the browser set the `multipart/form-data` boundary.

---

## 7. Two-Phase Flow, Cleanup & CORS

Because the backend never sees the uploaded bytes, solve DB ↔ storage sync with a **two-phase flow** ([1:24:42](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=5082s)):

1. **Init (before bytes move):** Backend authorizes user, generates key, inserts DB row (`status = "pending"`, key, expected size/type), returns `uploadId` + pre-signed POST policy.
2. **Direct Upload:** Client POSTs bytes straight to bucket.
3. **Complete:** Client calls completion endpoint with `uploadId` (**not** key). Backend calls **`HeadObject`** (metadata-only, effectively free) to verify existence, size, and `Content-Type`, then updates DB `pending → completed/ready`.

- **Abandoned upload cleanup** ([1:26:50](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=5210s)):
  - **Bucket lifecycle rule:** Auto-delete objects under the `pending/` prefix after **24 hours**.
  - **Background job:** Mark `pending` DB rows older than 24 hours as `expired` to prevent DB (source of truth for *existence*) and bucket (source of truth for *bytes*) from drifting.
- **CORS requirement** ([1:28:20](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=5300s)): Browser uploads to S3/R2/B2 are cross-origin. Bucket CORS policy must explicitly:
  - Allow your **frontend origin** (domain).
  - Allow `PUT` / `POST` methods.
  - **Expose the `ETag` response header** (required by JS for multipart completion).
  - *Debug rule:* Works in `curl`/Postman, fails in browser → almost always CORS.
