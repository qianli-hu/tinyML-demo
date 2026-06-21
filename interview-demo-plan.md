# Interview Demo Plan — TinyML for Vuse / Vapour

> Goal for round 1: a **complete, honest, end-to-end toy** showing TinyML on a Vuse-class device.
> Builds on `bat-ml-manager-notes.md` + `human-input/initial_conv.md` + the two saved papers.
> Last updated: 2026-06-16.

---

## 0. TL;DR (the decision)

- **Build ONE hero demo end-to-end:** **"Dry-Hit Guard"** — a tiny separable 1D-CNN that predicts wick under-saturation / an imminent dry (burnt) hit from the recent **electrical + thermal + timing** trace, sitting as an *early-warning layer in front of* the deterministic safety cutoffs, so the device can pre-emptively trim power.
- **Everything else becomes a one-slide "platform roadmap"** (§4) — breadth as vision, not as the centerpiece.
- **The spine of the whole pitch is your own best insight:** *AI is not the safety boundary; it is the early-warning + calibration layer in front of it.* The demo is literally a picture of that idea.

---

## 1. What I think of the scope so far

### Keep (these are senior-level and will land well)
- **Framing as a "reliability / safety / personalization layer" → "fewer bad moments," not "AI as a selling point."** Exactly the right altitude for a manager interview.
- **Deterministic safety boundary vs. ML early-warning layer.** This is the single best idea in your notes. Make it the spine.
- **Tiering** (Tier 0 rules/lookup/logreg/Bayes → Tier 1 tiny model → Tier 2 cloud). Signals pragmatism.
- **Cold-start generic→personal blend** (70/30 → 40/60 → 10/90). Great on-device personalization story.
- **Risk-awareness**: alert fatigue, creepiness, *cannot market increasing nicotine*. Keep — it shows maturity Big-Tobacco interviewers care about.
- **1D-CNN > LSTM evidence** + the modeling taxonomy. Solid and now backed by your two papers.

### Tighten (where I'd push back — in priority order)

1. **⚠️ Sensor-signal realism — the most important fix.** Your scenario table assumes a dedicated **liquid sensor**, **airflow/pressure sensor**. The *documented* Vuse/BAT connected stack measures **electrical (voltage, current → coil resistance), derived temperature, and timing (puff duration, inter-puff interval, count)** — and the BAT connected logger **explicitly does NOT measure puff volume/airflow** (see `bat-ml-manager-notes.md` §4). So:
   - **Design the hero demo to need NO new sensors** — run it on the voltage/current trace they *already* capture. Treat liquid level / saturation as an **inferred virtual sensor**, not a hardware input.
   - This is a *credibility + cost* superpower in the room: *"this adds zero BOM — it runs on the electrical signal you already log."* Inferring liquid state from the thermal signature is also a *more* impressive ML story than reading a sensor.
   - Robust manager stance: *"design for the signals you can guarantee across the fleet; treat a thermistor/pressure sensor as an optional input that improves the model where present."*

2. **Too many heroes → collapse to one.** 5–6 scenarios is a great *portfolio slide*, but a first-interview "complete toy" needs **one** buildable artifact + a roadmap. Breadth is the appendix, not the centerpiece.

3. **Pin down "buildable toy."** Concretely: a physics-grounded **synthetic data generator** + the full **train → INT8 quantize → profile-on-MCU** pipeline using the exact tools from your papers (TFLite Micro, ST Edge AI Developer Cloud / X-CUBE-AI). Be transparent it's synthetic; include a one-paragraph "how I'd validate on real telemetry."

4. **Make "why edge, not cloud/app" airtight per use case.** Your battery-charge example is elegant but its why-edge is weak (an app could do it). **Dry-hit has the strongest why-edge: the corrective action must happen *within the same puff* (sub-second) → cloud/app round-trip is impossible.** Lead with that; keep charge-prediction as the *personalization* companion story, not the hero.

5. **Metrics framing for a rare event.** Dry hits are rare → imbalanced. Mirror the TinyCNN paper: **PR-AUC + MCC**, class-balanced loss, threshold chosen by max-F1, and an explicit **cost-asymmetry** (a missed dry hit = harsh/harmful aerosol + flavour damage; a false alarm = an unnecessary power trim / a nag). Tune the threshold to that asymmetry.

### Scope risks to avoid
- **Overscoping** — don't build 3 models. One model, one crisp story, runnable in a notebook.
- **Synthetic-data dishonesty** — never imply toy data is real telemetry; "synthetic but physically grounded + a validation plan" earns respect, faking it is a credibility landmine.
- **Claiming hardware they don't have** (see fix #1).
- **Drifting into creepy / nicotine-promoting territory** — keep the value strictly safety/quality/reliability.

---

## 2. The ONE use case — "Dry-Hit Guard" (and why this one)

**What it is:** a tiny separable 1D-CNN that watches the last ~2 s (or last N puffs) of the **voltage/current → resistance/temperature** trace and outputs a *dry-hit risk score*. Above a tuned threshold, the firmware **pre-emptively trims heater power** (and optionally surfaces a gentle "pod low" nudge). It sits **in front of** the deterministic Tier-0 cutoffs — it acts *earlier and more selectively* than a hard threshold.

**Why this beats the alternatives (ranked reasoning):**

| Criterion | Why Dry-Hit Guard wins |
|---|---|
| **Why-edge is airtight** | Action must land *mid-puff* (sub-second) → on-device is the *only* option. Cleanest justification for the entire role. |
| **Uses the real signal palette** | Electrical + thermal + timing only → **no new sensors**, zero BOM, instant credibility. |
| **Hits all 3 strategic pillars at once** | Harm reduction (dry hits → elevated carbonyls/aldehydes → "A Better Tomorrow"); flavour consistency / UX → retention; coil/device protection → warranty + waste. |
| **Embodies your best insight** | It *is* the "deterministic boundary + ML early-warning" architecture, made visible. |
| **Maps exactly to your papers** | Separable 1D-CNN, ~300–500 params, <25 KB flash, <5 KB RAM, **sub-10 ms** on STM32; and the paper *proves* it beats naive thresholding on precision/generalization. |
| **Buildable & honest as a toy** | Physics-grounded synthetic generator (Ohm's law + lumped coil thermal model + wick depletion). |
| **Safe** | Not creepy, not identity/age inference, doesn't market more nicotine. |

**Runners-up (and why they're not the hero):**
- **Battery "run-out before your next session"** (your Bayesian/survival idea) — lovely *personalization* showcase, but weaker why-edge (app-viable). → Keep as the **companion personalization story**, not the hero.
- **Anti-counterfeit pod detection** — real business value, but you and I agree the *primary* tool is **cryptographic pod auth + firmware locks**, not ML. → Use as a *"where AI is deliberately NOT the answer"* talking point (shows judgment). 
- **Coil end-of-life / flavour drift** — good, but slower-horizon signal, harder to toy-ify convincingly. → Roadmap.

---

## 3. End-to-end build spec (so the toy is actually complete)

**Architecture story (one diagram):**
```
        ┌─ Tier 2 (cloud): fleet learning, federated model updates, drift monitoring
raw V,I ─┤
trace    ├─ Tier 1 (edge ML): Dry-Hit Guard  ← THE DEMO  →  risk score → pre-emptive power trim
        └─ Tier 0 (deterministic): hard cutoffs (temp, resistance, puff-duration, current limits) ← SAFETY BOUNDARY
```

**Pipeline:**
1. **Synthetic data generator** (the honest toy). Physics: Ohm's law (R from V/I), a lumped-parameter coil thermal model (power in vs. heat removed by aerosolizing liquid), and a wick-saturation state that depletes with puffs and re-wicks between them. Channels per timestep: `V, I, R(derived), T(derived), puff_duration, inter-puff_interval`. Classes: `{normal, under-saturated→dry-hit, weak-draw/pocket-fire (optional)}`. Add realistic sensor noise + **per-device / per-"user" variation** so you can do a subject-independent split.
2. **Windowing:** last ~2 s @ ~50 Hz (mirror CNNvsLSTM) *or* a last-N-puffs sequence. Standardize per window.
3. **Model:** depthwise-**separable 1D-CNN**, 2–3 sep-conv blocks → GlobalAvgPool → small dense → sigmoid/softmax. Target **~300–1,000 params** (Model-1/Model-2 scale from the TinyCNN paper).
4. **Training:** class-balanced loss (effective-number-of-samples), AdamW, early stop on **PR-AUC**, pick decision threshold by **max-F1 on validation**. Validate **device/subject-independent (LOSO-style)** to prove it generalizes, not memorizes.
5. **Quantize:** INT8 post-training (TF Model Optimization Toolkit). Show the accuracy drop is **negligible for the CNN** (CNNvsLSTM result) — a nice "this is why CNN over LSTM for INT8" aside.
6. **Profile on MCU:** TFLite Micro + **ST Edge AI Developer Cloud / X-CUBE-AI** → report a footprint table on an STM32 (F4/L4-class — the realistic premium-vape MCU):

   | Metric | Target (from your papers) |
   |---|---|
   | Flash | **< 25 KB** |
   | RAM | **< 5–12 KB** |
   | MACs | **~10k–18k** |
   | Latency | **< 10 ms** (sub-ms on H7) |

7. **The punchline — baseline comparison.** Pit the CNN against the **Tier-0 deterministic threshold** detector. Reproduce the paper's finding: the **threshold is cheap but imprecise & unstable (F1≈81%, precision≈76%, poor generalization); the tiny CNN lifts precision/F1 to ~91% at trivial cost.** Message: *"the rule keeps you safe; the model keeps you from nagging the user — and catches it a puff or two earlier."*
8. **Closed loop + eval artifacts:** plot **risk-score-vs-time firing *before* the hard cutoff** ("earliness" metric), confusion matrix, PR curve, footprint/latency table, and a **false-alarm-per-day** number (respect the alert-fatigue constraint).
9. **Manager-altitude wrapper (say it even if you don't build it):** OTA model lifecycle, on-device **drift monitoring**, **federated learning** so raw puff data never leaves the device (privacy/GDPR — ties to the regulatory story), A/B via the app, **model cards** + governance for FDA/TPD.

**What to actually show live:** a single notebook — synthetic generator → trained tiny CNN → INT8 → footprint table → the "fires N puffs before the cutoff" plot → the CNN-vs-threshold precision win. That's a *complete* end-to-end story in <10 minutes.

---

## 4. Where else TinyML is useful (the roadmap / breadth slide)

Ranked clusters. Each tagged by **why-edge strength** and **signal realism** (does it use signals we're confident exist?).

**A. On-device quality & harm-reduction (real-time — strongest cluster)**
- **Dry-Hit Guard** *(the hero)* — under-saturation / burnt-hit early warning. *Why-edge: high. Realism: high.*
- **Draw-type classification** (mouth-to-lung vs direct, intentional vs accidental). *High / high.*
- **Pocket-fire / accidental-activation suppression** — no valid draw signature → don't fire. *High / high.*
- **Thermal-runaway / overheat early warning** (before the Tier-0 cutoff). *High / high.*

**B. Virtual sensing (clever, no new hardware — feeds cluster A)**
- **E-liquid level / wick-saturation estimation** from the thermal/resistance response. *Med / high — the "no new sensor" showpiece.*

**C. Device & consumables health**
- **Coil end-of-life / flavour-drift prediction** from resistance drift. *Med / high.*
- **Battery state-of-health + "run-out before next session"** (your Bayesian/survival idea — precision-optimized to avoid nag). *Low–med / high.* ← the **personalization companion**.

**D. Personalization & UX**
- **Adaptive power/temp to the user's draw profile** — *with manual override, never auto-increasing nicotine.* *Med / high.*
- **Cold-start → on-device personalization** (your 70/30→10/90 blend). *Cross-cutting.*
- **Smart, precision-tuned nudges** (charge/pod reminders that don't cry wolf). *Low / high.*

**E. Integrity & compliance (AI is the *supporting* layer, not primary)**
- **Pod authenticity** — crypto/firmware first; ML anomaly detection as backup only. *Med / med.*
- **Tamper / jailbreak / abnormal-current safety detection.** *Med / high.*

**F. Cross-cutting platform enablers (the real "ML manager" thesis)**
- Tiered **rules → ML** architecture · INT8 **separable-CNN** TinyML stack · **federated learning + on-device feature extraction** for privacy · **OTA model lifecycle + drift monitoring** · the **"no new sensor"** design principle.

**Where AI is deliberately NOT the answer (say this — it shows judgment):**
- Age/identity inference (ethically fraught, scientifically weak) · counterfeit as the *primary* control (use crypto) · anything that markets more consumption · creepy usage surveillance.

---

## 5. Killer lines to have ready
- *"AI is not the safety boundary — the deterministic cutoffs are. AI is the early-warning and calibration layer in front of them."*
- *"I designed this to need zero new sensors — it runs on the voltage/current trace you already log, so it's a firmware update, not a BOM change."*
- *"It has to be on-device because the action lands mid-puff — a cloud round-trip is physically too slow."*
- *"The rule keeps you safe; the model keeps you from nagging the user — and catches it a puff earlier."*
- *"Raw puff data never has to leave the device — we learn with federated updates. That's a regulatory feature, not just an ML one."*

---

### Source notes
- `papers/CNNvsLSTM.pdf` — Saha & Samanta, *Rethinking Temporal Models for TinyML: LSTM vs 1D-CNN* (2026). 1D-CNN INT8 on ESP32@240MHz: ~95% acc, 19.85 KB RAM, 94.66 KB flash, **27.6 ms** vs LSTM 2038 ms; INT8 hurts LSTM, not CNN. Depthwise-separable, 2 s windows ≤50 Hz, TFLite Micro.
- `papers/TineyCNN.pdf` — Procopio et al. (Harvard/UNIVPM), *Time-Series at the Edge: Tiny Separable CNNs* (2025). Separable 1D-CNN, 2 s @30 Hz. Model 1: **305 params, 20.6 KB flash, 4.87 KB RAM, ~0.45 ms (H7)**, F1 91.0%. Model 2 (residual): 533 params, 23.9 KB flash, F1 91.2%. **Threshold baseline: F1 81.5%, precision 76.5%, unstable/poor generalization.** STM32 + ST Edge AI Developer Cloud; class-balanced loss, LOSO, PR-AUC/MCC, threshold by max-F1.
