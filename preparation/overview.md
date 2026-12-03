# Project Overview

**MinePlan AI** is a classical AI-based open-pit mine production planning prototype and interactive decision-support dashboard developed for the **Artificial Intelligence: Foundations and Applications (AIFA)** course project (documented in `README.md` and `AIFA_Course_Project_Guidelines.pdf`).

- **What problem it solves:** It converts raw geological drillhole assay records and mine fleet/site configurations into a structured open-pit scheduling problem—deriving mining blocks, precedence graphs, equipment capacities, maintenance downtime, and task networks—and generates feasible `drill -> blast -> haul` schedules compared across multiple heuristic strategies and a bounded branch-and-bound optimizer.
- **Who it is for:** Primarily built for course evaluation, academic demonstration, and mining/operations-research prototyping (mine planning students, instructors, and technical reviewers exploring how classical AI planning applies to industrial scheduling).
- **Primary value proposition:** Instead of relying on toy hardcoded inputs or opaque black-box ML, it bridges real public datasets (`external_data/geomet_drillholes.csv` and `external_data/openmines-main/openmines/src/conf/north_pit_mine.json`) with transparent, inspectable intermediate planning artifacts, deterministic constraint-satisfaction scheduling, economic scenario comparison, and browser-based visualization.
- **Apparent current stage:** **Course prototype / single-user local MVP.** It has a complete end-to-end Python pipeline, FastAPI REST API, Next.js interactive UI, and basic Docker setup, but lacks automated tests, authentication, concurrency isolation, persistent run history, and production observability.

---

## 1. Executive Summary

MinePlan AI models open-pit mine production planning as a deterministic, resource-constrained project scheduling problem (RCPSP) with precedence, safety, and maintenance constraints. Starting from 2,000 raw drillhole samples (Zenodo GeoMet) and a haulage/site configuration JSON (OpenMines North Pit), the Python core (`mine_scheduler/`) aggregates samples into bench-level mining blocks, constructs a directed acyclic precedence graph (both vertical within-hole and XY spatial cover), synthesizes periodic equipment maintenance windows, and executes six scheduling scenarios—five greedy dispatch heuristics (`priority`, `grade`, `value_density`, `net_value`, `tonnage`) plus a beam-pruned, node-budgeted branch-and-bound search (`optimized_branch_and_bound`).

The system uses a clean three-tier local architecture: a pure-standard-library Python domain engine (`mine_scheduler`), a thin FastAPI wrapper (`backend/app/main.py`) exposing synchronous execution and CSV/artifact inspection endpoints, and a Next.js + TypeScript + Recharts dashboard (`frontend/app/page.tsx`) for tuning parameters, triggering runs, comparing scenario NPVs, and viewing generated HTML reports and SVG Gantt charts. A standalone CLI (`mine_scheduler.cli`, `mine_scheduler.prepare_web_data`, `mine_scheduler.run_pipeline`) is also provided for headless execution.

The strongest engineering decisions are the strict separation of the zero-dependency scheduling engine from the web transport layer, explicit externalization of every intermediate planning artifact as inspectable CSVs in `data/web_derived/`, and deterministic resource-calendar modeling with hard safety gaps (`blast_reentry_gap_hours` and `post_blast_wait_hours`). This makes the AI reasoning auditable and easy to run locally without heavy solver licenses or external databases.

At the same time, inspecting the codebase reveals clear prototype limitations that an engineer must acknowledge upfront: `POST /api/pipeline/run` executes synchronously and mutates a shared `data/web_derived/` directory without locking; no automated test suite or authentication exists; `optimizer.py` optimizes a serial single-machine surrogate objective that ignores parallel equipment capacities and cross-subset dependencies (causing it to score lower discounted NPV than the `priority_heuristic` in the current `data/web_derived/scenario_comparison.csv`); and `economics.py` multiplies percent-unit `ore_grade` by `metal_price_per_grade_tonne` without dividing by 100, inflating modeled revenues by 100x.

---

## 2. Problem Statement

### The Underlying Problem
Open-pit mine production planning requires deciding **in what order and at what hour** to drill, blast, and haul mineral blocks so that economic value (discounted Net Present Value, NPV) is maximized without violating physical or operational safety constraints. Specifically, a block cannot be mined until overlying blocks are removed (pit slope / cover precedence), drilling must precede blasting, blasting must precede hauling, crews must wait after a blast before re-entering the bench or hauling muck, and equipment fleets have finite capacities plus periodic maintenance downtime.

### Why It Matters
Poor block sequencing delays high-grade ore recovery (reducing discounted NPV), causes equipment bottlenecks or idle periods, and risks infeasible or unsafe plans if blast safety gaps or overburden precedence are ignored. In an educational and prototyping context (`AIFA_Course_Project_Guidelines.pdf`), mining scheduling is also a strong interdisciplinary testbed for Classical AI techniques—constraint satisfaction, heuristic search, and rule-based task derivation.

### How Users Might Solve It Without This Project
- **Manual spreadsheets / ad-hoc scripts:** Error-prone for precedence chains, maintenance overlaps, and discounted cash-flow comparisons across strategies.
- **Commercial mine planning suites or MIP/CP solvers:** Powerful in industry, but expensive, complex to configure, and misaligned with a transparent, self-contained Classical AI curriculum project.

### Friction Removed and User Assumptions
MinePlan AI automates the tedious translation from raw drillhole CSVs and fleet JSONs into a valid scheduling instance, runs six comparable strategies in one click or CLI command, and renders visual Gantt charts and tables immediately.

The system assumes users:
- Provide GeoMet-formatted drillhole CSVs (`HOLEID`, `X`, `Y`, `Z`, `Cu ppm`, `Ag ppm`) and OpenMines-formatted JSON configs (`charging_site.trucks`, `load_sites`).
- Accept simplified engineering proxies (uniform 2,500 t/sample tonnage, fixed 0.8% Cu cutoff, rule-generated maintenance) for comparative prototyping rather than operational mine dispatch.
- Run the application in a trusted local or single-user environment.

---

## 3. Target Users and Use Cases

### Verified Use Cases (Directly Supported by Code and Docs)
- **Course Evaluators / Instructors & Student Developers (Primary Users):**
  - Run the end-to-end pipeline via CLI (`python -m mine_scheduler.run_pipeline`) or web UI (`POST /api/pipeline/run`) to validate Classical AI constraint satisfaction and heuristic vs. branch-and-bound behavior.
  - Tune spatial and solver parameters (`bench_height`, `max_blocks`, `spatial_neighbors`, `spatial_radius`, `exact_solver_limit`) in the dashboard Control Room (`frontend/app/page.tsx`) and observe how derived block counts, precedence arcs, makespan, and NPV change.
  - Inspect intermediate reasoning artifacts (`block_model`, `ore_blocks`, `tasks`, `block_precedence`, `task_precedence`, `maintenance`, `scenario_comparison`, `schedule`) in the Data Observatory table and export/view `project_report.html` and `gantt_chart.html`.
- **Operations / Scheduling Researchers (Secondary Users):**
  - Feed custom CSV inputs (`blocks.csv`, `precedence.csv`, `resources.csv`, `maintenance.csv`) directly into the standalone `mine_scheduler.cli` tool (verified via `data/blocks.csv` small 5-block fixture and `mine_scheduler/cli.py`).

### Inferred Use Cases
- **Algorithm Benchmarking / Sensitivity Studies:** Comparing five dispatch rules against bounded branch-and-bound (`scenario_comparison.csv`) to study why greedy domain heuristics outperform serial-surrogate search under parallel resource calendars.
- **Admin / Operational Users:** None exist in the codebase. There are no admin panels, user management screens, or operational health dashboards beyond `GET /api/health`.

---

## 4. Core User Journey

The primary end-to-end workflow is **interactive scenario tuning and execution from the Next.js Command Deck**.

```mermaid
sequenceDiagram
    participant User
    participant Frontend as "Next.js Dashboard (page.tsx)"
    participant API as "FastAPI (backend/app/main.py)"
    participant Pipeline as "Pipeline (mine_scheduler/pipeline.py)"
    participant Prep as "Data Prep (prepare_web_data.py)"
    participant Solver as "Scheduler & Optimizer"
    participant Disk as "Local CSV/HTML Files (data/web_derived/)"

    User->>Frontend: Opens dashboard in browser
    Frontend->>API: GET /api/dashboard & GET /api/datasets/scenario_comparison & GET /api/datasets/block_model?limit=500
    API->>Disk: Reads existing CSVs and counts rows
    Disk-->>API: Returns rows and counts
    API-->>Frontend: DashboardResponse + DatasetResponse
    Frontend->>API: GET /api/artifacts/report_html
    API-->>Frontend: Returns HTML report
    Frontend-->>User: Renders KPIs, charts, leaderboard, iframe report

    User->>Frontend: Adjusts parameters and clicks "Rebuild + Compare + Export"
    Frontend->>API: POST /api/pipeline/run (JSON parameters)
    API->>Pipeline: Calls run_web_pipeline(...) synchronously
    Pipeline->>Prep: Reads external_data/ files & derives planning CSVs
    Prep->>Disk: Writes block_model, ore_blocks, blocks, precedence, tasks, maintenance
    Pipeline->>Solver: Runs 5 heuristic scenarios + 1 B&B scenario
    Solver-->>Pipeline: Returns TaskWindows & search metadata
    Pipeline->>Disk: Writes scenario CSVs, schedule_output.csv, Gantt SVG/HTML, Reports MD/HTML
    Pipeline-->>API: Returns summary & artifact paths
    API-->>Frontend: PipelineRunResponse (HTTP 200)
    Frontend->>API: Re-fetches /api/dashboard, selected dataset, block_model, and artifact
    Frontend-->>User: Updates leaderboard, charts, tables, and live report
```

### Step-by-Step Breakdown & Failure Modes
1. **Initial Dashboard Load:** `useEffect` in `frontend/app/page.tsx` fires parallel `GET` requests to `/api/dashboard`, `/api/datasets/scenario_comparison?limit=60`, `/api/datasets/block_model?limit=500`, and `/api/artifacts/report_html`. *What can fail:* Backend unreachable (CORS/network error), missing `data/web_derived/` files (returns zeroed counts and empty previews; `/api/artifacts/{name}` returns HTTP 404).
2. **Parameter Configuration & Trigger:** User adjusts `benchHeight` (10–30), `maxBlocks` (10–300), `spatialNeighbors` (1–5), `spatialRadius` (50–2000), and `exactSolverLimit` (4–30) and clicks **Rebuild + Compare + Export**. *What can fail:* Pydantic rejects out-of-range inputs with HTTP 422; UI `input` elements have `min`/`max` attributes but allow manual typing of out-of-range values until backend validation rejects them.
3. **Data Preparation (`prepare_web_dataset`):** Reads `external_data/geomet_drillholes.csv` and `north_pit_mine.json`, groups drillholes by `(HOLEID, bench)`, computes economics, filters `max_blocks` and `ORE` (>= 0.8% Cu), builds precedence arcs, infers fleet counts, generates maintenance windows, and writes 10 CSV files to `data/web_derived/`. *What can fail:* Missing external data files (`FileNotFoundError`), zero ore blocks above cutoff causing `ValueError` in `min(scores)` if `block_model` were empty, or disk write failure.
4. **Multi-Scenario Scheduling & Optimization:** Runs `MineScheduler.solve()` across 5 heuristics and `optimize_block_order()` + `MineScheduler.solve(forced_order=...)` for branch-and-bound. Writes 6 per-scenario CSVs under `data/web_derived/scenarios/`. *What can fail:* Cyclic precedence (`ValueError: No schedulable blocks remain`), unschedulable task within `max_search_hour` (8,760 hours), or unhandled exception returning HTTP 500.
5. **Best Scenario Selection & Artifact Export:** Picks the scenario maximizing `(discounted_npv, net_value, -makespan_hours)`, writes `schedule_output.csv`, `scenario_comparison.csv`, `gantt_chart.svg`, `gantt_chart.html`, `project_report.md`, and `project_report.html`, then returns `PipelineRunResponse`.
6. **UI Refresh:** Frontend updates `lastRun` state and re-fetches `/api/dashboard`, active dataset tab, `block_model`, and the active artifact iframe (`?ts=${artifactVersion}` cache-buster).

---

## 5. Feature Breakdown

| Feature | Status | Components Implementing It | Purpose & Fit | Constraints & Current Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **Web Data Ingestion & Block Derivation** | **Fully implemented** | `mine_scheduler/prepare_web_data.py` | Converts GeoMet drillholes & OpenMines JSON into block models, tasks, and maintenance. | Hardcoded 2,500 t/sample proxy, 0.8% Cu cutoff, and inferred DRILL/BLAST counts; not a true 3D geological block estimator. |
| **Spatial & Vertical Precedence Builder** | **Fully implemented** | `derive_block_precedence_with_spatial_context` | Enforces top-down extraction within drillholes and across nearby upper-bench blocks. | Computed only on `ore_blocks` (waste blocks are dropped before precedence generation), so overburden waste stripping is not modeled if waste exists. |
| **Deterministic Maintenance Generator** | **Fully implemented** | `derive_maintenance`, `estimate_horizon_hours` | Simulates scheduled preventive service downtime for DRILL (48h), BLAST (72h), HAUL (24h). | Rule-based synthetic intervals rather than real fleet telemetry or breakdown models. |
| **Constrained Mine Scheduler** | **Fully implemented** | `mine_scheduler/scheduler.py` (`CapacityCalendar`, `MineScheduler`) | Schedules contiguous non-preemptive `drill -> blast -> haul` tasks respecting precedence, fleet counts, maintenance, and blast safety gaps. | Linear hourly scan up to 8,760h; `bench_reentry_ready` guards `drill` and `blast` on a bench, not `haul` of another block on the same bench; each task consumes 1 unit. |
| **Economic Valuation & NPV Scoring** | **Fully implemented** | `mine_scheduler/economics.py`, `summarize_solution` | Computes revenue, operating cost, net value, and hourly discounted NPV. | **Grade-unit bug:** `ore_grade` is in % (e.g., `2.1375`), yet multiplied directly by `9200.0` (`metal_price_per_grade_tonne`) without `/ 100`, inflating dollar values 100x; discounting occurs only at `haul` end hour. |
| **Bounded Branch-and-Bound Optimizer** | **Experimental / Partially aligned** | `mine_scheduler/optimizer.py` (`optimize_block_order`) | Searches block orderings for top `candidate_limit` blocks using beam pruning (`beam_width=6`) and `node_budget=50_000`. | Uses a serial single-machine surrogate timeline and intra-subset precedence only; hits node budget (`budget_exhausted=True`) and currently underperforms `priority_heuristic` on parallel schedules. |
| **Scenario Comparison & Exports** | **Fully implemented** | `mine_scheduler/pipeline.py`, `reporting.py`, `visualization.py` | Evaluates 6 scenarios, picks winner by NPV, exports CSVs, SVG/HTML Gantt, and MD/HTML reports. | Overwrites fixed paths in `data/web_derived/`; no historical run archive or scenario diffing across parameter runs. |
| **FastAPI REST Backend** | **Fully implemented** | `backend/app/main.py`, `backend/app/schemas.py` | Exposes health, dashboard snapshot, pipeline run, dataset preview, file list, and artifacts. | Synchronous blocking `POST`, wildcard CORS, no auth, no rate limiting, no run-ID isolation, minimal error handling. |
| **Next.js Command Deck UI** | **Fully implemented** | `frontend/app/page.tsx`, `globals.css`, `layout.tsx` | Provides parameter tuning, one-click pipeline run, KPI strip, Recharts analytics, leaderboard, report/Gantt iframe, and dataset table. | Truncates dataset table previews to `limit=60` (and Recharts analytics to `limit=500`, though `max_blocks` max is 300); no client-side validation error display per field; minor typo (`"block block ore grade"`). |
| **Standalone CLI Runners** | **Fully implemented** | `mine_scheduler/cli.py`, `prepare_web_data.py`, `run_pipeline.py` | Allows running prep, scheduling (including custom `data/blocks.csv`), or full pipeline without web servers. | `run_pipeline.py` defaults (`bench_height=100`, `exact_solver_limit=12`) diverge from `pipeline.py` / API defaults (`15`, `20`). |
| **Full MIP / CP Solver, Blending, Stochastic Uncertainty, Saved Experiments** | **Planned / Documented only** | Mentioned in `README.md` ("Future Improvements") | Intended evolution toward industrial-grade optimization. | Not implemented in codebase. |

---

## 6. Technology Stack

| Layer | Technology | Where It Is Used | Why It Fits | Trade-Offs |
| :--- | :--- | :--- | :--- | :--- |
| **Core AI / Scheduling** | Python 3.11+ (100% Standard Library) | `mine_scheduler/*.py` (`csv`, `json`, `math`, `dataclasses`, `collections`, `html`, `pathlib`) | Zero third-party dependencies keeps the scheduling engine portable, deterministic, transparent for coursework, and trivial to install. | Implementing branch-and-bound and CSV parsing manually lacks the speed and global optimality guarantees of C++/Rust-backed solvers like OR-Tools CP-SAT or HiGHS, and lacks DataFrame ergonomics. |
| **Backend API** | FastAPI (`>=0.115,<1.0`) + Uvicorn (`>=0.30,<1.0`) + Pydantic | `backend/app/main.py`, `backend/app/schemas.py`, `backend/requirements.txt` | Automatic OpenAPI docs (`/docs`), strong request/response schema validation, and clean Python integration with `mine_scheduler`. | Running heavy CPU-bound scheduling synchronously inside FastAPI routes blocks worker threads without an external task queue. |
| **Frontend UI** | Next.js (`^15.2.0`), React (`^19.0.0`), TypeScript (`^5.8.2`) | `frontend/app/page.tsx`, `layout.tsx`, `globals.css` | Fast single-page-style App Router dashboard with strong TypeScript typing and modern React `useTransition` loading states. | Uses `"use client"` with purely client-side `fetch()` calls, so SSR benefits aren't utilized; `NEXT_PUBLIC_*` env vars are baked at build time (causing a Docker Compose mismatch). |
| **Data Visualization** | Recharts (`^3.8.0`) + Custom Python SVG Generator | `frontend/app/page.tsx` (`BarChart`, `ScatterChart`), `mine_scheduler/visualization.py` | Recharts handles interactive React charts (tonnage by bench, grade vs. tonnage), while Python SVG generation produces portable, zero-JS Gantt charts embeddable in HTML. | Custom SVG Gantt lacks zoom/pan/hover interactivity for large block counts and uses fixed pixel layout (`chart_width = 1120`). |
| **Storage / Persistence** | Local Filesystem CSV, JSON, SVG, HTML, Markdown | `external_data/`, `data/`, `data/web_derived/` | Human-readable, inspectable artifacts directly viewable in the UI and Git/course submissions without running a database server. | Shared mutable directory causes race conditions under concurrent requests, offers no transactions or run history, and scales poorly for multi-user queries. |
| **Containerization** | Docker + Docker Compose (`3.8`) | `backend/Dockerfile`, `frontend/Dockerfile`, `docker-compose.yml` | Reproducible two-container local startup (`python:3.11-slim` + `node:18-alpine`) with mounted `./data` and `./external_data`. | `frontend/Dockerfile` builds before runtime `environment` injection in `docker-compose.yml`, so `NEXT_PUBLIC_API_URL` is not applied inside the built container; no production orchestration or healthchecks configured. |

---

## 7. High-Level Architecture

The repository follows a **modular monolith / layered local web application** pattern: a pure-Python core library (`mine_scheduler`) packaged alongside a FastAPI HTTP layer (`backend/`) and a separate Next.js client (`frontend/`), communicating via REST/JSON over local filesystem state.

```mermaid
flowchart LR
    User["User / Evaluator"] --> UI["Next.js Dashboard (frontend/app/page.tsx)"]
    CLI["CLI Runners (cli.py / run_pipeline.py)"] --> Pipeline["Pipeline Orchestrator (mine_scheduler/pipeline.py)"]
    UI -->|"HTTP JSON / FileResponse"| API["FastAPI Service (backend/app/main.py)"]
    API -->|"Validates via schemas.py"| Pipeline
    Pipeline --> Prep["Data Derivation (prepare_web_data.py)"]
    Prep -->|"Reads CSV & JSON"| ExtData["Raw Datasets (external_data/)"]
    Pipeline --> Sched["Constraint Scheduler (scheduler.py)"]
    Pipeline --> Opt["Beam B&B Optimizer (optimizer.py)"]
    Opt -->|"Uses"| Econ["Economics Model (economics.py)"]
    Sched -->|"Uses"| Econ
    Pipeline --> Viz["Gantt & Reports (visualization.py / reporting.py)"]
    Prep -->|"Writes planning CSVs"| Store["Local Artifact Store (data/web_derived/)"]
    Pipeline -->|"Writes schedules & exports"| Store
    API -->|"Reads snapshots, CSVs, HTML/SVG"| Store
```

### Component Responsibilities
- **Client (`frontend/`):** Client-side React dashboard managing parameter state, invoking `POST /api/pipeline/run`, polling/fetching `/api/dashboard`, `/api/datasets/{name}`, and `/api/artifacts/{name}`, and rendering Recharts visualizations plus sandbox-free `srcDoc` iframes.
- **Backend / API (`backend/app/`):** Stateless HTTP facade mapping Pydantic-validated requests to `mine_scheduler.pipeline` functions and serving files/CSV slices from `DEFAULT_OUTPUT_DIR` (`data/web_derived`).
- **Business-Logic Layer (`mine_scheduler/`):** Houses all domain rules—block aggregation, spatial precedence inference, economic valuation, capacity calendar tracking, heuristic ranking, branch-and-bound ordering, and report/SVG generation.
- **Database / Storage (`external_data/`, `data/`):** Flat-file storage. `external_data/` is treated as read-only source data; `data/web_derived/` acts as both working scratch space and the sole persistence store for the dashboard.
- **External Services / Background Processing:** None. External datasets (`geomet_drillholes.csv` and `north_pit_mine.json`, plus `openmines_main.zip`) are vendored locally in `external_data/` (no runtime network calls except Google Fonts CSS/fonts in `frontend/app/layout.tsx`). No background workers or task queues exist.

---

## 8. Module and Folder Map

| Path | Responsibility | Important Notes |
| :--- | :--- | :--- |
| `mine_scheduler/models.py` | Immutable `@dataclass(frozen=True)` domain entities (`Block`, `MaintenanceWindow`, `TaskWindow`, `SchedulerConfig`). | **Start reading here** to see exact data contracts and safety gap defaults (`blast_reentry_gap_hours=2`, `post_blast_wait_hours=1`). |
| `mine_scheduler/economics.py` | `EconomicParameters`, `compute_block_economics()`, `discounted_value()`. | Contains the unit-scaling bug (`tonnage * ore_grade * 9200.0` where `ore_grade` is %). |
| `mine_scheduler/prepare_web_data.py` | Raw dataset parser and artifact generator (`derive_block_model`, `derive_block_precedence_with_spatial_context`, `derive_resources`, `derive_maintenance`). | Core domain-translation rules live here; also runnable as CLI (`python -m mine_scheduler.prepare_web_data`). |
| `mine_scheduler/scheduler.py` | `CapacityCalendar`, `MineScheduler`, `summarize_solution()`. | Implements precedence release, 5 heuristic scorers, maintenance-aware hourly placement, and NPV summarization. |
| `mine_scheduler/optimizer.py` | `optimize_block_order()` bounded branch-and-bound with beam pruning. | Uses a serial surrogate objective and intra-candidate precedence only; returns `(combined_order, metadata)`. |
| `mine_scheduler/pipeline.py` | `run_web_pipeline()`, `get_dashboard_snapshot()`, CSV helpers. | **Main programmatic entrypoint** connecting prep, 6-scenario execution, selection, visualization, and reporting. |
| `mine_scheduler/reporting.py` | Generates `project_report.md` and `project_report.html`. | Uses `html.escape()` on interpolated values in HTML output. |
| `mine_scheduler/visualization.py` | Generates `gantt_chart.svg` and `gantt_chart.html`. | Pure-Python SVG layout with fixed `chart_width=1120` and `row_height=32`. |
| `mine_scheduler/io.py` | CSV readers/writers for blocks, precedence, resources, maintenance, and schedules. | Raises `ValueError` if attempting to write an empty task list. |
| `mine_scheduler/cli.py` & `run_pipeline.py` | Standalone CLI entrypoints. | `cli.py` defaults to `data/*.csv` toy fixture; `run_pipeline.py` defaults to `bench_height=100`, `exact_solver_limit=12`. |
| `backend/app/main.py` & `schemas.py` | FastAPI endpoints and Pydantic models. | Synchronous pipeline execution; `DATASET_FILES` & `ARTIFACT_FILES` whitelist allowed names. |
| `frontend/app/page.tsx` | Entire interactive Next.js UI (single-file component, 827 lines). | Contains KPI cards, Control Room form, Leaderboard, Recharts analytics, iframe report/Gantt viewer, and Data Observatory table. |
| `data/` & `data/web_derived/` | `data/*.csv` holds a 5-block sample fixture; `data/web_derived/` holds latest generated artifacts. | `data/web_derived/` is listed in `.gitignore` (though currently present in workspace) and acts as mutable state. |
| `external_data/` | Public source snapshots (`geomet_drillholes.csv`, `openmines-main/`). | Unmodified reference data; `openmines-main` is an external repo snapshot (`north_pit_mine.json` is the only file read by code). |
| `docker-compose.yml` & `*/Dockerfile` | Local container build and orchestration definitions. | Backend mounts `./data` and `./external_data`; frontend has the `NEXT_PUBLIC_API_URL` build-time vs runtime issue. |

**Where a new engineer should start reading:** `mine_scheduler/models.py` -> `mine_scheduler/prepare_web_data.py` -> `mine_scheduler/scheduler.py` -> `mine_scheduler/pipeline.py` -> `backend/app/main.py` -> `frontend/app/page.tsx`.

---

## 9. Data Model

MinePlan AI uses immutable Python dataclasses in memory (`mine_scheduler/models.py`) and flat CSV tables on disk (`data/web_derived/`), without a relational database or ORM.

```mermaid
erDiagram
    DRILLHOLE_SAMPLE ||--o{ BLOCK : "aggregated by (HOLEID, bench)"
    BLOCK ||--o{ BLOCK_PRECEDENCE : "predecessor / successor"
    BLOCK ||--|{ TASK : "expands into 3 tasks"
    TASK ||--o{ TASK_PRECEDENCE : "within-block & cross-block"
    RESOURCE ||--o{ MAINTENANCE_WINDOW : "reduces hourly capacity"
    RESOURCE ||--o{ TASK : "executes"
    BLOCK ||--o{ SCHEDULED_TASK : "placed in scenario schedule"
    SCENARIO ||--|{ SCHEDULED_TASK : "produces"
```

### Important Entities and Lifecycle
1. **`Block` (`block_model.csv`, `ore_blocks.csv`, `blocks.csv`):**
   - Key fields: `block_id` (formatted `H{hole_id}_B{P|M}{abs(bench):04d}`), `bench`, `tonnage` (`samples * 2500.0`), `ore_grade` (`mean_cu_ppm / 10000.0`), `material_type` (`ORE` if `>= 0.8` else `WASTE`), `priority` (`1..5` normalized from `priority_signal = mean_cu_ppm * tonnage`), `drill_hours`, `blast_hours`, `haul_hours`, `revenue`, `cost`, `net_value`, `value_density`, and `centroid_{x,y,z}`.
   - **Behavior impact:** `max_blocks` slices the sorted block model *before* `derive_ore_blocks` filters to `ORE`, and `blocks.csv` receives only `ore_blocks`.
2. **Precedence Arcs (`block_precedence.csv`, `precedence.csv`, `task_precedence.csv`):**
   - Directed edges `(predecessor, successor)` capturing vertical same-hole top-down extraction (`same_hole_top_down_bench_precedence`) and nearest upper-bench XY neighbors (`spatial_cover_precedence` within `spatial_radius`).
   - `task_precedence.csv` expands each block into `drill -> blast -> haul` and maps block precedence `A -> B` to `A::haul -> B::drill`. (Note: `MineScheduler` reads `precedence.csv` at block level rather than `task_precedence.csv`; `tasks.csv` and `task_precedence.csv` are inspection/observability artifacts.)
3. **Resources & Maintenance (`resources.csv`, `maintenance.csv`):**
   - `resources.csv`: `DRILL` (`len(load_sites)` = 5), `BLAST` (`max(1, len(load_sites)//2)` = 2), `HAUL` (sum of `charging_site.trucks[].count` = 71).
   - `maintenance.csv`: Periodic `MaintenanceWindow(resource_type, start_hour, end_hour, units_offline)` generated over `estimate_horizon_hours()`.
4. **Scheduled Outputs (`scenarios/*_schedule.csv`, `schedule_output.csv`, `scenario_comparison.csv`):**
   - `TaskWindow(block_id, task_type, resource_type, start_hour, end_hour, bench)` plus economic KPIs and B&B telemetry (`visited_nodes`, `pruned_nodes`, `budget_exhausted`, `elapsed_seconds`).
5. **Lifecycle, Ownership & Deletion:** Single global workspace (`data/web_derived/`). No multi-user ownership, soft-deletes, or archival exist; every `run_web_pipeline()` call unconditionally overwrites all CSV, SVG, HTML, and MD files in `output_dir`.

---

## 10. API and Interface Design

### FastAPI Endpoints (`backend/app/main.py` & `backend/app/schemas.py`)
- `GET /api/health` -> `{"status": "ok"}`.
- `GET /api/dashboard` -> `DashboardResponse` (`counts`, `resources`, `previews` capped at 12 rows each, `schedule_metrics` cast to `int`, `sources`, `artifacts`).
- `POST /api/pipeline/run` -> Accepts `PipelineRunRequest` with Pydantic bounds:
  - `bench_height`: `int` (`10..30`, default `15`)
  - `max_blocks`: `int` (`10..300`, default `60`)
  - `spatial_neighbors`: `int` (`1..5`, default `2`)
  - `spatial_radius`: `float` (`50.0..2000.0`, default `450.0`)
  - `exact_solver_limit`: `int` (`4..30`, default `20`)
  - Executes `run_web_pipeline()` synchronously and returns `PipelineRunResponse`.
- `GET /api/datasets/{dataset_name}?limit=50` -> Validates `dataset_name` against `DATASET_FILES` whitelist (404 otherwise) and `limit` (`1..500`), returning `DatasetResponse(dataset, rows, total_rows)`.
- `GET /api/files` -> Returns string paths for all whitelisted datasets and artifacts.
- `GET /api/artifacts/{artifact_name}` -> Validates `artifact_name` against `ARTIFACT_FILES` whitelist and file existence (404 otherwise), returning `FileResponse` with appropriate media type (`image/svg+xml`, `text/html`, `text/markdown`).

### Cross-Cutting API Characteristics
- **Authentication / Rate Limiting / Versioning:** None implemented. Endpoints live under unversioned `/api/...`.
- **Idempotency:** `GET` endpoints are read-only and idempotent (unless racing with a concurrent `POST`). `POST /api/pipeline/run` is *not* idempotent-keyed—it recomputes and overwrites shared files on every call, though deterministic inputs produce identical outputs.
- **Error Handling:** FastAPI/Pydantic handles request validation (HTTP 422) and unknown dataset/artifact names raise HTTP 404. Domain errors (`ValueError` from cyclic precedence or empty datasets, `FileNotFoundError`) are uncaught and bubble up as HTTP 500.

### CLI Interfaces
- `python -m mine_scheduler.prepare_web_data` (flags for `--drillholes`, `--openmines-config`, `--output-dir`, `--bench-height`, `--max-blocks`, `--spatial-neighbors`, `--spatial-radius`).
- `python -m mine_scheduler.cli` (flags for `--blocks`, `--precedence`, `--resources`, `--maintenance`, `--output`).
- `python -m mine_scheduler.run_pipeline` (flags `--bench-height` default `100`, `--max-blocks` default `60`, `--spatial-neighbors` default `2`, `--spatial-radius` default `450.0`, `--exact-solver-limit` default `12`).

---

## 11. Authentication and Authorization

**Status: Not implemented.**

- **Identity & Sessions:** There is no login flow, user model, session store, JWT validation, or API key check anywhere in `backend/` or `frontend/`.
- **Permissions & Protected Resources:** All API routes—including `POST /api/pipeline/run`, which triggers CPU-intensive search and overwrites server-side files—are publicly accessible to anyone able to reach port `8000`.
- **Missing Production Safeguards:** No user identity, no RBAC (e.g., viewer vs. planner/admin), no tenant/workspace isolation, no CSRF protection (currently moot without cookies/auth, though CORS is `*`), and no request throttling on expensive compute endpoints.

---

## 12. Important Engineering Decisions

### 1. Zero-Dependency Pure-Python Scheduling Engine (`mine_scheduler/`)
- **Decision:** Implement the entire data prep, scheduler, branch-and-bound optimizer, economics, SVG generator, and HTML reporter using only the Python standard library.
- **Evidence:** All imports across `mine_scheduler/*.py` are stdlib (`csv`, `json`, `math`, `time`, `collections`, `dataclasses`, `html`, `pathlib`, `argparse`); `backend/requirements.txt` contains only `fastapi` and `uvicorn[standard]`.
- **Likely Reason:** Simplifies local setup for a 4-person academic team across heterogeneous machines (Windows/macOS/Linux) and keeps the Classical AI algorithms transparent for course grading (`AIFA_Course_Project_Guidelines.pdf`).
- **Benefit:** Fast installs, zero native compilation headaches in Docker (`python:3.11-slim`), full algorithmic visibility.
- **Cost:** No vectorized processing for large drillhole datasets, and hand-rolled branch-and-bound cannot compete with industrial CP/MIP solvers on large instances.
- **Alternative:** `pandas` + `scipy`/`ortools`/`pulp` for data prep and exact MIP/CP-SAT scheduling.
- **When to Reconsider:** Once block counts exceed a few hundred blocks, multi-period blending/stockpile constraints are added, or near-optimal schedules are required for production mines.

### 2. Deriving Planning Artifacts from Static Public Datasets Instead of Toy Fixtures Alone
- **Decision:** Build `prepare_web_data.py` to transform GeoMet drillholes and OpenMines North Pit JSON into explicit planning CSVs, while retaining `data/*.csv` as a minimal CLI fixture.
- **Evidence:** `mine_scheduler/prepare_web_data.py`, `external_data/geomet_drillholes.csv`, `external_data/openmines-main/openmines/src/conf/north_pit_mine.json`.
- **Likely Reason:** Public mining datasets rarely ship in exact `drill/blast/haul` RCPSP format; deriving them satisfies the course requirement for real-world data while keeping assumptions explicit.
- **Benefit:** Produces realistic spatial coordinates, grade distributions, and fleet sizes (`71` haul trucks, `5` load sites) without manual data entry.
- **Cost:** Introduces synthetic proxies (2,500 t/sample, inferred drill/blast counts, rule-based maintenance) and drops waste blocks before precedence construction.
- **Alternative:** Synthetic random block generator or using an industry-standard MineLib benchmark dataset.
- **When to Reconsider:** When integrating with a real mine's geological block model (e.g., Surpac/Datamine/Vulcan exports) and fleet telemetry.

### 3. Multi-Scenario Dispatch Comparison + Bounded Branch-and-Bound Surrogate
- **Decision:** Run five deterministic list-scheduling heuristics (`priority`, `grade`, `value_density`, `net_value`, `tonnage`) alongside a beam-pruned (`beam_width=6`), node-budgeted (`node_budget=50_000`) branch-and-bound solver over the top `candidate_limit` blocks (`optimizer.py`), selecting the winner by discounted NPV.
- **Evidence:** `DEFAULT_SCENARIOS` in `mine_scheduler/pipeline.py`, `optimize_block_order()` in `mine_scheduler/optimizer.py`, `data/web_derived/scenario_comparison.csv`.
- **Likely Reason:** Full exact search over 60 blocks is factorial (`60!`), so bounding the search subset, beam width, and node budget guarantees sub-second/few-second interactive termination in the web UI.
- **Benefit:** Prevents server hangs during live demos and makes heuristic vs. search trade-offs directly visible in the UI leaderboard.
- **Cost:** The B&B surrogate evaluates a serial timeline (`current_time += drill + blast + haul`) and intra-subset precedence only, diverging from `MineScheduler`'s parallel resource calendar—causing B&B to rank last (`6,662,056,716.18` NPV vs. `6,676,729,284.18` for `priority_heuristic` in `data/web_derived/scenario_comparison.csv`).
- **Alternative:** Simulate actual parallel `CapacityCalendar` earliest-start inside B&B/beam search, or formulate a time-indexed MIP/CP-SAT model.
- **When to Reconsider:** Immediately if optimization quality matters over demonstration simplicity, or whenever `exact_solver_limit` is expected to beat greedy heuristics consistently.

### 4. Flat-File CSV/HTML Persistence in `data/web_derived/` Instead of a Database
- **Decision:** Persist all intermediate datasets, scenario schedules, and visual exports as local files in `data/web_derived/` and serve them directly via FastAPI.
- **Evidence:** `DEFAULT_OUTPUT_DIR = Path("data/web_derived")` in `pipeline.py`, `DATASET_FILES` and `ARTIFACT_FILES` in `backend/app/main.py`, volume mounts in `docker-compose.yml`.
- **Likely Reason:** Eliminates database setup/migrations and lets developers, instructors, and the UI inspect exact CSV tables and standalone HTML/SVG reports directly.
- **Benefit:** Zero infrastructure dependencies; easy offline inspection and submission.
- **Cost:** Global mutable state causes race conditions on concurrent requests, prevents multi-run history/comparison, and forces full CSV re-reads on `GET /api/datasets/{name}`.
- **Alternative:** SQLite/PostgreSQL for run metadata and tables, plus run-scoped object storage (S3 or `data/runs/{run_id}/`).
- **When to Reconsider:** Before supporting more than one concurrent user or needing saved experiment history.

### 5. Synchronous Pipeline Execution in `POST /api/pipeline/run`
- **Decision:** Run `run_web_pipeline()` inline inside the synchronous FastAPI route handler (`def run_pipeline`).
- **Evidence:** `backend/app/main.py:62-71`.
- **Likely Reason:** With `max_blocks <= 300` and `node_budget=50_000`, runs finish quickly enough locally (e.g., B&B `elapsed_seconds=1.022` for 20 candidates in `scenario_comparison.csv`) that async job polling seemed unnecessary for an MVP.
- **Benefit:** Simpler frontend/backend contract—one `POST` returns the full `PipelineRunResponse` without WebSockets or job polling.
- **Cost:** Ties up a Uvicorn worker thread for the full run duration, risks HTTP gateway timeouts as `max_blocks` or `exact_solver_limit` increases, and provides no progress streaming or cancellation.
- **Alternative:** FastAPI `BackgroundTasks` (for lightweight single-node) or Celery/RQ/Dramatiq + Redis with `POST /api/jobs` -> `202 Accepted` + `GET /api/jobs/{id}`.
- **When to Reconsider:** If `max_blocks` increases past ~300, a full MIP/CP solver is introduced, or multiple users access the API simultaneously.

### 6. Dual-Channel Visualization (Recharts in React + Python-Generated SVG/HTML)
- **Decision:** Render interactive analytics (`BarChart`, `ScatterChart`) in React via Recharts while generating the Gantt chart and summary report in Python (`visualization.py`, `reporting.py`) and embedding them via `<iframe srcDoc>`.
- **Evidence:** `frontend/app/page.tsx:6-15, 665-761`, `mine_scheduler/visualization.py`, `mine_scheduler/reporting.py`.
- **Likely Reason:** CLI users (`run_pipeline.py`) also need standalone visual deliverables (`gantt_chart.svg`, `project_report.html`) without running Next.js, while the web UI benefits from Recharts for block-model exploration.
- **Benefit:** CLI and Web share identical report/Gantt outputs; artifacts are self-contained and portable.
- **Cost:** Duplicated styling across `globals.css`, `reporting.py`, and `visualization.py`; `<iframe srcDoc>` lacks `sandbox` attributes and makes the Gantt non-interactive.
- **Alternative:** Return structured schedule JSON and render an interactive Gantt in React, with optional headless export for reports.
- **When to Reconsider:** When users need interactive Gantt filtering, hover tooltips per task, or mobile-friendly responsive schedule zooming.

### 7. Monolithic Single-Page Client Component (`frontend/app/page.tsx`)
- **Decision:** Implement all state, API helpers, charts, forms, leaderboard, and data table inside `frontend/app/page.tsx` (827 lines) with custom CSS in `globals.css` (1,351 lines).
- **Evidence:** `frontend/app/page.tsx`, `frontend/app/globals.css`, `frontend/package.json` (no Tailwind, state library, or component library).
- **Likely Reason:** Rapid iteration for a single-screen dashboard with minimal dependency overhead.
- **Benefit:** Easy to trace all UI state in one file; minimal `node_modules` footprint beyond Next/React/Recharts.
- **Cost:** Harder to test, reuse, or extend with multi-page views (e.g., experiment history or scenario comparison diffing); minor bugs like duplicate word `"block block"` or unvalidated numeric input states sit inline.
- **Alternative:** Split into modular components (`ControlPanel`, `Leaderboard`, `BlockAnalytics`, `DataObservatory`) with Zod/React Hook Form validation and a shared API client.
- **When to Reconsider:** As soon as a second route/page or user workflow (e.g., saved runs, auth) is added.

---

## 13. Reliability and Failure Handling

- **Likely Failure Points:**
  1. Cyclic or broken precedence graphs in custom inputs (`MineScheduler.solve()` raises `ValueError: No schedulable blocks remain`).
  2. Unplaceable tasks within `max_search_hour = 8760` (`MineScheduler._find_earliest_start()` raises `ValueError`).
  3. Empty `block_model` or `ore_blocks` (e.g., if no samples exceed `0.8% Cu`), causing `min(scores)` in `prepare_web_data.py:134` or `write_schedule_csv()` to raise `ValueError`.
  4. Missing `external_data/` files or uninitialized `data/web_derived/` files (`FileNotFoundError` during run; `404` on `/api/artifacts/{name}`).
  5. Concurrent `POST /api/pipeline/run` requests overwriting `data/web_derived/` mid-read by `/api/dashboard` or `/api/datasets/{name}`.
- **Validation Behavior:**
  - API boundary: `PipelineRunRequest` validates numeric bounds (`bench_height` 10–30, `max_blocks` 10–300, `spatial_neighbors` 1–5, `spatial_radius` 50–2000, `exact_solver_limit` 4–30) and `limit` (`1..500`).
  - Core engine: Checks dataset/artifact keys against `DATASET_FILES` / `ARTIFACT_FILES` whitelists; detects precedence cycles at runtime in `solve()`. No schema validation on uploaded/external CSV headers or negative/NaN assay values.
- **Retries, Timeouts, and Partial Failure:**
  - **No retries or HTTP timeouts** exist in either `frontend/app/page.tsx` (`fetch`) or `backend/app/main.py`.
  - **Partial failure risk:** `run_web_pipeline()` writes files sequentially (`prepare_web_dataset` -> 6 scenario CSVs -> `schedule_output.csv` -> `scenario_comparison.csv` -> SVG/HTML -> reports). If step 4 fails (e.g., cycle detected), `data/web_derived/` is left in a **half-updated inconsistent state** (new `block_model.csv`, stale `schedule_output.csv`).
- **Transaction Boundaries & Recovery:** None. Recovery requires re-running `POST /api/pipeline/run` or `python -m mine_scheduler.run_pipeline` with valid parameters.
- **External Dependencies Failure:** Local snapshots in `external_data/` mean Zenodo/GitHub outages do not affect runtime. However, Google Fonts CDN failure in `frontend/app/layout.tsx` degrades typography gracefully to system `sans-serif`/`monospace`.
- **User-Visible Failure States:** `page.tsx` catches `fetch` non-OK statuses and renders `.error-note` plus `"Pipeline run failed."` in `.status-ribbon`. Uncaught backend `ValueError` surfaces generically as `"Request failed with status 500"`.

---

## 14. Performance and Scalability

*(No benchmarks were executed or invented; the analysis below is derived directly from inspecting algorithmic complexity and I/O patterns in the codebase.)*

- **Expensive Workflows:** `POST /api/pipeline/run` executes full CSV parsing of `geomet_drillholes.csv` (2,000 rows), spatial O($N^2$ across adjacent benches) precedence matching, 5 heuristic runs, up to `node_budget=50,000` DFS nodes in `optimize_block_order` (calling `optimistic_bound()` which sorts remaining blocks at every node, making each node $O(K \log K)$ for $K \le 30$), plus synchronous writes of 16+ files.
- **Linear Calendar Scan (`MineScheduler._find_earliest_start`):** Scans hour-by-hour from `earliest_start` up to `max_search_hour` (`8760`), checking `duration` hours per candidate start ($O(H \cdot D)$ per task). For small `max_blocks <= 300`, this is fast; for multi-year horizons or thousands of blocks, an interval tree or event-driven availability heap would be required.
- **Full-File CSV Reads (`read_csv_rows` / `count_csv_rows`):** `backend/app/main.py` calls both `read_csv_rows(path, limit=limit)` (which loads **all** rows into memory via `list(reader)` before slicing `rows[:limit]`) and `count_csv_rows(path)` (which opens and iterates the file a second time). Also `frontend/app/page.tsx` fires `GET /api/datasets/block_model?limit=500` separately even though `dashboard` already returns a preview.
- **Payload Sizes:** Currently small because `max_blocks` is capped at `300` (at most `900` task rows). `gantt_chart.svg` grows linearly with block count (`32px` per row).
- **Horizontal Scaling Constraints & Statefulness:** The backend is **stateful via local disk (`data/web_derived/`)**. Scaling to multiple Uvicorn workers (`--workers > 1`) or multiple containers would cause immediate read-after-write inconsistencies unless `data/web_derived/` is replaced with shared DB/object storage and run-IDs.
- **Cache Opportunities:** Memoizing parsed `external_data/geomet_drillholes.csv` rows in memory (file is static), caching `total_rows` alongside paginated slices, and skipping redundant `block_model` fetches when `max_blocks <= 60`.
- **What to Measure Before Optimizing:** Wall-clock breakdown per stage in `run_web_pipeline()` (`prepare_web_dataset` vs. `optimize_block_order` vs. `MineScheduler.solve` vs. file/SVG serialization), memory peak during `read_csv_rows`, and p50/p95 `POST /api/pipeline/run` latency at `max_blocks=300, exact_solver_limit=30`.

---

## 15. Security and Privacy Review

### Observed Issues in Repository
1. **Unauthenticated Compute & Write Endpoint (`backend/app/main.py`):** `POST /api/pipeline/run` has no authentication, authorization, or rate limiting, allowing any reachable client to trigger 50k-node searches and overwrite server files.
2. **Permissive CORS (`backend/app/main.py:42-48`):** `allow_origins=["*"]`, `allow_methods=["*"]`, `allow_headers=["*"]` allows any origin to invoke the API from a user's browser (safe only insofar as no cookies/credentials are used: `allow_credentials=False`).
3. **Unsandboxed HTML Iframe (`frontend/app/page.tsx:667-671`):** `<iframe srcDoc={previewContent} className="preview-iframe" />` lacks a `sandbox` attribute. While `reporting.py` and `visualization.py` currently apply `html.escape()`, any future unescaped field from CSV inputs or report templates would execute in the frontend origin.
4. **Unhandled Internal Errors:** `run_pipeline()` does not catch `ValueError`/`OSError`, risking raw tracebacks in logs or generic 500s.
5. **Running Container as Root:** Neither `backend/Dockerfile` nor `frontend/Dockerfile` creates a non-root `USER`.
6. **Exposed/Outdated Lockfile Hygiene & Dependencies:** `frontend/package.json` uses caret ranges (`next ^15.2.0`, `react ^19.0.0`); `backend/requirements.txt` uses unpinned minor bounds (`fastapi>=0.115,<1.0`). No `npm audit` / `pip-audit` or CI security scanning is configured.
7. **Privacy / Secrets:** No PII, passwords, API keys, or secrets exist in the repository. External data is public geological/mine config data.

### What Is Mitigated Today
- **Path Traversal on Dataset/Artifact Endpoints:** `DATASET_FILES` and `ARTIFACT_FILES` in `backend/app/main.py` use explicit dictionary lookups rather than interpolating user-supplied strings into `Path(...)`, preventing arbitrary file reads.
- **SQL Injection:** Not applicable (no SQL database).
- **File Uploads:** Not implemented (inputs are read from fixed local paths in `external_data/`).

### General Production Recommendations
- Add API authentication (JWT/OAuth2 or API gateway), per-IP/user rate limiting on `POST /api/pipeline/run`, strict `allow_origins` whitelist from env config, `sandbox="allow-same-origin"` (or `sandbox=""` since reports need no JS) on the `srcDoc` iframe, non-root Docker users, and dependency vulnerability scanning in CI.

---

## 16. Testing and Quality Strategy

- **Existing Tests:** **None.** There is no `tests/` directory, no `pytest` configuration, and no Jest/Vitest/Playwright suite in `frontend/package.json`.
- **What Is Covered Today:** Only manual verification via CLI runs (`data/web_derived/` outputs and root `schedule_output.csv` exist as generated artifacts). No automated assertions verify constraint satisfaction, precedence ordering, or API contracts.
- **Important Missing Test Cases:**
  1. **Schedule Feasibility Invariant Checker (Highest ROI):** Verify for *every* scenario output that: (a) all blocks are scheduled, (b) `drill_end <= blast_start`, `blast_end + post_blast_wait_hours <= haul_start`, (c) `predecessor.haul_end <= successor.drill_start`, (d) same-bench tasks respect `blast_reentry_gap_hours`, and (e) concurrent resource usage never exceeds `available(resource_type, hour)` minus `units_offline`.
  2. **Precedence Cycle & Edge-Case Tests:** Empty CSVs, zero ore blocks above cutoff, cyclic precedence raising `ValueError`, infeasible `max_search_hour`.
  3. **Economics & Unit Scaling Tests:** Catching the `%` vs. decimal `ore_grade` revenue calculation and verifying `discounted_value` math.
  4. **FastAPI Contract Tests (`TestClient`):** Bounds validation (`422` on out-of-range parameters), `404` on unknown dataset/artifact names, `POST /api/pipeline/run` schema compliance.
  5. **Frontend Component / E2E Smoke Test:** Mocking API responses to verify state transitions, error banners, and Recharts rendering.

### Recommended Realistic Testing Pyramid
- **Base (Unit & Property/Invariant Tests — ~70%):** `pytest` over `mine_scheduler/` (`economics`, `prepare_web_data`, `CapacityCalendar`, `MineScheduler`, `optimize_block_order`) plus a deterministic schedule validator asserting zero constraint violations on generated outputs.
- **Middle (API Integration Tests — ~20%):** FastAPI `TestClient` with `tmp_path` output directories verifying `/api/health`, `/api/pipeline/run`, `/api/datasets/{name}`, and `/api/artifacts/{name}` without mutating repo `data/`.
- **Top (UI / E2E Smoke — ~10%):** 1–2 Playwright tests launching backend + frontend to verify initial load, clicking **Rebuild + Compare + Export**, and switching dataset tabs.

---

## 17. Deployment and Operations

- **Local Development:** Run backend via `uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000` (from repo root so `mine_scheduler` is importable) and frontend via `npm run dev` in `frontend/` with `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000`.
- **Build & Containers:**
  - `backend/Dockerfile` (`python:3.11-slim`, installs `build-essential` and `requirements.txt`, sets `PYTHONPATH=/app`, copies `mine_scheduler`, `backend`, `data`, `external_data`, runs `uvicorn` on `0.0.0.0:8000`).
  - `frontend/Dockerfile` (`node:18-alpine`, runs `npm install` and `npm run build`, starts `npm start` on `3000`).
  - `docker-compose.yml` defines `backend` (mounting `./data:/app/data` and `./external_data:/app/external_data`) and `frontend` (`depends_on: backend`).
  - **Verified Container Bug:** `docker-compose.yml` passes `NEXT_PUBLIC_API_URL=http://localhost:8000` at container *runtime*, but `frontend/Dockerfile` runs `npm run build` at image *build* time without an `ARG NEXT_PUBLIC_API_URL`, so the client bundle falls back to hardcoded `"http://127.0.0.1:8000"`. (Works on local host browser accessing loopback, fails if hosted remotely.)
- **Production Deployment / Infra / CI/CD / Migrations / Monitoring / Alerting / Rollback / Backups:**
  - **Absent from repository.** There are no GitHub Actions (`.github/`), Kubernetes/Terraform/cloud manifests, reverse proxy (Nginx/Caddy), database migrations, structured logging, Prometheus/OpenTelemetry metrics, error tracking (Sentry), healthcheck probes in Compose, backup scripts, or rollback procedures.
  - Note: `README.md` contains machine-specific developer paths (`C:\Users\Srinjoy\OneDrive\Desktop\AIFA` and Google Cloud SDK `bundledpython\python.exe`), confirming local workstation execution rather than automated deployment.

---

## 18. Current Strengths

1. **Clean Separation of Core Engine and Web Layer:** `mine_scheduler/` has zero imports from `fastapi` or `pydantic`, making it cleanly runnable from CLI (`cli.py`, `run_pipeline.py`) or HTTP (`backend/app/main.py`).
2. **Transparent, Inspectable AI Artifacts:** Every intermediate step—`block_model.csv`, `ore_blocks.csv`, `block_precedence.csv` (with `reason`, `vertical_drop`, `distance_xy`), `tasks.csv`, `task_precedence.csv`, `maintenance.csv`, and per-scenario schedules—is persisted and surfaced in the Data Observatory UI.
3. **Zero-Dependency Core Portability:** Pure Python stdlib implementation in `mine_scheduler/` avoids complex solver installation issues while remaining easy to audit line-by-line.
4. **Thoughtful Input Validation at API Boundary:** `PipelineRunRequest` in `backend/app/schemas.py` enforces sensible numeric bounds (`ge`/`le`), and `DATASET_FILES` / `ARTIFACT_FILES` in `main.py` prevent arbitrary path traversal.
5. **Interactive Scenario Comparison & Visual Deliverables:** Combining Recharts exploratory charts, a multi-scenario NPV leaderboard, and standalone SVG/HTML Gantt and Markdown/HTML reports makes the Classical AI trade-offs immediately demonstrable.

---

## 19. Current Limitations and Technical Debt

### Critical
1. **Optimizer Surrogate Mismatch (`mine_scheduler/optimizer.py`):**
   - *Limitation:* `optimize_block_order` optimizes a serial single-machine timeline (`current_time += drill + blast + haul`) and ignores precedence arcs outside `candidate_limit` blocks, hitting `node_budget=50,000` and producing *worse* discounted NPV than `priority_heuristic` in `data/web_derived/scenario_comparison.csv`.
   - *Impact:* Defeats the purpose of the optimization-assisted solver in scenario comparisons.
   - *Urgency:* Critical for technical credibility.
   - *Improvement:* Evaluate candidate partial schedules using an incremental parallel `CapacityCalendar` simulator (or true CP-SAT/MIP solver) and respect external predecessors.
   - *Acceptable now?* Only as an explicitly acknowledged experimental baseline in coursework; unacceptable in production.

2. **Economic Grade-Unit Scaling Bug (`mine_scheduler/economics.py` vs. `prepare_web_data.py`):**
   - *Limitation:* `prepare_web_data.py` stores `ore_grade` in percentage (`mean_cu_ppm / 10000.0`, e.g., `2.1375` for 2.1375% Cu), while `economics.py` multiplies `tonnage * ore_grade * 9200.0` without dividing by `100.0`, inflating revenues/NPVs 100x (~$6.84B for 350kt ore).
   - *Impact:* Misleads financial interpretation (though relative ranking across identical-tonnage scenarios remains consistent).
   - *Urgency:* Critical if numbers are presented as realistic economics.
   - *Improvement:* Use `ore_grade / 100.0` (or store grade as a decimal fraction consistently) and add unit tests.
   - *Acceptable now?* Needs proactive acknowledgement as a scaling bug in the prototype.

3. **Zero Automated Tests:**
   - *Limitation:* No unit, invariant, integration, or UI tests exist.
   - *Impact:* Any refactor to `scheduler.py` or `prepare_web_data.py` risks silent constraint violations (e.g., precedence or capacity bugs).
   - *Urgency:* Critical before further development.
   - *Improvement:* Add `pytest` suite with a formal schedule feasibility verifier and FastAPI `TestClient` checks.
   - *Acceptable now?* Common in time-boxed coursework, not acceptable beyond prototype.

### High
4. **Shared Mutable State & Synchronous Blocking API (`backend/app/main.py`, `pipeline.py`):**
   - *Limitation:* Concurrent `POST /api/pipeline/run` and `GET` requests race on `data/web_derived/`, and pipeline execution blocks the request thread.
   - *Impact:* Data corruption under concurrent users and worker starvation/timeouts at higher `max_blocks`.
   - *Urgency:* High for any multi-user or hosted deployment.
   - *Improvement:* Introduce `run_id`-scoped directories or SQLite/Postgres + async job queue (`202 Accepted` + status polling).
   - *Acceptable now?* Acceptable for single-user local demo only.

5. **Waste Overburden Excluded Before Precedence (`prepare_web_data.py:567-572`):**
   - *Limitation:* `derive_block_precedence_with_spatial_context` runs on `ore_blocks` rather than `block_model`, so if `WASTE` blocks exist above ore blocks, they are omitted from the schedule and precedence graph.
   - *Impact:* Underestimates stripping time/cost and breaks physical overburden precedence when cutoff filtering excludes waste.
   - *Urgency:* High for mining domain validity.
   - *Improvement:* Build precedence on the full `block_model`, schedule waste stripping (with zero metal revenue, only haul/drill/blast costs), or compute transitive closure / pit-shell selection.
   - *Acceptable now?* Acceptable only while top-`max_blocks` selection keeps 100% `ORE` blocks, as observed in current data.

6. **No Authentication, Authorization, or Rate Limiting (`backend/app/main.py`):**
   - *Limitation:* Open compute endpoints with `allow_origins=["*"]`.
   - *Impact:* Exposed to abuse/DoS and unauthorized data overwrites if placed on a network.
   - *Urgency:* High before public deployment.
   - *Improvement:* Add auth middleware, rate limiting, and explicit CORS origins.
   - *Acceptable now?* Acceptable strictly on `localhost`.

### Medium
7. **Bench Re-Entry Gap Omitted on `haul` (`scheduler.py:149-156`) & Single-Unit Resource Model:**
   - *Limitation:* `bench_reentry_ready[block.bench]` is checked on `drill` and `blast`, not on `haul` of *other* blocks on the same bench; also `CapacityCalendar` assumes 1 resource unit per task regardless of block tonnage.
   - *Impact:* Slight safety-model inconsistency and unrealistic haulage scaling (71 trucks sit mostly idle if only 1 unit is consumed per block).
   - *Urgency:* Medium.
   - *Improvement:* Check `bench_reentry_ready` (or active blast exclusion) on `haul` and parameterize fleet units per task.
   - *Acceptable now?* Acceptable for simplified prototype.

8. **Docker Compose `NEXT_PUBLIC_API_URL` Build-Time Bug & Missing Error Handling (`docker-compose.yml`, `main.py`):**
   - *Limitation:* `NEXT_PUBLIC_API_URL` is set at runtime instead of build time in `frontend/Dockerfile`; `main.py` lets `ValueError` become HTTP 500; `run_pipeline.py` CLI defaults (`bench_height=100`) mismatch API defaults (`15`).
   - *Impact:* Confusing behavior across environments (`localhost` vs remote host, CLI vs UI).
   - *Urgency:* Medium.
   - *Improvement:* Pass `NEXT_PUBLIC_API_URL` as Docker build `ARG` (or proxy `/api/*` via Next.js rewrites), map domain `ValueError` to HTTP `400`/`422`, and centralize default constants.
   - *Acceptable now?* Acceptable locally, easy quick fix.

### Low
9. **Monolithic UI (`frontend/app/page.tsx`) & Unsandboxed `iframe`:**
   - *Limitation:* 827-line single React component, `"block block"` typo on line 733, unsandboxed `srcDoc` iframe, double CSV file reads in `read_csv_rows`/`count_csv_rows`, and `read_csv_rows` loading full files before slicing.
   - *Impact:* Maintainability friction and minor UI/I/O inefficiency.
   - *Urgency:* Low.
   - *Improvement:* Modularize components, add `sandbox=""` to report/Gantt iframe, single-pass CSV slice+count.
   - *Acceptable now?* Yes.

---

## 20. Production Readiness Gap

Moving MinePlan AI from a local course prototype to a production-grade engineering platform would require:
- **Security:** Authentication/SSO, RBAC (viewer vs. planner), per-tenant workspace isolation, restricted CORS, rate limiting on solver runs, `sandbox` attribute on rendered HTML iframes, non-root container users, and automated dependency scanning.
- **Reliability:** Run-ID isolation + atomic writes (write to temp directory, then swap/commit), structured exception handling (`422` for infeasible/cyclic inputs), request timeouts, and asynchronous background job execution (e.g., Celery/Redis or cloud tasks) with retry and cancellation support.
- **Testing & Quality:** Automated `pytest` suite with a formal schedule constraint verifier, FastAPI integration tests, TypeScript/Playwright UI tests, and pre-commit/CI checks.
- **Observability:** Structured JSON logging with correlation/run IDs, solver telemetry metrics (nodes visited, optimality gap, runtime per scenario), API latency histograms, and alerting on 5xx spikes or solver timeouts.
- **Data Migration, Backups & Scalability:** Replace `data/web_derived/` CSVs with PostgreSQL (for blocks, runs, scenarios, metrics) and object storage (S3/GCS for Gantt/reports), with schema migrations (Alembic), automated backups, and stateless API containers behind a load balancer.
- **Domain & Optimization Fidelity:** Fix the `ore_grade` percentage scaling bug, include waste stripping in precedence, upgrade from serial-surrogate B&B to CP-SAT (`ortools`) or MIP (`HiGHS`/`Pyomo`) with multi-unit fleet allocation and blending/stockpile constraints.
- **Deployment & Support:** CI/CD pipelines (build, test, lint, container scan), Docker build-arg fix or server-side API proxy, staging environment, and user/API documentation matching actual code defaults.

---

## 21. Improvement Roadmap

### Immediate: Next 1–2 Weeks (Small, High-Impact Fixes)
1. **Fix `economics.py` Percentage Scaling & Add Schedule Invariant Test Suite**
   - *Why it matters:* Corrects 100x inflated revenue/NPV figures and guarantees no silent precedence/capacity/safety bugs.
   - *Expected impact:* Accurate economic outputs and foundational regression safety.
   - *Complexity:* Low.
   - *Dependencies:* Add `pytest` dev dependency.
   - *How success is measured:* 100% pass rate on invariant verifier across all 6 scenarios and parameter ranges (`bench_height` 10–30, `max_blocks` 10–300).
2. **Align `optimizer.py` Objective with Parallel Resource Calendar (or Replace with Beam Search on Real Calendar)**
   - *Why it matters:* Fixes the credibility gap where `optimized_branch_and_bound` loses to `priority_heuristic`.
   - *Expected impact:* Optimization-assisted scenario consistently matches or beats all greedy heuristics.
   - *Complexity:* Medium.
   - *Dependencies:* Schedule invariant tests from item 1.
   - *How success is measured:* `optimized_branch_and_bound` achieves $\ge$ best heuristic `discounted_npv` across default and edge-case runs.
3. **Fix `docker-compose.yml` / `frontend/Dockerfile` API URL Wiring, Sandbox `iframe`, & Unify Defaults**
   - *Why it matters:* Ensures containerized frontend works cleanly and eliminates minor security/UX mismatches (`run_pipeline.py` vs `pipeline.py` defaults, `ValueError` -> HTTP 422).
   - *Expected impact:* Reliable `docker compose up` and cleaner error feedback.
   - *Complexity:* Low.
   - *Dependencies:* None.
   - *How success is measured:* Clean `docker compose up --build` smoke test and HTTP 422 returned on synthetic cyclic precedence.

### Near Term: Next 1–2 Months (Structural Improvements & Missing Production Features)
1. **Run-Scoped Persistence & Asynchronous Job Queue**
   - *Why it matters:* Eliminates filesystem race conditions and request-thread blocking during `POST /api/pipeline/run`.
   - *Expected impact:* Supports concurrent users, run history comparison, and larger `max_blocks` without HTTP timeouts.
   - *Complexity:* Medium–High.
   - *Dependencies:* SQLite/PostgreSQL + Redis/worker (or `BackgroundTasks` as interim step) + UI polling.
   - *How success is measured:* Zero cross-request data corruption under concurrent load tests; `POST` returns `202` in <200ms.
2. **Include Waste Stripping in Precedence Graph & Multi-Unit Haulage Modeling**
   - *Why it matters:* Ensures overburden waste above ore blocks is stripped before ore extraction.
   - *Expected impact:* Physically valid pit sequencing and realistic equipment utilization.
   - *Complexity:* Medium.
   - *Dependencies:* `prepare_web_data.py` and `scheduler.py` updates + invariant tests.
   - *How success is measured:* Zero ore blocks scheduled before overlying waste blocks in full-model runs.
3. **Authentication, Rate Limiting & Structured Observability**
   - *Why it matters:* Required baseline before exposing the service beyond `localhost`.
   - *Expected impact:* Prevents unauthorized compute abuse and provides debugging visibility via structured logs/metrics.
   - *Complexity:* Medium.
   - *Dependencies:* API gateway or FastAPI auth middleware + Prometheus/OpenTelemetry.
   - *How success is measured:* Unauthenticated requests rejected with 401; per-stage timings logged for 100% of pipeline runs.

### Medium Term: Next 3–6 Months (Scale, Reliability & Product Maturity)
1. **Upgrade Solver to CP-SAT / MIP (`OR-Tools` / `HiGHS`) with Blending & Cut-Off Policies**
   - *Why it matters:* Classical custom B&B hits limits quickly when adding stockpiles, plant capacity, and grade-blending constraints.
   - *Expected impact:* Provable optimality bounds (gap %) and industry-relevant multi-period mine plans.
   - *Complexity:* High.
   - *Dependencies:* Run-scoped DB persistence and async workers.
   - *How success is measured:* Optimality gap reported per run; feasible schedules generated for 500+ blocks within target compute budget.
2. **Uploadable Custom Datasets & Interactive Gantt UI**
   - *Why it matters:* Frees users from static `external_data/` files and static SVGs.
   - *Expected impact:* Enables real-world dataset evaluation, custom fleet configs, and interactive task inspection in the browser.
   - *Complexity:* Medium–High.
   - *Dependencies:* Auth, file validation/sanitization, modularized React components.
   - *How success is measured:* Validated upload-to-schedule completion rate and zero parser crashes on malformed CSVs.

---

## 22. Metrics That Should Be Tracked

*(No current production telemetry exists in the repo; these are recommended metrics for operation.)*

- **Product Metrics:**
  - *Pipeline runs per active session / parameter tuning iterations:* Shows whether users actively explore sensitivity vs. viewing defaults.
  - *Dataset tab & artifact export views:* Measures which intermediate AI artifacts (`block_precedence`, `gantt_html`, `report_html`) provide real decision value.
- **AI / Optimization Quality Metrics:**
  - *NPV uplift of optimizer vs. best greedy heuristic (%):* Directly measures whether `optimizer.py` justifies its compute cost over fast heuristics.
  - *Node-budget exhaustion rate (`budget_exhausted == True`) & pruned-node ratio:* Indicates when search space exceeds `node_budget=50,000` and needs tighter bounds or a CP/MIP solver.
  - *Schedule feasibility pass rate (invariant check):* Must stay at 100% (zero precedence, safety-gap, or capacity violations).
- **Performance Metrics:**
  - *End-to-end and per-stage latency (p50/p95/p99) for `prepare_web_dataset`, `optimize_block_order`, `MineScheduler.solve`, and export serialization:* Identifies bottlenecks as `max_blocks` scales.
- **Reliability Metrics:**
  - *HTTP 4xx vs. 5xx error rates on `/api/pipeline/run` and `/api/datasets/{name}`:* Distinguishes user input/infeasibility errors from server bugs.
- **Cost & Operational Metrics:**
  - *CPU time & peak memory per pipeline run, plus disk growth per saved run:* Prevents OOMs or disk exhaustion as multi-run history is added.
- **Security Metrics:**
  - *Rate-limit rejections (429) and failed auth attempts (401/403):* Detects abuse of compute-heavy solver endpoints.

---

## 23. Key Project Stories for Interviews

*(Note: The repository does not record commit history or team anecdotes; the items below are structured as evidence-based discussion frameworks grounded in the codebase.)*

### 1. Why the Bounded Branch-and-Bound Optimizer Loses to a Greedy Heuristic
- **Context:** The project compares five greedy heuristics against `optimized_branch_and_bound` (`pipeline.py`, `optimizer.py`).
- **Challenge:** In `data/web_derived/scenario_comparison.csv`, `priority_heuristic` reaches `6,676,729,284.18` NPV in 84h, while `optimized_branch_and_bound` achieves `6,662,056,716.18` in 87h (`budget_exhausted=True` at 50,000 nodes).
- **Decision Framework:** Why did this happen? The optimizer uses a *serial* surrogate timeline (`current_time += drill + blast + haul`), ignoring 5 drills, 2 blasts, and 71 haul trucks working in parallel, and ignores precedence edges coming from outside the top-20 subset.
- **Result / Insight:** Demonstrates strong engineering honesty and debugging depth—recognizing that a surrogate objective misaligned with the true parallel resource calendar can make exact/beam search *worse* than a well-chosen domain heuristic.
- **Follow-up Improvement:** Replace the serial surrogate with an incremental parallel `CapacityCalendar` evaluation or a time-indexed CP-SAT formulation.

### 2. Translating Raw Public Datasets into an Inspectable Planning Representation
- **Context:** Public datasets (`geomet_drillholes.csv` and `north_pit_mine.json`) do not ship as ready-made `drill/blast/haul` scheduling benchmarks.
- **Challenge:** Bridging raw assay points (`HOLEID, X, Y, Z, Cu ppm`) and truck-dispatch JSON into a valid block model with precedence and maintenance constraints without hiding assumptions.
- **Decision Framework:** Built `prepare_web_data.py` to emit explicit intermediate artifacts (`block_model.csv`, `block_precedence.csv` with `reason` and `distance_xy`, `task_precedence.csv`, `maintenance.csv`) and surfaced every table in the Data Observatory UI.
- **Result / Insight:** Turns implicit engineering assumptions (like 2,500 t/sample and XY spatial cover precedence) into auditable data contracts.
- **Follow-up Improvement:** Retain waste blocks during precedence generation so overburden stripping is modeled accurately.

### 3. Balancing Compute Bounds vs. Interactive UX in a Synchronous API
- **Context:** Running combinatorial scheduling behind an interactive web button (`Rebuild + Compare + Export`).
- **Challenge:** Full factorial block ordering explodes quickly, risking browser/server hangs on `POST /api/pipeline/run`.
- **Decision Framework:** Capped API inputs (`max_blocks <= 300`, `exact_solver_limit <= 30`), added `beam_width=6` and `node_budget=50_000` in `optimizer.py`, and enforced `max_search_hour = 8760` in `scheduler.py`.
- **Result / Insight:** Keeps prototype runs fast (~1s for B&B in current snapshot) with a simple synchronous REST contract, while visibly logging `budget_exhausted` and `elapsed_seconds`.
- **Follow-up Improvement:** Move to an async job queue (`202 Accepted` + polling) and run-scoped storage before multi-user rollout.

### 4. Zero-Dependency Core Architecture for Cross-Platform Portability
- **Context:** An interdisciplinary 4-person course project (`AIFA_Course_Project_Guidelines.pdf`) needing both CLI and web execution.
- **Challenge:** Avoiding environment/dependency friction (`numpy`/`scipy`/native solver compilation) while delivering a full-stack app.
- **Decision Framework:** Kept `mine_scheduler/` 100% Python stdlib, wrapped it with a thin FastAPI layer (`backend/requirements.txt` has only 2 packages), and separated UI concerns into Next.js.
- **Result / Insight:** Any developer can run `mine_scheduler` directly or via FastAPI/Docker with minimal setup.
- **Follow-up Improvement:** Introduce `pytest` (dev-only) and optional `ortools` solver plugin behind a clean solver interface.

### 5. Catching Subtle Domain & Infrastructure Bugs Through Code Inspection
- **Context:** Reviewing `economics.py`, `scheduler.py`, and `docker-compose.yml` as a senior reviewer.
- **Challenge:** Finding silent correctness and deployment gaps that don't crash the app but distort outputs or fail outside `localhost`.
- **Decision Framework:** Identified (1) `ore_grade` (%) multiplied without `/100` in `economics.py`, (2) `docker-compose.yml` passing `NEXT_PUBLIC_API_URL` at runtime instead of Docker build time, and (3) `bench_reentry_ready` guarding `drill`/`blast` but not cross-block `haul` on the same bench.
- **Result / Insight:** Shows attention to physical units, Next.js build semantics, and constraint invariants rather than stopping at "it runs and renders charts."
- **Follow-up Improvement:** Fix unit scaling, add Docker build `ARG` (or Next.js rewrite proxy), and write an automated schedule invariant checker.

---

## 24. Facts, Inferences, and Assumptions

### Verified from the Repository
- `mine_scheduler/` uses only Python standard library modules (`csv`, `json`, `math`, `time`, `collections`, `dataclasses`, `html`, `pathlib`, `argparse`).
- `backend/requirements.txt` specifies only `fastapi>=0.115,<1.0` and `uvicorn[standard]>=0.30,<1.0`.
- `frontend/package.json` uses Next.js `^15.2.0`, React `^19.0.0`, TypeScript `^5.8.2`, and Recharts `^3.8.0`.
- `external_data/geomet_drillholes.csv` contains 2,000 sample rows (2,001 lines including header); `north_pit_mine.json` defines `5` `load_sites`, `5` `dump_sites`, and `71` trucks (`9 + 29 + 33`).
- `prepare_web_data.py` generates both `same_hole_top_down_bench_precedence` and `spatial_cover_precedence` arcs on `ore_blocks` (`ore_grade >= 0.8`% Cu), contradicting `README.md`'s narrower description of same-hole-only precedence.
- `run_pipeline.py` defaults to `--bench-height 100` and `--exact-solver-limit 12`, whereas `pipeline.py:run_web_pipeline` and `backend/app/schemas.py:PipelineRunRequest` default to `15` and `20`, and the existing files in `data/web_derived/` reflect `bench_height=20`.
- In `data/web_derived/scenario_comparison.csv`, `priority_heuristic` and `net_value_heuristic` achieve `discounted_npv = 6676729284.18` (84h makespan), while `optimized_branch_and_bound` achieves `6662056716.18` (87h makespan, `visited_nodes=50000`, `pruned_nodes=35669`, `budget_exhausted=True`, `elapsed_seconds=1.022`).
- `economics.py` computes `revenue = tonnage * ore_grade * 9200.0` where `ore_grade` is stored as percent (`mean_cu_ppm / 10000.0`).
- No automated tests, authentication, rate limiting, database, CI/CD workflows, or production deployment manifests exist in the repository.
- `docker-compose.yml` sets `NEXT_PUBLIC_API_URL=http://localhost:8000` at runtime, while `frontend/Dockerfile` runs `npm run build` at image build time without that `ARG`/`ENV`.

### Strongly Inferred
- The project was built incrementally for the AIFA course project (`AIFA_Course_Project_Guidelines.pdf`), evolving from a pure CLI heuristic (`cli.py` + `data/*.csv`) into a web-derived dataset pipeline (`prepare_web_data.py`) and later adding `optimizer.py`, `economics.py`, `reporting.py`, and the FastAPI + Next.js dashboard.
- A pure-stdlib Python engine and flat CSV storage were chosen to eliminate environment setup friction and maximize artifact inspectability for academic evaluation.
- `optimizer.py`'s `beam_width=6` and `node_budget=50_000` were added specifically to bound runtime after an earlier unpruned branch-and-bound risked exponential blow-up (indicated by the docstring in `optimizer.py:23-30`).

### Assumptions Requiring Confirmation
- **Team & authorship context:** `README.md:495` has a placeholder for team member names/roll numbers, and `AIFA_Course_Project_Guidelines.pdf` specifies 4-member groups; the candidate should confirm which modules they personally authored vs. teammates.
- **Intended economic unit interpretation:** Confirm with the team whether `metal_price_per_grade_tonne = 9200.0` in `economics.py` was an intentional normalized score or an accidental 100x unit mismatch (`%` vs. decimal Cu grade).
- **Target deployment context:** The repo shows no live production deployment; interview discussions assume this is an early-stage academic prototype running locally, and any scaling discussion assumes moderate multi-user traffic if later hosted.
- **Current test verification:** Confirm whether any ad-hoc manual validation scripts were run outside the repository before submission (none exist in the codebase).
