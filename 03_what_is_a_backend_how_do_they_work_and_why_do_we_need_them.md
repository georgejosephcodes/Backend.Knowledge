---
title: "3. What is a Backend, how do they work and why do we need them?"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=6Ss4dJD9Kzg"
video_id: 6Ss4dJD9Kzg
published: 2024-09-24
duration: "19:01"
tags: [backend-fundamentals, dns, aws-ec2, nginx, reverse-proxy, cors, databases, connection-pooling]
---

# What is a Backend, How Do They Work & Why Do We Need Them?

> **Core idea:** A backend is a centralized, internet-accessible server listening on open ports (`80`/`443`) to manage **data** and execute trusted server-side logic—unlike frontends, which ship code to be executed inside a sandboxed, resource-constrained browser runtime ([00:00](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=0s), [09:25](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=565s), [12:53](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=773s)).

## Mental Model

```mermaid
graph TD
    Client["Client (Browser / Mobile App)"] --> BE["Backend (Centralized Server Runtime)"]
    Client --> FE["Frontend (Code Shipped to Browser Runtime)"]
    BE --> BData["Core Purpose: Data (Fetch, Receive, Persist, Coordinate)"]
    BE --> BCaps["Unrestricted OS, FS, Env Vars, Network, Native DB Drivers"]
    FE --> FEnv["Sandboxed Environment (DOM, LocalStorage, Cookies)"]
    FE --> FLim["Blocked by CORS, No FS/OS Access, No DB Pooling, Low Compute"]
```

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS Server
    participant F as "AWS Security Group (Firewall)"
    participant N as "Nginx (Reverse Proxy + Certbot TLS)"
    participant S as "App Server (PM2 / Localhost)"
    B->>D: Lookup backend-demo.<domain>
    D-->>B: A Record -> EC2 Public IP
    B->>F: HTTPS Request (Port 443 / HTTP 80)
    F->>N: Allow Port 80 & 443 traffic
    N->>N: Redirect 80 -> 443 (TLS via Certbot)
    N->>S: Proxy to localhost:3001 (Backend) / :3000 (Frontend)
    S-->>B: JSON API Response (or HTML/JS/CSS)
```

## 1. What Is a Backend? ([00:00](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=0s))

- **Traditional definition:** A computer listening for requests (**HTTP**, **WebSocket**, **gRPC**, or other protocols) on an open port (e.g., `80` or `443`) accessible over the internet ([00:01](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=1s)).
- **Why it is called a "server":** It *serves* content to clients and *accepts* incoming data sent by them ([00:24](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=24s)).
  - **Static files:** Images, JavaScript, HTML, CSS ([00:30](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=30s)).
  - **Dynamic payloads:** JSON API responses, mutations, etc. ([00:38](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=38s)).
- **Distilled into one word:** **Data** — fetching, receiving, persisting, and coordinating every action that involves shared state ([09:21](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=561s)).

## 2. End-to-End Request Flow (AWS EC2 Demo) ([00:55](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=55s))

Trace of a real request from browser to `backend-demo.sriniously.xyz/users` (disable browser cache in DevTools Network tab to inspect true status codes rather than cached responses, [01:21](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=81s)):

| Hop | Component | Role | Demo Detail | Source |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Browser** | Sends HTTP request to subdomain | `backend-demo.sriniously.xyz/users` | [01:28](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=88s) |
| **2** | **DNS Server** | Resolves domain/subdomain to IP address | **`A` record** -> EC2 public IP | [02:00](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=120s) |
| **3** | **Firewall (AWS Security Group)** | Filters inbound traffic by allowed ports | Allows SSH (terminal access), **`80`** (HTTP), **`443`** (HTTPS) | [03:14](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=194s) |
| **4** | **Reverse Proxy (Nginx)** | Centralized entry server; TLS + host-based routing | **Certbot** auto-manages SSL certs; redirects `:80 -> :443`; proxies by `server_name` | [04:23](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=263s) |
| **5** | **App Process (Node.js via PM2)** | Handles request on internal localhost port | `localhost:3001` (backend) / `localhost:3000` (frontend) | [05:41](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=341s) |

### Key Infrastructure Primitives
- **DNS record types (simplified)** ([02:15](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=135s)):
  - **`A` record:** Maps a domain/subdomain directly to an IP address.
  - **`CNAME` record:** Maps a domain/subdomain to another domain/subdomain.
- **Security Group rule:** Without explicitly opening ports `80` and `443`, AWS drops traffic at the firewall before it ever reaches the EC2 instance ([04:04](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=244s)).
- **Why use a reverse proxy (Nginx):** Sits in front of internal servers so redirects, TLS termination, and routing rules live in one centralized config instead of every individual app server ([04:27](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=267s)).
- **Local vs. production parity:** From inside the EC2 instance, the backend is still just a localhost server—verifiable directly with CLI commands ([05:55](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=355s)):

```bash
pm2 list                       # Shows running frontend (Next.js) & backend (Node.js) processes
curl localhost:3001/users      # Returns identical response directly from the Node server
```

## 3. Why Do We Need Backends? ([07:31](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=451s))

Example: **Liking a friend's Instagram post** ([07:34](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=454s)):
1. User clicks **Like** -> client sends request to server.
2. Server parses request and identifies the acting user (name/ID).
3. Server **persists** the like event (typically in a database).
4. Server looks up the **post owner's ID**.
5. Server triggers a **notification** pushed to the friend's phone.

- **Centralized source of truth:** Each user's app only holds *their* personalized view and actions; a centralized server must hold **all users' data and global state** to coordinate multi-user interactions ([08:42](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=522s)).

## 4. How Frontends Actually Work (Next.js Demo) ([10:15](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=615s))

- **Same network hops up to Nginx:** DNS (`frontend-demo.sriniously.xyz` -> same EC2 IP) -> Security Group (`80`/`443`) -> Nginx (`server_name` routes to **`localhost:3000`** instead of `3001`) -> Next.js server ([10:59](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=659s)).
- **Browser rendering & hydration sequence** ([10:32](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=632s), [12:00](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=720s)):
  1. Fetch primary **HTML document**.
  2. Discover and fetch secondary assets separately (**JS**, **CSS**, **images**, **fonts**).
  3. Apply **CSS** to paint layout, colors, fonts, and button styles.
  4. Execute **JS** to **hydrate** event listeners and make buttons/navigation interactive.

| Dimension | Backend | Frontend | Source |
| :--- | :--- | :--- | :--- |
| **Execution runtime** | Server (e.g., AWS EC2 / Node.js) | Client's **browser** | [12:53](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=773s) |
| **What travels over network** | Request in -> processed **result** out | Server sends **code** -> browser runs it | [13:08](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=788s) |
| **OS / file system access** | Full (logs, files, env vars) | **Sandboxed** (isolated for user safety) | [13:32](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=812s) |
| **Accessible APIs** | Unrestricted sockets, native drivers, external APIs | DOM, `localStorage`, cookies, CORS-allowed HTTP APIs | [13:49](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=829s) |

## 5. Why Can't We Put Backend Logic in the Frontend? ([15:32](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=932s))

Because browsers download and run **untrusted remote code**, they enforce strict sandboxing so malicious websites cannot steal local files or secrets ([14:48](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=888s)). That creates four fundamental deal-breakers for backend workloads:

| Blocker | Why Browsers Fail | What Backends Do Instead | Source |
| :--- | :--- | :--- | :--- |
| **1. Security & Sandboxing** | Isolated from OS, processes, file system, and environment variables | Freely write log files, read env vars/secrets, access OS resources | [15:37](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=937s) |
| **2. CORS Restrictions** | **CORS** blocks JS from calling external domains unless the target API sends matching HTTP headers (which you don't control on third-party APIs) | Call any external server/API freely without browser origin policies | [14:04](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=844s), [16:02](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=962s) |
| **3. Database Connectivity & Pooling** | Cannot use native binary/socket drivers or hold persistent pooled connections; every user opening a direct DB connection overwhelms the DB | Use native drivers (e.g., `pg` for PostgreSQL, MongoDB) with **connection pools** to reuse sockets across thousands of req/s | [16:26](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=986s) |
| **4. Computing Power** | Client hardware is unpredictable (e.g., `256 MB RAM`, single-core CPU); heavy logic lags or crashes | Centralized server hardware scales CPU and RAM vertically/horizontally on demand | [17:48](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=1068s) |

- **Connection pooling mental model:** Opening and tearing down a DB connection per request collapses under thousands of requests per second; a server-side **connection pool** keeps reusable persistent connections open ([16:54](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=1014s)).
