<div align="center">

# PHY-22 · Safe Reinforcement Learning for Process Control with Guaranteed Constraint Satisfaction during Exploration

**Physical AI Scientist · Research project**

[← PHY-21](PHY-21.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-23 →](PHY-23.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Safe_Control-2BB673?style=flat-square" alt="Safe Control">
</p>

## 📌 Problem

Learning a control policy directly on a production process is attractive because simulators are inaccurate, but exploration on real equipment risks damage, scrap and injury. Existing safe exploration methods assume a known safe set that is rarely available in practice for a complex process. The open problem is online policy improvement on real equipment with constraint satisfaction guaranteed throughout learning under an imperfectly known model.

## 🧭 Where to start

Explore model based safe exploration with uncertainty aware backup controllers and incremental expansion of the certified safe region as evidence accumulates. Validate on a physical testbed with genuine safety constraints rather than in simulation alone. Report the rate of policy improvement against the conservatism of the safety mechanism.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
