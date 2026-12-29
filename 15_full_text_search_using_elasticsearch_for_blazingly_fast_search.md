---
title: "15. Full text search using Elasticsearch for blazingly fast search"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=7_sovzAhRSM"
video_id: 7_sovzAhRSM
published: 2025-07-05
duration: "32:07"
tags: [elasticsearch, full-text-search, inverted-index, lucene, bm25, postgres, search, backend]
---

# Full-Text Search Using Elasticsearch

> **Core idea:** Wildcard SQL (`ILIKE '%term%'`) forces a full table scan with zero relevance ranking or typo tolerance. Inverted-index search engines (Elasticsearch on Apache Lucene) flip the mapping from `document -> terms` to `term -> documents + positions`, delivering millisecond latency and BM25 relevance scoring. [[08:46](https://www.youtube.com/watch?v=7_sovzAhRSM&t=526s)]

## Mental Model

```mermaid
graph TD
    A["Search Request"] --> B["Relational DB (ILIKE '%term%')"]
    A --> C["Full-Text Search Engine"]
    B --> B1["Row-by-Row Scan (O(N))"]
    B --> B2["No Relevance Ranking"]
    B --> B3["Exact Pattern Only"]
    C --> C1["Apache Lucene / Inverted Index"]
    C --> C2["BM25 Relevance Scoring"]
    C --> C3["Typo Tolerance & Type-Ahead"]
    C1 --> D["Elasticsearch (JSON Docs & DSL)"]
    C1 --> E["Postgres Full-Text Search"]
```

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Search API (Streaming)
    participant PG as Postgres (ILIKE)
    participant ES as Elasticsearch (Lucene)

    C->>API: POST search query
    API->>API: Validate term (400 if invalid)
    par Concurrent execution
        API->>ES: query_string (reviews index)
        ES-->>API: Hits + score (~500 ms)
        API-->>C: Stream ES results immediately
    and
        API->>PG: SELECT ... WHERE review ILIKE '%term%'
        PG-->>API: Full-scan rows (~3–7.5 s)
        API-->>C: Stream PG results
    end
```

## 1. Why SQL `ILIKE` Fails at Scale

At 5,000 products, `ILIKE '%laptop%'` returns in ~50 ms; at millions of rows it degrades to ~30 seconds because the DB behaves like a librarian reading every book on every shelf one by one. [[00:00](https://www.youtube.com/watch?v=7_sovzAhRSM&t=0s)] [[01:21](https://www.youtube.com/watch?v=7_sovzAhRSM&t=81s)] [[03:14](https://www.youtube.com/watch?v=7_sovzAhRSM&t=194s)]

```sql
-- Baseline relational search: full table scan, no ranking
SELECT *
FROM products
WHERE name ILIKE '%laptop%'
   OR description ILIKE '%laptop%';
```

| Requirement | SQL `ILIKE '%term%'` | Search Engine (Elasticsearch) |
|---|---|---|
| **Speed at scale** | Scans every row & examines every character; hits multi-second latency [[06:25](https://www.youtube.com/watch?v=7_sovzAhRSM&t=385s)] | Direct term lookup via inverted index; millisecond-scale target [[07:58](https://www.youtube.com/watch?v=7_sovzAhRSM&t=478s)] |
| **Relevance** | Arbitrary order — "laptop bag" or a last-page mention can outrank "MacBook Pro" [[02:04](https://www.youtube.com/watch?v=7_sovzAhRSM&t=124s)] [[05:10](https://www.youtube.com/watch?v=7_sovzAhRSM&t=310s)] | Ranked by BM25 score + field boosts [[13:47](https://www.youtube.com/watch?v=7_sovzAhRSM&t=827s)] [[16:12](https://www.youtube.com/watch?v=7_sovzAhRSM&t=972s)] |
| **Typo tolerance** | Zero — misspelled queries miss valid rows [[02:26](https://www.youtube.com/watch?v=7_sovzAhRSM&t=146s)] | Fuzzy/context matching recovers intended query [[19:15](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1155s)] |
| **UX threshold** | 30 s breaks e-commerce conversion; even 2 s feels slow [[07:40](https://www.youtube.com/watch?v=7_sovzAhRSM&t=460s)] | Built for Google/Amazon/LinkedIn-style ms latency [[07:19](https://www.youtube.com/watch?v=7_sovzAhRSM&t=439s)] |

## 2. Inverted Index & Apache Lucene

Instead of scanning documents to check whether a term appears, build a lookup table **at write/ingest time** mapping every word to the documents and positions where it occurs. [[09:17](https://www.youtube.com/watch?v=7_sovzAhRSM&t=557s)] [[10:04](https://www.youtube.com/watch?v=7_sovzAhRSM&t=604s)]

| Term | Document → Page / Position |
|---|---|
| `machine` | *Introduction to Machine Learning* → pp. 1, 15, 23; *The Machine Age* → pp. 5, 89; *Coffee Machine Manual* → p. 1 [[10:40](https://www.youtube.com/watch?v=7_sovzAhRSM&t=640s)] |
| `learning` | *Introduction to Machine Learning* → pp. 1, 16, 24; *Learning to Cook* → 2 places; *Deep Learning Fundamentals* → 3 places [[11:04](https://www.youtube.com/watch?v=7_sovzAhRSM&t=664s)] |

- **Origin:** Born from information-retrieval research dating back to the 1960s. [[08:46](https://www.youtube.com/watch?v=7_sovzAhRSM&t=526s)]
- **Apache Lucene:** The underlying inverted-index engine powering Elasticsearch and many other full-text search tools. [[12:09](https://www.youtube.com/watch?v=7_sovzAhRSM&t=729s)]
- **Data model:** Each indexed entity in Elasticsearch is a **JSON document** (conceptually similar to MongoDB). [[17:08](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1028s)]
- **Query language:** JSON-based **Elasticsearch Query DSL** with configurable parameters for matching, scoring, and boosting. [[18:51](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1131s)]

## 3. Relevance Scoring (BM25)

Elasticsearch ranks matching documents using the **BM25** algorithm rather than returning matches in arbitrary order. [[16:12](https://www.youtube.com/watch?v=7_sovzAhRSM&t=972s)]

| Factor | What It Measures | Effect on Rank |
|---|---|---|
| **Term Frequency (TF)** | How often the query term appears inside a single document [[16:59](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1019s)] | More occurrences boost relevance |
| **Document Frequency (DF)** | How common the term is across *all* documents [[17:27](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1047s)] | Rare terms weigh more than ubiquitous ones |
| **Document Length** | Total length of the document (short blurb vs. long book) [[17:40](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1060s)] | Normalizes match density across sizes |
| **Field Boosting** | Configurable weight per field in the query DSL [[17:51](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1071s)] | e.g., `title` > `description` > `content` (customizable per query) |

> **Practical intuition:** Matching `machine` in page 1 (title) + 3 occurrences beats a passing mention buried in body text; you rarely need to derive BM25 math yourself — configure boosts via docs/DSL. [[14:44](https://www.youtube.com/watch?v=7_sovzAhRSM&t=884s)] [[16:25](https://www.youtube.com/watch?v=7_sovzAhRSM&t=985s)]

## 4. Field Mappings, Features & Use Cases

- **`text` vs `keyword` mappings:** Define field types at index creation so search behaves accurately. [[25:55](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1555s)]
  - `text`: Analyzed for full-text search across individual words (e.g., `review`).
  - `keyword`: Exact-value matching without tokenization (e.g., `sentiment` = `positive`/`negative`).
- **Type-ahead / autocomplete:** Serve instant suggestions as the user types (Amazon/Google search bar UX). [[19:38](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1178s)]
- **Typo tolerance:** Infer intended query from context — e.g., searching `"what is trading today"` resolves to `"what is trending today"`. [[20:09](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1209s)]
- **Log management (ELK Stack):** **E**lasticsearch + **L**ogstash + **K**ibana for fast log search, aggregation statistics, and visualization. [[21:23](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1283s)]

### When to Use Postgres FTS vs. Elasticsearch

| Scenario | Recommended Choice |
|---|---|
| Standard app already on Postgres, moderate search needs | **Postgres Full-Text Search** (no extra infra) [[20:55](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1255s)] |
| Already running Elasticsearch for **ELK** log management | **Reuse Elasticsearch** for app full-text search [[21:52](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1312s)] |
| Heavy search UX (type-ahead, typo tolerance, custom boosting) | **Elasticsearch** [[19:15](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1155s)] [[20:49](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1249s)] |

## 5. Benchmark Walkthrough (50,000 Reviews)

### Setup & Data Ingestion [[22:03](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1323s)]
- **Infrastructure:** Next.js prototype querying **Neon Serverless Postgres** and **Elastic Cloud**, both pinned to **US West** to eliminate geographic latency bias. [[22:41](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1361s)]
- **Dataset:** CSV with **50,000** records (`review`, `sentiment`). [[23:33](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1413s)]
- **Env vars:** `DATABASE_URL`, Elasticsearch host address, and Elasticsearch API key (`<SECRET>`); script throws if missing. [[24:00](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1440s)]
- **Postgres table & load:** `reviews(id, review text, sentiment)`; filter rows missing either field, reset ID, and `INSERT` in **batches of 1,000** (respecting Neon limits). [[23:07](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1387s)] [[25:09](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1509s)]
- **Elasticsearch index & load:** Recreate `reviews` index with `{ review: "text", sentiment: "keyword" }` mapping, then **bulk insert** all 50,000 JSON documents. [[25:39](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1539s)]

### Side-by-Side Query Implementation [[27:09](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1629s)]
- API validates the incoming search term (`400 Bad Request` on invalid input) and opens a **response stream** so the faster engine emits results immediately without waiting for the slower one. [[27:20](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1640s)]
- To compare speed fairly, both queries perform case-insensitive substring matching with leading/trailing wildcards. [[28:15](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1695s)] [[30:17](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1817s)]

```sql
-- Postgres query (timed)
SELECT id, review, sentiment
FROM reviews
WHERE review ILIKE '%' || $1 || '%';
```

```json
// Elasticsearch query_string equivalent on index "reviews"
{
  "query": {
    "query_string": {
      "query": "*<lowercased_term>*",
      "default_field": "review"
    }
  }
}
```

### Measured Results [[29:36](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1776s)]

| Query Term | Approx. Matches | Elasticsearch | Postgres (`ILIKE`) |
|---|---|---|---|
| `laptop` [[29:43](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1783s)] | — | **~1 s** | ~3–4 s |
| `only` (run 1) [[30:03](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1803s)] | ~8,000 | **~500 ms** | Slower (same match count) |
| `only` (run 2) [[30:33](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1833s)] | ~8,000 | **~500 ms** | **~7.5 s** |

## 6. Key Engineering Takeaway

- **Master relational databases first** — query optimization, indexing, and schema design govern ~99% of backend work. [[31:15](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1875s)]
- **Treat Elasticsearch as a specialized tool** — know *when* to reach for it (full-text search, type-ahead, typo tolerance, logs); copy proven DSL patterns from official docs and only dive deeper into Lucene/BM25 internals when tuning bottlenecks. [[14:01](https://www.youtube.com/watch?v=7_sovzAhRSM&t=841s)] [[31:40](https://www.youtube.com/watch?v=7_sovzAhRSM&t=1900s)]
