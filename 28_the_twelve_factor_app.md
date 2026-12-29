---
title: "27. The Twelve-Factor App"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=2_fcv3-XfN4"
video_id: 2_fcv3-XfN4
published: 2026-09-02
duration: "1:33:18"
tags: [twelve-factor, architecture, backend, deployment, devops, cloud-native, containers]
---

# The Twelve-Factor App

> **Core idea:** The Twelve-Factor App is a contract between a backend service and the platform that runs it—12 rules designed to prevent **software erosion** so any machine, platform, or teammate can run, scale, and update the app without surprises ([01:06](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=66s), [10:43](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=643s)).

## Mental Model

```mermaid
graph TD
  App["Twelve-Factor App (Service Contract)"] --> Static["Source & Packaging"]
  App --> Runtime["Runtime & Execution"]
  App --> Ops["Ops & Lifecycle"]

  Static --> F1["I. Codebase (1 repo -> many deploys)"]
  Static --> F2["II. Dependencies (declare + isolate)"]
  Static --> F3["III. Config (external env / secret mgr)"]
  Static --> F4["IV. Backing Services (attached handles)"]
  Static --> F5["V. Build, Release, Run (immutable)"]

  Runtime --> F6["VI. Processes (stateless share-nothing)"]
  Runtime --> F7["VII. Port Binding (self-contained)"]
  Runtime --> F8["VIII. Concurrency (process formation)"]
  Runtime --> F9["IX. Disposability (fast boot + SIGTERM)"]

  Ops --> F10["X. Dev/Prod Parity (shrink 3 gaps)"]
  Ops --> F11["XI. Logs (unbuffered stdout stream)"]
  Ops --> F12["XII. Admin Processes (one-off, same env)"]
```

```mermaid
graph LR
  Git["Git Commit (Factor I)"] --> Build["Build Stage: Code + Manifest (Factors II, V)"]
  Build --> Artifact["Immutable Build Artifact / Image"]
  Cfg["Config + Handles (Factors III, IV)"] --> Release["Release Stage: Build + Config"]
  Artifact --> Release
  Release --> Ledger["Immutable Release ID (append-only)"]
  Ledger --> Web["Web Processes xN (Factors VI, VII, VIII)"]
  Ledger --> Worker["Worker Processes xM (Factors VI, VIII)"]
  Ledger --> Admin["One-Off Admin Process (Factor XII)"]
  Web --> Stdout["Unbuffered stdout (Factor XI)"]
  Worker --> Stdout
  Web -.->|"SIGTERM (Factor IX)"| Exit["Drain & Clean Exit"]
```

## 1. Origin, Scope & Governance

- **Author & Platform:** Co-founder **Adam Wiggins** published `12factor.net` in **2011** from Heroku's experience running one of the first PaaS platforms (code in; platform handles build, config, DB wiring, networking) ([05:04](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=304s), [06:45](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=405s)).
- **Modern adoption:** Docker, Kubernetes, Render, Railway, Fly, Cloud Run, App Runner, Vercel, and Netlify all assume these rules directly or indirectly ([01:42](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=102s)).
- **Scope:** Apps running as network-reachable **services** (web apps, APIs), language/DB/queue-agnostic ([03:37](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=217s)). Excludes desktop/mobile apps and general code-quality rules (DRY, KISS), Kubernetes ops, or microservices design ([04:17](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=257s)).
- **Problem solved — Software Erosion:** Hand-built **"snowflake" servers** (manual OS, runtime, DB, FTP copy, SSH config edits) drift and slowly break with zero code changes (OS patches, shared-host library updates, tribal knowledge leaving) ([07:29](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=449s), [09:14](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=554s), [10:43](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=643s)).
- **Open-source rewrite (Nov 2024):** After being effectively frozen since a small 2017 update, Salesforce-owned Heroku open-sourced the doc under a neutral org with AWS/GCP/community maintainers ([12:05](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=725s), [12:44](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=764s)). Draft on branch `next` keeps all 12 names/mottos, turns each into numbered principles, and separates timeless rules from 2011-era specifics ([13:25](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=805s)).

## 2. Factor I — Codebase

> *One codebase tracked in revision control, many deploys.* ([15:04](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=904s))

- **Core rule:** 1:1 mapping between **codebase** and **app**; every running instance (production, staging, laptop, PR preview) is a **deploy** running a commit from the same repository ([16:17](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=977s)).
- **Code vs. config:** Code is identical across deploys (only commit SHA may differ during rollout); **config** is what differs per deploy ([16:45](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1005s), [18:00](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1080s)).
  - Example: Repo at commit `100` → prod runs `97`, staging runs `99`, laptop runs `100` + 2 unpushed commits. All four are deploys of one codebase ([18:00](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1080s)).
- **Litmus test:** Can you describe every environment strictly as *"this same codebase at commit X"*? ([18:57](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1137s))
- **Two boundaries** ([19:14](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1154s)):
  1. Multiple codebases = a **distributed system**, not one app (each service follows the 12 factors independently).
  2. Two apps sharing code via **copy-paste** = violation; extract a library and pull via a dependency manager (Factor II).
- **Anti-patterns:** Zip folders (`final_v2_really_final.zip`) ([15:50](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=950s)), separate repos for staging vs. prod, same app duplicated in two places.
- **2026 nuance — Monorepos:** Not a violation if 5 apps in one monorepo are treated as 5 logical codebases, each obeying the 12 factors independently. What Factor I bans is the *same app living in two places* ([20:03](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1203s)).

## 3. Factor II — Dependencies

> *Explicitly declare and isolate dependencies.* ([21:14](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1274s))

- **Declare (manifest + lockfile):** A file in the repo lists every library and version so onboarding/builds take one command instead of grepping imports ([21:23](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1283s)).
- **Lockfiles (modern upgrade):** Manifests specify ranges; **lockfiles** pin exact versions of direct *and* transitive dependencies for reproducible builds months/years later ([23:27](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1407s)).

| Ecosystem | Manifest | Lockfile | Classic Isolation Tool |
| --- | --- | --- | --- |
| Node.js | `package.json` | `package-lock.json` | `node_modules` |
| Go | `go.mod` | `go.sum` | module cache |
| Python | `requirements.txt` / `pyproject.toml` | tool lockfile | `virtualenv` |
| Ruby | `Gemfile` | `Gemfile.lock` | `bundle exec` |

- **Isolate (no host leaks):** Ensure the app never falls back to system-wide packages or OS binaries ([24:27](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1467s)):
  - **Library conflict:** App declares `requests==2` in `requirements.txt`, but runs on system Python where another tool installed `requests==1` → imports system copy first ([24:31](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1471s)).
  - **System binary conflict:** Shelling out to ImageMagick: macOS Homebrew installs v7 (`magick`), Ubuntu `apt` installs v6 (`convert`) with breaking flag/default differences ([26:21](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1581s)).
  - Declaring without isolating breaks reproducibility; isolating without declaring breaks setup ([25:13](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1513s)).
- **2026 upgrade — Containers:** Docker images freeze libraries, runtime, system binaries, *and* OS—practically solving Factor II at the image boundary ([27:28](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1648s)).

## 4. Factor III — Config

> *Store config in the environment.* ([28:08](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1688s))

- **Definition:** Everything likely to vary between deploys—DB URLs, Redis URLs, S3/MinIO endpoints, SMTP/email sandbox vs. prod API keys, timeouts, ports ([28:24](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1704s)).
- **Litmus test:** *Could you open-source your codebase right now without compromising a single credential?* If no, config is leaking into code ([29:55](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1795s)).
- **Why env vars (2011):** Easy to change per deploy without touching files, hard to accidentally commit, and **OS-level & language-agnostic** (unlike Java `.properties` or Rails `config/database.yml`) ([30:45](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1845s)).
- **Pattern (Tasker Go example):** Load all 38 settings into one typed config struct with a namespace prefix (`TASKER_SERVER_PORT`, `TASKER_DATABASE_HOST`, etc.); config changes frequently while code reading it barely changes (*separate things with different rates of change*) ([32:05](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=1925s)).
- **Anti-pattern — Named environment files:** Never group config into `config/environments/staging.rb` / `production.rb` or branch on `ENV=staging`. Environments don't scale (e.g., PR preview like staging + custom DB); keep env vars **granular and orthogonal** and compose deploys by setting individual values ([33:32](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2012s)).
- **2026 nuance — Secrets vs. env vars (Diogo Mónica, 2017):** Non-secret config in env vars is the right default, but **env vars leak for high-value secrets** ([34:43](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2083s)):
  - Child processes/subshells inherit the full environment.
  - Crash reporters and debug pages frequently dump the environment.
  - On Linux, `/proc/<pid>/environ` exposes process env vars to authorized readers.
  - **Fix at scale:** Fetch secrets at boot from a **secret manager** (HashiCorp Vault, AWS Parameter Store), hold strictly in memory, rotate periodically, and audit access. (Platform-injected secret env vars are acceptable for solo/tiny teams—still far better than committing to Git.) ([36:16](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2176s))

## 5. Factor IV — Backing Services

> *Treat backing services as attached resources.* ([38:07](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2287s))

- **Definition:** Any service the app consumes over the network—databases (Postgres), caches (Redis), queues, SMTP/email, object storage (S3), third-party APIs (payments) ([38:14](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2294s)).
- **Core rule:** Code makes **zero distinction** between local/self-hosted and managed/third-party services. Attach/detach purely via a **resource handle** (URL + credentials) stored in config (Factor III) ([39:00](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2340s)).
- **Litmus test:** Swap local Postgres for RDS, Neon, PlanetScale, or Supabase with **zero code changes**—only config changes ([40:19](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2419s)).

```text
postgres://<USER>:<PASSWORD>@db.internal:5432/app_db
\______/ \_________________/ \_________/ \__/ \____/
 scheme     credentials          host    port db name
```
([40:58](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2458s))

- **Anti-pattern:** Co-locating app server and DB on the same host or branching code for local vs. cloud providers ([41:43](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2503s)).
- **Aged well:** Considered eccentric in 2011; today it is universal default (RDS/Neon, managed Redis, S3, Resend) ([41:43](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2503s)).

## 6. Factor V — Build, Release, Run

> *Strictly separate build and run stages.* ([43:06](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2586s))

| Stage | Inputs | Output | Mutability |
| --- | --- | --- | --- |
| **Build** ([43:20](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2600s)) | Code at commit SHA + manifest (Factor II) | Compiled binary or app + deps bundle / **Docker image** (NO config) | Immutable |
| **Release** ([44:56](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2696s)) | Build artifact + deploy-specific config (Factor III) | Versioned **release** (`#100`, `#101`, timestamp/ID) | Immutable, append-only ledger |
| **Run** ([45:41](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2741s)) | Exact release | Running process(es) in execution env | Minimal/ephemeral |

- **Two major payoffs:**
  1. **Instant, zero-cost rollbacks:** Every release is append-only and never modified. Example: `#100` (commit 97) → rotate DB password → `#101` (same build, new config) → ship new code → `#102` throws `405` errors → roll back immediately to `#101` in seconds, then debug `#102` calmly offline ([46:07](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2767s), [46:49](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2809s)).
  2. **No prod code drift:** Code enters *only* at build—no SSH hot-patching production directly ([49:13](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2953s)).
- **Modern rewrite update:** Makes **immutability** explicit and mandatory (only implied in 2011) ([49:55](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2995s)).

## 7. Factor VI — Processes

> *Execute the app as one or more stateless processes.* ([50:16](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3016s))

- **Core rule:** **Share-nothing.** Processes must not share memory or local disk, and must expect any request to hit any process and any process to vanish at any moment ([50:16](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3016s)). Persist all durable state in a backing service (Factor IV).
- **Allowed local state:** Single-transaction scratch cache or temp files (download → process → write to DB → discard). Forbidden if *any* future request expects it to exist ([51:28](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3088s)).
- **Anti-pattern — Sticky sessions:** Storing user sessions in RAM, scaling to 3 instances behind a load balancer, then forcing the LB to pin users to one instance ([52:23](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3143s)):
  - Killing an instance logs out its pinned users.
  - Adding an instance receives zero existing users.
  - **Fix:** Store sessions in Redis or Postgres ([54:47](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3287s)).
- **Nuance — WebSockets / real-time:** Holding live sockets in memory breaks strict statelessness; pair with **pub/sub** so any instance can publish events to sockets on other instances. Statelessness is the default—break it only when *the feature itself is the live connection state* ([55:06](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3306s)).
- **Litmus test:** If killing any single instance loses user data, state is in the wrong place ([56:29](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3389s)).

## 8. Factor VII — Port Binding

> *Export services via port binding.* ([57:42](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3462s))

- **2011 problem:** Apps ran as *guests* inside host-managed web servers (PHP inside Apache, Java WAR inside Tomcat), coupling app behavior to host server versions/configs ([57:42](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3462s)).
- **Core rule:** App is **self-contained**—bundles its own HTTP server library (via Factor II manifest), binds a port (e.g., `:8080`, `:4000`), and listens directly ([58:52](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3532s)).
  - Dev: hit `localhost:8080` directly.
  - Prod: routing layer / reverse proxy forwards public hostname to the bound port ([59:55](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3595s)).
- **Bonus:** Any port-bound app can cleanly serve as a **backing service** (Factor IV) for another app ([1:00:07](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3607s)).
- **What aged — Serverless:** AWS Lambda and FaaS do **not** bind a port; the platform invokes an exported handler. The rewrite broadens Factor VII to *"self-contained, exporting its service through a declared interface"* ([1:00:52](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3652s)).

## 9. Factor VIII — Concurrency

> *Scale out via the process model.* ([1:02:09](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3729s))

- **2011 contrast:** Monolithic JVM scaling via huge RAM + internal threads vs. Apache/PHP spawning child processes on demand ([1:02:13](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3733s)).
- **Process types (Unix daemon model):** Split distinct workloads into separate process types so each scales independently ([1:03:42](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3822s)):
  - `web` — HTTP request handling
  - `worker` — heavy background jobs (video encoding, image resizing)
  - `scheduler` — cron / periodic jobs (midnight emails)
- **Process formation math (food delivery example, 500 MB/process):** ([1:04:37](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=3877s))
  - **Combined process:** Lunchtime spike needs 10 web copies → drags 10 worker copies along = **10 GB** (5 GB wasted).
  - **Split formation:** Lunchtime: `web=10, worker=2` = **6 GB**. Nighttime batch jobs: `web=5, worker=20`.
- **Formation syntax:** Declared as type + count in a `Procfile` or Kubernetes `replicas: N` ([1:06:44](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4004s)).
- **In-process concurrency is fine:** Threads, goroutines, and Node event loops are allowed *inside* a process—the **unit of horizontal scale** must be the share-nothing process ([1:07:20](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4040s)).
- **Never daemonize or write PID files:** Run in the foreground; lifecycle management belongs to the platform/orchestrator (Kubernetes, systemd, Overmind) ([1:08:15](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4095s)).
- **2026 status:** So deeply absorbed by orchestrators that you rarely think about it unless deploying directly via `systemd` ([1:09:05](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4145s)).

## 10. Factor IX — Disposability

> *Maximize robustness with fast startup and graceful shutdown.* ([1:10:00](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4200s))

- **Why death is normal:** Deploying 5×/week across 10 instances = 50 stops + 50 starts from deploys alone, before autoscaling or rescheduling ([1:11:11](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4271s)).
- **Fast startup (a few seconds):** 60s boot × 10 instances = 10-minute rolling deploy and 1-minute lag on autoscaler spikes; 2s boot makes restarts negligible ([1:11:55](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4315s)).
- **Graceful shutdown on `SIGTERM` (~30s grace window):**
  - **Web process:** Stop accepting new requests → finish in-flight requests → close resources → clean exit ([1:12:38](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4358s)).
  - **Worker process:** Return current job back to the queue cleanly (don't discard it). Requires **re-entrancy** via DB transactions or **idempotent** operations so reprocessing leaves no dirty state or duplicates ([1:14:06](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4446s)).
- **Sudden death & crash-only design:** OOM kills and hardware faults send **no warning** (`SIGTERM` is the polite case). Design so processes can die mid-instruction and recover cleanly—if you survive crashes, the crash path *is* your shutdown path ([1:15:29](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4529s), [1:16:33](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4593s)).

## 11. Factor X — Dev/Prod Parity

> *Keep development, staging, and production as similar as possible.* ([1:16:48](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4608s))

| Gap | Traditional App | Twelve-Factor App |
| --- | --- | --- |
| **Time gap** ([1:17:02](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4622s)) | Code ships weekly/bi-weekly in big batches | Ships every few hours (continuous deployment) |
| **Personnel gap** ([1:17:30](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4650s)) | Devs write; ops deploys & watches errors | Same devs write, deploy, and inspect prod logs |
| **Tools gap** ([1:17:47](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4667s)) | Lightweight substitutes on laptop vs. prod stack | Identical backing services across dev/staging/prod |

- **Classic trap — SQLite in dev, Postgres in prod:** ORMs (Drizzle, Prisma, GORM, SQLAlchemy) hide DB differences until silent behavioral bugs hit prod ([1:19:16](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4756s)):
  - **Example:** `LIKE` is **case-sensitive** in Postgres (needs `ILIKE`), but **case-insensitive** for ASCII in SQLite—zero errors, silently wrong search results in prod ([1:20:36](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4836s)).
- **Modern rule:** Run identical backing services locally via Docker Compose—one command removes any excuse ([1:21:45](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4905s)).
- **2026 nuance — Proprietary managed services:** Services like AWS DynamoDB cannot run natively on a laptop; emulators (e.g., **LocalStack**) approximate documented behavior, not the exact engine. Accept the gap pragmatically when managed-service benefits (scaling, ops cost) outweigh parity loss ([1:22:04](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=4924s)).

## 12. Factor XI — Logs

> *Treat logs as event streams.* ([1:24:04](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5044s))

- **Core mental model:** A log is **not a file**—it is a time-ordered, infinite stream of events with no beginning or end. A file is just one possible sink ([1:24:07](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5047s)).
- **Strict rule:** Write all log events **unbuffered to `stdout`**. The app must **never** manage log file paths, rotation, routing, or storage ([1:25:32](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5132s)).
- **Why this division wins** ([1:26:25](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5185s)):
  - **Zero code changes across deploys:** Platform/config decides the sink (2011: `syslog`; modern: Loki, Datadog).
  - **Composable streams:** Dev reads live in terminal; container runtimes stamp events with process ID; prod orchestrators merge streams from all instances into one time-ordered stream ([1:27:14](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5234s)).
- **2026 addition — Observability:** 2011 predated widespread **metrics and traces**; treat them as modern additions alongside `stdout` logs rather than limits of the factor ([1:28:50](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5330s)).

## 13. Factor XII — Admin Processes

> *Run admin/management tasks as one-off processes.* ([1:29:27](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5367s))

- **Examples:** Database migrations (run before app start, then exit) and one-off data-fix/auto-archive scripts ([1:29:46](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5386s), [1:31:31](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5491s)).
- **Strict rule:** Run against an **identical environment** to regular long-running processes—same codebase/commit, same config, same dependency isolation, shipped alongside app code ([1:30:20](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5420s)).
- **Anti-pattern:** SSHing into prod to run ad-hoc `UPDATE`/`DELETE` SQL with no code review, record, or audit logs—guaranteed prod drift ([1:30:52](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5452s)).

## 14. Live Formation Demo (Tasker Go Backend)

Demonstrates Factors VIII, IX, XI, and XII together ([1:31:45](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5505s)):
- **Formation:** `Procfile` declares the `web` process type; **Overmind** manages the process formation.
- **Startup order:** Schema check → background job server → port binding → streaming logs to `stdout`.
- **One-off admin task:** Second pane executes an auto-archive task using the same code, config, and environment, then exits ([1:32:52](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5572s)).
- **Graceful shutdown (`Ctrl-C`):** Closes DB connection pool → waits for active job workers to finish → clean exit ([1:33:04](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=5584s)).

## 15. Scorecard: What Aged Well vs. Evolved

| Factor | 2026 Status | Key Modern Evolution |
| --- | --- | --- |
| I. Codebase | Timeless | Monorepos allowed if each app obeys 1:1 logical codebase |
| II. Dependencies | Solved by default | Lockfiles + Docker images freeze OS, binaries & libs |
| III. Config | Split rule | Env vars for config; **secret managers** (Vault/Parameter Store) for secrets |
| IV. Backing Services | Aged brilliantly | Managed services (RDS/Neon, Redis, S3, Resend) are the norm |
| V. Build, Release, Run | Timeless | Release **immutability** made mandatory in `next` rewrite |
| VI. Processes | Default (rare exception) | WebSockets/real-time keep socket state + pub/sub fan-out |
| VII. Port Binding | Partially aged | Rewrite covers **serverless** (exported handler, no port) |
| VIII. Concurrency | Absorbed | Orchestrators (Kubernetes) enforce declared formations |
| IX. Disposability | Timeless | Essential for rolling deploys, autoscaling & crash-only OOM kills |
| X. Dev/Prod Parity | Nuanced | Docker closes most gaps; proprietary cloud (DynamoDB/LocalStack) forces trade-offs |
| XI. Logs | Extended | Add **metrics & traces** alongside unbuffered `stdout` |
| XII. Admin Processes | Timeless | Versioned migrations & reviewed one-off jobs replace SSH edits |
