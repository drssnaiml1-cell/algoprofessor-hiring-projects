<div align="center">

# DSC-08 · Explainable Credit Scoring with Fairness Constraints

**Data Scientist · Build project**

[← DSC-07](DSC-07.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-09 →](DSC-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/ML-0B1F3A?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Trustworthy_AI-2BB673?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Credit access for thin-file borrowers is India’s largest financial inclusion problem, and the model is also a regulated artefact.

## 📌 Problem

Build a credit default model that is both accurate and explainable at the individual decision level, then measure fairness across available protected or proxy attributes and implement one mitigation. Report the accuracy cost of each fairness constraint and produce reason codes for individual decisions that a loan officer could actually act on.

## 📡 Data

UCI default of credit card clients, Home Credit Default Risk which includes thin-file alternative data, and the Give Me Some Credit set.

## 🛠️ Tools

Python, LightGBM and XGBoost, scikit-learn, SHAP, fairlearn or AIF360, optbinning for interpretable scorecards, statsmodels for the logistic regression benchmark.

## 🧭 Where to start

A well-constructed logistic scorecard with binned features remains competitive with gradient boosting on tabular credit data and is natively explainable, so include it and be ready for it to win on the explainability-adjusted comparison. Fairness definitions conflict mathematically, so pick two, show that satisfying one violates the other, and explain the choice rather than claiming the model is fair. SHAP values are not reason codes; converting them into language a borrower can act on is real work and part of the deliverable.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
