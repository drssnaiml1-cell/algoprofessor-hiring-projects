<div align="center">

# DSC-20 · Short-Term Electricity Load Forecasting for a Campus

**Data Scientist · Build project**

[← DSC-19](DSC-19.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-21 →](DSC-21.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Sustainability-C9A227?style=flat-square" alt="Sustainability">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Grid balancing and demand-side management both start from an accurate short-horizon load forecast.

## 📌 Problem

Forecast electricity demand for a campus or feeder at a horizon of 15 minutes to 24 hours, incorporating weather, calendar, holiday and occupancy effects. Quantify how much each exogenous input is actually worth, evaluate separately on anomalous days such as holidays and exam weeks, and produce probabilistic forecasts suitable for a scheduling decision.

## 📡 Data

POSOCO and state load dispatch centre demand data, campus or building meter data if a site provides it, ASHRAE Great Energy Predictor for building-level modelling, and IMD or open weather data as covariates.

## 🛠️ Tools

Python, LightGBM, statsforecast, a temporal convolutional network or N-BEATS in PyTorch, MAPIE or quantile regression for intervals, pandas, matplotlib.

## 🧭 Where to start

Weather is less useful than people assume at short horizons and more useful at 24 hours, so measure its contribution by horizon with an ablation. Holidays and the academic calendar dominate campus load, and a model that misses them will be accurate on average and badly wrong exactly when it matters. Probabilistic forecasts should be evaluated with pinball loss and coverage, because a scheduling decision needs the interval, not the mean.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
