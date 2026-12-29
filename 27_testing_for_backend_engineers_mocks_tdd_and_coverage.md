---
title: "26. Testing for Backend Engineers: mocks, TDD and coverage"
channel: "Sriniously"
url: "https://www.youtube.com/watch?v=HgVrfHX92y4"
video_id: HgVrfHX92y4
published: 2026-08-31
duration: "1:24:32"
tags: [testing, backend, tdd, mocks, testcontainers, coverage, mutation-testing, code-quality]
---

# Testing for Backend Engineers: Mocks, TDD, and Coverage

> **Core idea:** A test is a second program that executes your code and makes assertions to catch regressions—bad or flaky tests are worse than no tests because they create false confidence ([00:09](https://www.youtube.com/watch?v=HgVrfHX92y4&t=9s), [00:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=49s)). Classify tests by what resources they are allowed to touch (process vs machine vs internet), verify final state rather than call sequences, keep logic in a pure functional core, and never mistake line coverage for test effectiveness.

## Mental Model

```mermaid
graph TD
    Q["Backend Testing System"] --> S["Test Size (Enforceable Rule)"]
    Q --> D["Test Doubles (Isolation)"]
    Q --> R["Real Dependencies (Hermetic)"]
    Q --> M["Quality & Metrics"]

    S --> S1["Small: 1 process (no net/DB/FS/sleep)"]
    S --> S2["Medium: same machine (local DB/Redis)"]
    S --> S3["Large: anything (external APIs/internet)"]

    D --> D1["Dummy / Stub / Spy"]
    D --> D2["Mock / Fake"]

    R --> R1["DB: Testcontainers + Tx/Template"]
    R --> R2["HTTP: httptest / MSW"]
    R --> R3["Time: Signals / Injected Clock"]

    M --> M1["Coverage (Line vs Branch)"]
    M --> M2["Mutation Testing (Stryker)"]
    M --> M3["Complexity (Cyclomatic vs Cognitive)"]
    M --> M4["Static: Linter / Formatter / Type Checker"]
```

```mermaid
graph LR
    A["Core Logic (Functional Core)"] -->|"Pure values in/out"| B["Small Tests (Fast, 0 mocks)"]
    C["External I/O (Imperative Shell)"] -->|"Wrapped behind owned interface"| D["Medium Tests (Hermetic DB / httptest)"]
    D --> E["Large / E2E Tests (Full user journey)"]
    B --> F["CI Gate (Catch regressions)"]
    D --> F
    E --> F
    F --> G["Mutation & Complexity Checks (Audit test + code quality)"]
```

---

## 1. What a Test Actually Is

- **Definition:** A second program that calls your program with predetermined inputs, inspects the output, and fails/panics if expectations mismatch ([00:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=49s), [05:44](https://www.youtube.com/watch?v=HgVrfHX92y4&t=344s)).
- **Primary goal:** Catch **regressions**—bugs that were previously fixed (or features that once worked) returning after later changes ([01:34](https://www.youtube.com/watch?v=HgVrfHX92y4&t=94s), [12:42](https://www.youtube.com/watch?v=HgVrfHX92y4&t=762s)). Secondary goals: design guidance, executable documentation.
- **Why bad tests hurt:** A rushed, incomplete, or flaky test creates false confidence, whereas missing tests visibly signal an uncovered hole ([00:09](https://www.youtube.com/watch?v=HgVrfHX92y4&t=9s), [1:02:56](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3776s)).
- **Scope:** Focuses on the ~80% of testing backend engineers write and run themselves—excludes corporate manual QA, test management suites, mobile testing, and frontend browser automation ([02:25](https://www.youtube.com/watch?v=HgVrfHX92y4&t=145s)).
- **CI feedback loop:** Running the deterministic suite on every PR in CI (e.g., GitHub Actions) lets teams ship faster without fearing silent breaks in old behavior ([13:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=803s)).

### Reference Codebase (Task Board, 11 Go Files)

| Package | Role | Key Testing Property |
| :--- | :--- | :--- |
| `cmd/board` | Executable binary (`main`) | Only place that wires dependencies together ([03:18](https://www.youtube.com/watch?v=HgVrfHX92y4&t=198s)) |
| `internal/board` | Domain (tasks, columns) | Pure business rules; zero external I/O ([03:30](https://www.youtube.com/watch?v=HgVrfHX92y4&t=210s)) |
| `internal/hub` | Rooms + per-subscriber counters | Stateful concurrency logic ([03:37](https://www.youtube.com/watch?v=HgVrfHX92y4&t=217s)) |
| `internal/bus` | Interface (2 methods) | Two impls: in-process (tests) vs Redis (prod) ([03:48](https://www.youtube.com/watch?v=HgVrfHX92y4&t=228s)) |
| `internal/store` | Interface (3 methods) | Backed by Postgres ([04:18](https://www.youtube.com/watch?v=HgVrfHX92y4&t=258s)) |
| `internal/httpapi` | Route table | Single file mapping all HTTP endpoints ([04:27](https://www.youtube.com/watch?v=HgVrfHX92y4&t=267s)) |

### Test Runner & Assertion Internals

- **Test runner:** Discovers test files, generates an executable entry point (`main`), runs tests, and prints a pass/fail report with file, line, wanted, and got values ([08:27](https://www.youtube.com/watch?v=HgVrfHX92y4&t=507s), [09:21](https://www.youtube.com/watch?v=HgVrfHX92y4&t=561s)).
- **Under the hood in Go** ([09:44](https://www.youtube.com/watch?v=HgVrfHX92y4&t=584s), [10:29](https://www.youtube.com/watch?v=HgVrfHX92y4&t=629s)):

```bash
go test -work ./...   # Keeps temp build dir containing generated _testmain.go
go test -x ./...      # Prints commands: links board.test binary and executes it
```

- Generated `_testmain.go` declares `package main`, lists discovered test functions, and calls `testing.MainStart(...)` followed by `os.Exit(...)` ([10:08](https://www.youtube.com/watch?v=HgVrfHX92y4&t=608s)).
- **Assertions:** The check inside a test that complains when a condition fails ([11:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=683s)). Go's stdlib omits `assert` helpers—write plain `if` + `t.Errorf(...)` ([11:58](https://www.youtube.com/watch?v=HgVrfHX92y4&t=718s)).
- **Rule:** In every language/library, always write descriptive failure messages showing enough context to debug without reading the test first ([12:24](https://www.youtube.com/watch?v=HgVrfHX92y4&t=744s)).
- **First test flow (red -> green):** Write a test asserting the task moved to `done` (deliberately expect wrong value so it fails with `got: doing, want: done`), then fix the expectation and confirm it passes ([08:59](https://www.youtube.com/watch?v=HgVrfHX92y4&t=539s), [09:21](https://www.youtube.com/watch?v=HgVrfHX92y4&t=561s)).

---

## 2. Test Types, Pyramid, and Enforceable Test Sizes

### Scope-Based Taxonomy (Traditional Labels)

| Type | What It Checks | Key Characteristic |
| :--- | :--- | :--- |
| **Unit** | One unit of code in isolation ([14:46](https://www.youtube.com/watch?v=HgVrfHX92y4&t=886s)) | No universal definition of "unit" (function, struct, package, service); may use real collaborators or mocks ([15:00](https://www.youtube.com/watch?v=HgVrfHX92y4&t=900s), [15:41](https://www.youtube.com/watch?v=HgVrfHX92y4&t=941s)) |
| **Integration** | 2+ parts working together ([17:53](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1073s)) | Usually your code + something external you didn't write (e.g., DB); may bypass auth middleware to test directly ([18:05](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1085s), [19:29](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1169s)) |
| **End-to-End (E2E)** | Entire system as a real user ([18:24](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1104s)) | Must traverse the full user path: login -> session token -> dashboard -> API -> create task ([18:52](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1132s)) |

### Why Cost Depends on Process Boundaries (Task Move Benchmark)

Same behavior tested 4 ways ([16:03](https://www.youtube.com/watch?v=HgVrfHX92y4&t=963s)):

| Test Variant | What It Runs Through | Reported Time |
| :--- | :--- | :--- |
| Mock bus | Records publish call only | `0s` ([16:53](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1013s)) |
| Real bus + hub | In-process pub/sub delivery to subscriber | `0s` ([16:53](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1013s)) |
| Real HTTP server | Actual TCP port, real `POST`, real response | `0s` ([16:53](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1013s)) |
| Real Postgres | Boots Postgres container + runs query | `10.5s` ([17:01](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1021s)) |

- **Takeaway:** Latency is NOT driven by how much logic you cover—it is driven by **leaving your process** into external territory ([17:16](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1036s)).

### Test Pyramid vs. Test Sizes

The **test pyramid** (wide base of unit tests, fewer integration, tiny cap of E2E) encodes **cost**—higher layers consume more CPU, memory, and wall time ([19:53](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1193s), [20:34](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1234s)).

Prefer **test sizes** over vague labels—a machine can enforce whether a test opened a socket, whereas nobody agrees on what a "unit" is ([21:17](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1277s), [22:16](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1336s)):

| Size | Allowed Resources | Disallowed | Determinism / Speed |
| :--- | :--- | :--- | :--- |
| **Small** | Single process only | Network, DB, filesystem, `sleep` ([21:29](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1289s)) | Peak determinism; instant |
| **Medium** | Same machine (local Postgres/Redis containers) | External internet ([21:43](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1303s)) | High determinism; seconds |
| **Large** | Anything (external services, internet) | None ([22:04](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1324s)) | Prone to flakiness; slowest |

- **Orthogonal test variations (purpose != scope):** Regression (re-verify fixed bugs), functional (spec-driven feature verification—often a variation of integration), performance (latency, CPU, memory), and security (auth/cookie/privacy/container bypasses). Any variation can be implemented at unit, integration, or E2E scope ([23:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1429s), [25:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1547s)).

---

## 3. Test Doubles & Common Mocking Traps

When a handler touches Postgres, payment APIs, email, and an event bus, stand-ins (**test doubles**, named after movie stunt doubles) replace external collaborators ([27:22](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1642s), [28:51](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1731s)). People casually call all five "mocks," but they behave differently:

| Double | Behavior | Example |
| :--- | :--- | :--- |
| **Dummy** | Satisfies a function signature; never actually used ([29:42](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1782s)) | No-op logger passed to a service constructor |
| **Stub** | Returns a canned/pre-written answer regardless of input ([30:35](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1835s)) | Always returns user ID `7` fixture |
| **Spy** | Stub that also records calls/mutations made to it ([31:14](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1874s)) | Returns user `7` and records `rename(x -> y)` |
| **Mock** | Pre-configured with expectations; fails if call count/args mismatch ([31:38](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1898s)) | Asserts `save(arg)` is called exactly once |
| **Fake** | Working, non-production implementation matching real contract ([32:10](https://www.youtube.com/watch?v=HgVrfHX92y4&t=1930s)) | In-memory map/set repository instead of Postgres |

### Trap 1: State vs. Interaction Verification (Change Detector Tests)

| Approach | What You Assert | Effect of Refactor (2 events -> 1 combined event) |
| :--- | :--- | :--- |
| **State verification** | Final observable state ("task is in `done`; sequence incremented") ([33:24](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2004s)) | **Passes** — end state is unchanged ([34:15](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2055s)) |
| **Interaction / behavior verification** | Internal call steps ("`publish` called once with `task.moved`") ([33:41](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2021s)) | **Fails** — brittle **change detector test** ([34:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2063s), [34:40](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2080s)) |

- **Rule of thumb:** Assert **what the system is now**, not **how it got there** ([35:07](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2107s)).
- **Exception:** Use interaction verification only when the side effect *is* the contract (e.g., ensuring a transactional email was sent **exactly once**) ([35:24](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2124s)).

### Trap 2: Mocking What You Do Not Own

- **Failure mode:** Mocking a payment provider SDK directly encodes *your assumptions* about field names, duplicate-charge semantics, and error shapes—tests stay green while production breaks ([35:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2147s), [36:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2183s)).
- **Rule:** Do not mock types you do not own ([36:45](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2205s)).
- **Two-part fix** ([36:54](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2214s)):
  1. **Wrap the third party** behind a small interface using your own domain structs/errors; mock/fake *your* interface in app tests.
  2. **Verify the wrapper** with a handful of fast contract tests against the provider's **sandbox API** to confirm request, success, and error formats still match reality ([37:37](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2257s)).

---

## 4. Architecture for Testability: DI & Functional Core

- **Root cause of untestable code:** A function creating its own dependencies internally (opening DB/Redis connections inside the handler) prevents callers from swapping them ([38:14](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2294s)).
- **Dependency Injection (DI):** Pass dependencies in as parameters/arguments instead of constructing them inside the function. DI frameworks are convenience layers over this single idea as codebases grow ([38:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2327s)).
- **Functional Core / Imperative Shell** ([39:20](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2360s)):
  - **Functional Core (middle):** Push all decisions, calculations, and business rules into pure functions (values in, values out). Easy to test thoroughly with **zero mocks** ([39:39](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2379s), [40:10](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2410s)).
  - **Imperative Shell (thin outer layer):** Isolate all DB queries, HTTP calls, Redis, and external APIs here. Hard to test, so keep it as thin as possible ([39:44](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2384s), [40:20](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2420s)).

---

## 5. Hermetic Testing: Database, Network, and Time

**Hermetic test:** Sealed/self-contained—starts every dependency it needs, stops it on teardown, and never relies on a manually provisioned DB or running service. Runs identically on laptops, SSH servers, and CI ([50:34](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3034s)).

### Database: Why In-Memory Fakes Lie

Replacing Postgres with an in-memory map (Node), fake repo (Go), or H2 (Java) trades **fidelity** for speed ([41:03](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2463s), [42:10](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2530s)). Real DB bugs live in the layer you deleted:
- Wrong column names, missing indexes, missing unique constraints
- Misbehaving transactions
- Postgres-specific features (e.g., JSON operators) absent or behaving differently in fakes ([42:20](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2540s))

**Use a real database and make it cheap** ([43:05](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2585s)):

| Strategy | Mechanism | Trade-off / Requirement |
| :--- | :--- | :--- |
| **Transaction per test** | Open tx at test start, run code, **rollback** at end ([43:21](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2601s)) | Very fast, clean slate; code must accept a **transaction handle** via DI, not a DB pool ([43:51](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2631s)) |
| **Template database** | Run migrations once on a template DB; each test clones it in ms ([44:09](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2649s)) | Fully isolated per test -> safe to run tests in **parallel** ([44:35](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2675s)) |

- **Testcontainers** (SDKs in Go, Node, Java, Python, etc.): Programmatically starts a real container from test code and returns its connection address ([44:45](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2685s)).
- **Measured demo (`postgres:18`):** Container boot + readiness = **7s once per package** (58s -> 05s); 9 tests each cloning the template DB ran in ~**3.5s total** (**10.5s** full package) ([45:19](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2719s)). Hermetic about the database ([51:25](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3085s)).

### Network

1. **Application logic:** Wrap the external API behind your own interface and fake/mock the wrapper ([46:37](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2797s)).
2. **Client code, headers, HTTP stack:** Spin up a real local server on an ephemeral port so requests traverse TCP like production ([46:55](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2815s)):
   - Go: `httptest` (`net/http/httptest`) ([47:18](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2838s))
   - Node.js: **MSW** (intercepts at the network layer without replacing your client) ([47:45](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2865s))

### Time & Async

- **Anti-pattern:** `sleep(100ms)` waiting for background work. Passes locally, fails in busy CI when work takes `110ms` ([48:00](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2880s), [48:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2929s)). Bumping sleep duration only slows the suite and stays flaky under higher load ([49:19](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2959s)).
- **Fix 1 — Wait for a condition/signal:** Block on a completion event (Go channel, Node callback) instead of guessing wall time ([49:41](https://www.youtube.com/watch?v=HgVrfHX92y4&t=2981s)).
- **Fix 2 — Inject the clock:** Pass a clock abstraction so tests control time and timeouts deterministically (**hermetic about time**) ([50:11](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3011s), [51:34](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3094s)).

---

## 6. TDD: Red, Green, Refactor

TDD is a **workflow**, not a separate type of test—you still write unit, integration, and E2E tests, just *before* the implementation ([51:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3109s)).

| Phase | Action | Purpose |
| :--- | :--- | :--- |
| **Red** | Write a failing test for nonexistent behavior; run and watch it fail ([52:44](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3164s)) | **Design:** Forces you to design the public API from the caller's view. Ugly tests immediately expose bad interfaces ([53:34](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3214s), [54:12](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3252s)) |
| **Green** | Write the smallest code to pass (messy code allowed temporarily) ([52:55](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3175s)) | **Proof:** Tests written *after* code pass on first try—you never prove the test actually catches a bug ([54:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3287s)) |
| **Refactor** | Clean up structure without changing behavior; re-run suite ([53:18](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3198s)) | **Non-negotiable:** Most skipped step; exists specifically to clean up Green's shortcuts ([55:45](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3345s)) |

- **Worked example** (`todo -> done` must go through `doing`) ([56:12](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3372s)):
  - *Red:* Move task from `todo` to `done`, expect error -> fails with `got nil`.
  - *Green:* Add one `if` statement inside `Move`.
  - *Refactor:* Extract the business rule out of the mutex-locking / sequence-incrementing / history-trimming method into pure `canMove(from, to)`; re-run package -> still green.

### Key Industry Perspectives & When to Use TDD

- **Ian Cooper ("TDD, Where Did It All Go Wrong"):** Treating "unit" as "one class" (1 test class per prod class, mocking everything) breaks hundreds of tests on every refactor. Treat the unit as **behavior / module public interface** ([58:19](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3499s)).
- **Kent Beck (2023):** Clarified what the loop actually intends amidst ongoing debate ([58:04](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3484s)).
- **DHH (2014, "TDD is dead, long live testing"):** Argued against test-first dogma and designing systems purely for mockability—sparked classic debates with Kent Beck and Martin Fowler ([59:42](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3582s)).

| Use TDD | Skip TDD (Write Code First) |
| :--- | :--- |
| Output/spec is known upfront, implementation is tricky ([1:00:41](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3641s)) | Exploratory work where the right design isn't clear yet ([1:01:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3707s)) |
| Parsers (e.g., JSON), pricing rules, state machines ([1:01:04](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3664s)) | Backend features involving open-ended system-design trade-offs ([1:02:17](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3737s)) |

---

## 7. Flaky Tests & Their Causes

A **flaky test** passes and fails on the *same* code with no edits ([1:02:33](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3753s)). It is **worse than no test** because it trains engineers to blindly re-run red CI builds—until a real bug gets waved through ([1:02:56](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3776s)).

**Luo et al. (2014) study** — 201 real flaky-test fixes across open-source projects ([1:04:01](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3841s)):

| Top Cause | Failure Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Async wait** | Waiting via arbitrary sleep/time guess ([1:04:22](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3862s)) | Wait for condition/signal, not duration ([1:05:04](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3904s)) |
| **Concurrency** | Two goroutines/threads racing inside the test ([1:04:30](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3870s)) | Deterministic concurrency primitives (e.g., Go `synctest`) ([1:05:15](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3915s)) |
| **Test order dependency** | Test B only passes after Test A leaves DB row, global state, or file behind; breaks under parallelism or reordering ([1:04:40](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3880s), [1:05:31](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3931s)) | Isolate state per test (tx rollback / template DB / fresh temp dirs) |

### Handling an Existing Flaky Test

1. **Delete it** — often pays off more than expected when a test adds noise without real protection ([1:06:19](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3979s)).
2. **Quarantine it** *(preferred)* — move out of the blocking CI suite into a non-blocking suite tagged with **owner name, date, and reason** ([1:06:35](https://www.youtube.com/watch?v=HgVrfHX92y4&t=3995s), [1:07:09](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4029s)).
3. **Auto-retry** *(anti-pattern)* — hides root cause and entrenches flakiness ([1:07:01](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4021s)).

---

## 8. Code Coverage: What It Can and Cannot Say

- **How it works:** The compiler/tool splits each function into branch-free **basic blocks**, inserts a counter at the top of each block, runs the suite, and reports blocks with count `0` ([1:07:52](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4072s)).
- **Core blind spot:** Coverage measures **execution**, not **verification**. Calling every function with *zero assertions* still yields **100% coverage** ([1:08:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4103s)).

| Metric | Definition | Single `if` (no `else`), tested only when `true` |
| :--- | :--- | :--- |
| **Line coverage** | % of lines executed | `100%` ([1:09:24](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4164s)) |
| **Branch coverage** | % of decision directions taken | `50%` (false branch never ran) ([1:09:33](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4173s)) |

- **Empirical reality (Laura & Reid Holmes, ICSE 2014):** Across thousands of test suites generated for large real-world Java programs, raw coverage correlates strongly with faults found *only because bigger suites touch more code*. When **controlling for suite size**, the correlation between coverage and effectiveness drops to **low-to-moderate** and varies by system ([1:09:49](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4189s), [1:10:56](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4256s)).
- **Practical rules** ([1:11:29](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4289s)):
  - Reference bands cited: **60%** acceptable, **75%** commendable, **90%** exemplary—no single universal target exists.
  - **Inspect the red (uncovered) lines**, not the headline percentage.
  - **Never mandate 100% coverage**—engineers game the gate with low-value assertion-free tests and stop improving once the quota is hit ([1:12:08](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4328s)).

---

## 9. Mutation Testing (with Stryker)

**Mutation testing** tests your tests by intentionally injecting small faults (**mutants**) into production code and checking whether your suite notices ([1:12:29](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4349s)).

- **Common mutations:** `>` -> `>=`, `+` -> `-`, return value -> `0` ([1:13:08](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4388s)).
- **Outcomes:**
  - Test **fails** -> mutant **killed** (good: suite caught the bug) ([1:13:33](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4413s)).
  - Test **passes** -> mutant **survived** (bad: weak assertion missed the bug) ([1:13:43](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4423s)).
- **Mutation score:** `(killed / total mutants) × 100%` ([1:13:58](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4438s)).
- **Stryker demo (pagination helper):**
  - Weak tests ("returns an array", "doesn't throw", `length > 0`) gave **100% line coverage** ([1:14:16](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4456s)).
  - Stryker generated **19 mutants** -> **52.63% score** (**9 of 19 survived**) ([1:14:47](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4487s)).
  - Example survivor: loop condition mutated from `i <= offset + limit` to `i < offset + limit`—wrong item count returned, yet every test stayed green ([1:15:15](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4515s)).

---

## 10. Code Complexity Metrics

| Metric | Origin & Calculation | Flat 20-Case `switch` | 3-Level Nested Loops/`if` |
| :--- | :--- | :--- | :--- |
| **Cyclomatic complexity** | Thomas (1976). Independent paths: `E - N + 2`, shortcut: `1 + decision points` (`if`, loop, `case`, `&&`, `||`) ([1:15:52](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4552s), [1:16:36](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4596s)) | **High (`21`)** — fails `<= 10` guideline despite being easy to read ([1:17:28](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4648s)) | **Moderate** ([1:19:23](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4763s)) |
| **Cognitive complexity** | SonarSource. Measures mental load; penalizes **nesting** steeply ([1:18:10](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4690s)) | **Low** — flat switch adds minimal mental load ([1:18:36](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4716s)) | **Very high** — hard to hold in your head ([1:18:52](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4732s)) |

- **Cyclomatic threshold:** `<= 10` is widely quoted; Thomas's original paper called it *"reasonable, but not magical"* ([1:17:12](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4632s)).
- **Codebase comparison (`hub.run`):** Scores **8** on cyclomatic complexity (3rd behind two stream handlers) but jumps to **19** on cognitive complexity (top of list, tied with WebSocket handler) because of deep nesting across 8 entry paths ([1:19:35](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4775s)).
- **Rule:** Treat both metrics strictly as **flagging tools**, never hard CI rules—inspect the flagged code and decide as a team ([1:20:30](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4830s)).

---

## 11. Static Tools (Catch Bugs Without Running Code)

| Tool | What It Does | Example Catch / Action | Does NOT Do |
| :--- | :--- | :--- | :--- |
| **Linter** | Flags suspicious code **patterns** (e.g., ESLint, Go linters) ([1:21:13](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4873s), [1:24:10](https://www.youtube.com/watch?v=HgVrfHX92y4&t=5050s)) | Always-true condition; ignored returned error ([1:21:54](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4914s)) | Syntax checks (compiler's job) or business-logic correctness ([1:21:32](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4892s)) |
| **Formatter** | Rewrites source into a standard team layout ([1:22:25](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4945s)) | Consistent indentation, spacing, wrapping | Change program behavior ([1:22:39](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4959s)) |
| **Type checker** | Verifies type compatibility (Go, TypeScript, Rust) ([1:22:50](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4970s)) | Arithmetic applied to a variable declared as `string` ([1:23:07](https://www.youtube.com/watch?v=HgVrfHX92y4&t=4987s)) | Catch runtime domain bugs |
| **Static analysis** | Advanced linter tracing a value's flow from entry point through conditions without execution ([1:23:25](https://www.youtube.com/watch?v=HgVrfHX92y4&t=5005s)) | Data-flow bugs across branches | Replace dynamic/behavioral tests |

- **Bottom line:** Code quality is inherently subjective—no deterministic tool can certify "high quality." Combine static tooling, hermetic tests, mutation spot-checks, and human judgment ([1:23:55](https://www.youtube.com/watch?v=HgVrfHX92y4&t=5035s)).
