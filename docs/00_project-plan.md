# Project Plan — BAT ML Manager (Edge AI) Interview

## Goal

Walk into the BAT ML Manager (Edge AI) interview with a comprehensive, organized project proving: (1) deep BAT research, (2) understanding of BAT's on-device AI direction, (3) **enterprise/industry-level ML system-design thinking — not just a UI**, (4) ability to handle messy/unlabeled data, (5) safety-first judgment, (6) strong math, (7) visible *effort*. The TinyML material doubles as personal study ("will be tested").

## Refocused emphasis

- **Don't chase real-dataset accuracy.** Center on the **"what-ifs"** and build **synthetic data** to explore them: *what if we have no target? noisy features? incomplete data?*
- **Modeling is the star.** Show **tradeoffs between model families and which to apply in which scenario** — explicitly **compute-limited vs less-limited**, and a **cold-start → personalization transition between models**.
- **Protected (must-polish) deliverables:** design docs, architecture/system docs, **TinyML study material**, **PPT**. The interactive Streamlit demo is **stretch**.

Two use cases as *vehicles* for the scenarios:
- **(A) Battery / puffs-remaining / time-remaining** — vehicle for **cold-start → personalization** and "label is (almost) free vs what-if-no-label."
- **(B) Dry-puff detection & prevention** — the *bar-raiser*; vehicle for **no-labels**, **noisy/hidden features**, **compute-tier tradeoffs**; safety-critical.

## The centerpiece: "what-if" scenarios × model-tradeoff study

A synthetic-data engine simulates each scenario; we train a **spectrum of models** to expose tradeoffs.

- **W1 — No target/labels?** unsupervised/anomaly (conv autoencoder, Isolation Forest, one-class SVM), self-supervised, **physics-informed synthetic labels**, **weak/programmatic labels** (Snorkel-style), active learning, LLM-as-labeler. *Vehicle: dry-puff.*
- **W2 — Noisy features?** robust losses, denoising (filter / denoising-AE), imputation, **OOD detection + abstain**, stability feature selection. → robustness curves.
- **W3 — Incomplete/messy data?** missingness, **leave-one-batch / leave-one-pod-design-out** validation, **virtual sensing** of hidden confounders, transfer learning.
- **W4 — Compute limited vs not?** size/latency/accuracy frontier: cheap **TI MSPM0G5187 (M0+, <$1)** → logreg/tree/IsolationForest/tiny-MLP, INT8; flagship **STM32N6 (M55+Neural-ART NPU)** → conv-AE / separable 1D-CNN / distilled teacher. Compression: **PTQ vs QAT, pruning, distillation**. → Pareto frontier.
- **W5 — Cold-start → personalization?** generic prior + **Bayesian/online** updating → blend generic+personal **70/30 → 40/60 → 10/90** → **model handoff** once data/uncertainty threshold crossed; never erodes safety limits. → personalization learning curve.

**Hero artifact:** a **Model Tradeoff Matrix** — rows = label/data regime × cols = compute budget → recommended model + math rationale, backed by synthetic experiments.

## Synthetic data engine (keystone — build first)

- **Battery:** Thevenin/OCV discharge → puff-pulse load; knobs = noise, aging, per-user puff-rate, label masking.
- **Puff/coil (dry-puff):** coil-thermal + wick-saturation ODE — under-saturation → evaporative-cooling collapse → **coil-temp runaway → resistance super-linear rise** (the `ΔR/Δt` knee). Knobs = noise, label availability, **hidden confounders (PG/VG, airflow, liquid level)**, coil age, wattage, per-user behavior.

Powers all experiments + (stretch) demo. A single shared simulator module.

## Use Case A — Battery / puffs-remaining

- **Target:** in a full discharge-to-cutoff trace the label is ~free (`puffs_remaining(t)=count in (t,cutoff]`) — contrast with W1. **W5 focus:** personalize time-remaining to the user's puff-rate.
- **Models:** EKF/coulomb-counting SoC backbone → **quantile regression** (P10/P50/P90 "≥N puffs") → Bayesian online personalization. Show the **Bayesian→learned handoff**.
- **Eval:** quantile coverage/calibration; **cost-asymmetry** (over-prediction ≫ under-prediction); leave-one-cell/temperature-out; OOD → widen interval / fall back to coulomb-counting.
- **Actions:** alert → charge-ahead nudge → eco/intensity downgrade → mild near-empty cap.

## Use Case B — Dry-puff detection & prevention (bar-raiser)

- **Physics:** under-saturation → cooling collapse → R super-linear runaway; `ΔR/Δt` knee = pre-onset tell.
- **Target:** early-warning **dry-risk ∈[0,1]** + offline binary + time-to-onset (survival).
- **Models (layered, inside L1/L2 safety):** fast-path rule → one-class core (conv-AE flagship; IsolationForest/OC-SVM cheap) → supervised separable 1D-CNN as weak labels mature → survival head for across-puff taper. Distill → tiny student; **QAT**.
- **Data:** physics-synthetic + weak/programmatic labels + active learning; W2 noise curves; W3 leave-one-pod-design-out.
- **Eval:** **PR-AUC + MCC**; **miss (carbonyl) ≫ false-alarm (taper)** → high recall under false-taper budget; **lead-time** across 50/100/250/500 ms windows; OOD mandatory.
- **Actions + real-time hedge:** in-puff taper (flagship); on <$1 MCU true in-puff cutoff may be infeasible → **across-puff baseline taper** from accumulated risk (claim-with-reserve). Hard cutoff only when L2 trips.

## Shared architecture

- **4-layer safety stack:** L1 hard electrical → L2 rule thermal → L3 ML risk → L4 OOD/missing fallback. **ML never relaxes L1/L2.**
- **Latency:** per-puff budget, report **P95/P99**; **observation window dominates detection latency**; fast/main/slow paths (50–100 / 200–250 / 500 ms+).
- **Data-strategy / learning-without-labels:** full technique catalog (= W1).
- **MLOps:** train→quantize→validate→**staged OTA (shadow→canary→advisory/taper→full w/ deterministic override→monitor+rollback)**→drift→retrain; governance; privacy (on-device default, no raw upload, aggregate, consent, federated-learning enhancement).
- **MCU & latency:** demo boards vs <$1 production part; flash/RAM/MAC/energy accounting (= W4).

## TinyML algorithms knowledge base (will be tested)

Per-algo template: **math · intuition · when-in-BAT · pros/cons · MCU footprint/latency.** Logistic regression; trees & quantile GBT; MLP; **1D-CNN incl. depthwise-separable** (why it beats LSTM on MCU); TCN; RNN/GRU/LSTM; **autoencoder**; **one-class SVM / Isolation Forest**; k-NN; **Kalman/EKF**, particle, Bayesian-online; **survival/hazard**; compression (**INT8 PTQ vs QAT**, pruning, distillation, fixed-point); uncertainty/calibration. Plus an overview decision guide tying algorithm ↔ scenario.

## Deliverables & tooling

- **HTML:** `build_html.py` (python-markdown) → inline CSS + base64 images = self-contained `.html`; `@media print` → PDF. Graphs = matplotlib PNGs; Mermaid for flow diagrams.
- **PPT (built LAST):** ~15 slides — effort/repo → BAT edge-AI thesis → what-if framing → model-tradeoff matrix → A (cold-start→personalization) → B (no-labels + safety + taper) → compute frontier → system arch → MLOps/rollout → MCU/latency → how I'd run it as a manager → open questions → TinyML appendix.
- **Streamlit "scenario explorer" (stretch):** toggle noise / labels / compute → watch which model wins; cold-start→personalization curve; graceful fallback so it never crashes.
- **Effort docs:** company research, edge-AI thesis, Q&A log, open-questions-for-BAT, theories+confidence, glossary, chronological research log.

## Environment (verified)

Python 3.13.7; pip + internet OK. Have: numpy, pandas, scipy, sklearn, matplotlib, **torch**, **streamlit**, jinja2. `pip install`: **markdown**. Substitutions: sklearn `HistGradientBoostingRegressor(loss="quantile")` for GBT; torch for tiny CNN/AE; `python -m streamlit run`; python-markdown for HTML (pandoc absent). Real datasets reachable but optional (a "where we'd validate" footnote).

## Decisions / verify / hedge

- **Certainty:** 4-layer safety stack (ML inside L1/L2); dry-out R-runaway physics; 1D-CNN > LSTM on MCU; leave-one-batch/pod-design-out + OOD (never random split); cost-asymmetric eval; quantile-calibrated battery output.
- **Reserve:** in-puff cutoff on <$1 MCU → across-puff taper; synthetic realism gated by bench validation; public-cell→vape-cell transfer → recalibrate; coil-T-from-R is a TCR-gated proxy; latent confounders → widen intervals/fallback; personalization never erodes safety limits.
- **Open questions for BAT:** ambient-temp sensing? coil alloy/TCR? airflow granularity? EEPROM fields + intra-puff waveform vs per-puff summary + retention? firmware authority + loop rate to taper mid-puff? path to real Vuse telemetry? ML-on-firing-power certification gate?

## 3-day schedule (P0 must / P1 should / P2 stretch)

**Critical path:** synthetic engine → what-if experiments → modeling/design docs + TinyML study material → HTML → PPT.

- **Fri — engine + framing:** repo skeleton + INDEX + migrate notes (P0); synthetic engine keystone (P0); what-if + model-tradeoff scaffolds (P0); start TinyML core (1D-CNN, separable, quantization) (P0); data-strategy + eval-and-safety (P0); company-research/edge-AI-thesis/open-questions (P1).
- **Sat — experiments + docs:** run W1 label-efficiency, W2 noise, W4 compute-Pareto, W5 personalization → figures (P0); finish tradeoff matrix + compute + cold-start docs (P0); both use-case design docs (P0); finish TinyML base (P0); architecture/mlops/mcu/system-arch (P1).
- **Sun AM — package:** build HTML for all docs (P0); **PPT last** (P0); INDEX/README + effort-doc polish (P0/P1); Streamlit explorer (P2).
- **Fallback:** if experiments lag, ship the tradeoff matrix + completed curves and mark the rest "method shown, numbers pending real telemetry."
