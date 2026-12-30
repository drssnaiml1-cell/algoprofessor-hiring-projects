<div align="center">

# DSC-28 · Transferable Remaining Useful Life Prediction across Machines with Few Observed Failures

**Data Scientist · Research project**

[← DSC-27](DSC-27.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-29 →](DSC-29.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Prognostics-2BB673?style=flat-square" alt="Prognostics">
</p>

## 📌 Problem

Predictive maintenance models require examples of failure, but a well maintained plant produces few, and each machine differs in configuration, duty cycle and environment so that pooling data across machines injects bias. The open problem is remaining useful life estimation for a machine with almost no failure history, transferring degradation knowledge from related machines while quantifying how much of the prediction is transferred rather than observed.

## 🧭 Where to start

Explore physics guided degradation representations that are more transferable than raw signal features, with hierarchical models sharing structure across machines while permitting machine specific deviation. Evaluate with strict machine wise holdout, never random splits over sensor windows. Report prediction intervals and their empirical coverage on unseen machines.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
