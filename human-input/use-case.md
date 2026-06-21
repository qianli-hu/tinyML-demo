# Use cases

**
what features to use, what target? and very importantly, how to get the first batch of training data? what is the roadmap for model update? how to combine offline and online? how to continously observe?
**
## Dry Puff/高温热解，干烧 prediction

- modeling:
![alt text](image.png)
- model failure:
    - false positive: when a dry puff occurs but the model fails to predict
- edge cases: 
    - extreme weather
    - chain-vaping
    - or the combined
- data drift
    - **carbon "gunking" deposits build up on the heater.**
- continuous observation
Continuous Observation: When a device experiences an unpredicted sharp resistance spike **(a false negative)** or executes an emergency power cutoff, the anonymized telemetry window (the 1-second trace of $V, I, R$) is cached in the device's **EEPROM**. The next time the user syncs their device via Bluetooth to the companion mobile app, this edge-case data packet is transmitted back to BAT's cloud infrastructure for retraining.

## Use Case 2: Multi-Substrate Thermal Control & Dynamic Profiling (glo Heated Products)
- what features?
    - /delta R, airflow, battery voltage profile, substance profiles
- what model to build?
    - predefine profiles and based on current information, adjust which profile to choose. profiles can be temp target or the burning intensity
    - optimal PWM power to emit to maintain core temperature
- model failure
    - fail to control temperature, overshoot the safety margin
- edge cases
    - erratic human puff behavior

## Use Case 3: Adaptive Flavor Profiling & AutoTune Systems (Connected Connected Vapour Platforms)

- what model to build?
    - 

- model failure
    - fail to adjust power to a dedicate flavor, or fail to supply power to a flavor that requires more aggressive tuning
- edge cases
    - counterfeit or pod leakage: defualt to a tuning that is mild, low-wattage 
