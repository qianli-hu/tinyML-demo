# Design-Fit & Standards Gaps (D1–D5)

> Whether my proposed design actually fits **BAT's** standards. These are almost all **ASK BAT** — and that's fine: presenting my design as *a reasoned proposal with explicit assumptions* is stronger than pretending I know their internal bar. The one I designed defensively for is the **edge-vs-cloud split (D3)**.

---

## D1 — BAT's latency standards / real-time requirements

**The gap.** My per-puff budget (sensing→inference→power-update in single-digit ms, with a 2–4 ms safety margin; report P95/P99) is a *proposal*. I don't know BAT's actual real-time bar.

**Close it — ASK:** *"What latency / loop-rate envelope does the firmware team hold for power control? Is there a hard real-time deadline I should design L3 inside?"* My budget is structured so the **observation window**, not inference, is the tunable knob — so if their deadline is tighter or looser, I move the window, not the architecture.

---

## D2 — Safety-certification gate for ML-on-firing-power

**The gap.** Any model that influences delivered power is safety- and regulation-adjacent (FDA PMTA / EU TPD context). I don't know BAT's sign-off process.

**Close it — ASK:** *"What's the certification path for software that touches firing power? Does a model need to ship behind a deterministic supervisor that's separately certified?"* My design already assumes the strict answer: **ML lives inside L1/L2 deterministic limits and never relaxes them** — so even under heavy regulation, L3 is a *comfort/flavour optimizer inside a certified safety envelope*, which is the easiest thing to get signed off.

---

## D3 — Edge vs cloud emphasis (designed defensively)

**The gap — and why it's real.** BAT runs the myVuse / myglo **apps**, so they may want a **heavier cloud** posture than my edge-first framing. I shouldn't assume edge-only.

**Close it — ASK + DESIGN-AROUND.** Ask: *"How do you weight on-device vs app/cloud intelligence today? Is the app a first-class compute surface or just a companion?"* — but the key point is I **designed the split as a dial, not a fixed choice:**

| Concern | Belongs on **edge** | Belongs in **cloud / app** |
|---|---|---|
| Safety taper, dry-cutoff | ✅ must (latency, works offline) | ✗ |
| Mid-puff inference | ✅ must | ✗ |
| Heavy / large models | ✗ | ✅ (teacher models, batch scoring) |
| Training & retraining | ✗ | ✅ (fleet data, GPUs) |
| Personalization | ✅ on-device adaptation… | ✅ …synced via the app (best of both) |
| Fleet analytics, drift monitoring | ✗ | ✅ |
| Distillation (train big → ship tiny) | — | ✅ produces the edge model |

So the architecture is **edge-first for anything safety/latency/offline-critical, cloud for training/heavy-models/fleet** — and the app is exactly the bridge that makes cloud personalization and OTA model updates work. **If BAT wants a more cloud-heavy posture, I slide the dial** (e.g., richer cloud teacher models, app-side personalization sync, cloud-side anomaly review) **without changing the on-device safety core.** The federated-learning option lets us learn across the fleet *without* centralizing raw puff data — a privacy win that needs the cloud+app but respects D5.

---

## D4 — Model governance / deployment / OTA norms

**The gap.** How BAT versions, approves, rolls out, and rolls back edge models.

**Close it — ASK:** *"What does your model-deployment governance look like — who signs off, how do OTA updates and rollbacks work on shipped devices?"* My assumed answer (the MLOps doc): staged rollout **shadow → canary → advisory/taper → full-with-override → OTA monitor + rollback**. I present it as my proposed operating model and invite correction.

---

## D5 — Data & privacy constraints

**The gap.** What telemetry is *allowed* to leave the device (tobacco + minors = heavy regulatory/privacy sensitivity).

**Close it — ASK:** *"What consumer telemetry can leave the device, under what consent, and what's the retention policy?"* My defaults already lean conservative: **on-device inference by default, minimal/aggregated upload, consent-gated app telemetry, anonymized lab/field data, federated learning as the privacy-preserving way to improve models.** If their constraints are tighter, the edge-first design absorbs it; if looser, we gain cloud options.

---

## The meta-point for the interview
> *"My design is a **proposal with its assumptions on the table**, not a claim to know your internal standards. Three of these (latency, certification, governance) I'd confirm with you and adjust to. The edge-vs-cloud one I built as a dial, so whichever way you lean — including more cloud, given the apps — the safety-critical core stays on-device and the rest slides."*

Questions D1–D5 feed `research/03_open-questions-for-BAT.md`.
