<div align="center">

# LLM-21 · Token Optimised On Vehicle Language Reasoning for Human Machine Interaction at Bounded Latency

**LLM Engineer · Research project**

[← LLM-20](LLM-20.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-22 →](LLM-22.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Embedded_Language_Models-2BB673?style=flat-square" alt="Embedded Language Models">
</p>

## 📌 Problem

Natural language interaction with a vehicle must respond within a driver’s attention window and continue to function without connectivity, on automotive grade compute that is far weaker than a data centre accelerator and thermally constrained. The open problem is achieving useful conversational and command capability within a hard token and energy budget, including the case where the request requires reasoning about the current driving context.

## 🧭 Where to start

Investigate context aware compression of the driving scene into a compact token representation, hierarchical caching of stable context, and early exit decoding under a latency deadline. Measure latency at high percentiles under thermal throttling on real automotive hardware. Report task completion against energy and token cost.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
