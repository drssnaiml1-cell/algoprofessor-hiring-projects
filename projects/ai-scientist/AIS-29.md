<div align="center">

# AIS-29 · Few Shot Visual Defect Detection for High Mix Low Volume Production with Zero Defect Escape

**AI Scientist · Research project**

[← AIS-28](AIS-28.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-30 →](AIS-30.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Anomaly_Detection-2BB673?style=flat-square" alt="Anomaly Detection">
</p>

## 📌 Problem

High mix production introduces new part variants continuously, and each variant has few or no defective examples, while the tolerance for escaped defects in safety relevant components is effectively zero. Supervised detectors cannot be trained per variant and general anomaly detectors produce false rejections that halt production. The open problem is defect detection for a newly introduced variant with only nominal examples, achieving zero escape at a false rejection rate the line can absorb.

## 🧭 Where to start

Investigate normality modelling with explicit handling of legitimate process variation, combined with a decision framework where uncertain cases route to human inspection at a controlled rate. Evaluate across variants held out entirely from training. Report escape rate and inspection load jointly, since either alone is meaningless.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
