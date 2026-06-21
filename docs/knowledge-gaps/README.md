# Knowledge Gaps & Closure Plan

> **Why this folder exists.** A senior ML manager is judged less on *having every answer* than on *knowing what they don't know and how they'll find out*. This folder is deliberate: it lists every open assumption in the design, and — most importantly — **exactly how each gap gets closed.** It turns uncertainty into a discovery plan and a set of sharp questions for BAT.

## How we close a gap — four tracks

| Track | Meaning | When |
|---|---|---|
| **STUDY** | I close it myself before the interview (learn the concept). | personal knowledge gaps |
| **ASK BAT** | Only BAT can answer; becomes an interview / first-week question. | their hardware, standards, strategy |
| **MEASURE** | We can get the answer ourselves with a quick bench test / prototype. | feasibility (e.g., polling rate) |
| **DESIGN-AROUND** | The architecture is already robust to either answer — the unknown just selects a recipe. | most hardware unknowns |

The headline message: **most hardware unknowns are already DESIGN-AROUND'd by the swappable modules** — so the gap doesn't block the design, it just picks which module variant ships. That is the point of the modular architecture.

## Master gap register

| ID | Gap | Why it matters | Working assumption | Closure track |
|---|---|---|---|---|
| **H1** | Which raw signals reach firmware/ML (V, I, R, temp)? | sets the entire feature set | V, I, R confirmed; temp = R-proxy | ASK · DESIGN-AROUND |
| **H2** | Is ~200 Hz intra-puff sampling achievable? Waveform vs per-puff summary? | decides in-puff CNN vs summary features | assume per-puff summary guaranteed, waveform uncertain | ASK · **MEASURE** · DESIGN-AROUND |
| **H3** | EEPROM buffer: fields, depth (~1000 puffs?), retention | sets on-device history for accumulation/personalization | ~1000-puff rolling buffer | ASK |
| **H4** | Firmware control authority + loop rate — can ML taper power mid-puff? | decides in-puff vs across-puff intervention | assume across-puff guaranteed, in-puff uncertain | ASK · DESIGN-AROUND |
| **H5** | Ambient-temperature sensor present? | improves battery + dry-puff accuracy | assume only a battery-safety thermistor | ASK · DESIGN-AROUND |
| **H6** | Coil alloy / TCR α (is R a good thermometer?) | decides dry-puff feasibility via R | assume modest α → lean on shape/energy too | ASK · DESIGN-AROUND |
| **H7** | Cell spec (chemistry, capacity, C-rate) + path to real telemetry | recalibration target for battery model | unknown; public-cell proxy for now | ASK |
| **T1** | Kalman filtering | Module 1 of both pipelines | — | **STUDY** (see `02_`) |
| **T2** | Recursive Bayesian Estimation | Module 4 (accumulation) + Module 1 | — | **STUDY** (see `02_`) |
| **T3** | Quantization (PTQ/QAT), separable conv, survival, calibration, one-class | the TinyML test surface | — | **STUDY** (tinyml-algorithms base) |
| **D1** | BAT's latency standards / real-time requirements | is my latency budget in range? | my budget is a *proposal* | ASK |
| **D2** | Safety-certification gate for ML-on-firing-power | what sign-off does L3 need? | assume heavy regulatory gate | ASK |
| **D3** | Edge vs cloud emphasis (they have apps → maybe cloud-heavy) | shifts where models live | designed edge-first, cloud-ready | ASK · DESIGN-AROUND |
| **D4** | Model governance / deployment / OTA norms | how I'd run it as a manager | assume staged OTA + rollback | ASK |
| **D5** | Data & privacy constraints (what telemetry may leave device) | shapes cloud/federated strategy | on-device default, minimal upload | ASK |

## Folder contents
- [`01_hardware-sensing-gaps.md`](01_hardware-sensing-gaps.md) — H1–H7: what we don't know about the device, and how each is closed (incl. design-around fallbacks).
- [`02_my-tinyml-learning-gaps.md`](02_my-tinyml-learning-gaps.md) — T1–T3: concepts I'm closing myself, with intuitive explainers (Kalman, Recursive Bayesian Estimation) + a self-quiz.
- [`03_design-fit-standards-gaps.md`](03_design-fit-standards-gaps.md) — D1–D5: whether the design fits BAT's standards + the edge-vs-cloud dial.

**Interview framing line:** *"Here's what I'd build, here's exactly what I assumed, and here's the shortlist of things I'd confirm with you in week one — most of which my architecture already degrades gracefully around."*
