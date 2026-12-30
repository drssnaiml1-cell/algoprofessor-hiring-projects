<div align="center">

# AIS-14 · Uncertainty Quantification That Can Be Trusted

**AI Scientist · Build project**

[← AIS-13](AIS-13.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-15 →](AIS-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Trustworthy_AI-0B1F3A?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** A model that knows when it does not know is the precondition for autonomy in any consequential setting.

## 📌 Problem

Compare uncertainty quantification methods, including softmax confidence, temperature scaling, deep ensembles, Monte Carlo dropout and conformal prediction, on calibration, on out-of-distribution detection and on the operational selective-prediction curve. Show which methods retain calibration under distribution shift, which is where most of them fail.

## 📡 Data

An in-distribution dataset and a deliberately shifted version: CIFAR-10 with CIFAR-10-C corruptions, or a tabular task split by time or region. Add a genuinely out-of-distribution set for the detection evaluation.

## 🛠️ Tools

Python, PyTorch, MAPIE or a hand-written conformal implementation, netcal for calibration metrics, scikit-learn, matplotlib for reliability diagrams and risk-coverage curves.

## 🧭 Where to start

Conformal prediction gives a distribution-free coverage guarantee, but only under exchangeability, and the interesting experiment is showing exactly how that guarantee degrades under shift. Deep ensembles remain the strongest practical baseline and are often omitted because they are expensive, so include them and report the cost. Risk-coverage curves translate the whole analysis into an operational decision about when to defer to a human.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
