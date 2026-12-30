<div align="center">

# PHY-02 · Traffic Signal Control That Survives a Reality Check

**Physical AI Scientist · Build project**

[← PHY-01](PHY-01.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-03 →](PHY-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/Physical_AI-E2655A?style=flat-square" alt="Physical AI">
</p>

> 🎯 **Why it matters:** Urban congestion is a trillion-rupee problem and signal timing is the cheapest lever available to a city.

## 📌 Problem

Train a reinforcement learning controller for a network of traffic signals in a microsimulator and then stress it: sensor noise, a failed detector, an unseen demand pattern, and a mismatch between the simulator’s assumptions and reality. Compare against fixed-time and actuated control, and report whether the learned advantage survives each perturbation.

## 📡 Data

SUMO with the sumo-rl environment; real network geometry from OpenStreetMap for an Indian junction cluster; demand profiles calibrated against any available city traffic study.

## 🛠️ Tools

Python, SUMO and TraCI, sumo-rl, Stable-Baselines3 or CleanRL, PettingZoo for the multi-agent setting, pandas, matplotlib.

## 🧭 Where to start

Everyone trains a controller that beats fixed-time in the simulator it was trained in; almost nobody tests the perturbations, which is why this project is worth doing. Mixed traffic with two-wheelers and lane indiscipline breaks the standard car-following assumptions of the simulator, and acknowledging that limitation honestly is part of the work. Report queue length and worst-case waiting time, not only average delay, because a policy that starves a side road looks excellent on the average.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
