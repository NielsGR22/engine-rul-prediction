# ✈️ Predicting Aircraft Engine Failures with Machine Learning

**Module:** B-498-01 — Emerging Technologies in Aviation Engineering (TSI, 2025-2026)  
**Team number:** [TEAM NUMBER]  
**Team members:** Niels Gruneisen · Simon [LAST NAME] · Mehdi [LAST NAME]

## Project in short

Aircraft engines wear out slowly. If maintenance is done too late, the engine can fail; if it is done too early, money and engine life are wasted. **Predictive maintenance** uses sensor data to estimate how long an engine can keep running safely.

In this project we predict the **Remaining Useful Life (RUL)** of turbofan engines, in flight cycles, from 14 sensors, using the NASA **C-MAPSS** dataset (sub-dataset FD001, 100 engines run until failure).

We compared three models and kept a **Random Forest** (200 trees), then turned its predictions into a simple **maintenance alert** (service the engine when predicted RUL < 30 cycles).

### Key results (NASA test set, 100 engines)

| Metric | Value |
|---|---|
| RMSE | 21.7 cycles |
| MAE | 15.6 cycles |
| Most important sensors | s4, s9, s11, s21, s15 |
| Maintenance alert | 17 / 25 engines caught, 1 false alarm |

## Table of contents

| Item | Description | Contributor(s) |
|---|---|---|
| [`notebooks/Engine_RUL_Prediction_FD001.ipynb`](notebooks/Engine_RUL_Prediction_FD001.ipynb) | Full pipeline: exploration, cleaning, model comparison, Random Forest, evaluation, maintenance alert | Simon (40%) Mehdi (40%) Niels (20%) |
| [`figures/`](figures/) | The 8 plots produced by the notebook (lifetimes, sensor trends, model comparison, predictions, sensor importance…) | Niels (60%) Simon (40%) |
| [`results/model_comparison_validation.csv`](results/model_comparison_validation.csv) | Linear regression vs Random Forest vs Gradient Boosting on validation engines | Mehdi |
| [`results/results_summary.csv`](results/results_summary.csv) | Final test metrics and alert results | Mehdi |
| [`data/README.md`](data/README.md) | Where the dataset comes from and what the columns mean | Simon |
| [`docs/meeting-minutes/`](docs/meeting-minutes/) | Notes from our team meetings | team |
| [`docs/presentations/`](docs/presentations/) | First presentation (5 slides) and final presentation | Niels |
| [`docs/feedback.md`](docs/feedback.md) | Feedback received from tutors and how we used it | team |
| [GitHub Project board](../../projects) | Kanban board used to split and track tasks | team |
| [Final video](docs/presentations/) | 10-minute recorded presentation | team |

## Methodology

1. **Exploration** — engine lifetimes and how sensors drift as engines wear.
2. **RUL labels** — last cycle − current cycle, capped at 125 (a new engine shows no measurable wear).
3. **Cleaning** — removed the 3 operating settings and 7 constant sensors → 14 sensors kept.
4. **Smoothing** — 10-cycle rolling mean per engine to reduce noise.
5. **Split by engine** — 20% of engines held out for validation, so the model never sees the engine it is tested on.
6. **Model comparison** — linear regression, Random Forest, Gradient Boosting.
7. **Final model** — Random Forest trained on all 100 training engines, tested on the official NASA test set.
8. **Metrics** — RMSE, MAE and NASA score (punishes late predictions more than early ones).
9. **Maintenance alert** — alert when predicted RUL < 30 cycles.

## Why a Random Forest?

| Model | Validation RMSE | Validation MAE |
|---|---|---|
| Linear regression | 21.4 | 17.4 |
| **Random Forest** | **18.9** | **14.0** |
| Gradient Boosting | 18.9 | 13.9 |

Engine wear is not linear, so the linear model does worst. The Random Forest matches Gradient Boosting while needing almost no tuning, being robust to noisy sensors, and showing which sensors matter.

## Limitations

- C-MAPSS is **simulated** data, not real airline engines.
- FD001 has one operating condition and one fault mode only.
- The alert misses 8 of the 25 engines close to failure — raising the threshold (e.g. 40 cycles) would be safer, at the cost of more early maintenance.

## How to run

Open the notebook in [Google Colab](https://colab.research.google.com/) and click *Runtime → Run all*. The data is downloaded automatically.

## Data source

A. Saxena, K. Goebel, D. Simon, N. Eklund, *Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation*, PHM 2008. NASA Prognostics Data Repository — Turbofan Engine Degradation Simulation (C-MAPSS).
