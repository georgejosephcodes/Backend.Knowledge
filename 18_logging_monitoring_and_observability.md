---
title: "18. Logging, Monitoring and Observability"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=5PEuwgLOQQM"
video_id: 5PEuwgLOQQM
published: 2025-07-26
duration: "39:51"
tags: [observability, logging, monitoring, metrics, tracing, opentelemetry, go, new-relic, grafana]
---

# Logging, Monitoring, and Observability

> **Core idea:** Distributed backends need a spectrum of practices — not rigid all-or-nothing rules — combining **logs** (what happened), **metrics** (trends and thresholds), and **traces** (request path across layers) so systems move from *alerting that something broke* to *pinpointing what and where it broke* ([00:19](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=19s), [08:29](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=509s), [38:01](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2281s)).

## Mental Model

```mermaid
graph TD
    OBS["Observability (Infer internal state from external outputs)"]
    OBS --> L["Logs (Discrete event records + metadata)"]
    OBS --> M["Metrics (Numeric aggregations over time)"]
    OBS --> T["Traces (End-to-end request transactions)"]

    L --> L1["Levels: debug / info / warn / error / fatal"]
    L --> L2["Format: Console text (dev) vs JSON (prod)"]

    M --> M1["Infra & runtime: CPU, memory, GC, DB pool"]
    M --> M2["App & business: throughput, latency, error rate, items created"]

    T --> T1["Middleware creates transaction + context"]
    T --> T2["Spans/segments: handler -> validation -> service -> repo -> DB"]
```

```mermaid
graph LR
    A["Threshold Breach (e.g., error rate > 80%)"] --> B["Alert (Slack webhook)"]
    B --> C["Metrics Dashboard (Quantify spike & time window)"]
    C --> D["Correlated Logs (Filter failed event metadata)"]
    D --> E["Linked Trace (Inspect exact failing layer & span)"]
```

---

## 1. Core Definitions & Distinctions

Distributed apps run across multiple servers and regions with global users, making local debugging impossible without systematic telemetry ([01:56](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=116s)).

| Practice | Primary Question Answered | Output Artifact | Scope & Notes |
| --- | --- | --- | --- |
| **Logging** ([02:41](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=161s), [09:22](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=562s)) | *What happened, when, and why?* | **Logs** (application journal/diary) | Records important, suspicious, security, and lifecycle events with context metadata (`user_id`, latency, method/function, timestamp, query). |
| **Monitoring** ([03:56](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=236s), [09:39](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=579s)) | *How healthy is the system right now and over time?* | **Metrics** (patterns & trends) | Tracks CPU, memory, req/s, DB connection pool, and historical aggregations. Typically near-real-time (**10–15 s delay**) to avoid overwhelming telemetry backends ([05:06](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=306s)). |
| **Observability** ([05:24](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=324s), [10:06](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=606s)) | *Which internal component caused the failure?* | **Logs + Metrics + Traces** | Determining internal system state strictly from external outputs ([10:09](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=609s)). Modern umbrella requiring all three pillars ([05:49](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=349s)). |

- **Traditional monitoring vs. observability:** Monitoring alone *tells you there is a problem* (via dashboards/alerts); observability *also tells you exactly what is wrong* because metrics, logs, and traces are linked ([07:56](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=476s), [08:29](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=509s)).
- **Traces as transactions:** Track where a request originated (frontend, load balancer, or backend) and every layer it traversed (e.g., handler → service → validation → repository → database) ([06:22](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=382s), [06:44](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=404s), [10:57](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=657s)).
- **Spectrum mindset:** No team achieves "100% observable"; adopt practices incrementally based on system complexity and team size ([00:19](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=19s), [38:01](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2281s)).
- **Shared ownership:** Requires both **developer** effort (in-code logging, metrics, span attributes) and **DevOps/infra** effort (collectors, storage, dashboards, alerts) ([39:17](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2357s)).

---

## 2. Production Debugging Workflow & Metrics

Concrete end-to-end incident triage connects the three pillars in sequence ([11:22](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=682s), [12:48](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=768s)):

1. **Alert fires:** Rule triggers (e.g., error rate > 80%) and sends a Slack notification via webhook ([11:24](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=684s), [12:51](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=771s)).
2. **Check metrics:** Confirm the spike across current windows (last 30 min / 1 hr) and historical baselines ([12:25](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=745s)).
3. **Pivot to logs:** Filter correlated failure logs (e.g., `500` or `401 Unauthorized`) tied to that metric ([13:41](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=821s)).
4. **Jump to trace:** Click a log entry to open its linked trace, walk each function/layer it hit, and pinpoint the exact failing call ([13:56](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=836s), [36:40](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2200s)).

**Common metric categories** ([11:53](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=713s), [35:36](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2136s), [37:32](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2252s)):
- **Traffic & reliability:** Requests processed, throughput, failed requests (video uses HTTP status `> 200` as a simplified example), error rate % ([12:02](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=722s), [35:44](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2144s)).
- **Latency:** Average transaction/response time per endpoint ([35:46](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2146s), [37:24](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2244s)).
- **Business/domain:** Custom counters decided upfront in code (e.g., to-dos created vs. failed) ([12:11](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=731s), [12:34](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=754s)).
- **Infrastructure & runtime:** CPU, memory usage (e.g., ~3 MB heap), open DB pool connections, garbage collection (GC) time ([04:14](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=254s), [37:34](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2254s)).

---

## 3. Logging: Levels & Formatting

### Log Levels
Assign a severity level to every log so environments can filter noise ([18:38](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1118s)):

| Level | When to Use | Typical Environment | Example |
| --- | --- | --- | --- |
| `debug` ([19:05](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1145s)) | Verbose troubleshooting details; too noisy for prod. | **Development only** (disabled in prod) | Step-by-step state dump, `"todo created successfully, id=..."` ([33:20](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2000s)). |
| `info` ([19:30](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1170s)) | Normal operations and successful business events. | Dev + **Prod default** | Server/DB startup, initiating `create_todo`, `todo_created` event ([27:35](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1655s), [33:36](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2016s)). |
| `warn` ([19:49](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1189s)) | Non-success, non-critical event; not a server bug. | Dev + Prod | Failed user authentication (wrong password — user's fault, not server's) ([20:04](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1204s)). |
| `error` ([20:20](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1220s)) | Application/operation failures requiring attention. | Dev + Prod | Validation errors, failed DB queries, unexpected exceptions. |
| `fatal` ([20:32](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1232s)) | Unrecoverable crash-level bug; app stops (and restarts per infra config). | Dev + Prod | Critical startup failure before serving traffic. |

### Structured vs. Unstructured Formats

| Aspect | Unstructured (Console / Plain Text) ([21:16](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1276s)) | Structured (JSON) ([22:00](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1320s)) |
| --- | --- | --- |
| **Best for** | **Local development** (terminal / VS Code console) | **Production** pipelines |
| **Readability** | High — human-friendly, colorized, easy to scan | Low for humans — easy to miss issues while reading raw terminal |
| **Machine parsing** | Poor — brittle/error-prone to extract `user_id`, `request_id` | High — natively indexed/parsed by ELK, Loki/Promtail, New Relic ([22:48](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1368s)) |

---

## 4. Open-Source vs. Proprietary Tooling & Standards

| Approach | Stack / Tools | Trade-offs |
| --- | --- | --- |
| **Open-source (Grafana stack)** ([13:12](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=792s), [22:48](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1368s), [24:27](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1467s)) | **Prometheus** (metrics backend) · **Grafana** (dashboards/alerts) · **Loki + Promtail** (logs) · **Jaeger** (traces) · **ELK stack** (logs alternative) | Full control, no vendor lock-in; requires significant setup, infra, and team maintenance ([25:02](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1502s)). |
| **Proprietary all-in-one** ([13:23](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=803s), [24:54](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1494s), [38:30](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2310s)) | **New Relic**, **Datadog** | Faster integration, single UI linking metrics → logs → traces; ideal for small teams without dedicated observability engineers ([25:00](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1500s)). |
| **Open standard** ([28:47](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1727s)) | **OpenTelemetry (OTel)** SDKs, APIs, & **Collector** | Language-agnostic (Go, Node.js, Python, etc.); decouples **instrumentation** from vendor backends (can still send OTel data into New Relic) ([29:20](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1760s)). |

- **Instrumentation:** Measuring attributes inside application functions so external tools can infer internal state ([28:26](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1706s)).
- **Self-hosting note (PaaS sponsor mention):** Platforms like **Sevala** (Kubernetes on GCP) can containerize self-hosted Grafana/Prometheus/Jaeger/OTel collectors on an internal private network, supporting Nixpacks, Heroku Buildpacks, or custom Dockerfiles plus per-PR preview deployments ([14:44](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=884s), [16:02](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=962s), [16:38](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=998s)).

---

## 5. Practical Implementation Pattern (Go To-Do Backend)

### Environment-Driven Logger Setup
Switch **level** and **format** dynamically from environment config before starting the server ([26:03](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1563s), [26:52](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1612s)):

```go
// Conceptual pattern matching the walkthrough (getLogLevel + format switch)
func getLogLevel(isDev bool) Level {
    if isDev {
        return DebugLevel // local: verbose troubleshooting
    }
    return InfoLevel // production: drop debug noise
}
// Format: "console" (human-readable) in local dev -> "json" in production
```

### Request Middleware & Distributed Trace Context
Two middlewares establish end-to-end observability before requests hit handlers ([27:55](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1675s), [30:02](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1802s)):

1. **Vendor/APM middleware** (e.g., New Relic middleware): Wraps the router to automatically instrument incoming HTTP requests ([28:03](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1683s)).
2. **Enhanced tracing middleware:** First point of contact — creates a transaction/trace and stores it in **request context** (`ctx`) with core attributes ([30:06](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1806s), [30:52](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1852s)):
   - `service_name`, `environment` (local/prod)
   - `ip_address`, `user_agent`, `request_id`
   - `user_id`, `user_email`, `tenant_id`

Passing that transaction via `ctx` binds middleware → validation → service → DB into **one unified trace** ([31:09](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1869s)).

### Service-Layer Instrumentation (`createTodo`)
Inside a service method, combine **span lifecycle**, **custom attributes**, and **structured logs** ([29:38](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1778s), [31:32](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1892s)):

```go
// Conceptual trace + log flow inside createTodo(ctx, input)
txn := txnFromContext(ctx)
defer txn.StartSegment("todo.create").End() // close segment on return

txn.AddAttribute("user_id", userID)
txn.AddAttribute("title", input.Title)
if input.Priority != "" {
    txn.AddAttribute("priority", input.Priority)
}
log.Info("initiating create_todo", fields)

created, err := repo.Create(ctx, input)
if err != nil {
    log.Error("create_todo failed", err, fields)
    txn.NoticeError(err)                    // attach error to trace
    txn.AddAttribute("operation", "create")
    return nil, err
}

txn.AddAttribute("operation", "create")
log.Debug("todo created", created.ID)       // suppressed in prod
log.Info("todo_created", meta)              // business event: id, title, category_id, priority
```

---

## 6. Reviewing Telemetry in New Relic (Live Flow)

Switching config to `json` logs + `production` mode streams telemetry to the dashboard ([34:06](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2046s)):

| Dashboard View | What It Shows | Verified Example from Demo |
| --- | --- | --- |
| **Summary (Metrics)** ([35:36](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2136s)) | Average transaction time, throughput, error rate %. | Spike to ~80% average errors after hitting `GET /todos` without auth token via OpenAPI UI ([34:40](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2080s), [35:57](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2157s)). |
| **Errors & Logs** ([35:06](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2106s), [36:05](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2165s)) | HTTP error groups → correlated JSON log entries. | `Unauthorized` log includes app name, environment, error code, host, IP, level, message, HTTP method (`GET`), route (`/todos`), **span ID**, and timestamp ([36:10](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2170s)). |
| **Linked Trace** ([36:40](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2200s)) | Full execution path tied to that log/span ID. | One-click jump from failed log into the full request trace. |
| **Transactions** ([37:01](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2221s)) | Per-route breakdown of attributes, error rate, and response time. | `/todos` endpoint metrics driven by middleware + custom transaction attributes. |
| **Go Runtime** ([37:32](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2252s)) | Process/infra health beneath application code. | Garbage collection time, memory usage (~3 MB), throughput, average response time. |

---

## 7. Key Rules & Pitfalls

- **Always correlate pillars:** Attach `request_id`, `span_id`/`trace_id`, `user_id`, and `tenant_id` to both traces and JSON logs so clicking from metric → log → trace works automatically ([30:38](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1838s), [36:33](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2193s)).
- **Separate dev vs. prod logger configs:** Console + `debug` locally; JSON + `info` (or higher) in production ([26:34](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1594s), [27:03](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1623s)).
- **Distinguish `warn` vs. `error`:** Expected client mistakes (e.g., bad password) are `warn`; system/DB/code failures are `error` ([20:04](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1204s)).
- **Log business events + errors:** Record domain milestones (e.g., `todo_created` with IDs/metadata) alongside failure paths, and attach errors to the active trace ([32:55](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1975s), [33:36](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=2016s)).
- **Prefer OpenTelemetry when avoiding lock-in:** Instrument with OTel SDKs/collector so telemetry backends remain swappable ([28:47](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1727s), [29:20](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1760s)).
