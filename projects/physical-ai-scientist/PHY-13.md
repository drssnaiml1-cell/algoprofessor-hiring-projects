<div align="center">

# PHY-13 · Building Energy Optimisation with Safe Control

**Physical AI Scientist · Build project**

[← PHY-12](PHY-12.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-14 →](PHY-14.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/Sustainability-2BB673?style=flat-square" alt="Sustainability">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/Physical_AI-E2655A?style=flat-square" alt="Physical AI">
</p>

> 🎯 **Why it matters:** Buildings consume a large share of electricity and their control systems are mostly thermostats from the previous century.

## 📌 Problem

Develop a control policy for building heating, cooling or ventilation that reduces energy use while respecting comfort constraints as hard limits rather than soft penalties. Use a simulator, compare rule-based control, model predictive control and reinforcement learning, and report energy saved, comfort violations and the sample efficiency of each approach.

## 📡 Data

Sinergym or CityLearn building simulation environments with EnergyPlus; ASHRAE building data for model calibration to realistic Indian climate zones.

## 🛠️ Tools

Python, Sinergym or CityLearn, EnergyPlus, Stable-Baselines3, do-mpc or cvxpy for model predictive control, pandas, matplotlib.

## 🧭 Where to start

Comfort constraints must be hard, because a policy that saves 30 per cent of energy by letting a room reach 33 degrees is not a solution and a soft penalty will let it happen. Model predictive control with a decent thermal model is a strong, interpretable and sample-efficient baseline that reinforcement learning often fails to beat within any realistic training budget. Report sample efficiency honestly: a policy needing ten simulated years is not deployable in a building that cannot be experimented on.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
