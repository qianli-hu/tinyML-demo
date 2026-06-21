## BAT - knowledge
### **Things to keep in mind**
- model compression
  - tree pruning, feature selection ｜matrix factorization, getting rid of hidden layers
- quantization
- **distill**
  - the student learns a combination of the correct output and the teacher's score. Why? On cases where the teacher is more confident, more focused, a student should be on. (those could be safety issues)

### fallback strategy
- rule-based 
  - threshold fallback
  - sensor failure: missing sensor, noisy sensor
- model prediction confidence fallback
  - for the **cases where model is not confident**, fall back (in binary case, prediction value near 0.5)
- out-of-distribution case fallback
  - model failure rate spike | single feature outlier detected, aggregated distribution/embedding drift detected | other implicit metric failure (revnue sudden decline, customer complains)
  - **for some models that can take nan as values, fallback can mean mute some features rather than changing to a lesser model**
- **different hardwares** fallback: might entail different regions of decision
  - a more capable hardware, thus a more capable model should handle a more dynamic/wilder range of distribution 
- watchdog/runtime fallback
  - memory error
  - model runtime error

### drift detection (4 methods) & anomaly detection
**drft/anomaly detection is different on device and online**
  - on-device: user **cache** or LRU structure => nearest neighbor for fast response | training loop/offline: **false negative indication/ model failure indication, needs to be defined well**  ememrgency cutoff rate, resistance spike
1. single feature abormal rate spike 
  - abonormal temperature rate, charge count rate etcetc
2. user profiling as embeddings, total deviation from usual distribution
3. **avoid aggregated trap (can mention work experience)**. divide into products, into pods: if complain rate or purchase/revenue has increased/decrease. **scrape data online, news or forums, and get sentimental analysis and use agentic loop to pin down possible bugs/abnormality**
4. anomaly detection
  - z-score threshold | isolation forest |one-class SVM(use hyperplance/hypersphere to separate normal from outlier) | autoencoder/embedding

### getting the training data
- types of training data
  - synthetic data
  - clustering, cohort/abnormal detection for labeling
  - data from other similar disciplines
  - curated data & user data --> semi supervised training based on data augmentation
  - lab data
- gold/adversarial(stress-test)/calibration/regression dataset

### TinyML algorithms
- why each algorithm works? where to apply each algorithm?
1. rule-based
2. **logistic regression vs linear regression**
3. svm, one-class svm
  - maximizing margin while minimizing classification errors
4. naive bayes, recursive naive bayes/recursive bayesian methods, gaussian naive bayes
5. isolation forest, autoencoder
6. 1dCNN
  - fix window size captures sudden voltage sag/spike, slow recovery, abonormal shape in the most recent memory, which is more relevant than longer history. **remember our utmost concern is safety.**
7. tinyLSTM
what is LSTM?
  - start from RNN
  **input gate, forget gate, output gate, cell state, hidden state**
  - selected older memory (passed through gates) + selected new information
  - **according to my research this week, ppl ussually prefer 1dCNN for its quantization ability, fast with lower latency, determinisitic behavior, and achieves better accuracy overall**
  - From LSTM to tinyLSTM?
    - drop some gates
    - matrix factorization
    - quantization from float32 to int8
8. random forest
  - sample with replacement, marjority vote, shallow trees each with okay bias but high variance.
9. gradient descend 
  - a combination of gradient descend/adaboost + majority vote
  - adaboost adjusts decision boundary iteratively based on residual
  - gradient descend makes sure that each step takes is in the right direction
  - **diff between GBT & RF**:
    - rf: majority vote vs GBT: additive
    - GBT is stronger with less trees (less memory usage), GBT has more native quantize support 

### testing procedure
- Training data / simulator:
used to train the float DQN

- Validation scenarios:
used to tune reward weights, architecture, checkpoint, hyperparameters

- **Quantization calibration set:**
representative states used to set INT8 ranges
not used for final evaluation

- Golden test set:
curated normal/important cases
used to compare float vs quantized behavior

- Adversarial / stress test set:
corner cases: repeated long puffs, low battery, hot ambient, blocked airflow, near-dry pod/stick

- Final holdout / r**elease test**:
locked set or locked simulator seeds/scenarios
used for final go/no-go on the deployed quantized model

### quantization
Calibration happens after the float model weights are already trained and frozen. The quantizer needs to convert float weights and, more importantly, float activations into INT8 values. Since INT8 only has about 256 possible buckets, the system must decide the float range that those buckets should cover, for example -4.0 to +4.0 or 0 to 12.0. To decide that, we feed in a representative set of input states and observe the internal activation ranges layer by layer. Small correction: it is usually float32 rather than float64, and calibration is not only about the raw feature distribution; it is also about the hidden-layer activation distributions caused by realistic inputs. The aquaculture paper does this after offline DQN training: it uses INT8 post-training quantization with a representative calibration dataset before deploying the model to the RP2040.

Your point about normal cases and important edge cases is exactly right. The calibration set should cover common usage plus safety-relevant difficult cases: normal puffs, long puffs, repeated puffs, low battery, hot ambient, cold start, weak airflow, near-dry consumable, etc. But you do not want calibration to be dominated by absurd outliers, because then the INT8 range becomes too wide and normal-case precision gets worse. Truly extreme or unsafe states should be handled by deterministic fallback logic, not by hoping the quantized DQN generalizes. In BAT language: the quantized DQN can optimize LOW/MED/HIGH within the normal operating envelope, while hard firmware rules handle impossible, out-of-distribution, or safety-critical states.

### evaluation metrics
- **false negative is more damaging than false positive** hence why recall is more important than precision
- 100 positive events; it is better to fire 120 times covering all than firing only 80 times with 100pct accuracy.
Optimize for **high recall with controlled false positive rate**

### where can we use cache?
- whitelist/blacklist (pods, users)
- **on-device failure mode patch** and what **cautions** to apply
  - cache failures on-device as embedding, and for the next loop, execute a rapid lookup before running the models. If dist small, override the preset. ==> this later goes on cloud and merge with other users for retraining
  - caution:
    - use **LRU** (least recently used)
    - use expiration timer (5 minutes)

### addressing JD
- algorithmic/modeling **risk**
1. false positive/precision vs ** false negative/recall**
2. bias variance tradeoff/overfit, **safety/quality/energy** tradeoff
3. model governance not clearly defined
4. 经验之谈： dont fix what not broken. When risk is a factor, default to simpler models unless proven extensively otherwise.

- model failure
two tradeoffs and caching: precision recall tradeoff & performance/latency, energy tradeoff
1. overfitting, feature engineering and model selection
  - feature engineering: window sliding to aoivd loss of failure information
2. dataset not well-defined
  - gold & adversarial/stress/on-device dataset + standard dataset + regression dataset
  - example: 20k holdout, 200 edge/adversarial cases. A model fails on 200 but succeeds on rest should be counted as a failure.
3. caching, and regression dataset

- edge cases (layer by layer)
  - **most extreme edge case or if it causes security risk**: default to fallback
  - during training:
    - upsampling when data scarce
    - test against different **noise** and environmental profile 
  during eval:
  -  make sure they are represented in gold/adversarial dataset + standard dataset
  - **4. sensitivity test**

- data drift
1. drift detection
2. find out cause
3. model retrain & **model registry for fast response**
  - make sure **testing/backtesting benefit from adjustments** -- otherwise overfitting
  - need to **dry run** a few models under registry
4. (on-device adjustment)

## why me?
- AI roadmap
- modeling roadmap
  - **Reinforcement learning,** transfer learning


