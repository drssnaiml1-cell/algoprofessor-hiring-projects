<div align="center">

# DSC-18 · Causal Inference from Observational Time Series

**Data Scientist · Build project**

[← DSC-17](DSC-17.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-19 →](DSC-19.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Time_Series-2BB673?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Trustworthy_AI-E2655A?style=flat-square" alt="Trustworthy AI">
</p>

> 🎯 **Why it matters:** Correlation-based forecasting cannot answer the question every decision-maker actually asks, which is what happens if we change something.

## 📌 Problem

Estimate the causal effect of an intervention using observational time-series data, with methods such as difference-in-differences, synthetic control, interrupted time series or causal impact. Validate on a case where the answer is approximately known, then apply to an open question, and be explicit about the assumptions each method requires and which of them are plausible in your setting.

## 📡 Data

A policy intervention with a clear date and comparable control units: air quality around a traffic or fuel policy change using OpenAQ or CPCB data, electricity demand around a tariff change, or mobility and economic indicators around a documented policy event.

## 🛠️ Tools

Python, CausalImpact or tfcausalimpact, DoWhy, EconML, statsmodels, pandas, matplotlib.

## 🧭 Where to start

Parallel trends is the assumption that carries difference-in-differences and it must be checked visually and statistically in the pre-period, not asserted. Run placebo tests, applying the method to a date when nothing happened and to control units that were untreated, because a method that finds effects everywhere has found nothing. State the counterfactual in words before you compute anything; if you cannot state it clearly, the design is not ready.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
