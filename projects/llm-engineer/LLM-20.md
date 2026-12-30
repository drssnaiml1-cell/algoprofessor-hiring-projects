<div align="center">

# LLM-20 · Token Optimised Edge Deployment of Language Model Advisory Agents under Intermittent Connectivity

**LLM Engineer · Research project**

[← LLM-19](LLM-19.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-21 →](LLM-21.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Edge_Computing-2BB673?style=flat-square" alt="Edge Computing">
</p>

## 📌 Problem

Advisory agents must operate where connectivity is intermittent and data cost is a real constraint for the user. Sending full context to a remote model on every query is unaffordable, while a purely local small model lacks the required knowledge. The open problem is a partitioning strategy that decides which queries can be resolved locally, what minimal context must be transmitted when escalation is required, and how to maintain conversational coherence across an intermittent link.

## 🧭 Where to start

Investigate learned routing between a local model and a remote model with context compression on the uplink, and cached semantic state that survives disconnection. Evaluate under measured rural network traces. Report advisory quality against total bytes and tokens transmitted per resolved query.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
