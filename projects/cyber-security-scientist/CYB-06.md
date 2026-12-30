<div align="center">

# CYB-06 · Adversarially Robust Fraud Detection for High Frequency Payment Streams with Concept Drift

**Cyber Security Scientist · Research project**

[← CYB-05](CYB-05.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-07 →](CYB-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Cyber_Security-0B1F3A?style=flat-square" alt="Cyber Security">
  <img src="https://img.shields.io/badge/Streaming_Machine_Learning-2BB673?style=flat-square" alt="Streaming Machine Learning">
</p>

## 📌 Problem

Payment fraud detectors face an adversary that observes rejection decisions and adapts, producing a drift that is strategic rather than natural. Detectors that adapt to drift can be deliberately poisoned by an adversary who feeds benign patterns to shift the decision boundary before attacking. The open problem is a streaming detector that distinguishes strategic drift from natural drift and that bounds the damage an adaptive adversary can inflict on the model through its own feedback loop.

## 🧭 Where to start

Consider a game theoretic formulation in which the update rule is itself the strategy, with robust aggregation of feedback and delayed label handling since fraud labels arrive weeks late. Evaluate against a simulated adaptive adversary rather than only against replayed historical fraud. Report cost weighted metrics reflecting the asymmetry between false positives and missed fraud.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
