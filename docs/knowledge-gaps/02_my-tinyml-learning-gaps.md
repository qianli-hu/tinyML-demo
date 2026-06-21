# My TinyML Learning Gaps (T1–T3)

> Concepts I'm closing **myself** before the interview. This doubles as study material ("will be tested"). I lead with intuition — the goal is to *explain it on a whiteboard*, not recite equations.

---

## T1 + T2 — Recursive Bayesian Estimation & the Kalman filter (start here — they're the same idea)

These two are **the same concept at different zoom levels**, and they are **Module 1 (Condition)** and **Module 4 (Accumulate)** of both pipelines. Master this and a third of the design explains itself.

### Recursive Bayesian Estimation (RBE) — the big idea
You want to know a **hidden state** you can't see directly (true State-of-Charge; true coil temperature; "is this pod drying out?"). You only get **noisy measurements over time.** Instead of a single guess, you keep a **belief** — a probability distribution over the hidden state — and update it as evidence arrives, in two repeating steps:

1. **PREDICT** — use a model of how the state changes to roll the belief forward in time. *(Belief gets more spread out / uncertain.)*
2. **UPDATE (correct)** — when a measurement arrives, reweight the belief by how well each possible state explains that measurement (the *likelihood*), then renormalize. *(Belief sharpens.)*

Under the hood it's just **Bayes' rule**: `posterior ∝ prior × likelihood`. "**Recursive**" = you keep only the *current* belief and fold in one new measurement at a time — no storing history. **That's why it's perfect for an MCU:** constant memory, constant cost per step.

> One-liner: *RBE = "predict, then correct," repeated forever, on a belief instead of a point.*

### Kalman filter — RBE's tidy special case
The Kalman filter is **what RBE becomes when two assumptions hold**: (a) the system is **linear**, and (b) all uncertainty is **Gaussian** (bell curves). Then the belief is fully captured by just a **mean + variance**, and predict/update have a **closed form** — a handful of arithmetic ops, microseconds on an MCU.

The clever part is the **Kalman gain** — it automatically decides *how much to trust the new measurement vs. your prediction*:
- noisy sensor → trust the prediction more;
- uncertain model → trust the measurement more.

It's an **optimal automatic blend** of "what I expected" and "what I just measured."

### Extended Kalman Filter (EKF) — what we actually use for battery
Our voltage↔SoC relationship `OCV(SoC)` is a **curve**, not a straight line, so the plain (linear) Kalman filter doesn't directly apply. The **EKF** handles this by **linearizing locally** — taking the slope (Jacobian) of the curve at the current estimate each step — then running the normal Kalman machinery. That's exactly Module 1 of the battery pipeline: fuse the drift-prone current-integral with the voltage anchor → a clean SoC track with uncertainty.

### The connection that impresses
Our dry-puff **"Bayesian log-odds accumulation"** (Module 4) is *also* RBE — just on a discrete risk state instead of a continuous one. **So Module 1 and Module 4, in both pipelines, are the same recursive-Bayes idea in different clothes.** Saying that out loud shows I understand the *unifying principle*, not five disconnected tricks.

### When it fails (know the limits)
- Strong nonlinearity → EKF's linearization errs → use **Unscented Kalman Filter** (sample points) or a **particle filter** (general, but heavier — usually too costly for the cheapest MCU).
- Wrong noise models / non-Gaussian, multi-modal belief → particle filter or a discrete Bayes filter.

### Self-quiz (must be able to answer)
1. What are the two repeating steps of any recursive Bayesian estimator? *(predict, update)*
2. What does the Kalman gain trade off? *(measurement trust vs. model/prediction trust)*
3. Why do we need the **E**KF for SoC, not the plain Kalman? *(OCV(SoC) is nonlinear → linearize)*
4. How is the dry-puff risk accumulation related to a Kalman filter? *(both are recursive Bayesian estimation; Kalman = the Gaussian/linear case)*
5. When would a Kalman filter break, and what replaces it? *(nonlinear/non-Gaussian → UKF / particle filter)*

---

## T3 — The rest of the TinyML test surface

Closing these via the `tinyml-algorithms/` knowledge base (one card each: math · intuition · when-in-BAT · pros/cons · MCU footprint). Priority = likelihood of being asked.

| Concept | Why it's on the list | Priority |
|---|---|---|
| **INT8 quantization: PTQ vs QAT** | core TinyML; I claim "QAT for the safety-critical threshold" — must defend it | **High** |
| **Depthwise-separable 1D-CNN** | my dry-puff Represent module; must explain the MAC saving | **High** |
| **One-class / anomaly (Isolation Forest, autoencoder)** | my "no-label" Decide module | **High** |
| **Calibration (temperature scaling / Platt)** | I claim accumulation needs calibrated probabilities — must justify | Med |
| **Knowledge distillation** | "train big → ship tiny"; my teacher→student step | Med |
| **Survival / hazard models** | my time-to-onset / time-to-empty heads | Med |
| **Weak / programmatic labeling (Snorkel)** | my "learning-without-labels" data strategy | Med |
| **Pruning, fixed-point, MAC/RAM/flash accounting** | hardware-credibility questions | Med |

---

## Closure schedule (mine, before Sunday)
- **Priority 1 (today):** T1/T2 — drill the predict/update loop, the gain intuition, EKF-for-SoC, and the "Module 1 = Module 4 = RBE" connection until I can whiteboard it cold.
- **Priority 2:** T3 High items (PTQ vs QAT, separable conv, one-class) via the knowledge-base cards.
- **Priority 3:** T3 Med items skimmed for definition + one-line "when I'd use it."
- **Dry run:** answer every self-quiz question aloud without notes.
