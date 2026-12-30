<div align="center">

# DSC-16 · Do Foundation Models Beat Classical Forecasting?

**Data Scientist · Build project**

[← DSC-15](DSC-15.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-17 →](DSC-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Generative_AI-C9A227?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Pretrained time-series models are being sold as a replacement for statistical forecasting, and the claim deserves an independent test.

## 📌 Problem

Evaluate time-series foundation models in zero-shot mode against classical statistical methods and against task-specific trained models, across many series with differing length, seasonality and noise. Determine where the pretrained models win, where they lose, and what their inference cost is relative to a statistical model that takes milliseconds.

## 📡 Data

Monash Time Series Repository for breadth, M4 and M5 competition data for a calibrated difficulty reference, plus an Indian series such as mandi prices or electricity demand for a domain check.

## 🛠️ Tools

Python, Chronos or TimesFM or Moirai for foundation models, statsforecast for ETS and ARIMA, LightGBM with lag features, Nixtla’s evaluation utilities, pandas.

## 🧭 Where to start

Seasonal naive and auto-ETS are the honest floor, and a surprising share of published comparisons omit them; your result is only credible with them present. Report by series characteristic, since the aggregate masks that foundation models help on short series with little history and lose on long, clean, strongly seasonal ones. Inference cost per series matters when forecasting a hundred thousand products nightly, so measure it.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
