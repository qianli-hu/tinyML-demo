# r1
Task: Research and design the repo for potential edge AI opportunities at BAT
Background:
- intention: BAT wants to use built-in device with minimal compute resources to host edge AI/small ML models. 
- use cases:
    1. notify user when a charge is needed. This can be roughly estimated by how much battery is remaining over batter loss per inhale, now we want to take it much further and provide customized and much more accurate predictions
    2. notify a user when 
    3. Are there other scenarios in which edge AI/ on-device models can help for BAT's vapor business
- ****

Notes:
- **make your response presentable: create another doc called conversation and divide it by rounds; in each rounds store my question and the key ideas of your responses**

# r2
## pipeline design

overall i think your graph, design are not up to my expectation. remember I'm a ML engineer not someone who is used to sensors jargons or tinyML.
here is my interpretation for the "pipeline"

### start with initial sensor reading. if it goes out of bounds (for instance if we use polling 200hz if in 0.1s one metric observes is constantly above a thres, we by pass the rest of
  the pipeline). this rule-based module can have many conponents to avoid risks:
  1. metric going out of bounds
  2. some composite weighted value out of bounds
  3. using clustering, if it is too near the centroid of some abnormal cluster
  4. or we might use patches of cachs to store recent abnormal behavior that is currently not covered by our models

### then goes into the filtering/smoothing. some algorithms here:
  1. simple moving average
  2. exponential weighted moving average
  3. kalman filtering or other recursive bayesian methods to update current estimation based on observation

### after the filtering is done and we have processed features:
  - we can do another layer of rule-based filter but this will be optional and -- just in my opinion -- nice to have; it shows that we have a keen eye on model safety and regulation


### this is where the modeling comes in
#### for battery modeling, check the updated .md. i think this design:
  - use ML as a correction term for flow draw I under different conditions => this is used for SoC
  - use daily ML to train SoH is a good separation and much cleaner.

#### for dry puff prediction, here we might use
- logsitic regression, linear regression as cold-start models
- then we can gradually update it with recursive bayesian models to predict p_t(risk), where we have
p(risk|long puff) = p(risk) * p(long puff|risk) / p(long puff). so p_t(risk) should be **gradually** updated online using bayesian methods or use beta distribution of some sort

In the html, we should include dedicated section to address each requirement.md's requiremnet: **note: this is just my thinking out loud, you are 100pct welcome to refine and adjust and add to this list**
- on algorithmic risk: 
1. use gating, slow adoption to protect against sudden device behavior changes
2. simpler models avoid overfitting and ussually is more stable
3. given unseen feature characteristics, fallback
    - to simpler model
    - to rule-based model and register failure for further detailed analysis and categorization into regression dataset
4. whenever we go from one model to the next, set rigid passing gates and eval framework:
    - use industry standard mnodel registry for model reproducibility and bug detection
    - set up gold/adversarial dataset in the beginning. they should be hand picked so that the models will have 100pct passing rate (or refuse to response rate)
    - later use regression dataset to include the hard cases for the models and add to the training data (and later merge into gold dataset)
- edge cases:
1. edge case detection: 
    - from raw and processed input
    - from model's confidence level or output
2. edge case prevention:
    - data-cleaning: normalization & smoothing
    - drift detection: if during continuous observing, we have observed that the distribution of one feature (temperature for example) has greatly exceeded our training data's normal corpus ==> adjust training data
3. edge case reconciliation
    - capping/normalization
    - clustering and design an initial fallback
4. data drift
    - observe occurence, frequency of features
    - embedding: observe user behavior drift
    - model success rate: has it degraded on new data?
5. hardware variability. this one will determine 
    - which model to use
    - training strategy
    - pipeline status
    - this one should also be counted into the performance/latency tradeoff. better hardware tolerates a deeper structure

## online vs offlinea
- which part are online and offline, for each task? i should we should make it more clear.

## summary
- some of your ideas are still highly relevant, but leave out the messy details.
- for each html, include a comprehensive

# note:
my above analysis is not complete. 
- some of the ideas in the design docs we should keep, but it is still too mathematical (i have no diea what is Bayesian log-odds counter or hazard model). remember this is an interview with a tech lead, i dont think he knows too much about tinyML. even if he does, i dont think we should pretend we know better than we already know.
- terminologies: in-puff taper? what does it even mean? 
![](image-2.png) => this graph is too abstract. i need a 流程图 for each html that is much more detailed. or rather, gimme multiple 流程图 so the process is very clear. 

Remember, **this is NOT about demonstrating my domain knowledge. Rather my systematic thinking in managing pipeline, risks, model eval, drift, continuous observation, tradeoff considerations etcetc**