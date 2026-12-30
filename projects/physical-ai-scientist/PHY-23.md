<div align="center">

# PHY-23 · Reinforcement Learning for Distributed Energy Resource Coordination with Grid Code Compliance

**Physical AI Scientist · Research project**

[← PHY-22](PHY-22.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-24 →](PHY-24.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Distributed_Control-2BB673?style=flat-square" alt="Distributed Control">
</p>

## 📌 Problem

Coordinating thousands of distributed batteries, electric vehicles and flexible loads is a natural multi agent control problem, but any policy deployed on real assets must comply with grid codes concerning voltage, frequency and reverse power flow at all times, not on average. The open problem is a scalable coordination policy with hard compliance guarantees that degrade gracefully when communication with a subset of assets is lost.

## 🧭 Where to start

Explore multi agent learning with a safety layer derived from network physics, plus explicit handling of communication loss through local fallback behaviours. Evaluate on a realistic distribution feeder model with measured load and generation profiles. Report compliance violations, which must be zero, alongside economic benefit.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
