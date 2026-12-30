<div align="center">

# PHY-05 · Visual Language Navigation in an Indoor Environment

**Physical AI Scientist · Build project**

[← PHY-04](PHY-04.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-06 →](PHY-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Physical_AI-0B1F3A?style=flat-square" alt="Physical AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/RL-E2655A?style=flat-square" alt="RL">
</p>

> 🎯 **Why it matters:** Instructing a machine in words to go somewhere is the natural interface for every service robot.

## 📌 Problem

Build an agent that follows a natural language instruction to navigate an indoor environment using visual observation, and evaluate it on instructions of increasing complexity, from single landmarks to multi-step routes with spatial relations. Analyse failure modes by instruction type rather than reporting a single success rate.

## 📡 Data

R2R and RxR in the Matterport3D simulator, or Habitat with HM3D scenes; optionally a small real deployment on a wheeled robot in a building corridor with hand-written instructions.

## 🛠️ Tools

Python, Habitat-Sim or Matterport3D simulator, a vision-language model for grounding, PyTorch, ROS 2 if deploying physically, matplotlib for trajectory plots.

## 🧭 Where to start

Break results down by instruction type: landmark reference, ordinal instruction, spatial relation and negation, because the aggregate success rate hides that the agent handles one class well and another not at all. Success weighted by path length matters more than raw success, since an agent that wanders into the right room is not navigating. Plot failed trajectories; the pattern in them is where your analysis comes from.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
