
# on divice
Build the demo on STM32N6 or NXP MCX N947 because they are easy to present as serious AI-MCU platforms. But say that for real BAT productization, the model could be compressed down to a cheaper TI TinyEngine-class MCU or Ambiq-class low-power MCU.

Latest edge-AI / TinyML hardware news, 2025–2026
1. TI MSPM0G5187 / AM13Ex with TinyEngine NPU — very relevant

TI announced new MCUs in March 2026 with its TinyEngine NPU. The key claim: up to 90× lower latency and 120× lower energy per inference compared with similar MCUs without an accelerator. The MSPM0G5187 is especially interesting because it is a Cortex-M0+ class MCU, under $1 in 1k-unit quantities, aimed at cheap, simple, battery-powered edge devices.

For a vape dry-hit model, this is probably the most realistic style of chip: cheap MCU, low power, small model, real-time sensor loop.

Suitability for TinyML: excellent for small time-series models, anomaly detection, sensor classification, simple CNN/MLP.
Estimated latency for dry-hit model: likely <0.1–1 ms for logistic regression, small MLP, decision tree, or shallow 1D CNN.
For 200 Hz sampling: sample interval is 5 ms, so even 1 ms inference is acceptabl

2. ST STM32N6 with Neural-ART NPU — powerful MCU-class edge AI

ST’s STM32N6 is one of the strongest current MCU-class edge-AI devices. It has an Arm Cortex-M55 plus ST’s Neural-ART Accelerator, clocked at 1 GHz and delivering up to 600 GOPS for real-time neural-network inference in vision/audio applications. ST says the NPU delivers around 600× the ML performance of its high-end non-NPU STM32H7 and around 3 TOPS/W.

Suitability for TinyML: excellent, but probably overkill for a vape unless BAT wants vision/audio/connectivity or a high-end smart pod platform.
Estimated latency for dry-hit model: tens of microseconds to <0.5 ms for small sensor models.
Estimated latency for bigger models: recent TinyML CubeSat work on STM32N6 reported optimized image CNN inference around 3.22–30.38 ms, but that is for much larger vision models, not a tiny 1D sensor classifier.

For your BAT interview, STM32N6 is a great demo board, but not necessarily the final mass-product chip.

**Latency chart for chips**

![alt text](image-1.png)

**pooling/observation window**
- we do NOT make inference and make the call based on just one example:

“I would benchmark 50 ms, 100 ms, 250 ms, and 500 ms windows. The model inference may be under 1 ms, but the observation window dominates detection latency. The key metric is lead time before dry-hit transition, not just inference speed.”


Sensing / ADC:             0.1–0.5 ms
Filtering:                 0.05–0.3 ms
Feature extraction:        0.1–0.5 ms
Inference:                 0.1–1.0 ms
Decision logic:            <0.1 ms
Power-control update:      0.1–0.5 ms
Safety margin:             2–4 ms


Fast path: 50–100 ms
- detects sudden dangerous acceleration
- triggers early soft taper

Main path: 200–250 ms
- robust dry-risk prediction
- controls normal intervention

Slow path: 500 ms to several puffs
- detects coil aging, gunk, pod abnormality, user pattern
- adjusts baseline carefully

In sum: the observation window size (assume 200hz polling rate) is much more important than computaional speed

## P95 / P99 latency: production reliability

## Safety layer
- should not be dependent solely on ML

Layer 1: Hard electrical limits
- max current
- max voltage
- max power
- short-circuit protection
- battery protection

Layer 2: Rule-based thermal limits
- max inferred coil temperature
- max puff duration
- max cumulative energy per puff
- cooldown after repeated puffs

Layer 3: ML dry-hit risk model
- early anomaly detection
- power tapering before hard cutoff

Layer 4: Fallback behavior
- if sensor data is missing, noisy, or out-of-distribution, reduce power or stop firing

## dealing with messy data
1. One-class classification
Train only on normal puffs. Detect abnormal resistance/thermal patterns.

2. Autoencoder
Compress normal puff curves. High reconstruction error = abnormal.

3. Contrastive learning, clustering
Learn representations of puff dynamics without labels.

4. Weak supervision
Use proxy labels: low liquid, high temperature, user complaint, burnt-taste panel, lab carbonyl marker, end-of-pod region.

5. Physics-informed synthetic data
Simulate dry-out transitions, then validate against bench data.

6. Active learning
Ask lab team to label only the most uncertain or high-risk puffs.

7. synthetica data generation based on pattern recognition
Lab team produces golden dataset and adversarial cases.

## other technical concerns

Flash size
RAM usage
activation memory
model parameters
INT8 quantization
fixed-point arithmetic
energy per inference
thermal impact of compute
battery cost

## consistency & safety
“I would validate leave-one-batch-out and leave-one-pod-design-out, not just random train/test split. Random split can hide manufacturing variation and make the model look better than it really is.”
Out-of-distribution detection

## calibration & personalization

I would allow slow baseline adaptation, but not let the model adapt away **hard safety limits**. The device can learn the user’s normal puff profile, but it cannot learn that unsafe overheating is acceptable

## rollout and continuous monitoring
Stage 1: Offline lab validation
Stage 2: Shadow mode on devices
Stage 3: Soft advisory/taper only
Stage 4: Full control with deterministic safety override
Stage 5: OTA monitoring and rollback

## privacy concerns
Do not upload raw puff-level data unless needed
Aggregate statistics where possible
On-device inference by default
User consent for app telemetry
Anonymized lab/field data

# Conservative fallback on missing/noisy/OOD signals
- or if a sample is way too out of distribution, fallback

# risk score and state machine
The device should not blindly cut power every time. It should use a state machine:
if risk < 0.4:
    normal

if risk > 0.5:
    soft taper

if risk > 0.8 for 3 consecutive windows:
    strong taper

if risk > 0.95 or hard temp limit crossed:
    cutoff