# Predicting Aircraft Engine Failures with Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NielsGR22/engine-rul-prediction/blob/main/notebooks/Engine_RUL_Prediction_FD001.ipynb)

**Module:** B-498-01 — Emerging Technologies in Aviation Engineering (TSI)  
**Team:** Niels Gruneisen · Simon David · Mehdi Taoussi

We predict the **Remaining Useful Life (RUL)** of aircraft engines — how many flight cycles are left before failure — from their sensor data, so maintenance can be planned before a breakdown. Data: NASA **C-MAPSS** (FD001, 100 engines).

## Objectives

1. Predict the Remaining Useful Life (RUL) of each engine with the smallest possible error.
2. Flag engines that need maintenance (RUL below 30) before they fail, with few false alarms.

**Learning type:** supervised (every training row comes with the real RUL).  
**Use case:** an Airbus A320 operator. The data is a simulated 90,000 lb-class turbofan, not A320 engines.

## Results: RUL prediction (regression)

| Validation | Linear regression | **Random Forest** | Gradient Boosting |
|---|---|---|---|
| RMSE (cycles) | 21.4 | **18.9** | 18.9 |
| MAE (cycles) | 17.4 | 14.0 | 13.9 |
| NASA score (lower is better) | 40,261 | 48,335 | 57,985 |

We keep the Random Forest: lower average error than linear regression, equivalent to Gradient Boosting, little tuning, shows which sensors matter. Its NASA score is worse than the linear model's. Validation and test NASA scores are not comparable (all validation rows vs 100 engines).

### Cross-validation (5 folds, split by engine)

| Model | Train R2 | CV R2 | CV RMSE (cycles) |
|---|---|---|---|
| Linear regression | 0.735 | 0.727 | 21.728 |
| Random Forest | 0.971 | 0.773 | 19.866 |
| Gradient Boosting | 0.922 | 0.775 | 19.761 |

Random Forest R2: 0.969 on training data, 0.734 on the test engines.
The Random Forest overfits (much higher R2 on training than in cross-validation), but it still generalises better than the linear model, and its cross-validation RMSE is practically the same as Gradient Boosting's.

Test set, true RUL capped at 125: RMSE 20.68, MAE 14.57, NASA score 2,024.92.  
Without the cap: RMSE 21.69.

## Results: maintenance alert

| Alert if predicted RUL below | Caught | Missed | False alarms |
|---|---|---|---|
| 30 | 17 | 8 | 1 |
| 40 | 21 | 4 | 2 |
| 50 | 22 | 3 | 6 |

| Model | Train acc | Test acc | Test F1 | CV acc | CV F1 |
|---|---|---|---|---|---|
| Logistic regression | 0.963 | 0.90 | 0.773 | 0.960 | 0.861 |
| Random Forest | 0.991 | 0.91 | 0.791 | 0.959 | 0.856 |
| SVM | 0.964 | 0.90 | 0.762 | 0.960 | 0.855 |
| KNN | 0.976 | 0.90 | 0.762 | 0.957 | 0.846 |
| Decision tree | 0.970 | 0.88 | 0.714 | 0.954 | 0.838 |
| Naive Bayes | 0.930 | 0.93 | 0.857 | 0.929 | 0.799 |

Retained classifier: Logistic regression, because it has the best cross-validation F1 (0.861), is the simplest model, and does not overfit (train accuracy 0.963 vs cross-validation 0.960).

**Which alert do we use?** The logistic regression is our retained classifier. A threshold of 40 on the predicted RUL does better on the test engines (21/25 caught, 2 false alarms), but we do not choose it from the test set: it would first have to be validated on training engines.

## Contents

| Item | Description | Contributor(s) |
|---|---|---|
| [notebooks/](notebooks/) | Full pipeline: data preparation, model comparison, cross-validation, Random Forest, maintenance alert and classification | Simon (40%) Mehdi (40%) Niels (20%) |
| [figures/](figures/) | The 9 plots used in the presentation | Niels (60%) Simon (40%) |
| [results/](results/) | Regression and classification comparisons, cross-validation, alert threshold, final scores | Mehdi |
| [data/](data/) | Dataset source and description | Simon |

## Limitations

Simulated data (90,000 lb-class turbofan, not A320 engines), one flight condition and one fault mode, heavy reliance on sensor s4, and some engines close to failure are missed by the alert.

**Run it:** open the notebook in Google Colab → *Run all* (data downloads automatically).

**Note:** the code builds on the methods we saw and practised in class during the module.
