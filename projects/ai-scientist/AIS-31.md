<div align="center">

# AIS-31 · Reinforcement Learning for Multi Echelon Inventory Control with Non Stationary Lead Times and Disruption

**AI Scientist · Research project**

[← AIS-30](AIS-30.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-32 →](AIS-32.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Operations_Research-2BB673?style=flat-square" alt="Operations Research">
</p>

## 📌 Problem

Classical inventory policies assume stable lead time distributions, an assumption invalidated by port congestion, geopolitical disruption and supplier failure. Learned policies adapt but are trained on historical disruption patterns that will not repeat in the same form. The open problem is a multi echelon policy that is robust to disruption structures absent from the training distribution, with a service level guarantee that survives distribution shift.

## 🧭 Where to start

Investigate distributionally robust reinforcement learning over lead time distributions, with an adversarial disruption generator during training. Evaluate on held out historical disruptions and on synthetic disruptions of novel structure. Report worst case service level rather than average, since the tail is the operational concern.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
