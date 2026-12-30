<div align="center">

# DSC-10 · Drift Detection That Alerts Only When It Matters

**Data Scientist · Build project**

[← DSC-09](DSC-09.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-11 →](DSC-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/MLOps-0B1F3A?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Models decay silently, and most drift monitors are switched off because they cry wolf.

## 📌 Problem

Build a monitoring system that detects data and concept drift in a deployed model and distinguishes harmless input shift from shift that actually degrades performance. Compare statistical detectors (KS, PSI, MMD) against a performance-estimation approach that predicts accuracy without labels, and evaluate both on precision of alerts and on lead time before measurable degradation.

## 📡 Data

A dataset with real temporal shift: WILDS distribution-shift benchmarks, IEEE-CIS fraud over time, or air quality and demand data spanning a disruption such as a seasonal or policy change.

## 🛠️ Tools

Python, Evidently or NannyML, river for streaming detectors, scikit-learn, MLflow for model registry, Grafana for the dashboard, Docker.

## 🧭 Where to start

Input drift and performance drift are different things, and conflating them is why monitors get muted; measure the correlation between your detector firing and actual accuracy falling, and report it. Confidence-based performance estimation without labels is the genuinely useful capability here, because labels arrive late or never. Report alert precision and the false alarm rate per month, which is the number that decides whether an operations team keeps the monitor on.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
