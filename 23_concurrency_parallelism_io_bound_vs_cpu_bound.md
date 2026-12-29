---
title: "22. Concurrency & Parallelism: IO Bound vs CPU Bound"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=bs9MEYRTA30"
video_id: bs9MEYRTA30
published: 2026-01-01
duration: "1:28:05"
tags: [concurrency, parallelism, io-bound, cpu-bound, threads, event-loop, async-await, goroutines, virtual-threads, race-conditions]
---

# Concurrency & Parallelism: IO Bound vs CPU Bound

> **Core idea:** Most backend workloads (>70% of runtime) are **IO-bound** — waiting on databases, networks, or disks while the CPU sits idle. **Concurrency** structures work so one core stays busy across overlapping waits (event loops, virtual threads/goroutines), whereas **parallelism** uses multiple CPU cores to accelerate **CPU-bound** computation ([08:15](https://www.youtube.com/watch?v=bs9MEYRTA30&t=495s), [12:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=733s)).

## Mental Model

```mermaid
graph TD
    Work["Backend Request Workload"] --> IO["IO-Bound (>70% typical SaaS)"]
    Work --> CPU["CPU-Bound (computation-heavy)"]

    IO --> Conc["Concurrency (1+ cores, structure)"]
    CPU --> Par["Parallelism (2+ cores, hardware)"]

    Conc --> EL["Event Loop (single thread + epoll/kqueue)"]
    Conc --> VT["Virtual Threads / Goroutines (M:N runtime scheduler)"]
    Conc --> OST1["OS Threads (preemptive, higher overhead)"]
    Par --> OST2["OS Threads (1 thread per core)"]

    EL --> Async["Callbacks / Promises / async-await (state machine)"]
    VT --> Go["Go Runtime (GOMAXPROCS) / Java Virtual Threads"]
    OST1 --> Shared["Shared Heap State -> Race Conditions"]
    OST2 --> Shared
    Async --> Shared
    Shared --> Fix["Fixes: Mutex/Lock or Channels (message passing)"]
```

```mermaid
sequenceDiagram
    participant C as "Client (Req A / Req B)"
    participant S as "Runtime / OS Scheduler (1 Core)"
    participant DB as "Database (TCP Socket IO)"

    C->>S: "Req A arrives"
    Note over S: "Parse/validate Req A (CPU: 5ms)"
    S->>DB: "SELECT * FROM users (send bytes)"
    Note over S: "Req A yields / blocks on socket read"
    C->>S: "Req B arrives"
    Note over S: "Parse/validate Req B (CPU: 10ms)"
    S->>DB: "SELECT * FROM orders (send bytes)"
    Note over S: "Req B yields / blocks on socket read"
    DB-->>S: "Req A bytes arrive (epoll/kqueue/OS wake)"
    Note over S: "Req A runnable -> resume & serialize JSON (CPU)"
    S-->>C: "Req A response"
    DB-->>S: "Req B bytes arrive"
    Note over S: "Req B runnable -> resume & serialize JSON (CPU)"
    S-->>C: "Req B response"
```

## 1. Cost of Synchronous Execution & Quantifying Idle Waste

A synchronous server processing one request at a time blocks every other client until the active request finishes ([00:21](https://www.youtube.com/watch?v=bs9MEYRTA30&t=21s), [05:05](https://www.youtube.com/watch?v=bs9MEYRTA30&t=305s)).

| Deployment Topology | Typical DB Query Wait | CPU Work During Wait |
|---|---|---|
| Localhost / local network | 1–2 ms ([04:17](https://www.youtube.com/watch?v=bs9MEYRTA30&t=257s)) | Idle (0 instructions) |
| Different Availability Zone (AZ) | 20–30 ms ([04:29](https://www.youtube.com/watch?v=bs9MEYRTA30&t=269s)) | Idle (0 instructions) |
| Different region (far) | 90–100 ms ([04:40](https://www.youtube.com/watch?v=bs9MEYRTA30&t=280s)) | Idle (0 instructions) |

- **Instruction waste math** ([05:52](https://www.youtube.com/watch?v=bs9MEYRTA30&t=352s)): Modern CPU ≈ **3 billion instructions/sec** (**3 million instructions/ms**). Waiting 100 ms synchronously wastes **300 million instructions**.
- **Mid-to-complex API call breakdown** ([06:44](https://www.youtube.com/watch?v=bs9MEYRTA30&t=404s)):
  - 3–5 DB queries + 1–2 external calls (email, Redis cache) ≈ **5 network ops × 50 ms = 250 ms IO wait**.
  - Actual CPU work (parsing, validation, serialization) ≈ **10 ms**.
  - Result: Hardware (CPU & memory) sits **~95% idle** ([08:15](https://www.youtube.com/watch?v=bs9MEYRTA30&t=495s)). Across typical backend apps, **>70% of time** is spent waiting on IO ([09:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=541s)).

## 2. IO-Bound vs CPU-Bound Workloads

| Dimension | IO-Bound | CPU-Bound |
|---|---|---|
| **Bottleneck** | External resources / devices; CPU waits ([19:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1141s)) | Raw computation / CPU cycles ([19:39](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1179s)) |
| **Examples** | DB queries, HTTP/external APIs, Redis/cache, email, file system (upload/download/temp files), stdin/stdout, logging ([07:31](https://www.youtube.com/watch?v=bs9MEYRTA30&t=451s), [19:24](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1164s)) | Light: JSON parse/serialize, validation, routing (1–2 ms) ([20:32](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1232s)). Heavy: image/video encoding, matrix multiplication, encryption, JWT verification, ML ([20:51](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1251s), [1:26:34](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5194s)) |
| **Primary Solution** | **Concurrency** (mandatory; adding cores does not remove IO waits) ([19:59](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1199s)) | **Parallelism** across multiple cores ([21:19](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1279s)) |
| **Best Primitives** | Event loop (`async`/`await`), goroutines, Java virtual threads ([1:26:03](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5163s)) | OS threads pinned/scaled across CPU cores ([1:26:58](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5218s)) |

- **Real backends need both** ([21:43](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1303s)): Concurrency for high-volume IO (requests, DBs, telemetry, logging, background jobs) + parallelism when heavy compute is unavoidable.

## 3. Concurrency vs Parallelism

| Property | Concurrency | Parallelism |
|---|---|---|
| **One-line rule** | **Dealing with** multiple things at once ([12:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=733s)) | **Doing** multiple things at once ([12:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=733s)) |
| **Nature** | Program **structure** (start, pause, resume) ([11:17](https://www.youtube.com/watch?v=bs9MEYRTA30&t=677s)) | **Hardware** capability (simultaneous execution) ([10:14](https://www.youtube.com/watch?v=bs9MEYRTA30&t=614s)) |
| **Minimum CPU cores** | **1 core** ([11:11](https://www.youtube.com/watch?v=bs9MEYRTA30&t=671s)) | **2+ cores** (1 core executes 1 instruction/instant) ([10:21](https://www.youtube.com/watch?v=bs9MEYRTA30&t=621s)) |
| **Zoomed-in instant** | Only 1 request executes on CPU; both are *in progress* ([17:45](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1065s)) | Multiple requests execute simultaneously in the same time window ([18:32](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1112s)) |

- **Concurrency timeline (1 core)** ([12:28](https://www.youtube.com/watch?v=bs9MEYRTA30&t=748s)):
  - `0–5 ms`: Req A runs CPU work (validation, routing, JSON deserialization), then blocks on DB IO until `40 ms`.
  - `5–15 ms`: Scheduler switches CPU to Req B; Req B runs CPU work, then blocks on DB IO until `50 ms`.
  - `40–50 ms`: Req A's DB response arrives, but it waits in the runnable queue (priority/scheduling) — **IO completion ≠ instant CPU resumption** ([15:05](https://www.youtube.com/watch?v=bs9MEYRTA30&t=905s)).
  - `50 ms+`: Req A resumes, finishes, responds; then Req B resumes, finishes, responds.
- **Parallelism timeline (2 cores)** ([18:04](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1084s)): Req A runs on Core 1 and Req B runs simultaneously on Core 2 within the same window.

## 4. Two Foundational Mechanisms: OS Threads vs Event Loops

Every language concurrency primitive (goroutines, JS/TS/Python `async`/`await`, Java virtual threads) builds on top of **threads**, **event loops**, or a hybrid scheduler layered over OS threads ([22:21](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1341s)).

### 4.1 Threading Model (OS-Managed)

An OS **thread** is an independent unit of CPU execution managed directly by the kernel ([23:21](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1401s)).

- **Per-thread OS allocations** ([23:54](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1434s)):
  - **Stack:** Tracks call frames (`main` → `getUsers`) and local variables (`let a = 3`).
  - **Instruction pointer (IP):** Tracks exact execution position so the thread resumes after a context switch.
- **Preemptive OS scheduling** ([25:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1501s), [27:05](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1625s)):
  - The OS scheduler assigns each thread a **time slice** (typically ms, e.g., 2 ms), pauses it forcibly when the slice expires (**preemption** — not in the thread's control), saves its state, and runs another thread.
  - On a **blocking/IO operation** (network card, DB socket `read()`, logging), the OS marks the thread **Blocked** and schedules another thread ([27:24](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1644s)).
  - When IO finishes, the OS transitions the thread from **Blocked → Runnable** (queued until the scheduler picks it) ([28:44](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1724s)).
  - Recommended reading: *Operating Systems: Three Easy Pieces* (OSTEP) ([26:43](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1603s)).
- **Processes vs Threads (Memory Isolation vs Sharing)** ([29:10](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1750s)):
  - **Separate processes** (`Process 1` vs `Process 2`, even same binary): **strictly isolated memory** for security and corruption safety.
  - **Threads in the same process**: **share heap memory, global variables, and dynamically allocated objects/structs** via pointers — zero copying/serialization (fast communication, **high race-condition risk**).
- **Parallelism:** With *N* cores, *N* OS threads truly execute in parallel (speeds up CPU-bound work) ([31:40](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1900s)).

#### Three Major Overheads of OS Threads ([32:20](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1940s))

| Overhead | Cause | Typical Cost / Scale Impact |
|---|---|---|
| **1. Memory** | Dedicated stack per thread | Linux reserves **~8 MB virtual** stack (physical pages allocated lazily, still **~500 KB–1 MB+ real RAM**). **10,000 requests/threads ≈ 8–9 GB RAM** → OOM crash ([32:31](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1951s)). |
| **2. Creation** | Kernel syscall to set up stack, internal structs, IP, scheduler registration | **Microseconds to milliseconds** per thread creation ([34:17](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2057s)). |
| **3. Context Switching** | Save current CPU registers → bookkeeping → pick next thread → restore registers (+ CPU cache effects) | **~1–10 µs per switch**; with 4 cores and 100–1,000 threads, milliseconds of pure **unproductive maintenance** ([35:14](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2114s)). |

- **Rule:** Thread-per-OS-request collapses under high IO concurrency; more threads on IO-bound work increases context switching and makes programs *slower* ([37:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2221s), [40:36](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2436s)).

#### Threading Request Flow & Blocking Code ([44:16](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2656s), [49:22](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2962s))

```python
# Threading model (looks sequential; thread blocks invisibly on IO)
def handle_request(req):
    user = db.query("SELECT * FROM users WHERE id = %s", req.id)  # blocks OS thread on socket read()
    return serialize_json(user)  # resumes when OS marks thread Runnable; thread returns to pool
```

Steps per request: parse JSON/params (CPU) → get pooled TCP connection → send SQL bytes → call blocking socket `read()` (thread marked **Blocked**, OS switches to another thread; if pool exhausted, waits) → OS wakes thread on packet arrival → deserialize bytes into struct/dict/object (CPU) → serialize JSON (CPU) → send response → return thread to pool ([45:17](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2717s)–[49:20](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2960s)).

### 4.2 Event Loop Model (Single-Threaded Non-Blocking IO)

Uses **one thread** + non-blocking IO + OS readiness notifications + callbacks ([37:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2233s)).

- **OS kernel primitives required** ([39:18](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2358s), [54:17](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3257s)):
  - Linux: **`epoll`**
  - macOS: **`kqueue`**
  - Windows: OS equivalent (IOCP)
- **Infinite loop cycle** ([39:46](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2386s)):
  1. Task starts IO (e.g., DB query over TCP), registers a **callback**, and **immediately yields CPU control** back to the event loop.
  2. Event loop monitors thousands of open sockets simultaneously via `epoll`/`kqueue`.
  3. On each iteration, poll for IO completion → when a socket becomes **readable**, enqueue/run its registered callback (according to priority queues).
  4. Loop repeats.
- **Why it beats OS threads on IO-bound workloads** ([40:24](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2424s)): Zero OS thread context switching, no per-request MB stacks, minimal latency overhead.
- **Golden rule / trade-off — NEVER block the event loop** ([37:56](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2276s), [41:20](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2480s)): Any CPU-heavy task (e.g., taking 100 ms+ for video/image/ML/crypto) **freezes the entire loop** — no other request, callback, or IO check can run until it finishes.

#### Callbacks vs `async`/`await` (JavaScript) ([56:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3373s))

```javascript
// Pre-ES6 callbacks (nested "callback hell" with 5-6 chained IO ops)
function handleRequest(req, sendResponse) {
  db.query("SELECT * FROM users WHERE id = ?", [req.userId], (err, user) => {
    db.query("SELECT * FROM orders WHERE user_id = ?", [user.id], (err, orders) => {
      sendResponse({ user, orders });
    });
  });
}

// ES6+ async/await (syntactic sugar over callbacks/promises)
async function handleRequest(req, sendResponse) {
  const user = await db.query("SELECT * FROM users WHERE id = ?", [req.userId]);
  const orders = await db.query("SELECT * FROM orders WHERE user_id = ?", [user.id]);
  sendResponse({ user, orders });
}
```

- Everything **after** `await` (within that function) behaves as the callback registered for when the IO completes ([59:11](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3551s)).

### 4.3 Virtual Threads & Goroutines (M:N Runtime Scheduler)

User-space **virtual threads** (Go: **goroutines**; Java: **virtual threads**) keep synchronous-looking code without OS-thread overhead ([1:00:26](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3626s), [1:26:27](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5187s)).

- **Go's `net/http` model** ([1:01:50](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3710s)): The standard library's `serve` loop spawns **one goroutine per incoming HTTP request** using the `go` keyword — safe because goroutines are tiny (unlike OS threads).
- **Two-layer M:N architecture** ([1:05:15](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3915s)):
  - **Bottom layer:** Fixed pool of OS threads (`M1, M2, M3, M4`) capped by **`GOMAXPROCS`** (defaults to number of CPU cores, e.g., 4) ([1:07:03](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4023s)).
  - **Top layer:** Go runtime scheduler maintains per-thread run queues and multiplexes thousands/millions of goroutines (`G1, G2, ...`) across those OS threads.
- **Switching cost:** When `G1` hits blocking IO (`db.query`), the **Go runtime scheduler** pauses `G1` and points `M1` to `G2` — essentially a **lightweight pointer switch** (no kernel context switch), enabling **~100× more goroutines than OS threads** ([1:08:19](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4099s), [1:09:11](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4151s)).

```go
// Go handler: looks blocking, but only pauses the goroutine — never stalls the OS thread
func handler(w http.ResponseWriter, r *http.Request) {
    rows, err := db.Query("SELECT * FROM users WHERE id = $1", userID) // pauses G1; M1 runs G2
    writeJSON(w, rows) // resumes when DB response arrives
}
```

### Side-by-Side Comparison of Concurrency Models

| Dimension | OS Threads | Event Loop (`async`/`await`) | Virtual Threads / Goroutines |
|---|---|---|---|
| **Scheduled by** | OS kernel (preemptive) ([25:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1501s)) | Single thread + loop (cooperative yield at `await`) ([37:56](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2276s)) | Language runtime scheduler over OS threads ([1:04:10](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3850s)) |
| **Pause/resume mechanism** | Save/restore registers + IP ([35:36](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2136s)) | Callbacks / state machine ([55:50](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3350s)) | Lightweight pointer switch ([1:08:19](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4099s)) |
| **Memory per task** | ~8 MB virtual / 500 KB–1 MB+ physical stack ([32:46](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1966s)) | Minimal (single stack + closure/state object) ([41:05](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2465s)) | Very small (~100× capacity vs OS threads) ([1:08:40](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4120s)) |
| **CPU-bound parallelism** | **Best** (1 thread/core) ([1:26:58](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5218s)) | **Poor** (blocks whole loop) ([41:25](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2485s)) | **Good** (`GOMAXPROCS` spreads across cores) ([1:06:50](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4010s)) |
| **IO-bound concurrency** | Struggles at 10k+ reqs ([37:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2221s)) | **Excellent** ([40:53](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2453s)) | **Excellent** ([1:06:56](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4016s)) |
| **Code ergonomics** | Sequential/blocking look ([50:30](https://www.youtube.com/watch?v=bs9MEYRTA30&t=3030s)) | Explicit `async`/`await` coloring ([1:15:02](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4502s)) | Sequential/blocking look ([1:09:42](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4182s)) |

## 5. How `async`/`await` Works Under the Hood (State Machines)

Runtimes (JS, Python, Rust, etc.) conceptually compile every `async` function into a **state machine** driven by the event loop across `await` boundaries ([1:10:44](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4244s), [1:12:07](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4327s)).

```javascript
// Source async function
async function fetchUserData(userId) {
  const user = await db.getUser(userId);
  const orders = await db.getOrders(user.id);
  return { user, orders };
}

// Conceptual state machine lowering
function fetchUserData(userId) {
  let state = 0;
  let user, orders;

  function step() {
    switch (state) {
      case 0:
        state = 1;
        return db.getUser(userId).then((res) => { user = res; return step(); });
      case 1:
        state = 2;
        return db.getOrders(user.id).then((res) => { orders = res; return step(); });
      case 2:
        return { user, orders };
    }
  }
  return step();
}
```

- **Why `await` only works inside `async` functions:** `async` signals the compiler/runtime to transform the function body into a resumable state machine ([1:15:02](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4502s)).
- **Why blocking the event loop breaks everything:** If the event loop thread is busy, callbacks can never advance the state machine from `state 0 → 1 → 2` ([1:15:26](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4526s)).

## 6. Concurrency Bugs: Shared State & Race Conditions

The root cause of most concurrency bugs is **shared mutable state** (shared heap/globals) ([1:16:01](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4561s)).

### 6.1 Multi-Threaded Race Condition: Lost Update ([1:16:22](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4582s))

Incrementing `counter = 0` is **not atomic** — it compiles to 3 steps: (1) read into CPU register, (2) add 1, (3) write back.

| Time | Thread A | Thread B | `counter` in Memory |
|---|---|---|---|
| t1 | Read `counter` → `0` | — | `0` |
| t2 | — | Read `counter` → `0` | `0` |
| t3 | Register `0 + 1 = 1` | — | `0` |
| t4 | — | Register `0 + 1 = 1` | `0` |
| t5 | Write `1` → `counter` | — | `1` |
| t6 | — | Write `1` → `counter` | **`1`** (expected `2` — **lost update**) |

### 6.2 Single-Threaded `async`/`await` Race Condition ([1:19:26](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4766s))

**Single-threaded ≠ race-condition-free.** Any `await` yields control mid-operation, allowing another invocation to interleave between check and mutation.

```javascript
let balance = 100;

async function withdraw(amount) {
  if (balance >= amount) {         // 1. Call 1 checks 100 >= 100 (true); yields at await
    await processWithdrawal();     // 2. Call 2 checks 100 >= 100 (true); yields at await
    balance -= amount;             // 3. Call 1 resumes -> balance = 0; Call 2 resumes -> balance = -100!
  }
}
```

### 6.3 Solutions to Race Conditions ([1:23:32](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5012s))

| Mechanism | How It Works | Example |
|---|---|---|
| **Locks / Mutexes (Mutual Exclusion)** | Thread acquires a lock before entering the critical section; all other threads block until the lock is released ([1:23:49](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5029s)). | Python `threading.Lock()` guarding counter increment |
| **Channels (Message Passing)** | Goroutines/tasks avoid mutating shared variables directly; they pass messages over a channel so **one owner** updates state ([1:24:48](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5088s)). | Go channels (`chan`) |
| **Avoid shared mutable state** | Isolate state per request/process or push mutations behind atomic/synchronized boundaries ([29:32](https://www.youtube.com/watch?v=bs9MEYRTA30&t=1772s), [1:16:13](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4573s)). | Process isolation; single-owner state goroutine |

## 7. Quick Decision Rules

- **Web servers, API gateways, microservices making many DB/API/Redis calls (IO-bound):** Prefer **event loops (`async`/`await`)** or **virtual threads / goroutines** over thread-per-request OS threads ([1:26:03](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5163s)).
- **Image/video processing, encryption, ML, heavy number/byte crunching (CPU-bound):** Use **OS threads with multi-core parallelism** — never run heavy CPU work directly on a single-threaded event loop ([41:25](https://www.youtube.com/watch?v=bs9MEYRTA30&t=2485s), [1:26:34](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5194s)).
- **Always check for `await` boundaries:** Read-check-yield-write on shared state causes race conditions even in single-threaded Node.js/Python async code ([1:23:22](https://www.youtube.com/watch?v=bs9MEYRTA30&t=5002s)).
