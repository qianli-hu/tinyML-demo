# RL for BAT — Interview Q&A (quick reference)

> 5 crisp pairs. Each ends with a **Say this** soundbite. Grounded in a TinyML DQN paper (aquaculture aerator control deployed on an RP2040 MCU).

---

## Q1 · Why RL at BAT?
- Use RL when the problem is **sequential control**, not just prediction.
- Supervised model says *"dry-hit risk = high/low."* RL decides *"use LOW / MEDIUM / HIGH heating right now?"*
- **Today's action changes future states:** HIGH now → great aerosol immediately, but hotter coil → faster liquid/stick depletion → more battery sag → higher *future* dry-hit/harshness risk.
- So it's a sequence optimised under tradeoffs: taste, aerosol consistency, battery efficiency, dry-hit prevention, safety.

**Say this:** *"A supervised model predicts risk; RL decides the action over time. I'd use it only where today's action affects tomorrow's state — adaptive heating is the clean example."*

---

## Q2 · Use-case scenario?
**Adaptive heating / power control.**
- **State** (sensor vector): coil-temp proxy · battery voltage · airflow · puff duration · time since last puff · recent puff frequency · ambient temp · consumable/liquid condition · session stage · dry-hit risk estimate.
- **Action**: { LOW, MEDIUM, HIGH } heating/voltage.
- **Reward**: `+` aerosol stability, taste proxy, temp-in-range, battery efficiency · `−` overheating, dry-hit, harshness, temp oscillation, safety violation.
- Firmware hard limits always override the chosen action.

**Say this:** *"Each puff the agent reads device state and picks LOW/MED/HIGH to balance taste and aerosol against battery drain and dry-hit risk — with firmware safety as a hard override."*

---

## Q3 · Math intuition (DQN)?
- DQN learns **Q(state, action)** = expected **long-term discounted reward**:  `Q = r_now + γ·r_next + γ²·r_after + …`
- It doesn't expand the whole series. **One-step bootstrapping (Bellman):**
  `target = r + γ · max_a′ Q(s′, a′)`  →  *real immediate reward* + the network's **estimate** of the future from the next state.
- Negative outcomes (overheating, dry-hit) are learned at the bad state first, then **propagate backward** to earlier states across episodes → the model learns to cool down *earlier*.
- **vs a bandit:** bandit learns `Q(action)` (no context); DQN learns `Q(state, action)` → *"HIGH is good at cold-start, bad after repeated long puffs."*
### ⭐ Worked example — why **HIGH** loses to **MEDIUM** here

> Key terms to keep straight: **state** `sₜ` → **action** `aₜ` → **immediate reward** `rₜ` (real, fast to compute) → **next state** `sₜ₊₁` → **Q-values** (the model's *estimate* of future value) → **max** (value of the best next action) → **discount** `γ` → **target** (what we train `Q` toward).

**State** `sₜ` = chained long puffs · **coil-temp proxy ↑** · **battery sag** · airflow normal

**▸ Option A — action `aₜ = HIGH`**
- **immediate reward** `rₜ = +1` &nbsp;(vapor is great *right now*)
- **next state** `sₜ₊₁` = hotter coil · **higher dry-hit risk** · worse battery sag
- Q-network on `sₜ₊₁`: `Q(LOW)=−0.5`, `Q(MED)=−1.5`, `Q(HIGH)=−4.0` → **max** `Q(sₜ₊₁,·) = −0.5`
- **target** `= rₜ + γ·max = 1 + 0.95·(−0.5) =` **`0.525`**

**▸ Option B — action `aₜ = MEDIUM`**
- **immediate reward** `rₜ = +0.8`
- **next state** `sₜ₊₁` = **temp stable** · **dry-hit risk low** · battery normal
- Q-network on `sₜ₊₁`: **max** `Q(sₜ₊₁,·) = 3.0`
- **target** `= 0.8 + 0.95·3.0 =` **`3.65`**

**→ Takeaway:** HIGH feels better *now* (`+1` > `+0.8`), but **MEDIUM's target `3.65` ≫ HIGH's `0.525`** because it leads to a *good next state*. So the model learns **`MEDIUM` > `HIGH` in this state** — the whole point of using `Q(state, action)` over a bandit.

**Say this:** *"DQN estimates each action's long-term value by one-step bootstrapping — the real reward now plus a discounted estimate of the next state. Delayed consequences propagate backward through training, so it doesn't expand the whole future every step."*

---

## Q4 · Setup — the paper, and how we'd do it?
- **Never train on the device.** Pipeline:
  `offline simulator / lab / logged data → train DQN → validate safety & performance → quantize (INT8) → deploy tiny inference model → firmware safety override`
- **On-device = inference only** (weights fixed): read sensors → build state → `Q(LOW/MED/HIGH)` → pick the max → firmware checks hard limits → apply.
- **The paper** (aquaculture, aerator OFF/LOW/HIGH): DQN compressed to MCU-class. Tiny net **4 → 16 → 16 → 3**, **20.4 KB Flash · 6.1 KB SRAM · 3.2 ms** inference on **RP2040**; reward = `0.8·safety + 0.2·energy`.
- **For BAT:** build a heating simulator (coil dynamics, airflow, battery sag, depletion, dry-hit labels, aerosol output) → train DQN offline → INT8 → ship the small policy with a firmware safety layer.

**Say this:** *"Train the DQN offline in a simulator, validate, quantize to INT8, and ship only the small policy to the MCU — the device infers, it doesn't learn, and firmware enforces the hard safety limits."*

---

## Q5 · Reward design & safety (likely follow-up)?
- Immediate reward must be **engineer-defined and fast to compute each control step** — sensor-based: temp-in-range, battery sag, power used, airflow, puff duration.
- Subjective targets (taste, harshness, satisfaction, longevity) aren't directly measurable → **proxy labels**: lab sensory panels, a dry-hit classifier, aerosol-consistency measurement, historical feedback.
- **Safety must NOT live in the reward.** Mature design: `DQN chooses → firmware safety layer checks hard limits → final action` (e.g. `if coil_temp > hard_limit: force LOW / shut off`).

**Say this:** *"Sensor-based rewards I compute every step; subjective ones like taste need proxy labels. But safety never lives in the reward — hard firmware limits override the policy."*

---

**The one core line:** *Reward is real feedback; Q-value is the model's estimate of total future reward. DQN uses the real one-step reward to keep correcting that estimate.*


## Q6. what test to run?

1. Action agreement test

Use a held-out state dataset:

state → float DQN action
state → quantized DQN action

Measure:

percentage of states where action is the same
Q-value error
cases where action changed
whether changed actions are safety-relevant

For BAT:

state = repeated long puff + rising temp + battery sag

float model chooses LOW
quantized model chooses MED

That needs serious inspection, because the quantized model may become less conservative.

2. Reward / return test

Run the quantized policy in the simulator again.

Measure:

average cumulative reward
dry-hit risk rate
over-temperature events
battery efficiency
temperature stability
aerosol consistency
number of safety override activations

This matters because DQN is trained to maximize long-term reward, not just match labels.

So the real question is not only:

Does quantized model predict similar Q-values?

It is:

Does quantized model still produce safe and good trajectories?
3. Worst-case safety test

For BAT, I would stress-test scenarios like:

repeated long puffs
low battery
cold start
hot ambient condition
blocked airflow
nearly depleted consumable
sensor noise
manufacturing variation

Then check:

Does the policy ever choose HIGH when it should not?
Does firmware override it?
Does dry-hit or overheating risk increase?