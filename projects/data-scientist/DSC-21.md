<div align="center">

# DSC-21 · Solar Generation Forecasting with Sky Imagery

**Data Scientist · Build project**

[← DSC-20](DSC-20.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-22 →](DSC-22.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Sustainability-E2655A?style=flat-square" alt="Sustainability">
</p>

> 🎯 **Why it matters:** Intermittency is the barrier to renewable penetration, and the horizon that matters is minutes, not days.

## 📌 Problem

Forecast photovoltaic output at horizons of 5 to 60 minutes by combining a ground-based sky camera with satellite data and numerical weather prediction. Evaluate specifically on ramp events, the sudden output changes caused by passing cloud, since those are what destabilise a grid and what average error metrics completely conceal.

## 📡 Data

NREL solar measurement stations with colocated sky imagery, Open Climate Fix datasets including satellite and PV output, and a local installation’s generation data if you have access to one.

## 🛠️ Tools

Python, PyTorch with a convolutional or video model for the sky camera, optical flow for cloud motion, xarray for satellite data, LightGBM for the fusion model, pandas.

## 🧭 Where to start

Persistence, forecasting that the next five minutes resemble the last five, is a genuinely hard baseline at short horizons and must anchor your results. Optical flow cloud advection is a strong classical method that deep models struggle to beat at the shortest horizons, so include it. Define ramp events precisely and report ramp detection separately, since that is the operationally meaningful metric and it is where your model will either earn its place or not.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
