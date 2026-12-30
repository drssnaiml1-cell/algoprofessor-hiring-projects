<div align="center">

# ARC-15 · Data Engineering for Continuous Fleet Learning under Bandwidth, Cost and Regulatory Constraints

**AI Architect · Research project**

[← ARC-14](ARC-14.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-16 →](ARC-16.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Distributed_Systems-2BB673?style=flat-square" alt="Distributed Systems">
</p>

## 📌 Problem

A fleet generates far more data than can be uploaded, so the selection of what to retain determines what the system can learn, and this selection is currently governed by heuristics that systematically discard the rare events most valuable for improvement. The open problem is a principled on vehicle data selection policy that maximises expected model improvement per uploaded byte while satisfying jurisdictional data residency and privacy rules.

## 🧭 Where to start

Consider on vehicle estimation of sample informativeness through disagreement or uncertainty, coupled with budget allocation across the fleet to avoid redundant uploads of the same scenario. Evaluate downstream model improvement per byte against random and heuristic selection. Include the residency constraint as an explicit part of the optimisation.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
