# BAT Edge-AI Interview Project — Docs

Documentation for the ML Manager (Edge AI) interview project.

## Design & architecture
| Doc | What it is |
|---|---|
| [`00_project-plan.md`](00_project-plan.md) | The full plan: strategy, scope, the two use cases, deliverables, 3-day schedule. |
| [`01_modeling-pipeline.md`](01_modeling-pipeline.md) | The shared 5-module pipeline + per-scenario instantiation (the "which model when" thesis). |
| [`design-battery.html`](design-battery.html) | **Battery / puffs-remaining** — architecture-first visual design (swap configurator, module graphs, safety/fallback/drift/outliers/hardware). |
| [`design-drypuff.html`](design-drypuff.html) | **Dry-puff detection** (bar-raiser) — same, with the 4-layer safety envelope front-and-centre. |

## Knowledge gaps (what I don't know & how I'll close it)
| Doc | What it is |
|---|---|
| [`knowledge-gaps/README.md`](knowledge-gaps/README.md) | Master gap register + the 4 closure tracks (Study / Ask BAT / Measure / Design-around). |
| [`knowledge-gaps/01_hardware-sensing-gaps.md`](knowledge-gaps/01_hardware-sensing-gaps.md) | H1–H7: device/sensing unknowns (incl. 200 Hz polling) + design-around fallbacks. |
| [`knowledge-gaps/02_my-tinyml-learning-gaps.md`](knowledge-gaps/02_my-tinyml-learning-gaps.md) | T1–T3: concepts I'm self-studying — Kalman & Recursive Bayesian Estimation explainers + self-quiz. |
| [`knowledge-gaps/03_design-fit-standards-gaps.md`](knowledge-gaps/03_design-fit-standards-gaps.md) | D1–D5: does my design fit BAT's standards? + the edge-vs-cloud dial. |

**Coming next (execution):** `tinyml-algorithms/` knowledge base, `research/` effort docs (incl. `03_open-questions-for-BAT.md`), the architecture docs (`data-strategy`, `eval-and-safety`, `mlops-lifecycle`, `mcu-and-latency`), and the synthetic-data experiments.

**North star:** depth on two use cases + visible enterprise thinking. *Claim with certainty, but with reserve.* Safety is deterministic and always wraps the ML. Name the gaps and how they close.
