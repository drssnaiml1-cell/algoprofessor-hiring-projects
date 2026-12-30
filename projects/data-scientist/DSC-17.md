<div align="center">

# DSC-17 · Anomaly Detection on Multivariate Telemetry

**Data Scientist · Build project**

[← DSC-16](DSC-16.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-18 →](DSC-18.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Time_Series-0B1F3A?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/MLOps-C9A227?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Everything that runs emits telemetry, and almost nobody can tell a real incident from noise automatically.

## 📌 Problem

Build anomaly detection over multivariate system or industrial telemetry and evaluate it with metrics appropriate to time series, not point classification. Address the standard methodological flaw in this literature, point-adjusted evaluation, which makes trivial detectors look excellent, and report both adjusted and unadjusted scores so the difference is visible.

## 📡 Data

AIOps KPI datasets, SWaT and WADI industrial control datasets (on request), NAB, or server metrics you generate with injected incidents.

## 🛠️ Tools

Python, PyOD, Merlion or TODS, an LSTM autoencoder and a transformer detector in PyTorch, river for streaming, matplotlib.

## 🧭 Where to start

Point-adjusted F1 is the scandal of this subfield: a detector that fires randomly once inside each anomaly window scores near-perfectly under it. Demonstrate that with a random baseline, then report unadjusted range-based metrics as your real results. Alert fatigue is the operational failure mode, so report alerts per day at your chosen threshold and ask whether a human could plausibly triage them.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
