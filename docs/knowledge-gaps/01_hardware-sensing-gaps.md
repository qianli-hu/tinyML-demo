# Hardware & Sensing Gaps (H1–H7)

> What I don't yet know about the Vuse hardware — and **how the design survives either answer.** The recurring theme: the swappable architecture means an unknown *selects a recipe*, it doesn't *block the build*.

---

## H2 — Is ~200 Hz intra-puff sampling achievable? (the big one)

**Why it matters.** A dry-puff detector that reads the *shape* of the resistance/temperature curve within a puff needs an intra-puff waveform (≥100–200 Hz). If the device only stores a *per-puff summary* (one row: duration, peak, energy), the in-puff CNN is impossible and we move to summary-feature + across-puff detection.

**How we close it — three tracks:**
1. **MEASURE (do it ourselves).** On a dev board (STM32N6 / NXP MCX N947) we can directly benchmark the achievable ADC + filter + inference loop rate. The per-puff latency budget already says sensing 0.1–0.5 ms + inference 0.1–1.0 ms — at 200 Hz the sample interval is 5 ms, so even a 1 ms inference fits. **We can prove or disprove 200 Hz feasibility on real silicon in an afternoon.**
2. **ASK BAT.** "Does current Vuse firmware expose an intra-puff waveform, or only a per-puff summary? At what rate? Is the EEPROM buffer waveform or summary?"
3. **DESIGN-AROUND.** The fast/main/slow path structure already encodes the fallback:

| If 200 Hz waveform IS available | If only per-puff summary | 
|---|---|
| Represent = 1D-CNN on the window; Decide = conv-AE / CNN classifier; **in-puff taper** | Represent = hand features (dR/dt, peak, energy); Decide = Isolation Forest / logreg; **across-puff taper** |

→ Same architecture, different recipe. **The unknown costs us in-puff latency, not the product.**

---

## H1 — Which raw signals reach firmware/ML?

**Why.** Sets the entire feature set. We're confident about V, I, R (=V/I) and derived energy/timing; temperature is an R-proxy.

**Close it:** ASK ("what does firmware expose to an on-device model?") + DESIGN-AROUND (every module is built on V/I/R, the signals we're most sure of; richer signals are *optional inputs that improve, never prerequisites*).

---

## H3 — EEPROM buffer: fields, depth, retention

**Why.** The on-device history (≈1000-puff rolling buffer) is what powers across-puff accumulation and cold-start personalization. Depth and fields decide how much context the device has between syncs.

**Close it:** ASK (exact fields, depth, retention, sync cadence). DESIGN-AROUND: accumulation needs only the *recent* window, so a smaller buffer just shortens context, not capability.

---

## H4 — Firmware control authority + loop rate (can ML taper mid-puff?)

**Why.** Decides whether L3 can intervene *during* a puff or only *between* puffs.

**Close it:** ASK ("can a model adjust delivered power within a puff, and at what update rate?") + DESIGN-AROUND — this is exactly the **real-time hedge**: flagship ships in-puff taper; cheap/limited firmware ships across-puff baseline taper from accumulated risk. Both are designed; BAT's answer just selects which.

---

## H5 — Ambient temperature sensor?

**Why.** Temperature shifts battery capacity (Use A) and the cooling baseline (Use B).

**Close it:** ASK. DESIGN-AROUND: if absent, treat ambient as a hidden variable → impute / widen prediction intervals / use the battery-safety thermistor as a coarse proxy. The model is built to degrade, not break, without it.

---

## H6 — Coil alloy / TCR α (is resistance a good thermometer?)

**Why.** Dry-puff detection via R leans on the temperature-coefficient of resistance. Kanthal's tiny α makes R a weak thermometer; SS316L/Ni/Ti make it strong. **This can decide dry-puff feasibility.**

**Close it:** ASK (coil material per SKU). DESIGN-AROUND: the Represent module is swappable — low α → lean on *shape and energy* features (dR/dt knee timing, cumulative energy, cooldown deficit) rather than absolute temperature. We never bet the detector on a single signal.

---

## H7 — Cell spec + path to real telemetry

**Why.** The battery model must eventually be recalibrated (OCV curve, R₀, capacity, fade rate) on the *actual* Vuse cell — public 18650/21700 data is analogous, not identical.

**Close it:** ASK (chemistry, capacity, C-rate) + request a path to real discharge traces. Until then we are explicit: public-cell pre-training + a **stated recalibration step** (claim-with-reserve).

---

## Summary — the framing that wins

> *"I designed against the signals I'm confident exist (V, I, R) and made everything else an optional input the architecture degrades around. So I can tell you what I'd ship today, and the handful of hardware answers I'd want from you in week one — and for each, which way the recipe flips."*

The questions for BAT (H1–H7) are collected in `research/03_open-questions-for-BAT.md`.
