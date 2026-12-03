# Senior Technical Interview Q&A

---

## 1. Question
**Scope & Product Framing:** Your system uses real public data (`geomet_drillholes.csv` and `north_pit_mine.json`), yet derives synthetic block tonnages, durations, and maintenance schedules. Why draw the product boundary there instead of using a pre-built mine scheduling benchmark or building a full 3D geological estimator?

### What the Interviewer Is Testing
Product-engineering judgment, clarity on scope vs. domain fidelity, and honesty about where real data ends and modeling assumptions begin.

### Strong Answer
I drew that boundary deliberately because public mining datasets rarely exist in a complete, ready-to-schedule `drill -> blast -> haul` format. The GeoMet Zenodo CSV gives spatial drillhole assays (`X`, `Y`, `Z`, `Cu ppm`, `Ag ppm`), and OpenMines' `north_pit_mine.json` gives real haulage fleet counts (71 trucks across 3 types) and 5 load sites, but neither defines block-level drilling/blasting durations, block precedence arcs, or equipment maintenance windows.

In `mine_scheduler/prepare_web_data.py`, I made those missing pieces explicit, deterministic derivations: aggregating samples by `(HOLEID, bench)`, treating each sample as 2,500 tonnes, applying a 0.8% Cu cutoff, inferring `DRILL` and `BLAST` capacities from `load_sites`, and generating periodic maintenance cycles. That kept the project focused on the core Classical AI planning problem—constrained scheduling and scenario comparison—rather than spending months building kriging/geostatistical interpolation or an enterprise EAM integration.

The main trade-off is domain fidelity: it's a realistic *comparative* sandbox, not an operational mine plan—especially because `derive_block_precedence_with_spatial_context` runs on `ore_blocks` after filtering out waste, so overburden waste stripping isn't modeled when waste blocks exist. An alternative would have been using a fixed MineLib benchmark dataset, which has real 3D block models but lacks equipment-level `drill/blast/haul` tasks and fleet configs. I would revisit this boundary as soon as we integrate real geological block models (e.g., Surpac/Datamine exports) or need multi-year pit-shell optimization.

### Likely Follow-Up
- If a mining engineer challenged your 2,500-tonne-per-sample proxy or missing waste blocks, how would you adapt the data pipeline without rewriting the scheduler?

### Strong Follow-Up Direction
Explain that `MineScheduler` in `scheduler.py` is already decoupled from `prepare_web_data.py`—it consumes generic `blocks.csv`, `precedence.csv`, `resources.csv`, and `maintenance.csv` (proven by `cli.py` running on the 5-block `data/` fixture). You can swap `prepare_web_data.py` to ingest a real 3D block model and pass waste blocks with zero revenue (only drill/blast/haul cost) straight into `MineScheduler` with minimal changes.

### Red Flags to Avoid
- Claiming the derived block model is a production-grade geological resource model.
- Glossing over the fact that waste blocks are dropped before precedence generation.

---

## 2. Question
**High-Level Architecture:** Walk me through how responsibilities are divided between `mine_scheduler/`, `backend/`, and `frontend/`. Why keep the pipeline coupled to a local `data/web_derived/` directory rather than streaming results purely in memory or using a database?

### What the Interviewer Is Testing
Architectural boundary reasoning, state management awareness, and ability to explain why a simple file-based architecture was chosen for an MVP.

### Strong Answer
The architecture is a three-layer local monolith. All domain logic lives in `mine_scheduler/`—`prepare_web_data.py`, `scheduler.py`, `optimizer.py`, `economics.py`, `visualization.py`, and `reporting.py`—with zero imports from FastAPI or Pydantic. `backend/app/main.py` is just a thin HTTP adapter validating inputs via `schemas.py` and calling `run_web_pipeline()` or `get_dashboard_snapshot()`, while `frontend/app/page.tsx` is a Next.js client dashboard consuming those JSON and artifact endpoints.

Persisting intermediate outputs into `data/web_derived/` as CSVs, SVGs, and HTML reports was a pragmatic MVP choice for two reasons: first, it satisfies the dual-entrypoint requirement so CLI runs (`python -m mine_scheduler.run_pipeline`) and the web dashboard share the exact same artifacts; second, inspecting the intermediate AI reasoning—`block_precedence.csv`, `task_precedence.csv`, `maintenance.csv`—is central to the project's value, and flat files require zero database setup.

The clear limitation is that `data/web_derived/` is a global mutable directory. Concurrent API calls race, there's no run history, and `GET /api/datasets/{name}` re-parses CSVs from disk on every request. The realistic production alternative is persisting block models, runs, and schedules in PostgreSQL while storing heavy exports like Gantt SVGs in object storage keyed by `run_id`. I would make that switch the moment we move beyond a single-user local environment or need experiment comparison across runs.

### Likely Follow-Up
- Why keep `visualization.py` and `reporting.py` in Python instead of rendering the Gantt chart and report in React?

### Strong Follow-Up Direction
Point out that `run_pipeline.py` needs to produce standalone deliverables (`gantt_chart.svg`, `project_report.html`) without requiring a Node/browser runtime. The trade-off is duplicated styling (`globals.css` vs. inline HTML/CSS in `reporting.py`) and a static SVG rather than an interactive zoomed Gantt in the UI.

### Red Flags to Avoid
- Saying "files are faster than a database" without acknowledging concurrency or query limitations.
- Claiming the backend is stateless when it mutates `data/web_derived/`.

---

## 3. Question
**Major Technology Choice:** You wrote the entire `mine_scheduler/` core—including CSV parsing, branch-and-bound search, and SVG generation—using only the Python standard library instead of `pandas`, `OR-Tools`, or `Pyomo`. Defend that choice and tell me where it breaks down.

### What the Interviewer Is Testing
Technology trade-off judgment, understanding of when "no dependencies" is a strength vs. premature reinvention.

### Strong Answer
Using 100% Python standard library inside `mine_scheduler/` was intentional for a prototype with 60–300 blocks. `backend/requirements.txt` literally only has `fastapi` and `uvicorn[standard]`. That meant zero C++ wheel issues across Windows/Linux machines, tiny Docker images (`python:3.11-slim`), and completely transparent algorithmic code—every loop in `MineScheduler` and `optimize_block_order` is inspectable without black-box solver wrappers.

At the current scale (`max_blocks <= 300`, 2,000 drillhole rows), `csv.DictReader` and Python dicts finish in roughly a second. The trade-off, however, shows up starkly in `optimizer.py`: writing a custom depth-first branch-and-bound in pure Python forced me to add `beam_width=6` and `node_budget=50_000` and simplify the objective to a serial surrogate, yet it still hits the node budget in ~1 second for 20 blocks and produces worse schedules than greedy heuristics.

The realistic alternative is keeping `mine_scheduler`'s clean interfaces (`Block`, `TaskWindow`) while plugging in `OR-Tools CP-SAT` or `HiGHS` (via `highspy`/`scipy.optimize.milp`) for the exact/optimization scenario, and `duckdb`/`polars` if drillhole inputs grow to hundreds of thousands of rows. I would trigger that migration as soon as we need provable optimality gaps, multi-unit truck allocation, or blending/stockpile constraints.

### Likely Follow-Up
- If you introduced `OR-Tools CP-SAT`, how would you keep the heuristic baselines and existing `MineScheduler` architecture useful?

### Strong Follow-Up Direction
CP-SAT can take a warm-start hint from the best greedy heuristic (`priority_heuristic`), and `MineScheduler` acts both as a fast sub-millisecond baseline for interactive previews and as an independent deterministic feasibility checker/fallback if CP-SAT hits a time limit.

### Red Flags to Avoid
- Claiming pure Python branch-and-bound is competitive with C++ CP/MIP solvers.
- Saying `pandas` was avoided for "performance" on a 2,000-row CSV.

---

## 4. Question
**Data Model:** Look at `mine_scheduler/models.py` and `prepare_web_data.py`. How did you model blocks, tasks, and precedence, and what subtle modeling flaw exists in how `block_model.csv`, `ore_blocks.csv`, and `tasks.csv` relate to `MineScheduler`?

### What the Interviewer Is Testing
Deep knowledge of the actual data model, schema redundancy, and ability to spot modeling flaws in one's own code.

### Strong Answer
In memory (`models.py`), the core entities are frozen dataclasses: `Block`, `MaintenanceWindow`, `TaskWindow`, and `SchedulerConfig`. On disk, `prepare_web_data.py` generates a rich `block_model.csv`, filters it to `ore_blocks.csv` (and its scheduler alias `blocks.csv`), derives `block_precedence.csv` (and alias `precedence.csv`), and also emits `tasks.csv` and `task_precedence.csv`.

There are two subtle flaws I'd call out immediately. First, **artifact duplication and drift risk**: `MineScheduler` doesn't actually read `tasks.csv` or `task_precedence.csv`—it reads `blocks.csv` and `precedence.csv` and expands each block into `drill -> blast -> haul` internally in `_schedule_block()`. `tasks.csv` and `task_precedence.csv` exist purely for UI/user observability, so if someone edits `task_precedence.csv`, the scheduler won't reflect it. Second, **waste filtering before precedence**: `derive_block_model()` slices top `max_blocks` by `priority_signal`, `derive_ore_blocks()` filters out `WASTE`, and *then* `derive_block_precedence_with_spatial_context()` runs on `ore_blocks`. If low-grade waste sits physically above an ore block, that overburden dependency vanishes from the graph.

The current model was reasonable for inspecting both block-level and task-level graphs in a small prototype, and with `max_blocks=60` all top blocks happen to be ore (`>= 0.8% Cu`). In a cleaner redesign, I'd compute precedence on the full `block_model` (including waste), have a single canonical `ScheduleInput` JSON/SQLite representation, and derive `tasks.csv` from the scheduler's actual task expansion rather than maintaining parallel derivation code.

### Likely Follow-Up
- Notice also how `block_id` is encoded (`H{hole_id}_B{P|M}{abs(bench):04d}`) and `bench` is stored as `str` in `Block`. Any risks there?

### Strong Follow-Up Direction
Storing `bench` as `str` works for dictionary keys (`bench_reentry_ready[block.bench]`) but prevents numeric vertical ordering inside `scheduler.py` without re-casting, and `hole_id` uniqueness assumes a single site without special characters. Switching `bench` to `int` (elevation in meters) in `models.py` makes spatial logic cleaner.

### Red Flags to Avoid
- Claiming `MineScheduler` schedules directly from `tasks.csv` and `task_precedence.csv`.
- Missing the waste-exclusion precedence gap.

---

## 5. Question
**API & Interface Design:** `POST /api/pipeline/run` triggers data preparation, six scenario runs, and SVG/HTML report generation synchronously inside a single HTTP call. Why was that acceptable initially, and how would you redesign the API contract as workload grows?

### What the Interviewer Is Testing
REST API design, synchronous vs. asynchronous boundaries, validation, and backward-compatible evolution.

### Strong Answer
In `backend/app/main.py`, `run_pipeline` is a synchronous `def` endpoint taking a Pydantic-validated `PipelineRunRequest` and returning `PipelineRunResponse` directly. For the initial MVP, that was a great trade-off: `PipelineRunRequest` caps `max_blocks` at `300` and `exact_solver_limit` at `30`, and `optimizer.py` caps search at `50,000` nodes (~1 second in the current 20-candidate run), so a synchronous POST kept the Next.js frontend simple—one `fetch` call, one `useTransition` spinner, and immediate state update without polling or WebSockets.

However, the contract has real limitations today. It has no idempotency key, ties up a Uvicorn worker thread for the full compute duration, leaves `data/web_derived/` partially overwritten if a `ValueError` occurs mid-run, and lets domain errors bubble as unhandled HTTP 500s instead of structured 422 responses.

The realistic alternative when `max_blocks` or solver complexity grows is an asynchronous job pattern: `POST /api/v1/runs` validates the payload, creates a `run_id` record in `queued` state, enqueues the job (Redis/Celery or Dramatiq), and immediately returns `202 Accepted` with a `Location` header to `GET /api/v1/runs/{run_id}`. Results and artifacts are then fetched under `/api/v1/runs/{run_id}/datasets/...`. I would switch to async the moment p95 run latency approaches ~5–10 seconds, or as soon as we add an exact CP-SAT/MIP solver or multi-user access.

### Likely Follow-Up
- Look at `DashboardResponse.schedule_metrics` in `backend/app/schemas.py` (`dict[str, int]`) versus `PipelineRunResponse.schedule` (`dict[str, Any]` with floats). Why is that dangerous?

### Strong Follow-Up Direction
`get_dashboard_snapshot` truncates `discounted_npv` and `net_value` with `int(float(...))`, while `run_pipeline` returns floats and the UI parses `scenario_comparison` CSV strings with `asNumber()`. Standardizing a single typed `ScenarioSummary` Pydantic schema across both endpoints eliminates silent precision mismatch and `dict[str, Any]` opacity.

### Red Flags to Avoid
- Saying "just make the FastAPI endpoint `async def`"—making a CPU-bound function `async def` without offloading it to a thread/process pool actually *blocks the entire event loop* and makes concurrency worse!

---

## 6. Question
**Authentication & Authorization:** Your backend exposes `POST /api/pipeline/run`, `GET /api/datasets/{dataset_name}`, and `GET /api/artifacts/{artifact_name}` with zero authentication. If an organization wanted to deploy MinePlan AI internally for multiple mine planners, what auth/authz model would you add?

### What the Interviewer Is Testing
Security architecture, understanding of the gap between local demo and multi-user enterprise deployment, and least-privilege design.

### Strong Answer
Today, there is no authentication, session handling, or authorization anywhere in `backend/` or `frontend/`—anyone who can reach port `8000` can trigger 50,000-node optimization runs and overwrite `data/web_derived/`. For a local coursework demo, omitting auth avoided credential management overhead so reviewers could open `localhost:3000` and test immediately.

For an internal multi-planner deployment, I wouldn't roll custom password hashing unless forced; I'd integrate corporate OIDC/SSO (e.g., via an API gateway or FastAPI JWT bearer verification against the org's IdP) and introduce three clear roles: `viewer` (read-only access to published runs, datasets, and reports), `planner` (can trigger `POST /api/runs` and own/delete their own runs), and `admin` (can manage shared baseline datasets and fleet configs). Crucially, authorization must be tied to **resource ownership / site scope**—a planner in Site A shouldn't read or overwrite Site B's runs.

Before adding auth, we also have to refactor storage from the single `data/web_derived/` directory to `run_id`-scoped records owned by `user_id`/`site_id`, because RBAC means little if all users write into the same folder. I'd prioritize this immediately before hosting the app on any shared network or cloud VM.

### Likely Follow-Up
- If you added cookie-based sessions instead of Bearer tokens, what new browser vulnerability would your current `CORSMiddleware` configuration interact with?

### Strong Follow-Up Direction
Point out `allow_origins=["*"]` with `allow_credentials=False` in `backend/app/main.py:42-48`. Switching to cookies (`allow_credentials=True`) forbids wildcard origins in browsers, and requires strict origin allowlisting plus CSRF protection (SameSite cookies + CSRF tokens) on state-changing `POST` requests.

### Red Flags to Avoid
- Saying "we only need a simple hardcoded API key in `frontend/.env.local`"—anything prefixed with `NEXT_PUBLIC_` is shipped publicly to every user's browser!

---

## 7. Question
**Reliability & Failure Handling:** Trace what happens if a user passes custom data with a cyclic precedence graph, or if no blocks pass the 0.8% Cu ore cutoff, or if a run fails halfway through `run_web_pipeline()`. How resilient is the system today?

### What the Interviewer Is Testing
Failure-mode analysis, atomicity/transaction boundaries, and defensive error handling.

### Strong Answer
The system detects major graph errors, but its failure handling is brittle and non-atomic. Specifically:
1. **Cyclic precedence:** `MineScheduler.solve()` detects when `ready` is empty while `unscheduled` is non-empty and raises a descriptive `ValueError("No schedulable blocks remain...")`. That's good domain validation, *but* `backend/app/main.py` doesn't catch `ValueError`, so the client gets an opaque HTTP 500 instead of a 422 explaining the cycle.
2. **Zero ore blocks:** In `prepare_web_data.py`, `derive_block_model()` calls `min(scores)` on line 134 without checking if `block_model` is empty, and if all blocks are `WASTE`, `write_schedule_csv()` raises `ValueError("No tasks were produced.")`.
3. **Partial failure corruption:** `run_web_pipeline()` writes directly into `data/web_derived/` sequentially—first `prepare_web_dataset` overwrites the 10 input/prep CSVs, then each of the 6 scenarios writes its CSV, then `schedule_output.csv` and reports are written. If scenario 6 raises an exception, `data/web_derived/` ends up with *new* `block_model.csv` paired with *stale* `schedule_output.csv` and `project_report.html`.

For a local MVP, failing loudly via exceptions was fast to build. To make it reliable, I'd validate inputs upfront (e.g., topological sort cycle check before scheduling, explicit empty-set guard), map domain `ValueError`s to HTTP `422 Unprocessable Entity`, and enforce **atomic staging**: write every artifact for a run into a temporary `data/runs/{run_id}.tmp/` directory and only rename/promote it (or commit the DB transaction) once all 6 scenarios and exports succeed.

### Likely Follow-Up
- What happens in `MineScheduler._find_earliest_start()` if maintenance windows block a resource for too long or a schedule exceeds 1 year?

### Strong Follow-Up Direction
`SchedulerConfig.max_search_hour` defaults to `24 * 365` (8,760 hours). If a task can't fit (e.g., if `units_offline >= capacity` permanently, or horizon overflows), `_find_earliest_start` scans all 8,760 hours and raises `ValueError("Unable to place task...")`. Even worse, `derive_maintenance()` generates maintenance only up to `horizon_hours`, so beyond `horizon_hours` maintenance silently drops to zero—another subtle modeling edge case to validate.

### Red Flags to Avoid
- Claiming FastAPI's Pydantic validation prevents pipeline failures (Pydantic only checks the 5 scalar parameters, not graph cycles or file contents).

---

## 8. Question
**Performance:** Looking at `backend/app/main.py`, `scheduler.py`, and `optimizer.py`, where are the main CPU and I/O bottlenecks today, and what would you measure before trying to optimize them?

### What the Interviewer Is Testing
Performance profiling mindset, ability to spot concrete O(N) / O(H*D) / I/O anti-patterns in code without guessing benchmarks.

### Strong Answer
Just from reading the code, there are four clear performance hotspots:
1. **Double full-file CSV reads (`backend/app/main.py` & `pipeline.py`):** On `GET /api/datasets/{dataset_name}?limit=50`, `main.py` calls `read_csv_rows(path, limit=50)` AND `count_csv_rows(path)`. Inside `pipeline.py:261-267`, `read_csv_rows` calls `list(reader)`—loading the *entire* CSV into memory before slicing `rows[:limit]`—and then `count_csv_rows` opens and iterates the whole file a second time. Also, on initial page load, `page.tsx` fetches `block_model?limit=500` separately even though `dashboard` already ran.
2. **Repeated raw input parsing:** Every `POST /api/pipeline/run` re-reads all 2,000 rows of `geomet_drillholes.csv` from disk even though `external_data/` is static.
3. **Branch-and-bound bounding cost (`optimizer.py:61-79`):** At every visited node (up to 50,000), `optimistic_bound()` constructs and sorts a list of remaining blocks (`O(K log K)` per node).
4. **Hourly linear scan (`scheduler.py:158-161`):** `_find_earliest_start` iterates hour-by-hour checking `duration` consecutive hours (`O(H * D)` per task), which degrades if makespan grows into thousands of hours.

Before optimizing anything, I wouldn't guess—I'd instrument `run_web_pipeline()` with `time.perf_counter()` per phase (`prepare_web_dataset`, each heuristic, `optimize_block_order`, SVG/report export) and profile API memory/CPU under `max_blocks=300, exact_solver_limit=30`. In `scenario_comparison.csv`, we already see `optimize_block_order` took `1.022s` for 20 candidates at 50k nodes, so I suspect B&B + CSV re-parsing dominate today. Quick wins would be single-pass streaming/counting in `read_csv_rows`, caching parsed `geomet_drillholes.csv` in memory, and pre-sorting `remaining` once before `optimistic_bound()` rather than sorting at every node.

### Likely Follow-Up
- How could you eliminate the `O(H * D)` linear scan in `CapacityCalendar` if tasks had long durations or multi-year horizons?

### Strong Follow-Up Direction
Represent resource availability as merged free time intervals (or a sweep-line event list of capacity changes from placed tasks and maintenance windows) rather than an hourly dictionary. Then finding the earliest contiguous window of length `duration` jumps directly between capacity-change timestamps instead of stepping hour-by-hour.

### Red Flags to Avoid
- Inventing fake latency numbers ("the endpoint takes 45ms").
- Jumping straight to "add Redis caching" before profiling or fixing obvious double-read I/O in `read_csv_rows`.

---

## 9. Question
**Scalability:** What breaks first if we increase `max_blocks` from 60 to 5,000 and serve 50 concurrent planners instead of one local user?

### What the Interviewer Is Testing
Scalability bottleneck analysis across compute, storage, memory, and browser rendering.

### Strong Answer
At 5,000 blocks and 50 concurrent users, four layers break in sequence:
1. **Storage & Concurrency (breaks immediately at 2+ users):** All runs read and write the single `data/web_derived/` folder. Concurrent `POST /api/pipeline/run` calls would overwrite each other's CSVs mid-flight and corrupt `/api/dashboard` snapshots.
2. **API Workers & Compute (`optimizer.py` + `prepare_web_data.py`):** Synchronous blocking routes would saturate Uvicorn workers. In `prepare_web_data.py:196-214`, `derive_block_precedence_with_spatial_context` checks pairs against the nearest upper bench ($O(B^2 / \text{benches})$); and `optimizer.py` with `candidate_limit=20` would only optimize 0.4% of 5,000 blocks unless raised, at which point `node_budget=50,000` exhausts immediately without exploring meaningful depth. Meanwhile, `MineScheduler._find_earliest_start()` would scan thousands of hours for 15,000 tasks (`5000 * 3`).
3. **Frontend & Visualization (`visualization.py`, `page.tsx`):** `generate_gantt_svg` draws a `32px`-high SVG row per block—5,000 blocks creates a **160,000-pixel-tall inline SVG** embedded in HTML, which would freeze or crash the browser tab inside `<iframe srcDoc>`. And Recharts `ScatterChart` / `BarChart` would lag if fetching all 5,000 blocks without server-side aggregation.
4. **Horizontal Scaling:** Because `data/web_derived/` lives on container-local disk (`./data:/app/data`), adding backend replicas breaks unless state moves to shared storage.

To scale to 5,000 blocks and 50 users, I'd move to: (a) run-scoped PostgreSQL + S3 storage and an async worker pool (`Celery`/`RQ`), (b) spatial indexing (KD-tree/grid hash) for precedence and a CP-SAT/MIP solver for scheduling, and (c) server-side pagination/aggregation for charts plus a virtualized canvas/windowed React Gantt instead of a monolithic 160k-px SVG.

### Likely Follow-Up
- Even if you keep the API single-instance for a small team, why shouldn't you just launch Uvicorn with `--workers 4` today?

### Strong Follow-Up Direction
Multiple workers still share `./data/web_derived/` on disk without file locks, so 4 workers actually *enables* concurrent writes to collide—and in-memory caching wouldn't share across processes. You must isolate state by `run_id` (and atomic writes or DB transactions) *before* scaling workers.

### Red Flags to Avoid
- Saying "put a load balancer in front of FastAPI" without addressing the shared `data/web_derived/` filesystem state.

---

## 10. Question
**Concurrency & Consistency:** Suppose User A triggers `POST /api/pipeline/run` with `bench_height=10` while User B is viewing the dashboard and clicks the "Tasks" tab (`GET /api/datasets/tasks`). What exact race condition occurs, and how would you fix it cleanly?

### What the Interviewer Is Testing
Concurrency reasoning, read/write consistency, and practical synchronization vs. architectural isolation.

### Strong Answer
Right now, `POST /api/pipeline/run` writes directly to `DEFAULT_OUTPUT_DIR` (`data/web_derived/`) in place. Suppose User A's run calls `prepare_web_dataset()`, which overwrites `block_model.csv`, `tasks.csv`, and `block_precedence.csv` for `bench_height=10`, and is halfway through running the 6 scenarios (which takes ~1+ second). At that exact moment, User B calls `GET /api/datasets/tasks` and `GET /api/artifacts/report_html`: User B receives `tasks.csv` from User A's `bench_height=10` run alongside `project_report.html` from the *previous* run—a torn, inconsistent snapshot. Worse, if User B calls `GET /api/datasets/schedule` *while* `write_schedule_csv` is truncating and writing `schedule_output.csv`, User B can read an empty or truncated CSV!

For a single-user local MVP, no locking was added to keep the pipeline dead simple. There are two levels of fix:
- **Minimal local fix (if keeping single-folder semantics):** Guard `run_web_pipeline()` with an inter-process/threading lock, write outputs to a staging directory (`data/web_derived.staging`), and atomically swap or update a `latest_run_id` pointer file.
- **Proper architectural fix:** Assign every execution an immutable `run_id` (`data/runs/{run_id}/` or database rows keyed by `run_id`), bind the frontend's dashboard/dataset/artifact requests to `/api/runs/{run_id}/...`, and only update the user's active `run_id` once the entire run completes. That gives snapshot isolation with zero read blocking.

### Likely Follow-Up
- On Windows (your local dev OS) vs. Linux (your Docker container), is replacing a populated directory `data/web_derived` atomic?

### Strong Follow-Up Direction
No—renaming/replacing a non-empty directory across processes isn't atomic on Windows (especially if another process has an open file handle to `report_html` or a CSV). Writing to immutable `runs/{run_id}/` directories and atomically updating a tiny `latest.json` pointer—or using SQLite WAL / PostgreSQL transactions—avoids in-place overwrite collisions altogether.

### Red Flags to Avoid
- Suggesting `threading.Lock()` in Python solves it if Uvicorn runs multiple worker processes (`--workers > 1`) or if readers don't also coordinate via immutable snapshots.

---

## 11. Question
**Security:** Reviewing `backend/app/main.py` and `frontend/app/page.tsx`, what security and XSS/injection risks exist today, and what already protects against path traversal?

### What the Interviewer Is Testing
Practical AppSec review grounded in actual code rather than generic checklists.

### Strong Answer
Looking closely at the code, there's one good safeguard already in place and three real gaps:
- **What's already protected:** `GET /api/datasets/{dataset_name}` and `GET /api/artifacts/{artifact_name}` in `backend/app/main.py` look up `dataset_name` and `artifact_name` inside static allowlist dictionaries (`DATASET_FILES` and `ARTIFACT_FILES`) and return 404 if missing. That cleanly blocks path traversal (`../../etc/passwd`). Similarly, `reporting.py` and `visualization.py` wrap interpolated strings in `html.escape()`.
- **Gap 1 — Unauthenticated Compute & File Overwrite:** `POST /api/pipeline/run` has no auth or rate limiting, so anyone with network access can repeatedly trigger 50,000-node branch-and-bound runs (compute DoS) and overwrite `data/web_derived/`.
- **Gap 2 — Unsandboxed `<iframe srcDoc>` (`frontend/app/page.tsx:667-671`):** The Live Report Viewer injects `previewContent` fetched from `/api/artifacts/{selectedArtifact}` into `<iframe srcDoc={previewContent} />` with **no `sandbox` attribute**. While `reporting.py` escapes strings today, `srcDoc` runs in the parent document's origin by default; if an unescaped string ever entered `project_report.html` (e.g., from a future dataset upload), script execution would have full access to the frontend origin.
- **Gap 3 — Wildcard CORS & Non-Root Containers:** `CORSMiddleware` allows `allow_origins=["*"]`, and both `Dockerfile`s run as `root`.

For local `localhost` development, these were acceptable shortcuts. Before any shared deployment, I'd add `sandbox=""` (since neither `project_report.html` nor `gantt_chart.html` needs JavaScript!) to the `iframe`, restrict `allow_origins` via environment variable, add auth + rate limiting on `POST`, and set a non-root `USER` in both Dockerfiles.

### Likely Follow-Up
- Wait: `gantt_html` embeds `gantt_chart.svg` inline, and `report_html` uses pure CSS. Would `sandbox=""` break either of them?

### Strong Follow-Up Direction
Verify from `visualization.py:81-145` and `reporting.py:75-206`: neither generates any `<script>` tags, forms, or popups—they are purely static HTML + CSS + inline SVG. So `sandbox=""` (most restrictive) preserves 100% of styling and layout while completely blocking script execution and same-origin access.

### Red Flags to Avoid
- Claiming the API is vulnerable to SQL injection (there is no SQL database) or path traversal on `/api/datasets/{name}` (the `DATASET_FILES` dict already blocks it).
- Missing the unsandboxed `<iframe srcDoc>` in `page.tsx`.

---

## 12. Question
**Testing:** There are zero automated tests in this repository (`tests/` doesn't exist). If I gave you two days to add high-leverage tests before handing this codebase to another team, what exact tests would you write first?

### What the Interviewer Is Testing
Pragmatic testing prioritization—focusing on domain invariants and high-risk integration seams rather than chasing 100% line coverage.

### Strong Answer
With zero existing tests, my top priority wouldn't be UI snapshot tests—it would be a **deterministic schedule feasibility invariant suite** in `pytest`. Because MinePlan AI is a constraint-satisfaction scheduler, silent constraint bugs are far more dangerous than crashes.

In two days, I'd build a realistic three-tier pyramid:
1. **Core Scheduling Invariants (~70% effort):** Write a helper `assert_valid_schedule(tasks, blocks, precedence, capacities, maintenance, config)` and run it across all 6 scenarios (`DEFAULT_SCENARIOS`) and edge cases (`bench_height` 10–30, `max_blocks` 10–120). It would assert: every input block has exactly `drill`, `blast`, `haul` tasks; `drill_end <= blast_start`; `blast_end + post_blast_wait_hours <= haul_start`; `predecessor.haul_end <= successor.drill_start`; same-bench blast re-entry gaps hold; and for every hour `t` and resource `r`, active tasks `<= available(r, t)`.
2. **Domain Unit & Edge-Case Tests:** Test `economics.py` (which immediately exposes the `%` vs. decimal `ore_grade` unit mismatch), `prepare_web_data.py` precedence arc generation (same-hole vs. spatial), and failure paths in `MineScheduler.solve()` (cyclic precedence raising `ValueError`, infeasible `max_search_hour`).
3. **API Integration Tests (~20%):** Use FastAPI `TestClient` with `tmp_path` overrides so tests don't clobber `data/web_derived/`, testing `PipelineRunRequest` bounds (`422` errors), `404` on invalid dataset/artifact names, and end-to-end `POST /api/pipeline/run` -> `GET /api/dashboard`.
4. **Minimal E2E Smoke (~10%):** One Playwright check verifying the dashboard loads, triggers a run, and renders the leaderboard without console errors.

I'd prioritize invariants first because once the invariant checker exists, any future change—like fixing `optimizer.py` or upgrading to CP-SAT—cannot silently violate mining safety or precedence rules.

### Likely Follow-Up
- If you ran that `assert_valid_schedule` invariant checker on `MineScheduler` today, is there any edge case where two blocks on the same bench could interact unexpectedly?

### Strong Follow-Up Direction
Yes! Point directly to `scheduler.py:132-156`: `bench_reentry_ready[block.bench]` is checked before `drill_start` and `blast_start`, *not* before `haul_start` of another block on the same bench. So if Block A and Block B share a bench, and Block A already blasted earlier, Block A's `haul` could overlap Block B's post-blast `blast_reentry_gap_hours` window unless `haul_start` also checks bench re-entry (or blast exclusion). Writing the invariant test forces the team to explicitly decide and enforce the exact safety rule!

### Red Flags to Avoid
- Saying "I'd mock out `MineScheduler` to unit test `pipeline.py`"—mocking the core solver hides the actual scheduling bugs.
- Claiming existing tests pass when none exist.

---

## 13. Question
**Deployment & Operations:** Inspecting `docker-compose.yml` and `frontend/Dockerfile`, if I run `docker compose up --build` and open the app from another machine on my network, what will break and why?

### What the Interviewer Is Testing
Containerization expertise, understanding of Next.js client-side environment variable bundling, and operational awareness.

### Strong Answer
Two things break if you access `docker compose up --build` from another machine—and there are other operational gaps too:
1. **Next.js `NEXT_PUBLIC_API_URL` build-time vs. runtime mismatch:** `docker-compose.yml` sets `NEXT_PUBLIC_API_URL=http://localhost:8000` under `frontend.environment` (which is injected at container *runtime*). However, `frontend/Dockerfile` runs `RUN npm run build` during image *build* time without an `ARG NEXT_PUBLIC_API_URL`. In Next.js, `NEXT_PUBLIC_*` variables are inlined into the static JavaScript bundle during `next build`. Because it wasn't set at build time, `frontend/app/page.tsx:61-65` bakes in its hardcoded fallback `"http://127.0.0.1:8000"`. From another machine's browser, `127.0.0.1:8000` tries to hit the *client's own laptop*, not the server!
2. **Inconsistent env var naming:** `frontend/.env.local.example` documents `NEXT_PUBLIC_API_BASE_URL`, whereas `docker-compose.yml` sets `NEXT_PUBLIC_API_URL` (`page.tsx` supports both, which masks the inconsistency locally).
3. **Operational absences:** There are no Docker `HEALTHCHECK`s, no non-root users, no CI/CD pipelines, no log aggregation, and no backups of `data/web_derived/`.

Why it slipped by: on the developer's own machine (`localhost:3000` talking to `127.0.0.1:8000`), the fallback happens to work! The cleanest fix—better than just adding Docker `ARG`s—is configuring Next.js `rewrites()` in `next.config.mjs` (or putting Nginx/Caddy in front) so the browser calls relative `/api/*` on the same origin and the server proxies to `http://backend:8000` internally. That makes the image environment-agnostic and eliminates CORS issues altogether.

### Likely Follow-Up
- Notice `docker-compose.yml` mounts `./data:/app/data` and `./external_data:/app/external_data`, while `backend/Dockerfile` also `COPY`s `data` and `external_data` into the image. What trade-off does that create?

### Strong Follow-Up Direction
In local Compose, the bind mounts override the baked image directories, persisting `data/web_derived/` on the host across container restarts. In production (e.g., ECS/Kubernetes), you wouldn't bake mutable `data/` into the image at all—you'd keep code immutable in the container and use managed DB/object storage.

### Red Flags to Avoid
- Assuming `environment:` in `docker-compose.yml` dynamically updates `process.env.NEXT_PUBLIC_API_URL` inside client-side React code after `next build`.

---

## 14. Question
**Observability:** If a user reports that clicking "Rebuild + Compare + Export" produced a suboptimal schedule or hung, what visibility do we currently have in the codebase to diagnose it, and what observability would you add?

### What the Interviewer Is Testing
Production debugging and observability design (logs, traces, metrics, domain telemetry).

### Strong Answer
Today, observability is minimal and ad-hoc. In `frontend/app/page.tsx`, there is a single `console.log` on mount and `console.error` on failed fetches; in `mine_scheduler/`, `cli.py`, `prepare_web_data.py`, and `run_pipeline.py` print summary lines to stdout, while `backend/app/main.py` emits nothing beyond Uvicorn's default access logs.

Interestingly, the best observability currently in the project is **domain search telemetry** inside `optimize_block_order()` (`optimizer.py:165-177`): it records `visited_nodes`, `pruned_nodes`, `beam_width`, `node_budget`, `budget_exhausted`, `elapsed_seconds`, `best_surrogate_objective`, and `candidate_blocks`, and writes them into `data/web_derived/scenario_comparison.csv`. That's actually how we can prove from the repo why B&B underperformed (`budget_exhausted=True` at `50,000` nodes in `1.022s`).

To diagnose production hangs or quality regressions properly, I'd add three layers:
1. **Structured JSON logging with `run_id` correlation:** Log start/end, input parameters, and phase timings (`prepare_web_dataset`, each scenario, `optimize_block_order`, exports) so we see immediately *which* stage stalled or failed.
2. **Prometheus/OpenTelemetry metrics:** Track request duration histograms per endpoint, solver `elapsed_seconds`, `budget_exhausted` counter, and HTTP 4xx/5xx rates.
3. **Surfacing solver diagnostics in the UI:** Today `scenario_comparison.csv` records `budget_exhausted` and `visited_nodes`, but `frontend/app/page.tsx` doesn't display those columns on the Leaderboard cards—surfacing a `"Budget Exhausted"` badge in the UI gives immediate user visibility too.

### Likely Follow-Up
- How would you debug a sudden jump in `POST /api/pipeline/run` p95 latency from 1.5s to 20s if the parameter bounds didn't change?

### Strong Follow-Up Direction
Check per-stage timing logs first: (a) if `prepare_web_dataset` spiked, inspect `external_data/geomet_drillholes.csv` row count or spatial precedence pair count (`spatial_radius=2000` expands neighbor checks); (b) if `MineScheduler.solve` spiked, check `makespan_hours` and `max_search_hour` (more blocks or tighter `BLAST=2` / maintenance bottlenecks push `_find_earliest_start` further); (c) if `optimize_block_order` spiked, check `elapsed_seconds` and `visited_nodes` at `exact_solver_limit=30`.

### Red Flags to Avoid
- Saying "we'd attach a debugger in production" or "we already have logging via `print()`".

---

## 15. Question
**External-Service Dependency:** Your system depends on `geomet_drillholes.csv` and `north_pit_mine.json` in `external_data/`. Since those are vendored locally, are there any external dependency risks—and what changes if you move to live data feeds?

### What the Interviewer Is Testing
Dependency resilience, schema contract fragility, and runtime vs. build-time external dependencies.

### Strong Answer
At runtime, the backend has **zero network dependencies** because both the Zenodo GeoMet CSV and the OpenMines repository (`openmines-main/`) are vendored locally in `external_data/`. The only external runtime call in the entire app is `frontend/app/layout.tsx:18-23`, which loads `Inter` and `JetBrains Mono` from Google Fonts CDN (and degrades gracefully to system fonts if offline).

However, vendoring `external_data/` doesn't eliminate external-dependency risk—it freezes two **brittle schema contracts**:
1. `prepare_web_data.py:72-86` assumes exact CSV column names (`HOLEID`, `X`, `Y`, `Z`, `Cu ppm`, `Ag ppm`) with zero missing/non-numeric values (`float(sample["Cu ppm"])` crashes on empty strings or `"NA"`).
2. `derive_resources()` (`prepare_web_data.py:222-237`) indexes `config["charging_site"]["trucks"]` and `config["load_sites"]` directly—any OpenMines schema update breaks with `KeyError`. Also, `external_data/` includes the entire `openmines-main` repo and `openmines_main.zip` (~extra dead weight in the repo and Docker context because `.dockerignore` doesn't exclude `openmines_main.zip`).

If we moved to live external ingestion (e.g., querying a geological assay store or fleet management API), I would decouple ingestion into an ETL/adapter step with strict Pydantic/Pandera schema validation, last-known-good snapshot fallback if the upstream API fails, timeouts/retries with backoff, and explicit data provenance versioning (`dataset_version`) attached to every `run_id`.

### Likely Follow-Up
- Why shouldn't `POST /api/pipeline/run` fetch `geomet_drillholes.csv` from Zenodo live on demand?

### Strong Follow-Up Direction
Fetching external datasets on the hot request path couples solver availability and latency to third-party uptime, introduces rate-limit/network failures, and breaks reproducibility if the upstream file mutates. Ingestion and scheduling must remain separate lifecycles.

### Red Flags to Avoid
- Claiming the project connects to Zenodo or OpenMines APIs dynamically today (it reads local files only).

---

## 16. Question
**Most Important Trade-Off:** What is the single most consequential engineering trade-off in MinePlan AI right now, and how do you justify whether it was the right call for this stage?

### What the Interviewer Is Testing
Critical self-evaluation, ability to identify the central architectural/algorithmic trade-off rather than a minor detail.

### Strong Answer
The most consequential trade-off is **choosing an inspectable, bounded heuristic-plus-surrogate-B&B pipeline over a full mathematical optimization solver (MIP/CP-SAT)**.

Look at what that choice gave us: `mine_scheduler` is 100% pure Python stdlib, runs in ~1 second for 60 blocks, cleanly models non-linear operational rules (`blast_reentry_gap_hours`, `post_blast_wait_hours`, hourly `MaintenanceWindow` capacity drops), and lets users compare six intuitive strategies side-by-side in the Next.js Command Deck. For an AIFA Classical AI course project (`AIFA_Course_Project_Guidelines.pdf`), demonstrating state-space search, constraint satisfaction, and dispatch heuristics transparently was the exact right priority.

The cost of that trade-off is visible right in `data/web_derived/scenario_comparison.csv`: because true joint resource-constrained scheduling over 60 blocks is too large for pure-Python exact search, `optimizer.py` optimizes a *reduced 20-block serial surrogate*, which diverges from `MineScheduler`'s parallel resource calendar and ends up scoring **lower** discounted NPV (`6.662B`) than `priority_heuristic` (`6.677B`).

I'd keep this simple design for interactive educational demos under ~100 blocks, *after* fixing the B&B surrogate to respect parallel resources. I would replace it with `OR-Tools CP-SAT` or a time-indexed MIP when stakeholders require provable optimality bounds, blending constraints, or multi-period scheduling at 300+ blocks.

### Likely Follow-Up
- If you had to fix `optimizer.py` *without* adding `OR-Tools`—keeping it pure Python—why would beam search over the *real* `MineScheduler` calendar work better than the current DFS branch-and-bound?

### Strong Follow-Up Direction
With `CapacityCalendar` incremental cloning (or state rollback), each search expansion can compute the *exact* parallel `haul_end` hour for a block given concurrent `DRILL=5`, `BLAST=2`, `HAUL=71` availability and external predecessors. Even a narrow beam search (`beam_width=6`, depth `20`) using true parallel completion times wouldn't be misled by a serial timeline, guaranteeing it at least matches the best greedy dispatch rule it seeds with.

### Red Flags to Avoid
- Pretending `optimized_branch_and_bound` is currently finding the global optimum.
- Ignoring the evidence in `data/web_derived/scenario_comparison.csv`.

---

## 17. Question
**Technical Debt:** Between the `optimizer.py` surrogate mismatch, the `economics.py` grade-unit scaling bug, and the lack of automated tests, which piece of technical debt would you pay down first and why?

### What the Interviewer Is Testing
Engineering prioritization, blast-radius analysis, and sequencing fixes safely.

### Strong Answer
I would pay them down in a strict dependency order: **Tests first -> `economics.py` bug second -> `optimizer.py` mismatch third**.

Specifically, here is what each piece of debt is:
1. **Zero automated tests:** No safety net exists anywhere in `mine_scheduler/` or `backend/`.
2. **`economics.py` unit-scaling bug:** `prepare_web_data.py:87` computes `ore_grade = round(mean_cu_ppm / 10000.0, 4)` (so 21,375 ppm becomes `2.1375`, i.e., **2.1375%**). Then `economics.py:25` computes `revenue = tonnage * ore_grade * 9200.0` without dividing `ore_grade` by `100.0`—inflating revenue and net value 100x (~$196.6M for 10,000 tonnes at 2.1% Cu instead of ~$1.96M).
3. **`optimizer.py` surrogate mismatch:** `optimized_branch_and_bound` ranks 6th out of 6 scenarios in `scenario_comparison.csv` because its serial objective disagrees with `MineScheduler`'s parallel execution.

I'd write the **schedule invariant and economics unit tests first**—that takes a couple of hours and locks down the behavior of `MineScheduler` and `compute_block_economics`. Next, I'd fix the `/ 100.0` factor in `economics.py` (low risk, immediate accuracy win, verified by the new test). Only *with* the invariant checker in place would I refactor `optimizer.py` (and the `bench_reentry_ready` check on `haul` in `scheduler.py`), because search/scheduler changes are high-risk without regression tests. Doing it in reverse order risks breaking constraints silently while fixing the optimizer.

### Likely Follow-Up
- Does the 100x revenue inflation in `economics.py` invalidate the *relative ranking* between the 6 scenarios in `scenario_comparison.csv`?

### Strong Follow-Up Direction
Explain precisely: since `total_tonnage` (`350,000`) and block sets are identical across all 6 scenarios, multiplying revenues by 100 dominates operating costs (`5.77M` vs `6.84B` revenue), which actually *underweights* drilling/blasting/hauling costs relative to metal revenue and changes the margin between high-tonnage and low-cost blocks. So fixing it can subtly change `net_value` and `discounted_npv` rankings!

### Red Flags to Avoid
- Refactoring `optimizer.py` first without tests, or dismissing the `economics.py` bug as "just a display issue."

---

## 18. Question
**Redesign With More Time:** If you were starting MinePlan AI from scratch today with hindsight from this codebase, what three architectural changes would you make on day one?

### What the Interviewer Is Testing
Reflective engineering maturity—learning from concrete pain points in the current repo.

### Strong Answer
With hindsight from building and reviewing this repo, I'd change three things from day one:

1. **Unified Run-Scoped Persistence & Solver Interface (`run_id` from day one):** Instead of writing directly to `data/web_derived/` and hardcoding `DEFAULT_SCENARIOS` inside `pipeline.py`, I'd store inputs and scenario results in SQLite (easily swappable to Postgres) keyed by `run_id`, and define a clean `SolverProtocol` so heuristics, bounded search, and CP-SAT share one contract. That prevents concurrency races, fixes the `run_pipeline.py` vs. `pipeline.py` default drift, and eliminates duplicate `tasks.csv`/`blocks.csv` aliases.
2. **True Parallel Objective Evaluation & Full-Model Precedence:** I'd construct precedence over *all* blocks (including waste overburden) before filtering, and evaluate candidate orderings against the actual parallel `CapacityCalendar` rather than a serial surrogate—ensuring optimization scenarios never regress below greedy heuristics.
3. **BFF / Same-Origin Proxy & Modular Frontend:** Instead of a monolithic 827-line `page.tsx` fetching directly across origins with build-time `NEXT_PUBLIC_*` env vars (which broke `docker-compose.yml` for remote browsers), I'd configure Next.js API rewrites to proxy `/api/*` to FastAPI, split `page.tsx` into focused components with Zod schema validation, and add `sandbox=""` on report iframes.

I didn't do all of that initially because the goal was validating the Classical AI pipeline end-to-end as fast as possible for coursework; with those three foundations, scaling to multi-user production later wouldn't require rewriting the core.

### Likely Follow-Up
- Of those three day-one changes, which one gives the biggest return with the smallest effort?

### Strong Follow-Up Direction
Unifying default config + introducing `run_id`-scoped output directories (even before adding Postgres). Simply writing each run to `data/runs/{run_id}/` and passing `run_id` in API queries takes minimal code while immediately solving concurrent-read corruption, enabling run history, and removing the global mutable directory bottleneck.

### Red Flags to Avoid
- Over-engineering the answer ("I'd start with Kubernetes, Kafka, and 6 microservices on day one").

---

## 19. Question
**Future Roadmap:** Suppose this prototype gets greenlit for a pilot with a real mining operations engineering team over the next six months. How would you sequence the roadmap?

### What the Interviewer Is Testing
Structured roadmapping, risk-driven sequencing, and alignment between engineering milestones and real user value.

### Strong Answer
I'd sequence a six-month pilot into three disciplined phases rather than jumping straight to ML or distributed scale:

- **Phase 1 — Weeks 1–2 (Correctness & Trust):** Before any real engineer looks at numbers, fix the `economics.py` grade-unit scaling (`/ 100.0`), build a `pytest` suite with a formal schedule feasibility invariant checker, align `optimizer.py` with parallel fleet calendars (so optimization actually beats greedy heuristics), and fix the `docker-compose.yml` API proxy + `iframe` sandbox.
- **Phase 2 — Months 1–2 (Domain Fidelity & Multi-User Safety):** Add waste overburden into the precedence graph and model multi-unit resource consumption (currently 1 block = 1 haul truck unit regardless of 71 available trucks). On the platform side, introduce `run_id`-scoped PostgreSQL/S3 persistence, async job execution (`202` + status polling), SSO/RBAC, and structured telemetry (`run_id` logs, stage timings).
- **Phase 3 — Months 3–6 (Optimization Scale & Real Inputs):** Swap the custom Python B&B for `OR-Tools CP-SAT` or a MIP solver (`HiGHS`) supporting grade-blending targets, stockpile buffers, and optimality gap reporting; add validated CSV/block-model upload workflows; and replace static SVG Gantt charts with an interactive, zoomable React timeline.

Every phase has a clear exit gate: Phase 1 proves mathematical and constraint correctness; Phase 2 makes multi-user pilot usage safe and realistic; Phase 3 scales problem size and economic fidelity.

### Likely Follow-Up
- Why defer custom file uploads and interactive React Gantt charts to Phase 3 instead of building them first so the pilot team can upload their own mines?

### Strong Follow-Up Direction
Uploading untrusted/arbitrary CSVs before you have auth, rate limiting, schema validation, waste-block precedence, and accurate economics creates a dangerous trap: users will upload real mine data, hit crashes (`KeyError` / `ValueError`), or see inflated 100x NPVs and immediately lose trust in the tool. Correctness and safety must precede self-serve ingestion.

### Red Flags to Avoid
- Proposing arbitrary calendar dates or vague milestones ("Phase 2: optimize everything with AI").

---

## 20. Question
**Measurement of Success:** How would you evaluate whether MinePlan AI is actually working well—both in terms of AI/scheduling quality and system/product health—once real planners start using it?

### What the Interviewer Is Testing
Ability to define concrete, repository-grounded KPIs covering algorithmic quality, reliability, and product adoption without inventing fake metrics.

### Strong Answer
Today the repository has no live metrics beyond per-run outputs in `scenario_comparison.csv` (`makespan_hours`, `discounted_npv`, `visited_nodes`, `budget_exhausted`, `elapsed_seconds`). To evaluate the system rigorously in operation, I'd measure success across four concrete dimensions:

1. **Constraint Integrity (Hard Gate):** A 100% pass rate on an automated post-solve feasibility verifier checking precedence, fleet capacity minus maintenance, and post-blast safety gaps. Any violation is a P0 bug regardless of NPV.
2. **AI / Optimization Quality:** Track the **NPV uplift (%) of the optimizer over the best greedy heuristic** (`priority`/`net_value`) on the exact same instance, alongside `budget_exhausted` rate (or CP-SAT optimality gap %). Right now, `optimized_branch_and_bound` actually has a *negative* uplift (`-0.22%` in `scenario_comparison.csv`) while exhausting its 50,000-node budget—so turning that uplift consistently positive is a direct, measurable proof that the optimizer adds value.
3. **System Performance & Reliability:** Track p50/p95 wall-clock latency broken down by stage (`prepare_web_dataset` vs. solver vs. export) and distinguish user-input/infeasibility HTTP `422` rates from unexpected `5xx` errors.
4. **Product Utility:** Track parameter-tuning iterations per session, exports downloaded (`gantt_html`, `report_html`, `schedule_output.csv`), and—once planners are piloting—whether generated schedules are accepted/exported without manual post-editing.

If NPV uplift is zero or negative while `elapsed_seconds` is high, we know immediately to tune or replace the optimizer rather than burning compute.

### Likely Follow-Up
- Suppose planners consistently override the `priority_heuristic` and `optimized` schedules in favor of `tonnage_heuristic`, even when `priority_heuristic` has higher modeled `discounted_npv`. What would that tell you?

### Strong Follow-Up Direction
It signals a **missing objective or constraint in the model**—for example, downstream mill/plant feed stability (preferring steady tonnage or shorter makespan over spiky high-grade NPV), or inaccurate cost/discount-rate assumptions in `EconomicParameters`. You'd inspect the chosen `tonnage_heuristic` schedules (`scenarios/tonnage_heuristic_schedule.csv`) and interview planners to refine the objective function.

### Red Flags to Avoid
- Inventing baseline metrics ("our accuracy is 94%").
- Evaluating a scheduling system solely by API latency or UI uptime without measuring schedule feasibility and NPV uplift.
