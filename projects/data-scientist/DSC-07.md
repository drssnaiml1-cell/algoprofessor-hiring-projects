<div align="center">

# DSC-07 · Volatility Forecasting Across Regimes

**Data Scientist · Build project**

[← DSC-06](DSC-06.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-08 →](DSC-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Volatility is the one financial quantity that is genuinely forecastable, which is why it is the foundation of risk and options pricing.

## 📌 Problem

Forecast realised volatility for an Indian index or liquid stock and test whether machine learning beats the classical GARCH family out of sample, with separate evaluation in calm and turbulent regimes. Include an implied-volatility signal where available and measure whether it subsumes the historical models.

## 📡 Data

NSE index and stock history for NIFTY and BANKNIFTY, India VIX series, and intraday data where obtainable for realised volatility estimation; Oxford-Man realised library for a cross-market comparison.

## 🛠️ Tools

Python, arch for GARCH and HAR models, LightGBM, PyTorch for an LSTM, statsmodels, scipy for Diebold-Mariano tests.

## 🧭 Where to start

HAR-RV is the baseline to beat and it is deceptively strong; in most honest studies it is not beaten by much, and reporting a small or absent gain is the correct scientific outcome. Split evaluation by regime, since an aggregate error rate conceals that every model fails in exactly the week when forecasting matters. Use a Diebold-Mariano test rather than eyeballing error differences, so your conclusion about significance is defensible.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
