<div align="center">

# AIS-19 · Regime Aware Meta Learning for Non Stationary Limit Order Book Prediction

**AI Scientist · Research project**

[← AIS-18](AIS-18.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-20 →](AIS-20.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Time_Series-2BB673?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/Domain_Adaptation-C9A227?style=flat-square" alt="Domain Adaptation">
</p>

## 📌 Problem

Predictive models trained on limit order book data degrade sharply when the market transitions between volatility regimes, because the conditional distribution linking order flow imbalance to short horizon returns changes discontinuously. Existing approaches either retrain periodically, which lags the transition, or use a fixed ensemble, which dilutes performance within any single regime. The open problem is the design of a model that detects an unlabelled regime transition from microstructure signals alone and adapts its parameters within a small number of ticks, while providing a statistical guarantee that adaptation does not overfit to transient noise.

## 🧭 Where to start

Consider combining online change point detection over microstructure statistics with a gradient based meta learning objective in which each regime is treated as a task. Evaluate whether the meta initialisation adapts faster than fine tuning under matched compute. Report performance conditioned on regime type rather than aggregated, and include transaction cost and market impact in the profitability metric.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
