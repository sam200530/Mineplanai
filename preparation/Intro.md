# Three-Minute Project Introduction

## Why
Open-pit mine production planning is fundamentally a constrained scheduling problem. Every mining block has to go through drilling, blasting, and hauling in strict order, while obeying physical slope and cover precedence so you don't mine beneath unexcavated rock, staying within finite equipment fleets, working around scheduled maintenance, and enforcing safety wait times after every blast. Most academic examples either use tiny hardcoded toy tables or jump straight to black-box machine learning, which doesn't respect hard operational constraints. For my Classical AI course project, I wanted to see how far deterministic planning, heuristic scheduling, and bounded search could go when grounded in real public mining data.

## What
So I built **MinePlan AI**, an end-to-end decision-support system and interactive dashboard for open-pit production planning. On the input side, it ingests two real public datasets: 2,000 geological drillhole assay records from Zenodo's GeoMet dataset and the North Pit fleet and site configuration from OpenMines. From those raw sources, it derives a bench-level block model, filters ore blocks, builds a vertical and spatial precedence graph, generates preventive maintenance windows, and compares six scheduling strategies—five greedy dispatch heuristics plus a bounded branch-and-bound optimizer—to maximize discounted Net Present Value. Users can run it via CLI or through a Next.js Command Deck where they tune parameters like bench height, block limits, and spatial precedence radius, inspect every intermediate CSV artifact, view block analytics charts, and open exported SVG Gantt charts and HTML reports.

## How
Architecturally, it's a three-layer local system. The core is a zero-dependency pure-Python package called `mine_scheduler`. Separating the entire domain engine from FastAPI and keeping it on the Python standard library was one of my key engineering decisions: it keeps the scheduling logic portable, deterministic, and transparent without native solver setup friction. A thin FastAPI backend validates parameters with Pydantic, runs the pipeline synchronously, and serves CSV slices and generated reports to a Next.js and TypeScript dashboard using Recharts.

One of the most interesting technical challenges was bounding the combinatorial search. Scheduling even 60 blocks has a factorial search space, so in `optimizer.py` I implemented a branch-and-bound solver over a reduced top-candidate subset with beam pruning (`beam_width=6`) and a 50,000-node budget. The honest trade-off is that this optimizer evaluates a simplified serial surrogate timeline rather than the full parallel multi-unit capacity calendar—and in our current benchmark snapshot, the simple `priority` and `net_value` heuristics actually beat branch-and-bound on discounted NPV because the scheduler executes five drills, two blasts, and 71 haul trucks concurrently.

## What Now
Right now, MinePlan AI is a functional local prototype rather than a production system. Its largest limitations are that `POST /api/pipeline/run` runs synchronously and mutates a shared `data/web_derived/` directory—which isn't concurrency-safe—there's no automated test suite or authentication yet, and there's a unit-scaling bug in `economics.py` where percentage ore grades aren't divided by 100. My highest-priority next steps would be adding a `pytest` suite with a formal schedule constraint verifier, aligning the optimizer with the true parallel calendar or replacing it with CP-SAT, and introducing run-ID isolation with an async job queue. Happy to dive into the scheduling engine, the optimizer discrepancy, or how I'd harden the architecture for production.

---

## Thirty-Second Version
I built **MinePlan AI**, a Classical AI decision-support prototype for open-pit mine production planning. It converts real public drillhole assays and fleet configs into a bench-level block model, spatial precedence graph, and maintenance schedule, then compares five greedy dispatch heuristics against a bounded branch-and-bound optimizer across `drill -> blast -> haul` tasks. The core scheduling engine is pure standard-library Python, wrapped by a FastAPI backend and a Next.js + Recharts dashboard that exports Gantt charts and scenario reports. Currently it's a single-user local prototype—so my next priorities would be adding an automated constraint-verification test suite, fixing the optimizer's serial-surrogate mismatch against parallel fleet capacities, and isolating runs behind an async job queue.

---

## Key Points to Remember
- **Problem:** Schedule `drill -> blast -> haul` under physical cover precedence, finite fleets (5 drills, 2 blasts, 71 trucks), maintenance downtime, and post-blast safety gaps.
- **Real Data + Derived Artifacts:** GeoMet drillholes (2,000 rows) + OpenMines North Pit JSON -> explicit, inspectable CSVs in `data/web_derived/`.
- **Architecture:** Zero-dependency Python stdlib engine (`mine_scheduler/`) -> thin FastAPI layer (`backend/`) -> Next.js + Recharts Command Deck (`frontend/`).
- **Strongest Decision:** Pure-stdlib, CLI-and-web decoupled domain engine + transparent intermediate CSV artifacts (`block_precedence.csv`, `task_precedence.csv`, `scenario_comparison.csv`).
- **Killer Technical Insight:** `optimized_branch_and_bound` loses to `priority_heuristic` (`6.66B` vs `6.68B` NPV in `scenario_comparison.csv`) because `optimizer.py` uses a serial surrogate timeline and intra-subset precedence while `MineScheduler` schedules parallel fleets.
- **Proactive Limitations:** No tests, no auth, shared mutable `data/web_derived/` directory, synchronous blocking `POST`, and the `ore_grade` (%) x `9200` scaling bug in `economics.py`.
- **Next Steps:** Schedule invariant tests -> fix `economics.py` & align optimizer / CP-SAT -> async jobs + run-ID persistence.
