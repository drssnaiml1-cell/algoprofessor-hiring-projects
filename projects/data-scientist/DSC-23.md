<div align="center">

# DSC-23 · Causal Graph Discovery for Cross Market Contagion under Latent Confounding

**Data Scientist · Research project**

[← DSC-22](DSC-22.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-24 →](DSC-24.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Causal_Inference-2BB673?style=flat-square" alt="Causal Inference">
  <img src="https://img.shields.io/badge/Graph_Learning-C9A227?style=flat-square" alt="Graph Learning">
</p>

## 📌 Problem

Correlation based contagion measures cannot distinguish a genuine transmission channel between markets from a common exogenous driver, which leads risk systems to hedge the wrong exposures during stress episodes. Causal discovery methods that assume no latent confounders are inapplicable because macroeconomic drivers are systematically unobserved. The open problem is the recovery of a time varying causal graph over asset classes and geographies that remains identifiable in the presence of latent common causes and that updates fast enough to be operationally useful during a crisis.

## 🧭 Where to start

Investigate constraint based discovery admitting latent variables, extended to a regime switching temporal setting, with stability selection to control false discoveries. Validate against known historical transmission episodes and against synthetic data with a planted ground truth graph. Quantify the hedging benefit of the recovered graph relative to a correlation baseline.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
