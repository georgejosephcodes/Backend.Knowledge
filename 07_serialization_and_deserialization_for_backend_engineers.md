---
title: "7. Serialization and Deserialization for backend engineers"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=vzg90tY3uM0"
video_id: vzg90tY3uM0
published: 2024-12-11
duration: "21:48"
tags: [backend, serialization, deserialization, json, protobuf, http, api]
---

# Serialization and Deserialization

> **Core idea:** Serialization converts language-specific in-memory data into a shared, language-agnostic wire/storage format (e.g., JSON), and deserialization parses it back into the receiver's native types so heterogeneous clients and servers can communicate ([08:36](https://www.youtube.com/watch?v=vzg90tY3uM0&t=516s), [21:12](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1272s)).

## Mental Model

```mermaid
graph TD
    Std["Serialization Standards"] --> Text["Text-Based (Human Readable)"]
    Std --> Binary["Binary Formats (Compact)"]
    Text --> JSON["JSON (Default for HTTP/REST ~80%)"]
    Text --> YAML["YAML"]
    Text --> XML["XML"]
    Binary --> Protobuf["Protobuf (e.g., gRPC)"]
    Binary --> Avro["Avro"]
```

```mermaid
sequenceDiagram
    participant JS as Client (JavaScript Object)
    participant Net as Lower OSI Layers (Frames / IP / Bits)
    participant Rust as Server (Rust Struct)
    JS->>Net: Serialize JS object -> JSON
    Net->>Rust: Transport 0s/1s -> reconstruct JSON
    Note over Rust: Deserialize JSON -> Rust struct & run logic
    Rust->>Net: Serialize Rust struct -> JSON
    Net->>JS: Transport 0s/1s -> reconstruct JSON
    Note over JS: Deserialize JSON -> JS object & render UI
```

## 1. The Cross-Language Communication Problem

- **Incompatible runtime types:** A client (e.g., dynamic, uncompiled JavaScript in Chrome) and a server (e.g., strictly typed, compiled Rust) have completely different internal data representations ([02:29](https://www.youtube.com/watch?v=vzg90tY3uM0&t=149s), [03:22](https://www.youtube.com/watch?v=vzg90tY3uM0&t=202s)).
- **Protocol independence:** Clients and servers communicate over HTTP/REST, gRPC, or WebSockets — each still needs an agreed payload format ([00:42](https://www.youtube.com/watch?v=vzg90tY3uM0&t=42s), [06:47](https://www.youtube.com/watch?v=vzg90tY3uM0&t=407s)).
- **Solution — common standard:** Both sides agree on one shared format instead of exposing language internals ([06:54](https://www.youtube.com/watch?v=vzg90tY3uM0&t=414s), [08:22](https://www.youtube.com/watch?v=vzg90tY3uM0&t=502s)):
  - **Serialization:** Native type (JS object / Rust struct) → common format (JSON) ([07:26](https://www.youtube.com/watch?v=vzg90tY3uM0&t=446s), [07:58](https://www.youtube.com/watch?v=vzg90tY3uM0&t=478s)).
  - **Deserialization:** Common format (JSON) → native type (Rust struct / JS object) ([07:37](https://www.youtube.com/watch?v=vzg90tY3uM0&t=457s), [08:10](https://www.youtube.com/watch?v=vzg90tY3uM0&t=490s)).
- **Two primary uses:** Cross-machine **transmission** over networks and **storage** ([08:45](https://www.youtube.com/watch?v=vzg90tY3uM0&t=525s)).

## 2. OSI Model Abstraction Boundary

- **Backend mental model:** You only operate at the **application layer** where payloads are serialized/deserialized (e.g., JSON) ([05:30](https://www.youtube.com/watch?v=vzg90tY3uM0&t=330s), [18:38](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1118s)).
- **Lower layers are transparent:** Below the application layer, data is converted into frames, IP packets, and physical bits (`0101...`) over hardware/optical fiber, then reconstructed back into the exact application-layer JSON at the receiver ([17:36](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1056s), [18:28](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1108s), [19:04](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1144s)).
- **Scope takeaway:** You do not need to manage intermediate packet framing or voltage signals when designing standard HTTP/JSON APIs ([18:44](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1124s), [19:24](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1164s)).

## 3. Serialization Standards Taxonomy

| Category | Formats | Typical Context | Timestamp |
| :--- | :--- | :--- | :--- |
| **Text-based** | **JSON**, YAML, XML | Human-readable; JSON dominates HTTP/REST APIs (~80% rule of thumb) | [11:27](https://www.youtube.com/watch?v=vzg90tY3uM0&t=687s), [11:57](https://www.youtube.com/watch?v=vzg90tY3uM0&t=717s), [12:07](https://www.youtube.com/watch?v=vzg90tY3uM0&t=727s) |
| **Binary** | **Protobuf**, Avro | Non-text binary encoding (e.g., gRPC/specialized pipelines) | [12:19](https://www.youtube.com/watch?v=vzg90tY3uM0&t=739s), [12:30](https://www.youtube.com/watch?v=vzg90tY3uM0&t=750s), [12:37](https://www.youtube.com/watch?v=vzg90tY3uM0&t=757s) |

- **Default stack recommendation:** Start with **HTTP/REST + JSON + PostgreSQL** — the most widely deployed baseline across startups and enterprise systems; pick up gRPC/WebSockets/NoSQL/binary formats as needed later ([09:40](https://www.youtube.com/watch?v=vzg90tY3uM0&t=580s), [10:00](https://www.youtube.com/watch?v=vzg90tY3uM0&t=600s), [10:53](https://www.youtube.com/watch?v=vzg90tY3uM0&t=653s)).

## 4. JSON (JavaScript Object Notation)

- **Origin vs reach:** Named after JavaScript object syntax, yet completely language-agnostic ([13:10](https://www.youtube.com/watch?v=vzg90tY3uM0&t=790s), [13:34](https://www.youtube.com/watch?v=vzg90tY3uM0&t=814s)).
- **Strength:** Built to be **human-readable** ([14:02](https://www.youtube.com/watch?v=vzg90tY3uM0&t=842s)).
- **Common uses beyond APIs:** Configuration files and structured runtime application/server logs ([13:39](https://www.youtube.com/watch?v=vzg90tY3uM0&t=819s), [13:47](https://www.youtube.com/watch?v=vzg90tY3uM0&t=827s)).

### Strict Syntax Rules

| Element | Rule | Timestamp |
| :--- | :--- | :--- |
| **Container** | Enclosed in opening `{` and closing `}` curly braces | [14:17](https://www.youtube.com/watch?v=vzg90tY3uM0&t=857s) |
| **Keys** | **Must** be strings wrapped in **double quotes** (`"key"`); no other type allowed | [14:24](https://www.youtube.com/watch?v=vzg90tY3uM0&t=864s), [14:30](https://www.youtube.com/watch?v=vzg90tY3uM0&t=870s) |
| **Values** | String, number, boolean, array, or nested JSON object (same rules recursively) | [14:37](https://www.youtube.com/watch?v=vzg90tY3uM0&t=877s), [15:43](https://www.youtube.com/watch?v=vzg90tY3uM0&t=943s) |

```json
{
  "name": "Example",
  "address": {
    "country": "India",
    "phoneNumber": 3456
  }
}
```
*(Structure illustrated at [14:47](https://www.youtube.com/watch?v=vzg90tY3uM0&t=887s)–[15:17](https://www.youtube.com/watch?v=vzg90tY3uM0&t=917s))*

## 5. End-to-End HTTP/JSON Round-Trip (`POST /api/books`)

Observed in Burp Suite HTTP history ([16:47](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1007s)–[20:18](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1218s)):

1. **Client request body** (serialized JSON with double-quoted keys, number + string values) ([17:08](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1028s)):
   ```json
   { "id": 1, "title": "...", "author": "..." }
   ```
2. **Server processing:** Deserializes request JSON, processes/adds the book entry, then serializes the updated collection back to JSON ([19:31](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1171s)).
3. **Server response body:** Outer `{ }` object containing a key holding an array of book JSON objects ([19:44](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1184s)):
   ```json
   { "books": [ { "id": 1, "title": "...", "author": "..." } ] }
   ```
4. **Client handling:** Parses JSON back into native objects (e.g., JavaScript, though equally usable from PHP or any other client) and renders the UI ([20:06](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1206s), [20:24](https://www.youtube.com/watch?v=vzg90tY3uM0&t=1224s)).

## Quick Rules Checklist

- **Never assume identical types across client/server** — treat the wire format as an explicit contract ([03:22](https://www.youtube.com/watch?v=vzg90tY3uM0&t=202s), [06:54](https://www.youtube.com/watch?v=vzg90tY3uM0&t=414s)).
- **Quote every JSON key in double quotes** and keep nested objects adhering to identical rules ([14:24](https://www.youtube.com/watch?v=vzg90tY3uM0&t=864s), [15:45](https://www.youtube.com/watch?v=vzg90tY3uM0&t=945s)).
- **Default to JSON for HTTP/REST** unless you specifically need YAML/XML (config/text) or binary formats like Protobuf/Avro ([11:34](https://www.youtube.com/watch?v=vzg90tY3uM0&t=694s), [12:30](https://www.youtube.com/watch?v=vzg90tY3uM0&t=750s)).
