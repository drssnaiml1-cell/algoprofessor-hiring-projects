<div align="center">

# DSC-05 · Market Price Forecasting with Honest Uncertainty

**Data Scientist · Build project**

[← DSC-04](DSC-04.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-06 →](DSC-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** A farmer’s decision of when and where to sell is worth more than any yield improvement available to them.

## 📌 Problem

Forecast mandi commodity prices at a horizon useful for a selling decision, producing prediction intervals rather than point forecasts. Benchmark against seasonal naive and ARIMA baselines, evaluate with pinball loss and interval coverage, and analyse which markets and commodities are genuinely predictable and which are not.

## 📡 Data

Agmarknet daily mandi arrivals and prices across commodities and markets, available through data.gov.in APIs; IMD rainfall and the national commodity sowing data as covariates.

## 🛠️ Tools

Python, statsmodels for ARIMA, Prophet, LightGBM with lag features, NeuralProphet or a small temporal model, conformal prediction via MAPIE, pandas.

## 🧭 Where to start

Seasonal naive is the baseline that humbles most forecasting projects, and a model that does not beat it has no result; establish it first. Agmarknet data is missing and irregular in ways that will shape your entire pipeline, so profile the gaps before modelling. Interval coverage is the deliverable: a 90 per cent interval that contains the truth 60 per cent of the time is worse than useless to someone deciding whether to hold their crop.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
