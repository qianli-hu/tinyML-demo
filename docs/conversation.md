# Conversation Log (by rounds)

> Per request: each round = **my question/direction** + **the key ideas of the response**. A running record of how the design evolved — evidence of the thinking, not just the output.

---

## R1 — What edge-AI opportunities does BAT have, and what data exists?
**Q:** Research BAT; what on-device data is available; which use cases fit minimal-compute edge AI.
**Key ideas:**
- BAT's "A Better Tomorrow" pivot → connected devices (Vuse Ultra, glo Hilo) = the edge-AI surface.
- Confirmed data is mostly *app/product-level* (battery level, puff count, usage, intensity, liquid-level estimate, pod metadata) — not raw electrical telemetry.
- Two anchor use cases chosen: **(A) battery / remaining-puffs** (credibility-builder) and **(B) dry-puff prevention** (bar-raiser).

## R2 — How dominant is BAT? Is this role a stable bet?
**Key ideas:** strong in core nicotine (Vuse #1 vapour) but edge-AI maturity is low (~3/10) industry-wide → the role is "build the capability," which is opportunity *if* there's real commitment. Diligence via "show me an artifact, not a vision."

## R3 — Pick the demo scope.
**Key ideas:** depth over breadth; lead with the use case whose "why-edge" is unattackable; keep the rest as roadmap.

## R4 — Battery vs dry-puff; pod-capacity; the liquid eye-test.
**Key ideas:** ML only where the cheap baseline fails. Pod-capacity = killed (eyeball/coulomb-count wins). Battery "stranding forecast" earns ML because per-puff drain varies; the value is *forecast under behaviour*, not state-reading.

## R5 — Which features actually exist on-device?
**Key ideas:** separate **confirmed** (battery %, puff count, intensity, liquid estimate, pod metadata, status) from **hidden/speculative** (raw V/I, coil R, airflow, exact durations). Design on confirmed; treat the rest as v2 upgrades.

## R6 — Full project plan & repo structure.
**Key ideas:** synthetic-data "what-ifs" + model-tradeoff study as the centrepiece; protected deliverables = design docs + TinyML study material + PPT; 3-day schedule.

## R7 — The modeling pipeline design.
**Key ideas:** one shared backbone, **two instantiations** — battery = forecasting, dry-puff = anomaly. Corrections: represent/decide is a *compute-budget choice* (not CNN-then-NaiveBayes in series); safety is an *enclosing envelope*.

## R8 — Two HTML design docs.
**Key ideas:** first cut was too math-heavy.

## R9 — Redesign: architecture-first, visual, swappable.
**Key ideas:** modular pipeline with a swap configurator; module graphs; demoted math into toggles; added safety/fallback/drift/outliers/hardware sections.

## R10 — Knowledge-gaps folder.
**Key ideas:** name every gap + how it closes (Study / Ask BAT / Measure / Design-around). Taught Kalman & Recursive Bayesian Estimation; edge-vs-cloud as a dial.

## R11 — Pipeline reframe + feature realism + flowcharts (current)
**Q:** Match my mental model of the pipeline; stop overclaiming features; replace the abstract diagram with detailed flowcharts; map to the job's real accountabilities; less jargon.
**Key ideas:**
- **Feature realism:** split **v1 (confirmed product signals → behavioural model)** from **v2 (internal telemetry → physics model)**; never claim v2 signals as given.
- **Pipeline order:** sensor → **out-of-bounds safety gate (can bypass)** → filter/smooth → optional rule check → model → output.
- **Map to `requirement.md` accountabilities:** algorithmic risk (failures / edge cases / drift / hardware variability / unseen conditions) + safety margins / operating envelopes / fallback / safe-state, *in collaboration with firmware, hardware, quality, regulatory*.
- **Plain language + multiple detailed flowcharts.** This is about **systematic pipeline/risk/eval/drift management**, not domain knowledge.
