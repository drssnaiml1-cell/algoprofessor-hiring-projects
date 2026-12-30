<div align="center">

# PHY-16 · Latency Aware Hierarchical Reinforcement Learning for Whole Building Thermal Comfort and Energy Cost

**Physical AI Scientist · Research project**

[← PHY-15](PHY-15.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-17 →](PHY-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Control-2BB673?style=flat-square" alt="Control">
</p>

## 📌 Problem

Building control agents that optimise energy cost frequently produce comfort violations that occupants resolve by overriding the system, which destroys the learned policy’s assumptions. The physical system has slow thermal dynamics while occupant behaviour and price signals change quickly, creating a multi timescale control problem that flat agents handle poorly. The open problem is a hierarchical controller that respects thermal inertia at the slow layer and occupant response at the fast layer, with an explicit model of override behaviour as part of the environment.

## 🧭 Where to start

Consider a hierarchical agent with a model based slow layer trained on building physics and a model free fast layer, treating occupant override as a costly signal that the policy must learn to avoid. Validate on a calibrated building simulator and then on a real building over a heating or cooling season. Report override frequency alongside energy savings.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
