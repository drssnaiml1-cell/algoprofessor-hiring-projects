<div align="center">

# DSC-12 · Fairness Across Conflicting Definitions

**Data Scientist · Build project**

[← DSC-11](DSC-11.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-13 →](DSC-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Trustworthy_AI-0B1F3A?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** There is no single definition of fairness, and pretending otherwise is how teams ship unfair systems with a clean conscience.

## 📌 Problem

Take one consequential decision task and measure it against several formal fairness criteria: demographic parity, equalised odds, predictive parity and calibration within groups. Demonstrate empirically that satisfying some of them simultaneously is impossible when base rates differ, implement two mitigations at different pipeline stages, and report the accuracy and fairness trade-off of each.

## 📡 Data

COMPAS recidivism as the canonical conflicting-criteria case, Adult income, and a hiring or lending dataset for a second domain.

## 🛠️ Tools

Python, fairlearn, AIF360, scikit-learn, matplotlib for the trade-off frontiers, statsmodels.

## 🧭 Where to start

The impossibility result is not a theoretical aside, it is the project’s spine: show it numerically on your own data so that the trade-off becomes concrete rather than quoted. Preprocessing, in-processing and post-processing mitigations behave very differently and the post-processing approach often wins on the metric while being hardest to defend ethically, which is worth discussing. State who is harmed by each choice; a fairness report without a named stakeholder is an arithmetic exercise.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
