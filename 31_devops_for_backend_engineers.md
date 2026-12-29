---
title: "30. DevOps for backend engineers"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=_E8X5RIJfQ4"
video_id: _E8X5RIJfQ4
published: 2026-09-10
duration: "1:48:25"
tags: [devops, ci-cd, docker, containers, kubernetes, gitops, terraform, iac, slo, sre, supply-chain]
---

# DevOps for Backend Engineers

> **Core idea:** DevOps is the end-to-end journey from a local commit to a live, reachable, self-healing production service — achieved by making deployments **small, cheap, and boring** so speed and stability reinforce each other rather than compete. [00:40](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=40s) [05:50](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=350s)

## Mental Model

```mermaid
graph TD
    A["DevOps System"] --> B["Deliver (CI/CD)"]
    A --> C["Package (Containers)"]
    A --> D["Run & Scale (Hosting)"]
    A --> E["Provision (IaC)"]
    A --> F["Operate & Secure"]

    B --> B1["Trunk-Based Git + CI"]
    B --> B2["Pipelines + OIDC"]
    B --> B3["CD vs Continuous Deploy"]

    C --> C1["Namespaces + cgroups + OverlayFS"]
    C --> C2["Dockerfile + Multi-Stage Builds"]
    C --> C3["OCI Registry + dockerd/containerd/runc"]

    D --> D1["Single Host (systemd + Caddy/TLS)"]
    D --> D2["Multi-Host SSH (Kamal)"]
    D --> D3["Kubernetes + GitOps (Argo CD/Flux)"]

    E --> E1["Terraform/OpenTofu (State + Drift)"]
    E --> E2["Ansible (Config) + Packer (Images)"]

    F --> F1["SLI / SLO / SLA + Error Budget"]
    F --> F2["On-Call + Incident Response + Postmortems"]
    F --> F3["Chaos Engineering + Supply Chain"]
```

```mermaid
flowchart LR
    C["Commit to main"] --> CI["CI Pipeline (Test + Build)"]
    CI --> SCAN["Image Build + CVE Scan"]
    SCAN --> REG["OCI Registry (SHA Digest)"]
    CI -. "OIDC Short-Lived Token" .-> CLOUD["Cloud IAM"]
    REG --> GO["GitOps PR (Bump Digest)"]
    GO --> K8S["Argo CD / Flux Reconcile"]
    K8S --> RUN["Zero-Downtime Rollout"]
    RUN --> OBS["SLI/SLO Monitor + On-Call"]
```

---

## 1. Why DevOps Exists & DORA Metrics

- **Structural conflict (pre-DevOps):** Devs are measured on feature velocity (want *more* deploys); Ops/Infra is measured on uptime (want *fewer* deploys because every deploy adds entropy). Result: blame loops ("code vs infra") and delayed batch releases (weekly/biweekly). [01:45](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=105s) [03:19](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=199s)
- **DevOps fixes:**
  - **Automate infra as code** instead of manual server setup; co-locate infra config with app code in Git. [04:24](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=264s)
  - **One-step build & one-step deploy** (single command/merge/button) instead of multi-hour checklists. [04:47](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=287s) [05:58](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=358s)
  - **Feature flags** to toggle features centrally without redeploying. [05:02](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=302s)
  - **Shared observability** (logs, metrics, alerts visible to devs, not siloed in Ops). [05:16](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=316s)

### The Four DORA Metrics [06:39](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=399s)

| Metric | Dimension | Definition | Top Group (~20%, 2024) | Bottom Group (2024) |
| :--- | :--- | :--- | :--- | :--- |
| **Change lead time** | Speed | Time from commit merge → live in production | **< 1 day** | Months |
| **Deployment frequency** | Speed | How often code deploys to production | **On demand** | **1–6 months** |
| **Change failure rate** | Stability | % of deployments causing production failure | **~5%** | **~40%** |
| **Failed deployment recovery** | Stability | Time to recover after a failed deploy | **< 1 hour** | **~1 week** |

- **Speed and stability are NOT a trade-off:** Top performers ship more *and* break less. Monthly batch deploys bundle ~200 commits from 10–20 devs (stale context, hard to bisect, big risky hotfix). Per-commit deploys isolate 1 fresh change (instant root cause, fast fix). [08:45](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=525s) [09:37](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=577s)
- **Rule of thumb:** Make deployments as **frequent** and as **small** as possible. [11:05](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=665s)

---

## 2. Continuous Integration & Git Branching

- **CI is a practice, not a server:** Every developer merges into one shared branch **at least once a day**, verified by an automated build + full test suite. The CI server only enforces checks; it cannot force developers to merge frequently. [11:34](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=694s)
- **Why daily merges:** 3-week feature branches drift into hours of risky merge conflicts; 1-day deltas resolve in minutes while context is fresh. [12:22](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=742s)

| Branching Model | Structure | Best For | Trade-Off / Pitfall |
| :--- | :--- | :--- | :--- |
| **Git-Flow** [13:53](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=833s) | `develop`, `release`, `hotfix`, `main`/`master` | Installed/versioned software (desktop/mobile needing v2 + v3 simultaneously) | Author advised *against* it for continuously shipped web apps; unnecessary overhead for single-version backends |
| **Trunk-Based Development** [15:02](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=902s) | Single `main` + short-lived feature branches (1–2 days, deleted after merge) | Web apps & backend APIs (one live version) | Multi-week features must merge behind **feature flags** so incomplete code stays hidden in prod |

---

## 3. Builds, Pipelines, GitHub Actions & Secrets

### Reproducible Builds & Artifacts [15:50](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=950s)
- A **build** transforms source code → runnable **artifact/binary/executable** (compiles, fetches deps, packages).
- **Reproducibility rule (12-Factor):** Never depend on ambient machine installs. Declare exact compiler/runtime version + lockfile so identical inputs yield **byte-identical** outputs.
  - **Go:** Pinned Go version + committed `go.sum` → `go build` [17:03](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1023s)
  - **Node.js:** Committed `package-lock.json` → `npm ci` [17:33](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1053s)
- **Version stamping:** Backends are for HTTP clients, not library consumers — skip SemVer (`major.minor.patch`: breaking / backward-compat feature / bug fix) for deploys. Stamp the **Git commit hash** (+ optional build ID) into the artifact, container image tag, and `/health` or info endpoint to verify what is live. [24:18](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1458s)

### Deployment Pipeline Stages [18:19](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1099s)
- Arrange **fast/cheap → slow/expensive** so failures abort early (fail fast):
  1. **Stage 1 (fast, minutes):** Compile + unit tests (immediate feedback on failure).
  2. **Stage 2 (slower):** Integration tests with real DBs, staging deploy, optional manual checks.
  3. **Stage 3 (final):** Production release.

### GitHub Actions — 5 Core Primitives [19:23](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1163s)

| Term | Meaning |
| :--- | :--- |
| **Workflow** | YAML file in `.github/workflows/` defining triggers and execution |
| **Event** | Trigger: `push`, `pull_request`, schedule, or manual click |
| **Job** | Set of steps executing on one machine (runs in parallel or chained with dependencies) |
| **Runner** | Fresh ephemeral VM per job (GitHub-hosted or self-hosted); always assume clean state → start with `checkout` |
| **Step** | Individual shell command or action inside a job |

### Pipeline-to-Cloud Auth: Static Secrets vs OIDC [21:45](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1305s)

| Approach | Mechanism | Risk / Advantage |
| :--- | :--- | :--- |
| **Repository Secrets** | Static long-lived API keys/credentials stored in VCS | Masked in logs, but accessible by *every* job; a leak grants cloud access until rotated |
| **OIDC (OpenID Connect)** *(preferred)* | GitHub IdP issues short-lived signed JWT claiming `(repo, branch, workflow)` → AWS verifies signature + trust policy → returns temporary creds | Creds expire immediately when the job finishes; no permanent keys stored in GitHub |

```mermaid
sequenceDiagram
    participant GH as GitHub Actions Job
    participant IdP as GitHub OIDC Provider
    participant AWS as Cloud IAM (e.g., AWS)
    GH->>IdP: Request token for job
    IdP-->>GH: Signed JWT (repo, branch, workflow)
    GH->>AWS: Exchange JWT for credentials
    AWS->>AWS: Verify signature & trust claims (e.g., main branch)
    AWS-->>GH: Short-lived credentials (expire after job)
```

---

## 4. Containers: Kernel Mechanics & Internals

- **Problem solved:** "Works on my laptop" — mismatched libc/system libs, CA cert stores, tzdata, or runtime versions (e.g., local Node 22 vs server Node 18). Solution: ship code **+ runtime + libs + files + exact versions** as one unit. [26:26](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1586s)
- **Container ≠ small VM:** [28:22](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1702s)

| Property | Virtual Machine (VM) | Container |
| :--- | :--- | :--- |
| **Isolation boundary** | Partitioned hardware + virtual disks | Host kernel features on an ordinary Linux process |
| **Kernel** | Own full guest OS kernel | **Shared host OS kernel** (visible in host `ps`/`pstree`) |
| **Security isolation** | Very strong | Weaker than VM (shared kernel attack surface) |
| **Footprint & boot** | GBs RAM, own disk, slow boot | Lightweight, fast startup |

### Three Linux Kernel Primitives [31:10](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1870s)

#### 1. Namespaces — control what a process can *see* [31:19](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=1879s)
- Wraps global OS resources so a process sees its own isolated copy.
- **8 Linux namespaces:** `PID` (own process tree starting at PID 1), `mount` (own mount table/rootfs), `network` (own interfaces/ports/routing — two containers can both bind `:80`), `UTS` (hostname), `IPC`, `user`, `cgroup`, `time`.
- **3 system calls:**
  - `clone()` — spawn new child process inside new namespaces (via flags).
  - `unshare()` — move calling process into new namespaces.
  - `setns()` — join an existing namespace.
- **Minimal container from scratch (Liz Rice's ~76-line Go demo):** Parent calls `clone` with `NEWUTS | NEWPID | NEWNS` and re-execs itself as `"child"` → child sets hostname, `chroot`s into Ubuntu rootfs, mounts fresh `/proc` (so `ps` reads the new PID namespace), and execs shell. Inside: hostname is `container`, PID 1 is itself. On host: `pstree` shows the real host PID. [34:04](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2044s)

#### 2. cgroups (Control Groups) — control how much a process can *use* [36:47](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2207s)
- Exposed as virtual filesystem at `/sys/fs/cgroup`; each subdirectory is a group containing plain files:
  - `cgroup.procs` — write a PID to enroll it in the group.
  - `memory.max` — hard memory ceiling (exceeding triggers kernel OOM killer → **`OOMKilled`**).
  - `cpu.max` — CPU quota limit.
  - `pids.max` — max process count.
- When Kubernetes sets a 512 MB memory limit, `kubelet` literally writes that byte count into `memory.max`. [37:31](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2251s)

#### 3. Layered Filesystem (`OverlayFS`) — share immutable base files [38:18](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2298s)
- **Layer** = tarball/diff of filesystem changes (adds, edits, deletes).
- **OverlayFS** stacks read-only **lower directories** + one thin writable **upper directory** into a single merged view:
  - Reads return the topmost layer containing the file.
  - Writes **copy-up** the file into the upper layer (lower layers never mutate).
- **Consequences:** 10 containers from the same image share all lower layers. Stopping a container destroys its upper layer → **disposable filesystem** (persist state externally). [39:47](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2387s)

---

## 5. Images, Dockerfiles, Registries & OCI Runtime Stack

### Image Structure = 3 Documents + Set of Blobs [40:26](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2426s)
- **Layer blobs:** Binary tarballs addressed by **SHA-256 digest** of bytes → deduplicated across images.
- **Config JSON:** Ordered layer list + runtime defaults (`CMD`, `ENV`, `WORKDIR`, ports).
- **Manifest JSON:** Pointers to config + each layer (size, SHA-256 digest).
- **Image identity:** SHA-256 digest of the manifest. Tags (e.g., `ubuntu:24.04`, `myapp:v2.3.1`) are mutable pointers to digests. Mental model: *Git commit for a filesystem*. [41:57](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2517s)

### Dockerfile Caching & Multi-Stage Builds [43:32](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2612s)
- Each filesystem-modifying instruction (`FROM`, `COPY`, `RUN`) creates a cached layer.
- **Top-down invalidation:** Cache hits until the *first* instruction whose inputs change; everything *below* rebuilds.
- **Golden ordering rule:** Copy dependency manifests (`go.mod`, `package.json`, `Cargo.toml`, `requirements.txt`) → install deps → copy source tree *last*. Code changes 100×/day without busting the dep cache. [44:30](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2670s)
- **Multi-stage builds** (compiled langs like Go/Rust): Stage 1 holds compiler + builds binary; Stage 2 starts from tiny base image and `COPY`s only the compiled binary → drops compile-time toolchain and shrinks image size drastically. [45:33](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2733s)
- **Buildpacks / Nixpacks:** PaaS tools (Render, Railway) auto-detect language from manifest files and build optimized images with no Dockerfile. [52:50](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3170s)

### Container Registry (Push/Pull by Digest) [46:31](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2791s)
- HTTP server storing **blobs** (by digest) and **manifests** (by tag or digest) — decouples build machine from runtime machine.
- **Push:** Upload only layer blobs registry lacks → config → manifest.
- **Pull:** Fetch manifest → read layer digests → download only missing layers (small code updates pull in seconds).
- Examples: Docker Hub, GHCR (GitHub), AWS ECR, GCP, Azure, or self-hosted container registry. [48:41](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2921s)

### Runtime Call Chain & OCI Standard [48:57](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=2937s)

```text
docker CLI (client)
  └─(socket)─► dockerd (daemon)
                 └─► containerd (image/lifecycle manager)
                       └─► runc (executes clone/unshare, cgroups, chroot, exec)
                             └─► exits; leaves tiny shim as parent

Kubernetes skips dockerd: kubelet ──(CRI)──► containerd ──► runc
```

- **OCI (Open Container Initiative)** standardizes 3 specs: (1) image layout, (2) runtime execution spec, (3) registry HTTP API → Docker-built images run on Docker-free Kubernetes clusters. [50:20](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3020s)

### Production Image Checklist [51:20](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3080s)
- **Small:** Fewer files = fewer CVEs to patch & faster pulls.
- **Single process:** Run only the backend service (no init system, no cron).
- **Non-root:** Run as unprivileged user to limit blast radius on escape.
- **Pinned:** Explicit base image version/digest — **never `:latest`**.
- **Scanned:** Match image package list against known CVE databases in CI.

---

## 6. Hosting Ladder: Single Host → Kamal → Kubernetes

### Single Linux Machine — 3 Core Jobs [54:00](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3240s)
1. **Process supervision (`systemd`):** Init system starts service at boot (`ExecStart=docker run ...`), specifies user, sets restart-on-failure with delay, and routes stdout → journal (inspect via `journalctl -u <unit>`). [54:52](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3292s)
2. **Reverse proxy (`Nginx` / `Caddy`):** Firewall exposes only ports `80`/`443`; domain DNS resolves to host IP; proxy terminates TLS and forwards to container port. [55:32](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3332s)
3. **Centralized readable logs:** Captured off stdout so operators can inspect failures.

#### Automated TLS via ACME & Let's Encrypt [56:08](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3368s)
- ACME client generates key → requests cert for domain → CA issues challenge (serve token on HTTP port `80` or DNS record) → CA validates from multiple vantage points → signs **90-day cert**.
- **Short lifetime by design:** Auto-renews at **60 days**; stolen keys expire quickly. **Caddy** embeds ACME natively (give it a domain name, TLS auto-provisions/renews). [57:35](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3455s)

### Multi-Host Without Kubernetes: Kamal [58:56](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3536s)
- Horizontal scaling across multiple VMs makes manual restarts error-prone. **Kamal** automates zero-downtime deploys over **SSH**:
  1. Connects to each host via SSH, installs Docker if missing, logs into registry.
  2. Builds + pushes image → pulls new image on each host.
  3. Starts new container alongside old → polls unauthenticated `/health` or `/status` until `200 OK`.
  4. Flips reverse proxy traffic to new container → stops old container.

### Snowflakes vs Immutable Infrastructure [1:00:59](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3659s)
- **Snowflake server:** Hand-maintained, patched via SSH — drifts uniquely until only 1–2 engineers know how it works (massive bus-factor risk).
- **Immutable infrastructure:** Never modify a running server/container in place. Change code → rebuild → replace old instance with new. Containers make replacement cheap and fast.

### Hosting Ladder — Start Small, Earn Complexity [1:15:45](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4545s)

| Stage | Stack | When to Use |
| :--- | :--- | :--- |
| **1. Simplest** | Single VM (`systemd` + Caddy or Docker Compose) or PaaS | Early stage, low ops budget, small team |
| **2. Multi-host** | Multiple VMs + **Kamal** | Horizontal scaling needed without cluster overhead |
| **3. Orchestrated** | **Kubernetes** (+ GitOps) | Large fleets, multi-team scheduling, autoscaling, self-healing earned by scale |

---

## 7. Kubernetes: Architecture, Primitives, Rollouts & Probes

- **Declarative control loop:** Specify *desired end state* (not imperative steps). **Controllers** continuously diff *desired* vs *actual* state and reconcile (e.g., desired=3, actual=2 → start 1). [1:04:43](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3883s)

### Cluster Components [1:05:39](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3939s)

| Layer | Component | Role |
| :--- | :--- | :--- |
| **Control Plane** | **API Server** | Front door; *only* component talking to `etcd` |
| **Control Plane** | **etcd** | Distributed key-value store holding desired cluster state |
| **Control Plane** | **Scheduler** | Controller that assigns new pods to nodes |
| **Control Plane** | **Controller Manager** | Runs built-in reconciliation loops |
| **Node** | **kubelet** | Primary node agent; asks API server what to run, manages containers via CRI |
| **Node** | **kube-proxy** | Programs node networking rules for Services |

### Core Workload & Networking Objects [1:06:17](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=3977s)

| Object | Purpose | Key Detail |
| :--- | :--- | :--- |
| **Pod** | Smallest schedulable unit (1+ containers sharing network namespace & volumes) | Ephemeral, unique IP (no port conflicts); used for main app + optional helper (log shipper, localhost proxy); grouped via **labels** (`app=api`) |
| **ReplicaSet** | Ensures `N` healthy pods matching template | Managed by Deployment — rarely touched directly |
| **Deployment** | Owns ReplicaSets; orchestrates versioned rollouts/rollbacks | Keeps old ReplicaSet at `0` replicas for instant rollback |
| **Service** | Stable virtual IP + internal DNS name routing to pods via label selector | Shields callers from constantly changing pod IPs |
| **Ingress / Gateway API** | External HTTP routing: maps hostname + path → Service | Programs cloud load balancer (`Gateway API` is newer replacement for `Ingress`) |
| **ConfigMap** | Non-sensitive key-value config mounted as env vars or files | Fine if readable |
| **Secret** | Sensitive creds/API keys (similar shape to ConfigMap) | Mounted only into pods that explicitly request them |

- **Resource requests vs limits:** `requests` = capacity reserved during scheduling; `limits` = hard cgroup ceiling (`memory.max` → `OOMKilled` + kubelet restart; `cpu.max` → CPU quota). [1:09:59](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4199s)
- **Scaling:** Manual (change `replicas` count) or **HPA (Horizontal Pod Autoscaler)** (auto-adjusts replica count between min/max based on average CPU target). [1:14:45](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4485s)

### Rolling Update Mechanics [1:10:44](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4244s)
- **Bounds (both default `25%`):**
  - `maxSurge` — max pods allowed *above* desired count during rollout.
  - `maxUnavailable` — max pods allowed *below* desired count during rollout.
- Example (3 replicas, defaults): scale new ReplicaSet +1 → wait until **ready** → scale old ReplicaSet −1 → repeat until new=3, old=0. A broken image stalls the rollout instead of taking the service down.

### Probes — Three Checks Run by `kubelet` [1:12:41](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4361s)

| Probe | Question Answered | On Failure | Rule |
| :--- | :--- | :--- | :--- |
| **Readiness** | Can this pod receive traffic right now? | Removed from Service endpoints (*no restart*) | Return `200` on `/health` when ready to serve |
| **Liveness** | Is the process alive or deadlocked? | `kubelet` **kills & restarts** container | Check only if process is stuck |
| **Startup** | Has a slow-starting app finished booting? | Blocks readiness & liveness until passing | Protects slow startup from premature kills |

> **Classic outage trap:** Wiring a **liveness** probe to a DB query. When the DB slows down, probes time out → `kubelet` restarts healthy pods in waves → restart storm hammers the DB even harder. Keep liveness self-contained. [1:14:15](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4455s)

---

## 8. Delivery Modes, Deployment Strategies & GitOps

### Continuous Delivery vs Continuous Deployment [1:16:28](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4588s)
- **Continuous Delivery (technical property):** Every commit passes the full pipeline and stays in an always-deployable state; a human clicks a button to release.
- **Continuous Deployment (business/product decision):** Removes the button — every green commit auto-deploys to prod multiple times/day.
- **Dependency:** Teams may practice Continuous Delivery with weekly releases (compliance/changelogs), but *cannot* do Continuous Deployment without Continuous Delivery first.

### Deployment Strategy Matrix [1:17:54](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4674s)

| Strategy | How It Works | Zero Downtime? | Single Version at Once? | Cost / Trade-Off |
| :--- | :--- | :--- | :--- | :--- |
| **Recreate** | Stop all old → start all new | **No** (gap = 5xx/blank pages) | Yes | Simplest; causes outage |
| **Rolling Update** *(K8s default)* | Replace pods incrementally gated by readiness probe | **Yes** | **No** (v1 + v2 overlap) | Requires backward-compatible v1/v2 coexistence |
| **Blue-Green** | Two full prod envs (`blue` live, `green` idle); test `green` → flip router | **Yes** | **Yes** | **2× infra cost** while both run; instant rollback by flipping back |
| **Canary** | Deploy new version to 1 of 10 pods (10% traffic); compare error/latency metrics → ramp 20→50→75→100% | **Yes** | No | Limits blast radius; revert traffic if metrics degrade |
| **Progressive Delivery** | Automated controller drives canary ramp + auto-rollback from live metrics | **Yes** | No | Removes manual metric-watching |

### GitOps (Pull-Based Cluster Sync) [1:21:40](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4900s)
- **Three rules:** (1) Declarative desired state lives in Git (versioned, reviewed, reversible); (2) In-cluster agent (**Argo CD** or **Flux**) pulls from Git and reconciles; (3) Manual out-of-band cluster edits are detected and auto-reverted → Git is single source of truth.
- **Security win:** Deploy = PR updating the image SHA digest. CI **never holds cluster credentials** — it only pushes images and opens a PR.

### Environments [1:23:51](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5031s)
- `dev`, `staging`, `prod` run the **same image** with different configs.
- **Preview environment:** Ephemeral live env spun up per PR and destroyed on merge/close.
- **Promotion:** Moving the *exact same built artifact* across environments (often gated by human approval).

---

## 9. Infrastructure as Code (IaC) & Terraform

- **The 1-hour rebuild test:** Could you recreate an identical cloud account (VPCs, VMs, LBs, DNS, security groups) in < 1 hour without the original author? Manual click-ops fails; **IaC** makes infra declarative, repeatable, and Git-versioned. [1:25:29](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5129s)

| IaC Category | Responsibility | Primary Tool(s) |
| :--- | :--- | :--- |
| **Provisioning** | Create machines, networks, cloud resources via provider APIs | **Terraform** / **OpenTofu** (open-source fork) |
| **Configuration Management** | Install/configure software on existing machines via script/file | **Ansible** |
| **Image Baking** | Pre-build VM images with everything installed at boot | **Packer** (+ **cloud-init** for first-boot scripts) |

### Terraform Workflow, State & Drift [1:27:42](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5262s)
- **Workflow:** Write resource blocks → `terraform plan` (review API diff) → approve → `terraform apply` (creates/updates/deletes cloud resources).
- **State file rules:** Maps code blocks ↔ cloud resource IDs. [1:29:26](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5366s)
  1. **Never lose it:** Lost state = Terraform assumes zero infra exists and plans to recreate everything.
  2. **Remote store + locking:** Concurrent local runs overwrite each other.
  3. **Encrypt & NEVER commit to Git:** State stores full resource attributes, **including secrets**.
- **Drift:** Manual console/CLI edits diverge from code (e.g., opening port `22` via CLI). Next `terraform plan` treats the unlisted rule as unauthorized and reverts/closes it on `apply` because code + state are the source of truth. [1:31:01](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5461s)

---

## 10. Reliability: SLIs/SLOs/SLAs, Incidents & Postmortems

### Reliability Hierarchy [1:32:47](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5567s)

| Term | Definition | Example |
| :--- | :--- | :--- |
| **SLI** *(Indicator)* | User-facing measurement (not purely internal) | % successful requests; % responding < 300 ms |
| **SLO** *(Objective)* | Target for an SLI over a **time window** | `99.9%` success over last 30 days |
| **SLA** *(Agreement)* | External contract with financial/credit penalty if SLO is breached | Refund/plan extension if monthly availability < `99.9%` |

### Availability Nines & Error Budgets [1:34:52](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5692s)
- Each added `9` cuts allowed downtime by **10×**:
  - **`99.9%`** (three nines) → **~43 min/month** (`0.1%` error budget).
  - **`99.99%`** (four nines) → **~4.5 min/month** / **~52 min/year**.
- **Error budget rule:** Reserve budget for deploys, experiments, and migrations. Budget remaining → ship fast. Budget exhausted (e.g., day 23) → **freeze feature deploys** until window resets; spend 100% effort on reliability. [1:35:48](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5748s)

### On-Call, Incident Response & Postmortems [1:37:00](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=5820s)
- **On-call rotation:** Weekly **primary** + **backup** responder receiving urgent mobile pages triggered by SLI/SLO or threshold alerts.
- **Incident roles (when outage hits):**
  - **Incident Commander:** Coordinates high-level response (does *not* touch code).
  - **Responder(s)/Engineers:** Focus solely on fixing without communication distractions.
  - **Communicator:** Updates public status page + internal leadership.
- **Outage priority #1:** **Stop the bleeding first** (rollback deploy, flip feature flag off). Root-cause investigation comes *after* service restoration. [1:40:44](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6044s)
- **Postmortem contents:** Minute-by-minute timeline (symptoms, attempts, outcomes), user impact %, confirmed root cause, concrete prevention action items (e.g., Cloudflare outage: DB permission change → duplicate query rows → config file doubled → hit hardcoded size limit). [1:41:13](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6073s)
- **Blameless culture:** Never name/blame individuals; blame **systems**. If people fear blame, you never learn *why* the wrong command looked right — making repeats inevitable. [1:42:27](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6147s)

### Operating Principles & Chaos Engineering [1:43:20](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6200s)
- **Design for failure:** Assume every host and dependency *will* fail.
- **Keep deploys simple** (code/config, not manual steps) and **change one thing at a time** for instant attribution.
- **Chaos engineering:** Inject controlled failures in prod during business hours (kill a pod to verify ReplicaSet recovery, drain a node, inject dependency latency to test timeouts) so you learn defenses work *before* a real outage. [1:44:04](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6244s)

---

## 11. Software Supply Chain Security

- Your container contains far more external code (base OS image, runtime, transitive packages) than your own code. [1:45:14](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6314s)
- **Two common supply-chain failures:**
  1. **Disappeared/mutated dependency:** Upstream package yanked or altered breaks thousands of builds.
  2. **Poisoned dependency (backdoor):** e.g., **2024 `xz` backdoor** — malicious code injected into the *release tarball*, not the Git source repo, bypassing code reviewers. [1:46:07](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6367s)
- **Mitigations:** Pin exact versions/digests in every Dockerfile and manifest (never `:latest`) + run automated CVE scanners against public vulnerability DBs on every build. [1:46:28](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=6388s)
