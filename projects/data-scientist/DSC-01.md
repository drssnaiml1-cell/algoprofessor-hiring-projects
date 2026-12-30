<div align="center">

# DSC-01 · Wearable Signal Screening with Calibrated Risk

**Data Scientist · Build project**

[All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-02 →](DSC-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/DL-0B1F3A?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Time_Series-C9A227?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/Trustworthy_AI-E2655A?style=flat-square" alt="Trustworthy AI">
</p>

> 🎯 **Why it matters:** A billion phones and watches are already collecting the signal; the missing piece is a screening output a clinician trusts.

## 📌 Problem

Build a screening model over a physiological time series, such as single-lead ECG for arrhythmia or PPG for atrial fibrillation, that outputs a calibrated probability rather than a label. Evaluate with precision at clinically chosen recall, with calibration curves and with a cost analysis of false positives in a screening population where prevalence is low.

## 📡 Data

PhysioNet/CinC 2017 single-lead ECG, PTB-XL 12-lead with rich labels, or MIT-BIH Arrhythmia. Reweight the test distribution to realistic screening prevalence, which changes every conclusion.

## 🛠️ Tools

Python, PyTorch, 1D CNN and a small transformer, wfdb and neurokit2 for signal processing, scikit-learn calibration tools, imbalanced-learn.

## 🧭 Where to start

Prevalence is the trap: a model with 95 per cent sensitivity and 95 per cent specificity generates mostly false positives when the condition affects one person in two hundred, and showing that arithmetic honestly is more valuable than another percentage point of AUC. Calibrate with temperature scaling or isotonic regression on a held-out split and show the before-and-after reliability diagram. Signal quality rejection is a legitimate and necessary output class.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
