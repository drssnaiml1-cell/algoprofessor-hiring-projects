<div align="center">

# PHY-07 · Multi-Robot Coordination Under Communication Limits

**Physical AI Scientist · Build project**

[← PHY-06](PHY-06.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-08 →](PHY-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Physical_AI-0B1F3A?style=flat-square" alt="Physical AI">
  <img src="https://img.shields.io/badge/RL-2BB673?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/Agentic_AI-E2655A?style=flat-square" alt="Agentic AI">
</p>

> 🎯 **Why it matters:** Warehouses, farms and inspection fleets all need many cheap machines to cooperate without a perfect network.

## 📌 Problem

Build a coordination system for several agents performing a shared task, such as area coverage, search or transport, and study how performance degrades as communication is restricted by range, bandwidth, latency and packet loss. Compare centralised planning, decentralised auction-based allocation and a learned multi-agent policy.

## 📡 Data

Simulation in PettingZoo or ROS 2 with Gazebo; optionally two or three small differential-drive robots or ESP32 rovers for a physical demonstration of the same protocol.

## 🛠️ Tools

Python, PettingZoo, ROS 2 with multi-robot namespaces, Gazebo, Stable-Baselines3 or a MARL library, a network emulator such as tc netem for degraded links.

## 🧭 Where to start

Communication degradation is the independent variable and must be swept rather than assumed ideal; a centralised planner is optimal with a perfect network and worthless without one, and finding the crossover is the result. Auction-based allocation is a strong, interpretable classical baseline that learned methods often fail to beat at this scale. Measure fairness of workload across agents as well as total task time, since a fast but unbalanced plan drains one robot’s battery first.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
