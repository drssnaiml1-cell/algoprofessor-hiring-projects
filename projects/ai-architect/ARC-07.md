<div align="center">

# ARC-07 · Carbon and Cost Accounting for the Model Lifecycle

**AI Architect · Build project**

[← ARC-06](ARC-06.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-08 →](ARC-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/MLOps-0B1F3A?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Sustainability-2BB673?style=flat-square" alt="Sustainability">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Compute budgets and emissions budgets are both tightening, and almost nobody measures either at project level.

## 📌 Problem

Instrument a full model lifecycle, from data preparation through hyperparameter search, training, evaluation and serving, and account for the energy, emissions and rupee cost of each stage. Then find the reductions that do not cost accuracy: early stopping, smarter search, mixed precision, a smaller model, region selection, and report the savings.

## 📡 Data

Any training workload you run; use published grid-region carbon intensity factors from Electricity Maps or the Central Electricity Authority for India, and measured power draw from your own hardware.

## 🛠️ Tools

Python, CodeCarbon or experiment-impact-tracker, NVIDIA SMI power sampling, MLflow, pandas, matplotlib.

## 🧭 Where to start

Hyperparameter search usually dwarfs the final training run in total cost, and quantifying that ratio on your own project is the most surprising and most actionable number you will produce. Serving overtakes training for anything with real traffic, so project it over a plausible request volume rather than stopping at training. Be careful with emissions factors and state your assumptions, because the uncertainty is large and overstated precision undermines the work.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
