# Predicting Aircraft Engine Failures with Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NielsGR22/engine-rul-prediction/blob/main/notebooks/Engine_RUL_Prediction_FD001.ipynb)

**Module:** B-498-01 — Emerging Technologies in Aviation Engineering (TSI)  
**Team:** [TEAM NUMBER] — Niels Gruneisen · Simon David · Mehdi Taoussi

We predict the **Remaining Useful Life (RUL)** of aircraft engines — how many flight cycles are left before failure — from their sensor data, so maintenance can be planned before a breakdown. Data: NASA **C-MAPSS** (FD001, 100 engines).

## Results

| | Linear regression | **Random Forest** | Gradient Boosting |
|---|---|---|---|
| Validation RMSE (cycles) | 21.4 | **18.9** | 18.9 |

We kept the **Random Forest**: better than the linear model (engine wear is not linear), as good as Gradient Boosting, simpler to tune, and it shows which sensors matter.

On the NASA test set: **RMSE 21.7 cycles**, top sensors s4, s9, s11, s21, s15.  
Maintenance alert (RUL < 30): **17/25** engines caught, 1 false alarm.

## Contents

| Item | Description | Contributor(s) |
|---|---|---|
| [notebooks/](notebooks/) | Full pipeline: data preparation, model comparison, Random Forest, maintenance alert | Simon (40%) Mehdi (40%) Niels (20%) |
| [figures/](figures/) | The 8 plots used in the presentation | Niels (60%) Simon (40%) |
| [results/](results/) | Model comparison and final scores | Mehdi |
| [data/](data/) | Dataset source and description | Simon |

## Limitations

Simulated data, one flight condition only, and the alert misses 8 engines close to failure — a higher threshold would be safer.

**Run it:** open the notebook in Google Colab → *Run all* (data downloads automatically).

**Note:** the code builds on the methods we saw and practised in class during the module.
