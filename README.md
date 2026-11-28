# Synthetic-Glucose-Time-Series
Comparing deep generative and statistical autoregressive models in glucose time series generation

## Pipelines

Current proposed pipelines for each model. Similar data loading/prep could be used on both. Once outputs are received we can evaluate both for strengths, weaknesses, similarities, and differences.

### GRU generator

A 2-layer GRU will predict a mean and variance for the next reading.

![GRU pipeline: load CGM data, data cleaning, train GRU, generate traces, evaluate vs real](images/gru_pipeline.svg)

### AR(p) baseline

A linear autoregressive model is fit separately for each person, with the order p chosen by AIC.

![AR(p) pipeline: load CGM data, data cleaning, fit AR(p) per person, generate traces, evaluate vs real](images/ar_pipeline.svg)
