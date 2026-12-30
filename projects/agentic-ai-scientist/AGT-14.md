<div align="center">

# AGT-14 · Small Language Model Orchestration for Offline Capable Ambient Assistants under Strict Token and Memory Budgets

**Agentic AI Scientist · Research project**

[← AGT-13](AGT-13.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-15 →](AGT-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Large_Language_Models-2BB673?style=flat-square" alt="Large Language Models">
</p>

## 📌 Problem

Household assistants must respond within a few hundred milliseconds, work when the internet connection fails, and run on hardware costing a small fraction of a server accelerator. Large models satisfy capability but not cost, latency or offline operation, while small models fail on compositional household requests. The open problem is an orchestration scheme in which a small local model handles the majority of interactions and escalates selectively, with total token expenditure and memory footprint as first class optimisation targets rather than afterthoughts.

## 🧭 Where to start

Explore learned escalation policies conditioned on predicted local competence, aggressive conversational state compression, and speculative decoding with a local draft model. Measure end to end latency at high percentiles and offline task coverage. Report capability against monetary cost per thousand interactions.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
