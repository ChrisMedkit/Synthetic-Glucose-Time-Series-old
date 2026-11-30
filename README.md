# Synthetic-Glucose-Time-Series
Comparing deep generative and statistical autoregressive models in glucose time series generation

## Pipelines

Current proposed pipelines for each model. Similar data loading/prep could be used on both models. Once outputs are received we can evaluate for strengths, weaknesses, similarities, and differences.

### GRU generator

This is the proposed pipeline for the GRU. 

<p style="text-align:center;"> ![GRU pipeline: load CGM data, data cleaning, train GRU, generate traces, evaluate vs real](images/gru_pipeline.svg) </p>

### AR(p) baseline

This is our possible linear autoregressive model pipeline.

![AR(p) pipeline: load CGM data, data cleaning, fit AR(p) per person, generate traces, evaluate vs real](images/ar_pipeline.svg)
