---
title: "25. Real-Time Backends"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=wUQryt697cs"
video_id: wUQryt697cs
published: 2026-08-29
duration: "51:53"
tags: [realtime, polling, sse, websockets, pubsub, scaling, linux, networking]
---

# Real-Time Backends

> **Core idea:** Standard HTTP forces the client to initiate every exchange, making cost scale with *users* instead of *events*; real-time backends invert this via persistent connections (SSE or WebSockets), hit OS-level limits (file descriptors, client ephemeral ports, per-connection RAM), and scale across machines via Pub/Sub plus sequence-based catch-up rather than sticky sessions ([01:24](https://www.youtube.com/watch?v=wUQryt697cs&t=84s), [09:16](https://www.youtube.com/watch?v=wUQryt697cs&t=556s), [41:33](https://www.youtube.com/watch?v=wUQryt697cs&t=2493s)).

## Mental Model

```mermaid
graph TD
  A["Real-Time Delivery"] --> B["Client-Initiated (HTTP)"]
  A --> C["Persistent Connection"]
  B --> B1["Short Polling (Interval GET)"]
  B --> B2["Long Polling (RFC 6202 Hold)"]
  C --> C1["SSE (1-Way HTTP text/event-stream)"]
  C --> C2["WebSocket (2-Way Framed TCP)"]
  C2 --> D["Single-Machine Limits"]
  D --> D1["File Descriptors (ulimit -n)"]
  D --> D2["Ephemeral Ports (Client 4-Tuple)"]
  D --> D3["RAM per Conn (~9.6 KB Go Heap)"]
  C2 --> E["Multi-Instance Scaling"]
  E --> E1["Pub/Sub Bus (Redis / NATS / Kafka)"]
  E --> E2["Catch-Up (Event ID / Seq #)"]
  E --> E3["Fan-Out & Reconnect Storm Mitigations"]
```

```mermaid
sequenceDiagram
  participant A as "Client A"
  participant I1 as "Instance 1"
  participant Bus as "Pub/Sub Bus"
  participant I2 as "Instance 2"
  participant B as "Client B"
  A->>I1: "GET (Upgrade: websocket, Sec-WebSocket-Key)"
  I1-->>A: "101 Switching Protocols (Sec-WebSocket-Accept)"
  A->>I1: "Masked WS Frame (opcode 0x1, task moved)"
  I1->>Bus: "PUBLISH board:412 (seq=3, event)"
  Bus-->>I2: "Deliver to subscribed instance"
  I2-->>B: "Unmasked WS Frame (seq=3, event)"
  I1->>A: "Ping (opcode 0x9)"
  A-->>I1: "Pong (opcode 0xA, else close after 30s)"
```

## 1. The HTTP Constraint & Real-Time Design Goals

- **Core HTTP limitation:** The client always initiates; the server has no mechanism to speak first and can only reply to (or hold) an existing client request ([01:24](https://www.youtube.com/watch?v=wUQryt697cs&t=84s)).
- **Target architecture shift** ([09:16](https://www.youtube.com/watch?v=wUQryt697cs&t=556s)):
  1. **Server pushes first** when state changes (e.g., task moved on a shared board).
  2. **Cost scales with events, not users** — idle viewers should not burn the same compute/DB budget as busy boards.

## 2. Short Polling & Its Cost Model

- **Mechanism:** Client fires `GET /boards/:id` on a fixed interval (e.g., every 3s); server answers with either deltas or "unchanged" ([02:46](https://www.youtube.com/watch?v=wUQryt697cs&t=166s)).
- **When acceptable:** Small internal tools with few users ([04:33](https://www.youtube.com/watch?v=wUQryt697cs&t=273s)).
- **Average latency formula:** `avg_delay = interval / 2` (3s interval → 1.5s average delay) ([05:14](https://www.youtube.com/watch?v=wUQryt697cs&t=314s)).

| Open Browsers | Poll Interval | Request Rate | Full Pipeline Paid Per Empty Poll |
| :--- | :--- | :--- | :--- |
| 10,000 | 3s | ~3,333 req/s ([06:29](https://www.youtube.com/watch?v=wUQryt697cs&t=389s)) | Load balancer → auth token validation → logging → service → DB query → JSON serialization |
| 10,000 | 1s | 10,000 req/s ([07:29](https://www.youtube.com/watch?v=wUQryt697cs&t=449s)) | 3× UX snappiness for 3× cloud/DB bill |

- **Idle-board penalty:** A board with zero changes all day costs the same as a board changing every second ([07:52](https://www.youtube.com/watch?v=wUQryt697cs&t=472s)).
- **Mobile cost:** Every poll wakes the device cellular radio — draining battery and data even when nothing changed ([08:49](https://www.youtube.com/watch?v=wUQryt697cs&t=529s)).

## 3. Long Polling (RFC 6202)

- **Mechanism:** Client opens a request; server holds it open (up to ~60s) without replying until a change occurs, then sends the response and closes the request. Client immediately opens the next request ([10:27](https://www.youtube.com/watch?v=wUQryt697cs&t=627s)).
- **Primary flaw — the reconnect gap:** Between the server sending a response, the client processing it, and the next request arriving, the server has no active connection to that client ([11:27](https://www.youtube.com/watch?v=wUQryt697cs&t=687s)).
- **Latency (RFC 6202):** ~1 network transit on average, **>3 transits** worst case due to the gap ([11:43](https://www.youtube.com/watch?v=wUQryt697cs&t=703s)).

## 4. Server-Sent Events (SSE)

- **Mechanism:** "Long polling where the response never ends" — client sends a normal HTTP `GET` with `Accept: text/event-stream`; server replies `200 OK` with `Content-Type: text/event-stream` and streams text chunks over the open connection until the client disconnects ([12:18](https://www.youtube.com/watch?v=wUQryt697cs&t=738s), [12:49](https://www.youtube.com/watch?v=wUQryt697cs&t=769s)).
- **Wire protocol:** Runs directly over standard HTTP headers and response body — no new protocol or proxy compatibility surprises ([13:51](https://www.youtube.com/watch?v=wUQryt697cs&t=831s)).

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream

id: 42
event: task_moved
data: {"task_id": 7, "status": "in_progress"}
retry: 3000

```

| SSE Field | Purpose | Timestamp |
| :--- | :--- | :--- |
| `id` | Event identifier stored by browser for replay/catch-up after drop | [14:33](https://www.youtube.com/watch?v=wUQryt697cs&t=873s), [14:53](https://www.youtube.com/watch?v=wUQryt697cs&t=893s) |
| `event` | Named event type (e.g., `task_moved`, `task_deleted`, `task_created`) | [14:33](https://www.youtube.com/watch?v=wUQryt697cs&t=873s) |
| `data` | Payload body rendered/processed by the client | [14:33](https://www.youtube.com/watch?v=wUQryt697cs&t=873s) |
| `retry` | Server-controlled reconnect wait time (ms) | [15:24](https://www.youtube.com/watch?v=wUQryt697cs&t=924s) |

- **Built-in browser resilience:** Native automatic reconnection plus automatic `Last-Event-ID` header on reconnect so the server replays missed events — zero custom client retry code required ([15:47](https://www.youtube.com/watch?v=wUQryt697cs&t=947s), [16:01](https://www.youtube.com/watch?v=wUQryt697cs&t=961s)).
- **Real-world production use (not a "toy"):**
  - **Uber** push platform (notifying drivers of trips) ([16:33](https://www.youtube.com/watch?v=wUQryt697cs&t=993s)).
  - **LinkedIn** messaging (typing indicators, read receipts) ([16:45](https://www.youtube.com/watch?v=wUQryt697cs&t=1005s)).
  - **LLM APIs** streaming generated tokens one chunk at a time to browsers and CLIs ([17:13](https://www.youtube.com/watch?v=wUQryt697cs&t=1033s)).
- **Limitation — strictly one-way:** Client-to-server actions (e.g., moving a task) must use a separate HTTP `POST` request; they cannot share the SSE stream ([18:28](https://www.youtube.com/watch?v=wUQryt697cs&t=1108s)).

## 5. WebSockets: Handshake & Binary Framing

### HTTP Upgrade Handshake
- Starts as a plain HTTP `GET` request so it passes through standard HTTP infrastructure ([21:01](https://www.youtube.com/watch?v=wUQryt697cs&t=1261s)).

```http
# Client Request
GET /echo HTTP/1.1
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Key: <16 random bytes, Base64>

# Server Response
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Accept: Base64(SHA-1(Sec-WebSocket-Key + <RFC constant GUID>))
```

- **Why `Sec-WebSocket-Accept` exists:** *Not* for security (the GUID constant is public in the RFC and anyone can compute the hash). It proves the responder actually understood the WebSocket upgrade rather than a cache replaying an old `200 OK` HTTP response ([22:11](https://www.youtube.com/watch?v=wUQryt697cs&t=1331s)).
- **After `101`:** HTTP is finished on that TCP socket — no headers, methods, or status codes. It becomes a bidirectional stream of binary frames ([22:42](https://www.youtube.com/watch?v=wUQryt697cs&t=1362s)).

### Frame Structure (RFC Bit Layout)

| Field | Bits | Meaning / Encoding | Timestamp |
| :--- | :--- | :--- | :--- |
| `FIN` | 1 | `1` if final fragment of a message | [23:02](https://www.youtube.com/watch?v=wUQryt697cs&t=1382s) |
| `RSV1–3` | 3 | Reserved bits | [23:18](https://www.youtube.com/watch?v=wUQryt697cs&t=1398s) |
| `opcode` | 4 | `0` continuation, `1` text, `2` binary, `8` close, `9` ping, `10` pong | [23:18](https://www.youtube.com/watch?v=wUQryt697cs&t=1398s) |
| `MASK` | 1 | `1` for every client→server frame | [23:37](https://www.youtube.com/watch?v=wUQryt697cs&t=1417s) |
| `Payload len` | 7 (+ ext) | `0–125`: inline (2-byte total header); `126`: +2-byte length; `127`: +8-byte length | [23:41](https://www.youtube.com/watch?v=wUQryt697cs&t=1421s) |

- **Overhead win:** A small message (<126 bytes) has just a **2-byte header**, versus hundreds of bytes of HTTP headers on every polling/long-polling request ([24:10](https://www.youtube.com/watch?v=wUQryt697cs&t=1450s)).

## 6. Masking & Proxy Cache Poisoning

- **Mechanism:** Every client→server frame payload is XORed byte-by-byte with a cycling **4-byte random masking key** sent in cleartext immediately before the payload ([24:25](https://www.youtube.com/watch?v=wUQryt697cs&t=1465s)).
- **Not encryption:** Anyone sniffing the wire can unmask it in one line of code ([24:54](https://www.youtube.com/watch?v=wUQryt697cs&t=1494s)).
- **Why it exists (proxy poisoning defense):** A malicious webpage could open a WebSocket to an attacker server through an intermediary caching proxy that doesn't understand the upgrade, then craft raw bytes resembling a `GET` for a popular script (e.g., analytics JS). The proxy would cache the attacker's response and serve it to all users behind that proxy ([25:03](https://www.youtube.com/watch?v=wUQryt697cs&t=1503s)).
- **Rule:** Because the browser generates a **fresh random key per frame** unpredictable by page JS, the attacker controls plaintext but *not* the wire bytes — defeating forged HTTP framing ([26:16](https://www.youtube.com/watch?v=wUQryt697cs&t=1576s)).

## 7. Heartbeats: Ping, Pong & Half-Open Dead Connections

- **Silent TCP death:** When a user enters an elevator or switches Wi-Fi → cellular, TCP sends no close frame and no error. To the server socket, an **idle** connection and a **dead** connection look identical ([27:31](https://www.youtube.com/watch?v=wUQryt697cs&t=1651s), [28:04](https://www.youtube.com/watch?v=wUQryt697cs&t=1684s)).
- **Heartbeat protocol:** Either side sends `Ping` (opcode `9`); the peer must reply with `Pong` (opcode `10`) ([27:07](https://www.youtube.com/watch?v=wUQryt697cs&t=1627s)).
- **Timeout rule:** Common production threshold — if no `Pong` returns within **30s**, treat the connection as dead, close the socket, and free its resources ([28:26](https://www.youtube.com/watch?v=wUQryt697cs&t=1706s)).

## 8. Single-Machine Scaling Limits

Measured on a **16-core, 61 GB RAM Linux box** running a minimal Go WebSocket server that only accepts and holds idle connections ([28:56](https://www.youtube.com/watch?v=wUQryt697cs&t=1736s)):

| Ceiling | Symptom / Error | Measured Limit | Root Cause & Fix |
| :--- | :--- | :--- | :--- |
| **1. File descriptors** | Server logs `too many open files` (exponential backoff); clients **timeout** (no `connection refused`); `/health` still responds! ([30:50](https://www.youtube.com/watch?v=wUQryt697cs&t=1850s)) | **1,017** conns at `ulimit -n = 1024` (7 FDs for stdin/stdout/stderr, listener, `epoll`, etc.) ([30:24](https://www.youtube.com/watch?v=wUQryt697cs&t=1824s)) | Every socket is a file in Unix. Node/Python/Java inherit soft limit `1,024`; **Go's runtime automatically raises `RLIMIT_NOFILE`** to `max - 1` (`1,048,575`) on startup so it avoids legacy `select`/`FD_SET` limits and can detect external changes ([31:57](https://www.youtube.com/watch?v=wUQryt697cs&t=1917s), [32:36](https://www.youtube.com/watch?v=wUQryt697cs&t=1956s)). |
| **2. Ephemeral ports** | Client fails with `cannot assign requested address` ([33:32](https://www.youtube.com/watch?v=wUQryt697cs&t=2012s)) | **28,190** conns from 1 client IP (`32768..60999` = `28,232` ports minus 42 in use) ([33:44](https://www.youtube.com/watch?v=wUQryt697cs&t=2024s), [34:00](https://www.youtube.com/watch?v=wUQryt697cs&t=2040s)) | **Myth bust:** A server is *not* capped at 65,535 connections. TCP connections are keyed by the **4-tuple** `(src_ip, src_port, dst_ip, dst_port)` ([34:46](https://www.youtube.com/watch?v=wUQryt697cs&t=2086s)). Fix is on the **client/load-generator** side: bind multiple source IPs (3 IPs × 25,000 = **75,000 conns, 0 failures, 75,009 FDs**) ([35:48](https://www.youtube.com/watch?v=wUQryt697cs&t=2148s)). |
| **3. Memory (RAM)** | Process heap grows linearly with active conns ([36:34](https://www.youtube.com/watch?v=wUQryt697cs&t=2194s)) | `7.5 MB` idle → `722 MB` at 75k conns ≈ **9,750 B (~9.6 KB) heap/conn** (runs: `9,752 B`, `9,881 B`) ([36:52](https://www.youtube.com/watch?v=wUQryt697cs&t=2212s), [37:37](https://www.youtube.com/watch?v=wUQryt697cs&t=2257s)) | Excludes kernel socket memory. 1M idle conns ≈ **<10 GB heap** + kernel share. Most of the ~9.6 KB is the **goroutine + read/write buffers**, not the socket itself; extreme-scale servers replace goroutine-per-connection with a single **`epoll`** event loop ([38:08](https://www.youtube.com/watch?v=wUQryt697cs&t=2288s), [38:21](https://www.youtube.com/watch?v=wUQryt697cs&t=2301s)). |

## 9. Multi-Instance Scaling: Stateful Connections & Pub/Sub

- **Broken stateless assumption:** A persistent WebSocket is **in-process state** — the live socket, goroutine, and board subscription map live in one instance's memory and cannot be moved or shared ([40:16](https://www.youtube.com/watch?v=wUQryt697cs&t=2416s)).
- **The cross-instance failure:** Client A connects to Instance 1; Client B connects to Instance 2. When A updates board 412, Instance 2 has never heard of it — B receives nothing ([39:14](https://www.youtube.com/watch?v=wUQryt697cs&t=2354s)).
- **Why sticky sessions do NOT solve it:** Sticky sessions pin Client A back to Instance 1 across reconnects, but Client B is *still* on Instance 2 — instances still cannot communicate ([40:42](https://www.youtube.com/watch?v=wUQryt697cs&t=2442s)).
- **Solution — Publish/Subscribe (Pub/Sub):**
  1. Receiving instance publishes the event to a topic (e.g., `board:412`) on a broker (**Redis**, **NATS**, or **Kafka**) ([41:33](https://www.youtube.com/watch?v=wUQryt697cs&t=2493s)).
  2. Broker delivers the event to every instance subscribed to that topic.
  3. Each instance scans its local socket map and writes the WebSocket frame to matching clients.
  - Result: **receiving instance and delivering instance are decoupled.**

## 10. Delivery Semantics & Catching Up

| Mechanism | Guarantee | Behavior on Instance Restart / Disconnect |
| :--- | :--- | :--- |
| **Redis Pub/Sub** | **At-most-once** (fire-and-forget) ([42:47](https://www.youtube.com/watch?v=wUQryt697cs&t=2567s), [43:53](https://www.youtube.com/watch?v=wUQryt697cs&t=2633s)) | Zero queueing/retry. Messages published while a replacement container boots are **permanently lost** until the user refreshes. |
| **Redis Streams / Kafka / Queue** | **At-least-once** ([44:05](https://www.youtube.com/watch?v=wUQryt697cs&t=2645s)) | Persists messages with acknowledgements so consumers can recover missed events. |

- **Catch-up pattern (sequence numbers / event IDs):** Clients inevitably drop (Wi-Fi switch, laptop lid closed, LB idle timeout) ([44:24](https://www.youtube.com/watch?v=wUQryt697cs&t=2664s)).
  - Assign monotonic IDs/sequence numbers to every event ([45:05](https://www.youtube.com/watch?v=wUQryt697cs&t=2705s)).
  - On connect/reconnect, the client sends its last received sequence (e.g., Uber: starts at `seq=0`, drops after `seq=2`, reconnects requesting `>2` → server replays from `seq=3`) — identical in spirit to SSE's `Last-Event-ID` header ([45:27](https://www.youtube.com/watch?v=wUQryt697cs&t=2727s)).

## 11. Fan-Out & Reconnect Storms

- **Fan-out multiplication:** Work = `events × subscribers`. One move on a board with 30,000 viewers requires **30,000 socket writes** ([46:03](https://www.youtube.com/watch?v=wUQryt697cs&t=2763s)).
  - **Discord case study:** Delivering a single message to a 30,000-member community took **900 ms – 2.1 s** when fanned out centrally ([46:39](https://www.youtube.com/watch?v=wUQryt697cs&t=2799s)).
  - **Fix:** Distribute fan-out work across the edge/gateway machines that actually own the recipient sockets ([47:06](https://www.youtube.com/watch?v=wUQryt697cs&t=2826s)).
- **Reconnect storms:** If an instance holding **50,000 connections** dies, all 50,000 clients reconnect simultaneously and demand initial state (boards, tasks, online list) → 50,000 expensive requests in 1 second ([47:23](https://www.youtube.com/watch?v=wUQryt697cs&t=2843s)).
  - **Slack case study fix:** Make reconnects cheap by serving startup state from an **edge cache**, shielding the origin/core from thundering-herd spikes ([47:53](https://www.youtube.com/watch?v=wUQryt697cs&t=2873s)).
- **Advanced topics beyond this foundation:** Online **presence** tracking and **collaborative editing** (concurrent conflict resolution, live cursors, **CRDTs**) ([50:50](https://www.youtube.com/watch?v=wUQryt697cs&t=3050s)).

## 12. Protocol & Pattern Decision Matrix

| Approach | Direction | Protocol / Overhead | Auto-Reconnect & Replay | Cost Scales With | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Short Polling** | Client → Server | Full HTTP request/headers every tick | Trivial (next tick) | Users × frequency | Low-user internal tools |
| **Long Polling** | Client → Server (held) | Full HTTP per event; gap risk | Manual loop | Users + events | Legacy HTTP-only fallback |
| **SSE** | **Server → Client (1-way)** | Plain HTTP `text/event-stream` | **Native** (`retry`, `Last-Event-ID`) | Active conns + events | Notifications, feeds, LLM token streaming, driver alerts |
| **WebSocket** | **Bidirectional (2-way)** | HTTP Upgrade → 2-byte binary frames (+4-byte mask C→S) | Manual + Ping/Pong + seq # | Active conns + events | Live boards, chat, collaborative apps, gaming |
