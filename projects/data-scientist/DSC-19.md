<div align="center">

# DSC-19 · Hierarchical Forecasting That Reconciles

**Data Scientist · Build project**

[← DSC-18](DSC-18.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-20 →](DSC-20.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Forecasts at every level of a business must add up, and naive bottom-up forecasting produces an incoherent plan.

## 📌 Problem

Forecast a hierarchical series, such as sales by product within store within region, and apply reconciliation methods so that forecasts are coherent across the hierarchy. Compare bottom-up, top-down, middle-out and optimal reconciliation (MinT), and measure accuracy at every level, since methods differ in where they help and where they hurt.

## 📡 Data

M5 which is natively hierarchical across 12 aggregation levels, Favorita, or an electricity demand hierarchy by state and region from Indian grid data.

## 🛠️ Tools

Python, hierarchicalforecast and statsforecast from Nixtla, LightGBM for base forecasts, numpy for the reconciliation algebra, pandas.

## 🧭 Where to start

Implement the reconciliation projection yourself once in numpy, because the matrix algebra is where the understanding lives and the library hides it. Report accuracy at every level; top-down helps aggregates and destroys bottom-level accuracy, and the aggregate-only report conceals that. Intermittent demand at the lowest level requires appropriate methods and appropriate metrics, since mean absolute percentage error is undefined when sales are zero.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
