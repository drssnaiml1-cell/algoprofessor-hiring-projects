<div align="center">

# DSC-09 · Fraud Detection Under Extreme Imbalance and Drift

**Data Scientist · Build project**

[← DSC-08](DSC-08.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-10 →](DSC-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/ML-0B1F3A?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-2BB673?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/MLOps-C9A227?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Fraud is adversarial, rare and non-stationary, which breaks every assumption behind standard classification.

## 📌 Problem

Build a fraud detection model for a highly imbalanced transaction stream and evaluate it as a production system would be evaluated: with a temporal split rather than a random one, at a fixed alert budget that reflects the capacity of a review team, and over time as the fraud distribution drifts. Implement and measure one drift detection and retraining policy.

## 📡 Data

Credit card fraud detection with its natural time ordering, PaySim synthetic mobile money transactions, or the IEEE-CIS fraud dataset which has richer features and genuine drift.

## 🛠️ Tools

Python, LightGBM, scikit-learn, imbalanced-learn, river for online learning and drift detection (ADWIN, DDM), PyOD for unsupervised baselines, matplotlib.

## 🧭 Where to start

Random splits leak the future into the past and make fraud detection look solved; use a temporal split and expect your metrics to fall sharply, which is the true picture. Evaluate at a fixed alert budget, precision in the top N alerts per day, because an analyst team can only review so many cases and AUC does not express that. Resampling techniques often help on a random split and fail on a temporal one, which is a clean experiment worth running and reporting.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
