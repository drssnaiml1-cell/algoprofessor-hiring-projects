<div align="center">

# AGT-09 · Token Budgeted Multi Agent Language Model Reasoning for Real Time Financial News Arbitrage

**Agentic AI Scientist · Research project**

[← AGT-08](AGT-08.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-10 →](AGT-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Large_Language_Models-0B1F3A?style=flat-square" alt="Large Language Models">
  <img src="https://img.shields.io/badge/Token_Optimisation-2BB673?style=flat-square" alt="Token Optimisation">
</p>

## 📌 Problem

Language model pipelines that read financial news and produce trading signals face a hard tradeoff. Deeper reasoning chains and multi agent debate improve signal quality but consume tokens and wall clock time, and in news driven trading the alpha decays within seconds. The open problem is the design of an adaptive reasoning controller that allocates a strict token budget across candidate news items and reasoning depths, learning from realised profit and loss which items deserve expensive reasoning and which can be resolved by a cheap classifier.

## 🧭 Where to start

Formulate the allocation as a budgeted bandit or knapsack problem where the reward is realised alpha net of latency decay, and the cost is measured tokens. Investigate early exit criteria based on inter agent agreement entropy. Report the full Pareto frontier of profit against total token spend rather than a single operating point.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
