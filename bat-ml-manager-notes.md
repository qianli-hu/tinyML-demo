# BAT — ML Manager (Edge AI) Interview Notes

> Working notes for interview prep. Focus: edge AI on connected next-gen-nicotine devices.
> Confidence tags: **[H]** high / **[M]** medium / **[L]** low / **[?]** open question to verify.
> Last updated: 2026-06-16.

---

## 1. Company snapshot (context for the role)

- BAT = British American Tobacco, London-HQ, one of the largest tobacco/nicotine companies globally. Brands incl. Dunhill, Lucky Strike, Pall Mall, Rothmans, Newport/Camel (US via Reynolds). **[H]**
- Strategic pivot = **"A Better Tomorrow" / "Building a Smokeless World"** — shift revenue from combustibles to **"New Categories"** (reduced-risk products). This is the narrative the edge-AI role lives inside. **[H]**
- "New Categories" = three pillars:
  - **Vapour** → **Vuse** (e-cigarettes / ENDS)
  - **Heated tobacco** → **glo**
  - **Modern oral** → **Velo** (nicotine pouches — no device, less relevant to edge AI)
- ~18M+ non-combustible consumers reported (2021 figure; now larger). Large installed base = large data opportunity. **[M]**
- Innovation/M&A arm: **Btomorrow Ventures (BTV)** — corp VC used to source/integrate external AI capability. Good to name-drop. **[M]**
- They publicly frame AI as a **hybrid strategy**: internal operational efficiency + external "open science" / regulatory engagement. **[M]**

## 2. Why "Edge AI" specifically (the strategic thesis)

The edge-AI angle is about their **connected devices** — vapes/heated-tobacco units with Bluetooth + companion apps. On-device (edge) AI matters because:
- **Privacy / regulation** — nicotine + minors is a regulatory minefield; on-device inference avoids shipping sensitive raw signals to cloud.
- **Latency / UX** — real-time dosing, draw detection, session feedback.
- **Constrained hardware** — these are tiny battery devices (see §5: only ~1000 puffs stored on-device). Edge ML = quantized/tiny models, not big cloud nets.
- **Age-gating / anti-counterfeit / anti-misuse** — on-device verification is a recurring theme.

---

## 3. The devices they fabricate (the "edge")

| Device | Category | Connectivity | Notable AI-relevant features |
|---|---|---|---|
| **Vuse Ultra** | Vapour | Bluetooth → **myVuse** app | Consumption tracking, recharge reminders, **find-my-device**, **device lock**, app control **[H]** |
| **Vuse** (Solo/Go/ePod etc.) | Vapour | Varies; some connected | Pods/cartridges, puff sensing **[H]** |
| **glo Hilo** | Heated tobacco | Bluetooth → **myglo** app | Puff-count tracking, **customisable session duration**, personalised display, find/lock device, ~5s heat-up **[H]** |
| **glo** (earlier gens) | Heated tobacco | Some connected | Session/heating control **[M]** |
| **PUB instrument** | Research tool (Vuse Solo) | Bluetooth → app → AWS | Clinical "puffing topography" data logger — not a retail product but reveals their sensing stack **[H]** |

Key takeaway: **they design and manufacture the hardware**, so the role likely touches firmware/sensor co-design, not just cloud ML.

---

## 4. Answers to your specific questions

### Q: What data do they have? (rated by confidence)

**Device telemetry / sensory (on-device sensors):**
- **Puff count** — **[H]**
- **Puff duration** (measured voltage rising→falling edge) — **[H]**
- **Inter-puff interval (IPI)** — time between puffs — **[H]**
- **Battery voltage** — **[H]**
- **Current** (derived via shunt resistor) — **[H]**
- **Session duration / heating profile** (glo) — **[H]**
- **NOT** puff *volume* / airflow — explicitly a noted limitation of their PUB logger; so direct flow sensing may be absent in current sensing stack — **[M]**
- Temperature / coil-resistance signals — **likely** (needed for heat control) but unconfirmed — **[?]**
- Device location (find-my-device implies phone-side GPS, not device GPS) — **[M]**

**App / consumer data (myVuse, myglo):**
- Consumption patterns over time, recharge behaviour, device-lock usage — **[H]**
- Account/registration data, loyalty — **[M]**
- Purchase / re-order data, flavour/pod preference — **[M]**
- Age-verification records (3rd-party verification for online sales) — **[H]**

**Confidence summary:** the *raw sensor list is high-confidence* (documented in a peer-reviewed BAT study + product pages). The *breadth of consumer/CRM data* is medium — inferred from app features and analytics job posts (Snowflake, Azure, Alteryx in their stack).

### Q: For how long? (retention / history)
- **On-device storage:** EEPROM holds **~1000 puffs**, synced (study asked users to sync end-of-day) → device is a rolling buffer, cloud holds the history. **[H]** — *this is a key edge constraint to mention.*
- **Cloud retention duration:** unknown — **[?]** (regulatory/GDPR-dependent; good question to ask them).

### Q: Which age group / gender / features?
- **Age: adults only**, hard age-gated. Markets enforce 18+ or **21+** (US). Their consumer universe is by definition adult; age verification is a first-class data point and an ML use case itself. **[H]**
- **Gender:** collected at registration in some markets but not confirmed as a modelling feature — **[?]**. (In their clinical study, gender was balanced across groups, race skewed ~88% White, non-Hispanic — but that's a US trial sample, not the consumer base.) **[M]**
- **Features likely available for modelling:** usage frequency/intensity, time-of-day patterns, flavour/product choice, device model, market/geo, tenure, channel (online vs retail). **[M]**

### Q: What sensory data / what devices? 
→ Covered in §3 (devices) and §4 sensory list above. The headline sensors: **electrical (voltage/current), timing (puff duration, IPI, count), and heating/session profile.** Mostly *electrical + temporal*, not rich multimodal (no camera/audio/IMU confirmed) — **[M/?]** worth probing whether newer devices add IMU/airflow/thermistor streams.

---

## 5. Plausible edge-AI use cases (to show you "get" the role)

- **On-device draw/puff detection & classification** (mouth-to-lung vs direct, intentional vs pocket-activation) from electrical signal — tiny model. 
- **Personalised dosing / session control** — adapt heating/power to user's puffing topography in real time.
- **Anti-counterfeit / pod authentication** at the edge.
- **Age / adult-use assurance** — on-device behavioural or biometric signals to deter underage use (high regulatory value, high sensitivity).
- **Predictive maintenance / battery & coil health** from voltage/current drift.
- **Privacy-preserving analytics** — federated learning / on-device aggregation so raw nicotine-use data never leaves the device.
- **Consumption nudges / harm-reduction features** (find-my, lock, reminders already shipping → ML personalisation layer).

## 6. Hardware/ML reality check (constraints to speak to)
- Targets are **microcontroller-class** (EEPROM ~1000-puff buffer) → **TinyML**: quantization, pruning, on-MCU inference, maybe DSP-style signal features rather than deep nets.
- Likely **firmware + ML co-design**, OTA model updates, power budget as a first-class metric.
- **Regulatory weight**: FDA (US PMTA), EU TPD, GDPR — every data/feature decision is compliance-bound. As a *manager*, governance & explainability matter as much as model accuracy.

## 7. Stack signals (from their job posts)
- Cloud: **Azure**, **Snowflake** **[M]**
- Analytics/prep: **Alteryx** **[M]**
- Ingestion (clinical): **AWS Kinesis Data Firehose** → DB **[H]**
- GenAI mentioned in DS roles: RAG, prompt engineering **[M]**
- → Multi-cloud (Azure + AWS); be fluent in both.

## 8. Smart questions to ask them (turn notes into dialogue)
- "Is the edge inference target the current MCU class, or a new SoC roadmap with an NPU?"
- "What sensor streams beyond electrical/timing are on the roadmap — IMU, thermistor, airflow?"
- "How do you balance on-device inference vs cloud given GDPR and FDA constraints?"
- "What's the cloud-side retention window for consumer telemetry, and who owns the governance?"
- "Is age-assurance an ML problem you're investing in on-device?"
- "How does Btomorrow Ventures feed build-vs-buy decisions for the ML team?"
- "What does the firmware ↔ ML org boundary look like — do ML engineers ship to device?"

## 9. Open items to circle back on
- [ ] Confirm exact sensor suite on **glo Hilo** and **Vuse Ultra** (thermistor? IMU? airflow?). **[?]**
- [ ] Cloud data **retention duration** & jurisdictional split. **[?]**
- [ ] Whether **gender** and other demographics are used as model features or just stored. **[?]**
- [ ] Size of the connected-device installed base (vs total NC consumers). **[?]**
- [ ] Where this ML Manager role sits org-wise (Digital & Information vs R&D/Product). **[?]**
- [ ] Read the original **Klover.ai BAT AI strategy** writeup (403'd this session — open in browser).

---

### Sources
- [BAT — Driving innovation](https://www.bat.com/brands-and-innovation/driving-innovation)
- [BAT AGM 2026 Chair's address (glo Hilo, Vuse Ultra, digital/AI)](https://www.bat.com/media/press-releases/_2026/april/agm-2026-chairs-address)
- [Klover.ai — BAT's AI Strategy analysis](https://www.klover.ai/british-american-tobacco-ai-strategy-analysis-of-dominance-in-tobacco/)
- [JMIR Formative Research — Connected device (PUB) puffing topography study, Vuse Solo](https://formative.jmir.org/2023/1/e49876) ([PMC mirror](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10644193/))
- [Ecigator — BAT launches Vuse Ultra smart vape with app control](https://ecigator.com/news/bat-launches-vuse-ultra-smart-vape-with-app-control/)
- [2Firsts — glo Hilo launch (Japan)](https://www.2firsts.com/news/bat-japan-launches-glo-hilo-in-japan-with-limited-edition-shell)
- [BAT careers — Consumer Analytics Data Scientist (stack signals)](https://careers.bat.com/job/hamburg/consumer-analytics-data-scientist-m-w-d/36476/149330304)
- [BAT careers — Data Scientist (GenAI/RAG mention)](https://careers.bat.com/en/job/kuala-lumpur/data-scientist/27325/32240487552)
