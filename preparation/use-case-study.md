1. Heated product 自适应加热控制：glo 类产品

解决什么问题：
让加热产品在不同环境、不同用户抽吸方式、不同 stick 状态下保持一致体验，同时避免过热、焦糊、能耗过高。

数据：

heater temperature proxy
coil / heater resistance
battery voltage and voltage sag
puff duration
inter-puff interval
airflow strength
ambient temperature
session stage
stick type / batch metadata

建模：
小型 MLP、GBDT、TinyLSTM，或者 DQN。
如果动作是 LOW / MED / HIGH，加热控制很适合 DQN；如果只是预测风险，可以先用 GBDT 或 1D CNN。

Inference / result：

next heating level = LOW / MED / HIGH
or heating curve parameter
or overheat risk score

Fallback：

temperature proxy > hard limit → force LOW or shut off
battery voltage too low → reduce power
airflow abnormal → stop heating

注意事项：
面试里要说：RL 只能优化体验，不能拥有最终安全权。最终安全要由 firmware hard rule 接管。

2. Vapour 产品 dry-hit / near-dry 检测：Vuse 类产品

解决什么问题：
检测 pod/liquid 接近耗尽、导油不足、异常加热，防止 dry-hit、焦味、用户投诉和潜在安全问题。

数据：

puff duration
airflow curve
heater resistance curve
temperature proxy curve
battery voltage sag
power level
pod age / puff count
time since pod inserted
ambient temperature
lab dry-hit label

建模：
先做 supervised learning：

features from recent N puffs → dry-hit risk

模型可以是：

GBDT
small random forest
1D CNN on sensor time series
TinyLSTM for recent puff sequence

Inference / result：

dry-hit risk = low / medium / high
near-dry probability
recommended action = continue / reduce power / warn / stop

Fallback：

risk high → reduce power or stop heating
sensor missing → use conservative puff-count threshold
uncertain → warn or lower power

注意事项：
这是我觉得 BAT 最容易讲得扎实的方向之一，因为它非常符合 tinyML + 低维传感器 + 安全/体验。

3. 耗材识别与假冒耗材检测

解决什么问题：
防假冒 pod/stick，避免非授权耗材导致体验差、安全风险、品牌损害和合规问题。

数据：

NFC / secure chip ID
QR / packaging code
electrical signature
initial resistance profile
airflow response
heating response curve
manufacturing batch metadata
usage anomaly history

建模：
不一定需要复杂模型。可以是：

secure authentication rule
+ anomaly detection
+ small classifier

例如：

known genuine signature → pass
unusual resistance / heating response → suspicious

Inference / result：

genuine / suspicious / unknown
confidence score
allowed heating profile

Fallback：

unknown consumable → limited mode
suspicious → block or require app verification
sensor mismatch → refuse high-power heating

注意事项：
这里不能只靠 ML。真正的 anti-counterfeit 应该是 cryptographic authentication + ML anomaly detection，而不是“AI 看起来像不像”。

4. 年龄验证 / 授权使用 / 防未成年人使用

解决什么问题：
受监管产品的核心问题之一是：谁可以使用设备。BAT 这种公司如果做智能硬件，合规访问控制会非常重要。

数据：

app account verification
device unlock history
optional biometric embedding
liveness signal
failed unlock attempts
usage pattern anomaly

建模：
可分两层：

身份认证：secure token / app account / biometric matching
风险识别：anomaly detection or simple classifier

如果用人脸或声纹，模型要非常轻量，并且最好只存 embedding，不存原始图像/音频。

Inference / result：

authorized / unauthorized / uncertain
unlock / lock / require app confirmation

Fallback：

uncertain → lock
sensor abnormal → lock
too many failed attempts → temporary lock

注意事项：
这不是普通 AI feature，而是隐私、合规、安全问题。面试里要强调 privacy-preserving on-device inference 和 conservative failure mode。

5. 电池健康与热安全预测

解决什么问题：
预测电池老化、异常电压跌落、过热、充电异常，减少安全风险和售后返修。

数据：

charge / discharge curves
battery voltage
current draw
voltage sag under puff
device temperature
charging temperature
cycle count
shutdown events
historical failure labels

建模：

GBDT / random forest for risk scoring
Kalman filter for state estimation
small anomaly detection model

可以预测：

battery state of health
thermal risk
abnormal discharge
charging fault

Inference / result：

battery risk score
safe max power
charging allowed / not allowed
service-needed flag

Fallback：

battery temperature too high → disable charging
voltage sag too large → cap power
abnormal current → shut off

注意事项：
这是非常工程化的方向，面试里容易显得靠谱。尤其适合 tinyML，因为输入是低维时间序列，不需要大模型。

6. 个性化 puff pattern 识别与体验调节

解决什么问题：
不同用户的 puff 行为不同：短抽、长抽、连续抽、间隔长、偏好浓度高/低。设备可以在安全范围内自适应，提升一致性。

数据：

puff duration distribution
inter-puff interval
daily usage rhythm
preferred power setting
session length
battery level
dry-hit events
user feedback if available

建模：
可以从简单到复杂：

user baseline statistics
clustering: user style group
contextual bandit: choose profile
DQN: sequential heating policy

Inference / result：

user style = light / normal / intense
recommended heating profile
personalized cutoff threshold
risk-adjusted power level

Fallback：

new user / insufficient data → default factory profile
risky usage pattern → conservative profile
manual user setting overrides model

注意事项：
不要说“模型无限学习用户”。更成熟的说法是：
online update user statistics，offline retrain model，device-side policy is constrained.

7. 传感器漂移 / 自校准 / 生产差异补偿

解决什么问题：
量产设备里，每个传感器、heater、battery、airflow channel 都有差异。随着使用，传感器还会漂移。模型要知道什么时候读数不可信。

数据：

factory calibration data
sensor readings under known test conditions
field usage traces
temperature proxy residual
airflow sensor baseline
battery ADC readings
device batch / hardware revision

建模：

drift detector
Kalman filter
small regression model for correction
autoencoder for abnormal sensor pattern

Inference / result：

sensor health score
correction factor
calibration needed flag
trust / do-not-trust signal

Fallback：

sensor unreliable → conservative heating curve
critical sensor failure → disable device
minor drift → apply correction factor

注意事项：
这个方向很像真实硬件团队会关心的事情。很多 AI 项目失败不是因为模型不够强，而是传感器漂移、分布变了、量产差异没处理好。

8. 设备故障诊断与售后预测

解决什么问题：
提前识别 airflow blockage、heater degradation、battery issue、pod connection issue，减少用户投诉和售后成本。

数据：

error codes
puff sensor logs
charging logs
temperature response curve
resistance curve
battery sag curve
firmware events
return / repair label
customer complaint category

建模：

multi-class classifier
anomaly detection
GBDT on engineered features
sequence model for recent events

Inference / result：

fault type:
- blocked airflow
- heater aging
- battery degradation
- sensor failure
- consumable contact issue

recommended action:
clean / replace pod / service / stop use

Fallback：

uncertain fault → generic troubleshooting
safety-relevant fault → stop heating
repeated fault → require service

注意事项：
这可以部署一部分在设备端，一部分在 app/cloud。设备端负责实时安全，云端负责长期售后分析。

9. Velo / modern oral 产品的制造质量检测

解决什么问题：
Velo 这种 modern oral pouch 本身不一定有电子设备，但 BAT 主线里 Velo 很重要。AI 不一定在 pouch 上，而是在制造和质检中：填充量、水分、封口、外观缺陷、包装缺陷。

数据：

high-speed camera images
pouch weight
moisture sensor
NIR / spectral data
seal pressure
machine vibration
production line temperature / humidity
reject label
batch quality result

建模：

tiny vision model for defect detection
GBDT for process-quality prediction
anomaly detection for machine drift

Inference / result：

pass / reject
defect type
quality risk score
process adjustment recommendation

Fallback：

model uncertain → human QC
sensor abnormal → traditional sampling inspection
quality risk high → slow down line / reject batch

注意事项：
这不是“tinyML on consumer device”，而是 edge AI in manufacturing。但它非常贴近 BAT 主业，尤其 Velo 增长很强。Reuters 也提到 Velo 是 BAT 新产品增长的重要驱动之一。

10. 设备制造线上的预测性质量控制：glo / Vuse hardware

解决什么问题：
在出厂前预测哪些设备未来可能失败，提升良率，减少返修和召回风险。

数据：

factory end-of-line test curves
heater resistance test
battery load test
airflow test
button / actuator test
charging test
vision inspection
firmware logs
later return / warranty outcome

建模：

GBDT / random forest for failure risk
1D CNN for test curve pattern
one-class anomaly detection for rare defects

Inference / result：

ship / reject / rework
predicted failure mode
quality score

Fallback：

borderline case → manual inspection
critical deviation → reject
model unavailable → SPC / rule-based QC

注意事项：
这类模型可能不需要部署在用户设备上，而是在产线 edge device 上跑。它依然属于 AI hardware 产品事业部很可能做的东西：低延迟、边缘部署、质量闭环。

我会优先讲的 Top 5

如果你面试只能讲几个，我建议按这个顺序：

1. dry-hit / near-dry / abnormal heating detection
2. 自适应加热控制
3. 耗材识别与假冒耗材检测
4. 电池健康与热安全预测
5. 设备故障诊断与售后预测

这 5 个最像 BAT 会认真做，因为它们直接对应：

用户体验
安全
合规
耗材生态
产品质量
售后成本

而不是泛泛的 AI 眼镜、机器人、智能冰箱。

你可以在面试里这样总结：

“如果从 BAT 的主线出发，我会优先考虑新型烟草和 smokeless 产品相关的 tinyML：比如 dry-hit 检测、自适应加热、电池和热安全、耗材认证、设备故障诊断，以及制造端质量检测。这些问题都有低维传感器数据，适合在 MCU 或 edge device 上做实时推理。建模上我不会一上来就用复杂 RL，而是根据问题选择 GBDT、1D CNN、TinyLSTM、小型 MLP 或 DQN。最终部署必须有 fallback：模型优化体验，firmware 和规则负责安全边界。”