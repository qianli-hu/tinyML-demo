# Modeling Pipeline Design — Assessment & Recommendation

## The proposed pipeline (under review)

```
raw sensor signal
   ↓  Kalman filter / smoothing
   ↓  feature extraction or 1D CNN
   ↓  Naive Bayes / logistic regression / tiny dense classifier
   ↓  Bayesian risk update over multiple puffs
   ↓  rule-based safety override
```

## Verdict (one line)

**Adopt it as the shared *meta-architecture* for BOTH use cases — but instantiate the middle stages differently per scenario, and upgrade "safety override" from a final box to an enclosing envelope.** It is almost the default; it needs two tweaks and a per-scenario swap. It is currently tuned for *dry-puff*; battery reuses the skeleton but changes the organs.

## Why it's good

- **Clean separation of concerns:** condition → represent → decide → accumulate → bound.
- **Right tool per job:** Kalman = noise/hidden-state; CNN = signal shape; NB/logreg = cheap interpretable fusion; Bayesian = temporal belief; rules = safety.
- **Decides over time, not on one sample** — matches your `recent_mcu.md` ("we do NOT make the call on one example"). The across-puff Bayesian accumulation is the sophisticated part.
- **Safety is deterministic** — correct instinct.

## The abstraction to sell: a shared 5-stage meta-architecture

This is the framing that turns the pipeline into your "which model in which scenario" thesis:

| Stage | Job | Maps to what-if |
|---|---|---|
| **1. CONDITION** | Kalman / smoothing → denoise + estimate hidden state | **W2 noise** |
| **2. REPRESENT** | hand-crafted features *(cheap MCU)* vs 1D CNN *(flagship)* | **W4 compute** |
| **3. DECIDE** (per-instant) | scenario-specific head (classifier *or* regressor) | problem-type |
| **4. ACCUMULATE** (over time) | recursive Bayesian / online update = temporal belief + personalization | **W5 cold-start→personal** |
| **5. BOUND** | deterministic safety envelope (not just a final node) | safety |

**"Same backbone, different organs."** One slide, both use cases. That *is* the tradeoff story.

## Two tweaks (apply to both)

### Tweak 1 — "features OR 1D CNN → then NB/logreg" is muddled. Make REPRESENT+DECIDE a tiered *choice*, not a serial chain.

A 1D CNN already **ends in a classifier** — so running CNN *and then* a separate Naive Bayes in series is redundant. Present it as a compute-budget choice (this is literally W4):

- **Cheap path:** hand-crafted features → NB / logreg / tiny-dense head (interpretable, <$1 MCU).
- **Rich path:** 1D CNN end-to-end (when the *signal shape* carries information hand-features miss; flagship NPU).
- **Hybrid (legit):** CNN as a feature extractor → small probabilistic head (logreg) for a *calibrated* probability — but that's "CNN features → logreg," not "CNN *or* features, then NB."

> **Note on Naive Bayes specifically:** NB assumes conditional independence of features. Puff duration, temperature, and airflow are **correlated**, so that assumption is violated → logistic regression or a tiny gradient-boosted tree is usually better-calibrated. Keep NB as the *absolute-cheapest* option, not the default.

### Tweak 2 — Safety is an ENVELOPE, not the last stage. (This matches your own 4-layer stack in `recent_mcu.md`.)

```
┌──────────────── L1 hard electrical limits (always-on, silicon: max I/V/P, short-circuit) ───────────────┐
│ ┌────────────── L2 rule thermal limits (max coil-T, max puff duration, max energy/puff, cooldown) ────┐ │
│ │   [ Stage 1 CONDITION → 2 REPRESENT → 3 DECIDE → 4 ACCUMULATE ]   ← the ML lives INSIDE the box      │ │
│ │                              ↓ soft taper before L2 trips (L3)                                       │ │
│ └─────────────────────────────────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────── L4 fallback: sensors missing / noisy / OOD → reduce power or stop firing ───────┘
```

Hard limits gate the **input** and form the **final boundary** — the override isn't only downstream. Draw it as a box *around* stages 1–4.

> **Calibration caveat:** for the Stage-4 Bayesian accumulation to be meaningful, the Stage-3 head must output **calibrated probabilities** (temperature scaling / Platt). An uncalibrated classifier makes the belief update garbage-in-garbage-out.

## Per-scenario instantiation

### Dry-puff (B) — the pipeline fits almost as-is ✓ (this is its native home)

| Stage | Instantiation |
|---|---|
| CONDITION | Kalman estimates true coil temp from noisy resistance ✓ |
| REPRESENT | features (`ΔR/Δt`, peak-T, energy, duration) on cheap MCU **OR** 1D CNN on flagship |
| DECIDE | per-puff dry-risk classifier (logreg/tiny-dense); **or one-class AE / Isolation Forest when there are no labels (W1)** |
| ACCUMULATE | Bayesian risk update over recent puffs (hazard accumulation) ✓ |
| BOUND | 4-layer envelope; soft taper → hard cutoff |

It's a classification / anomaly problem → the proposed pipeline is native here. Adopt with the two tweaks.

### Battery (A) — same skeleton, but DECIDE & ACCUMULATE change. It's regression/forecasting, not classification.

| Stage | Instantiation (note the swaps) |
|---|---|
| CONDITION | **EKF on a Thevenin/SoC model** — here it's the *core*, not just smoothing ✓✓ |
| REPRESENT | mostly state + simple usage features; a CNN is rarely needed (shape-anomaly isn't the signal) |
| DECIDE | **quantile regression / survival head** for "≥N puffs / time-to-empty" — **NOT** a NB/logreg classifier (there's no class label) |
| ACCUMULATE | Bayesian **online personalization** of consumption rate / capacity (cold-start→personal, W5) — belief about *run-out time*, not *risk* |
| BOUND | battery has hard protection (UVLO/over-discharge), but the predictor is **advisory** (alert/nudge), not safety-firing — so the "override" is a *separate* battery-protection rule, and the ML output drives UX actions, not a heating cutoff |

## Direct answer to your question

- **Default for BOTH?** Yes — the **5-stage meta-architecture** is the shared default.
- **As literally drawn?** It's tuned for **dry-puff**; adopt it ~as-is there (with the two tweaks).
- **Battery needs the swap:** classifier → **quantile/survival regressor**; "risk update" → "**personalization update**"; "safety override" → "**advisory + independent battery-protection rule**."
- **Net:** **one backbone, two instantiations** — which is exactly the "which model in which scenario" thesis you want to showcase. The fact that the *same* pipeline adapts (anomaly-classification for B, forecasting-regression for A) is itself the strongest demonstration of judgment.

## How this feeds the rest of the project

- It's the spine of the **Model Tradeoff Matrix** (Stage 2/3 swap by compute budget = W4; Stage 4 = W5).
- The dry-puff "no-label" branch (one-class AE / Isolation Forest at Stage 3) is the concrete **W1** demo.
- The Stage-1 Kalman + Stage-3 calibration directly answer **W2** (noisy features).
- The safety envelope is the `eval-and-safety` doc made visual.
