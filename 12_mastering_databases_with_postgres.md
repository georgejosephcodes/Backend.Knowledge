---
title: "12. Mastering Databases with Postgres"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=F7Vwp2Xo5Do"
video_id: F7Vwp2Xo5Do
published: 2025-03-03
duration: "2:45:24"
tags: [postgres, postgresql, sql, databases, schema-design, migrations, indexing, triggers, backend]
---

# Mastering Databases with Postgres

> **Core idea:** Backend systems rely on disk-based DBMS software like Postgres to persist data reliably with strict schemas, constraints, and safe concurrency — using versioned migrations, parameterized SQL, strategic indexes, and triggers to power production APIs ([00:21](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=21s), [2:44:36](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9876s)).

## Mental Model

```mermaid
graph TD
    DB["Backend Persistence Layer"] --> RAM["RAM / Primary Memory (Caches: Redis)"]
    DB --> Disk["Disk / Secondary Storage (DBMS: HDD / SSD)"]
    Disk --> Rel["Relational / SQL (Tables, Rows, Columns)"]
    Disk --> NoRel["Non-Relational / NoSQL (Collections, Documents)"]
    Rel --> PG["PostgreSQL (SQL Standard + JSONB + Extensions)"]
    NoRel --> Mongo["MongoDB (Flexible Schema)"]
    PG --> Design["Schema & Integrity (Types, ENUMs, Constraints, FKs)"]
    PG --> Ops["Operations (Migrations, Seeding, Triggers, Indexes)"]
```

```mermaid
sequenceDiagram
    participant Client as "Frontend / Client"
    participant API as "Backend API (Driver / ORM)"
    participant DB as "PostgreSQL (Disk + Indexes)"
    Client->>API: "HTTP Request (params, query, body)"
    API->>API: "Validate & allowlist sort/filter fields"
    API->>DB: "Parameterized SQL (escaped slots, no concat)"
    DB->>DB: "Index lookup or Seq Scan + Join + Filter + Sort"
    DB-->>API: "Rows (e.g. RETURNING * or to_jsonb)"
    API-->>Client: "Serialized JSON Response"
```

---

## 1. Persistence, Storage Tiers & DBMS

- **Persistence** ([00:21](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=21s)): Data survives after the creating process stops, across time and physical locations (e.g., to-do list state). Broadly, any structured CRUD store qualifies (phone contacts, browser `localStorage`/`sessionStorage`/cookies, plain text files) ([01:59](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=119s)).
- **Backend databases = disk-based databases** (HDD/SSD secondary storage) ([04:00](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=240s)).

| Tier | Typical Capacity | Speed | Cost | Backend Role |
| :--- | :--- | :--- | :--- | :--- |
| **RAM (Primary memory)** ([04:26](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=266s)) | 8–128 GB | Very fast | High | Caching (Redis, in-memory cache) |
| **Disk (Secondary memory — HDD/SSD)** ([04:26](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=266s)) | 512 GB–2 TB | Relatively slower | Cheap | Persistent DBs (Postgres, MongoDB) |

### DBMS Core Responsibilities ([08:40](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=520s))

| Responsibility | Meaning |
| :--- | :--- |
| **Data organization** ([10:08](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=608s)) | Efficient disk layout for hundreds/thousands of GBs |
| **Access** ([10:23](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=623s)) | Fast CRUD (`Create`, `Read`, `Update`, `Delete`) operations |
| **Integrity** ([10:31](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=631s)) | Enforces accuracy, validity, and consistency (e.g., rejects string inside numeric `payment` column) |
| **Security** ([12:09](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=729s)) | Users, roles, and unauthorized-access protection |

### Why Plain Text Files Fail ([12:30](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=750s))

- **Parsing overhead & bugs** ([13:05](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=785s)): Every lookup reads/splits lines and compares fields in app code — slow (especially in JS/Python/Ruby vs Rust) and error-prone.
- **No formal structure** ([14:49](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=889s)): Fluid strings cannot enforce column types or data consistency rules.
- **Concurrency / lost updates** ([15:34](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=934s)): Two writers read `amount = 40`; one computes `40 + 20 = 60`, the other `40 - 20 = 20`. Last write wins unpredictably depending on CPU scheduling — no consistency guarantee.

---

## 2. SQL vs NoSQL & Why Postgres

| Dimension | Relational (SQL) ([18:29](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1109s)) | Non-Relational (NoSQL) ([20:30](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1230s)) |
| :--- | :--- | :--- |
| **Structure** | Tables, rows, columns | Collections (= tables), documents (= rows) |
| **Schema** | Predefined, strict (upfront) | Flexible / schema-less (docs may differ) |
| **Integrity enforcement** | Database level (types, constraints, FKs) | Application level (higher complexity, bug-prone) ([25:05](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1505s)) |
| **Examples** | Postgres, MySQL, SQLite, SQL Server | MongoDB |
| **Best-fit example** | **CRM** — strict customer, contact, sales relations & complex queries ([22:35](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1355s)) | **CMS / rapid prototype** — dynamic blocks (images, code, embeds) ([23:23](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1403s)) |

**Why default to PostgreSQL** ([26:29](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1589s)):
- **Open source & free:** Self-hostable, no proprietary lock-in.
- **SQL standard compliant:** Queries/migrations port to MySQL or SQL Server with minor edits ([26:58](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1618s)).
- **Extensible:** Rich feature set (~1,400-page docs) + native extension ecosystem for SaaS needs ([28:01](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1681s)).
- **Reliable & scalable:** Battle-tested default for startups and large companies ([28:26](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1706s)).
- **Native JSON/JSONB:** Store, index, and query dynamic schema-less data inside Postgres — removes the main reason to add MongoDB solely for dynamic payloads ([28:33](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1713s)).
- **Premature optimization trap:** Benchmark diffs vs MySQL rarely matter until serving millions of users with a measured bottleneck ([30:20](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1820s)).
- **SQL vs Postgres:** SQL is the query language; Postgres is the DBMS executing it ([31:22](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1882s)). GUI client used in demos: **TablePlus** ([32:45](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=1965s)).

---

## 3. Postgres Data Types

| Category | Type | Behavior & When to Use |
| :--- | :--- | :--- |
| **Auto-ID** | `SERIAL` / `BIGSERIAL` ([34:15](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2055s)) | Auto-incrementing integer on omit; prefer `BIGSERIAL` in production for headroom |
| **Integer** | `SMALLINT`, `INTEGER`, `BIGINT` ([35:24](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2124s)) | Exact whole numbers scaled by capacity (`SMALLINT` < `INTEGER` < `BIGINT`) |
| **Exact decimal** | `DECIMAL(p, s)` / `NUMERIC(p, s)` ([35:51](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2151s)) | Identical in Postgres; `p` = total digits, `s` = digits right of decimal (`DECIMAL(10,2)` max `12345678.90`). **Always use for prices/money** |
| **Floating point** | `REAL`, `DOUBLE PRECISION` (`FLOAT`) ([37:19](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2239s)) | Faster storage/compute, approximate binary representation — use for measurements/scientific values where tiny rounding drift is acceptable |
| **Fixed string** | `CHAR(n)` ([40:45](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2445s)) | Right-pads shorter values with spaces to length `n` (e.g., `'AB'` -> 8 spaces in `CHAR(10)`). Avoid except truly fixed codes (`'MO'`, `'TU'`) |
| **Bounded string** | `VARCHAR(n)` ([41:51](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2511s)) | Variable length up to `n` (errors if exceeded). `VARCHAR(255)` is a MySQL legacy habit with **no special meaning in Postgres** |
| **Unbounded string** | `TEXT` ([42:46](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2566s)) | **Recommended default in Postgres** — no perf penalty vs `VARCHAR`, indexable, avoids migrations when limits grow and misleading magic numbers; validate length in app code |
| **Boolean** | `BOOLEAN` ([49:42](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2982s)) | `true` / `false` |
| **Temporal** | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL` ([49:49](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=2989s)) | Prefer `TIMESTAMPTZ` (includes time zone) for `created_at`/`updated_at`; `INTERVAL` stores durations (`10 days`, `1 week`) |
| **UUID** | `UUID` ([50:24](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3024s)) | Native globally unique identifier; popular choice for primary keys |
| **JSON** | `JSON` vs `JSONB` ([50:40](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3040s)) | `JSON` stores raw plain text; `JSONB` (Postgres-specific binary) serializes for faster querying, indexing, and retrieval — **prefer `JSONB`** |
| **Arrays** | `<type>[]` ([51:35](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3095s)) | Arrays of integers, JSON, dates, etc. |
| **Other** | IP, MAC, geometric points, XML ([51:49](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3109s)) | Specialized native types (refer to official docs when needed) |

```sql
INSERT INTO data_types_demo (col_a, col_b, col_c)
VALUES (value_a, value_b, value_c); -- order must match column list
```

---

## 4. Database Migrations

- **Rule:** Never run ad-hoc schema DDL directly in a GUI (TablePlus) in production — there is no version history, audit trail, or rollback path ([54:22](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3262s)).
- **Layout:** Commit sequential SQL files under `db/migrations/` (numeric `1.sql`, `2.sql` or timestamp-prefixed) alongside application code in Git ([55:09](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3309s)).
- **Tools:** `dbmate` (used in video), `golang-migrate` (`go-migrate`) ([55:49](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3349s)).
- **State tracking:** Tool creates a `schema_migrations` table storing the latest applied `version` so migrations never re-run and collide ([58:52](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3532s), [1:39:20](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5960s)).
- **Up vs Down:** `-- migrate:up` applies changes; `-- migrate:down` reverses them (drop tables before dependent types, reverse creation order) for rollbacks ([56:58](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3418s), [1:38:28](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5908s)). Note: some modern teams omit down migrations ([57:03](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3423s)).

```bash
# .env: DATABASE_URL=<DATABASE_URL>
dbmate new create_users_table   # creates timestamped SQL file in db/migrations/
dbmate up                       # applies pending -- migrate:up blocks
```

---

## 5. Schema Design, Constraints & Relationships

### Conventions & Rules

- **Naming** ([1:15:33](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4533s)): Plural table names (`users`, `projects`, `tasks`, `project_members`), **all lowercase `snake_case`**. Postgres folds unquoted identifiers to lowercase — camelCase forces `"fullName"` double-quotes everywhere.
- **Standard metadata columns** ([1:09:11](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4151s)): `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `updated_at TIMESTAMPTZ`.
- **Passwords** ([1:14:09](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4449s)): Store `password_hash`, never plain-text passwords.
- **Custom ENUMs** ([1:03:48](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3828s)): Enforce a closed set of allowed values at the DB level *and* serve as living schema documentation for onboarding/debugging. Always pair with a sensible `DEFAULT` ([1:21:18](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4878s)).

### Constraints

| Constraint | Effect | Rule of Thumb |
| :--- | :--- | :--- |
| **`PRIMARY KEY`** ([1:10:19](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4219s)) | Implicitly enforces `NOT NULL` + `UNIQUE`; **auto-indexed** ([2:34:39](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9279s)) | Every table gets a PK (`id`, FK for 1:1, or composite PK for M:N) |
| **`NOT NULL`** ([1:12:29](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4349s)) | Disallows `NULL` (columns are nullable by default) | Apply to **>70%** of columns unless optionality is intentional |
| **`UNIQUE`** ([1:13:35](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4415s)) | Rejects duplicate values across the table | Natural unique fields (e.g., `users.email`) |
| **`DEFAULT`** ([1:11:59](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4319s)) | Supplies value when omitted on `INSERT` | `gen_random_uuid()`, `now()`, initial status/priority |
| **`CHECK`** ([1:27:29](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5249s)) | Custom boolean predicate validated on writes | Domain bounds (e.g., `CHECK (priority BETWEEN 1 AND 5)`) |
| **`FOREIGN KEY`** ([1:29:51](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5391s)) | Rejects IDs absent from referenced parent (`REFERENCES users` implies `users(id)`) | **Not auto-indexed** — add indexes manually for joins ([2:35:05](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9305s)) |

### Referential Integrity (`ON DELETE`) ([1:22:17](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4937s))

| Action | Behavior on Parent Delete | Project Management Example |
| :--- | :--- | :--- |
| **`RESTRICT`** | Fails deletion if child rows exist | `projects.owner_id -> users` (must delete projects before owner) |
| **`CASCADE`** | Deletes child rows automatically | `tasks.project_id -> projects`, `project_members` FKs |
| **`SET NULL`** | Sets child FK to `NULL` (fails if `NOT NULL`) | `tasks.assigned_to -> users` (task becomes unassigned) |
| **`SET DEFAULT`** | Sets child FK to column's `DEFAULT` value | Fallback owner/bucket when default is defined |

### Relationship Patterns

```sql
-- Custom ENUMs (self-documenting closed value sets)
CREATE TYPE project_status AS ENUM ('active', 'completed', 'archived');
CREATE TYPE task_status    AS ENUM ('pending', 'in_progress', 'completed', 'cancelled');
CREATE TYPE member_role    AS ENUM ('owner', 'admin', 'member');

CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         TEXT NOT NULL UNIQUE,
  full_name     TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 1:1 — Isolate mutable/optional profile data; FK doubles as PK (no extra id)
CREATE TABLE user_profiles (
  user_id    UUID PRIMARY KEY REFERENCES users ON DELETE CASCADE,
  avatar_url TEXT,
  bio        TEXT,
  phone      TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 1:N — Child stores parent PK as non-PK foreign key
CREATE TABLE projects (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  description TEXT,
  status      project_status NOT NULL DEFAULT 'active',
  owner_id    UUID NOT NULL REFERENCES users ON DELETE RESTRICT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tasks (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id  UUID NOT NULL REFERENCES projects ON DELETE CASCADE,
  title       TEXT NOT NULL,
  description TEXT,
  priority    INTEGER NOT NULL DEFAULT 1 CHECK (priority BETWEEN 1 AND 5),
  status      task_status NOT NULL DEFAULT 'pending',
  due_date    DATE,
  assigned_to UUID REFERENCES users ON DELETE SET NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- M:N — Linking table with composite PK prevents duplicate (project, user) pairs
CREATE TABLE project_members (
  project_id UUID NOT NULL REFERENCES projects ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES users ON DELETE CASCADE,
  role       member_role NOT NULL DEFAULT 'member',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (project_id, user_id)
);
```

- **Why split 1:1 (`users` vs `user_profiles`)** ([1:17:25](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=4645s)): Keeps frequently edited and ever-growing optional fields (bio, avatar, phone, socials, preferences) out of core `users` table and avoids constant migrations on it.
- **Why composite PK on M:N (`project_members`)** ([1:34:43](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5683s)): User 1 being in Project 2 is a single unique fact — `(project_id, user_id)` guarantees uniqueness and non-nullness while storing edge attributes like `role`.
- **Down migration order** ([1:38:28](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=5908s)): `DROP TABLE` children -> parents first, then `DROP TYPE` enums.

---

## 6. Data Seeding

- **Purpose** ([1:40:17](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6017s)): Populate realistic dev/test records before production traffic exists.
- **Best practice** ([1:41:10](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6070s)): Keep seed SQL in a **separate migration file** from schema DDL (`dbmate new seed_data`).
- **CTEs (`WITH ...`)** ([1:42:33](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6153s)): Chain multi-table inserts cleanly using `INSERT ... RETURNING` inside named temporary expressions and `CASE WHEN` for per-row variations:

```sql
WITH inserted_users AS (
  INSERT INTO users (email, full_name, password_hash)
  VALUES ('alice@example.com', 'Alice Brown', '<HASH>')
  RETURNING id, email
),
inserted_profiles AS (
  INSERT INTO user_profiles (user_id, avatar_url, bio, phone)
  SELECT
    id,
    'https://example.com/avatar.png',
    CASE WHEN email = 'alice@example.com' THEN 'Admin bio' ELSE 'Default bio' END,
    '000-000-0000'
  FROM inserted_users
)
SELECT 1;
```

---

## 7. Querying Data for Backend APIs

- **Authoring habit** ([1:46:06](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6366s)): Write `FROM` + short aliases (`users u`, `user_profiles up`) before `SELECT` so data sources stay clear.
- **`LEFT JOIN` vs `INNER JOIN`** ([1:47:20](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6440s)): Use `LEFT JOIN` when the parent row must appear even if the optional child row is missing (e.g., user with no `user_profiles` record); `INNER JOIN` drops unmatched rows.
- **Single round-trip nesting** ([1:49:26](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6566s)): `to_jsonb(up.*) AS profile` embeds the 1:1 profile as a JSON object directly on each user row.
- **Always sort lists** ([1:50:54](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6654s)): SQL result order is unspecified without `ORDER BY` — default list endpoints to `created_at DESC` for newest-first.

### Parameterized Queries (SQL Injection Defense) ([1:53:41](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=6821s))

- Placeholders/slots send dynamic values separately from SQL syntax so the DB treats them strictly as escaped literals — never executable commands (e.g., `DELETE FROM users` passed as a parameter stays harmless text).
- **Never** build queries via string concatenation. Rely on your driver/ORM's parameter binding.

### API Query Patterns

```sql
-- GET /v1/users — List + 1:1 JSON embed + ILIKE prefix filter + pagination
SELECT u.*, to_jsonb(up.*) AS profile
FROM users u
LEFT JOIN user_profiles up ON u.id = up.user_id
WHERE u.full_name ILIKE $1 || '%'     -- ILIKE = case-insensitive LIKE
ORDER BY u.created_at DESC            -- allowlist column & direction in backend!
OFFSET $2                             -- (page - 1) * limit (0-indexed in SQL)
LIMIT  $3;

-- GET /v1/users/:userId — Single row lookup
SELECT u.*, to_jsonb(up.*) AS profile
FROM users u
LEFT JOIN user_profiles up ON u.id = up.user_id
WHERE u.id = $1;

-- POST /api/users — Insert & return created row in one round-trip
INSERT INTO users (email, full_name, password_hash)
VALUES ($1, $2, $3)
RETURNING *;

-- PATCH /api/users/:userId/profile — Partial update (include only provided allowed fields)
UPDATE user_profiles
SET bio = $1, phone = $2
WHERE user_id = $3
RETURNING *;
```

| Dynamic List API Param | Backend Default | Rule |
| :--- | :--- | :--- |
| **`page`** ([2:02:11](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=7331s), [2:09:27](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=7767s)) | `1` (1-indexed API) | Convert to `OFFSET = (page - 1) * limit` (0-indexed in SQL) |
| **`limit`** ([2:02:23](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=7343s)) | `10` or `20` | Always paginate list endpoints unless UI explicitly requires all rows |
| **Filters** ([2:02:35](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=7355s)) | Omitted | Dynamically append `WHERE` clause only when query param is supplied |
| **`sort_by` / `sort_order`** ([2:03:23](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=7403s)) | `created_at` / `DESC` | Restrict to an explicit allowlist (e.g., `full_name`, `email`, `created_at`). *Note: while TablePlus substitutes `:sort_by` / `:sort_order` textually, real Postgres drivers cannot bind column names or `ASC`/`DESC` keywords as `$n` parameters — map allowlisted values into SQL in app code.* |

---

## 8. Triggers (`updated_at` Automation)

- **Problem** ([2:17:13](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8233s)): `updated_at` stays stale at `created_at` after `UPDATE` unless updated manually on every query in app code.
- **Solution** ([2:41:15](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9675s)): Attach a `BEFORE UPDATE` trigger executing a reusable PL/pgSQL function that sets `NEW.updated_at = CURRENT_TIMESTAMP`.

```sql
-- migrate:up
CREATE FUNCTION update_updated_at() RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
-- Repeat trigger creation for user_profiles, projects, tasks

-- migrate:down (drop triggers -> function -> indexes)
DROP TRIGGER trg_users_updated_at ON users;
DROP FUNCTION update_updated_at();
```

---

## 9. Indexes & Performance Trade-offs

- **Mental model** ([2:20:47](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8447s)): Like a book index — a compact lookup structure mapping column value -> physical disk row location.
- **Without index (Sequential Scan)** ([2:24:32](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8672s)): DB scans scattered rows across disk one-by-one — fast at 6 rows, slow at millions/billions.
- **With index** ([2:26:17](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8777s)): Lookup finds the matching key in the index and jumps straight to its disk location.
- **Sort direction matters** ([2:29:06](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8946s)): Indexing `created_at DESC` serves `ORDER BY created_at DESC` directly without an extra sort pass.
- **Auto-indexed vs manual** ([2:34:39](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9279s)): Postgres **automatically indexes primary keys**, but **NOT foreign keys**.

### When to Create (vs Skip) an Index

| Signal | Action | Example from Schema Migration ([2:31:55](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9115s)) |
| :--- | :--- | :--- |
| **`JOIN` column (non-PK FK)** | Index frequently joined FKs | `tasks(project_id)`, `tasks(assigned_to)`, `project_members(project_id)`, `project_members(user_id)` |
| **`WHERE` filter column** | Index frequent filter predicates | `users(email)`, `tasks(status)` |
| **`ORDER BY` sort column** | Index matching sort direction | `users(created_at DESC)`, `tasks(created_at DESC)` |
| **Rarely queried / write-heavy** | **Skip or drop** ([2:38:46](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=9526s)) | Every `INSERT`/`UPDATE` must maintain every index — measure query frequency before keeping |

```sql
CREATE INDEX idx_users_email             ON users(email);
CREATE INDEX idx_users_created_at        ON users(created_at DESC);
CREATE INDEX idx_tasks_project_id        ON tasks(project_id);
CREATE INDEX idx_tasks_assigned_to       ON tasks(assigned_to);
CREATE INDEX idx_tasks_created_at        ON tasks(created_at DESC);
CREATE INDEX idx_tasks_status            ON tasks(status);
CREATE INDEX idx_project_members_project ON project_members(project_id);
CREATE INDEX idx_project_members_user    ON project_members(user_id);
```
