<div align="center">

# PHY-06 · Predictive Maintenance from Vibration and Acoustic Signatures

**Physical AI Scientist · Build project**

[← PHY-05](PHY-05.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-07 →](PHY-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Physical_AI-0B1F3A?style=flat-square" alt="Physical AI">
  <img src="https://img.shields.io/badge/Time_Series-2BB673?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Edge_AI-E2655A?style=flat-square" alt="Edge AI">
</p>

> 🎯 **Why it matters:** Unplanned downtime is the largest controllable cost in manufacturing, and the sensors needed are cheap.

## 📌 Problem

Build a fault detection and remaining-useful-life model from vibration or acoustic signals on rotating machinery, and confront the realistic difficulty that failures are rare and most available data is healthy. Compare supervised, semi-supervised and purely unsupervised anomaly detection, and evaluate with a lead-time metric that reflects whether maintenance could actually have been scheduled.

## 📡 Data

NASA bearing and turbofan degradation datasets, AI4I 2020, MIMII machine sound, or your own recordings from a motor or fan with induced imbalance.

## 🛠️ Tools

Python, scipy and librosa for spectral features, PyOD, scikit-learn, a 1D CNN or autoencoder in PyTorch, an accelerometer or microphone with an ESP32 for the self-collected variant.

## 🧭 Where to start

Spectral feature engineering, envelope analysis and order tracking still outperform deep models on small bearing datasets, so build the classical pipeline as your baseline and be ready to report that it wins. Remaining-useful-life is only meaningful with a stated maintenance lead time; evaluate against that threshold rather than against regression error. Inducing a fault yourself, by adding mass to a fan blade, produces a tiny but genuinely real dataset that is worth more than another public benchmark.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
