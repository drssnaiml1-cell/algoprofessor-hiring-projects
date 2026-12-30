<div align="center">

# PHY-10 · Neural Architecture Search Under Hardware Constraints

**Physical AI Scientist · Build project**

[← PHY-09](PHY-09.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-11 →](PHY-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/LLM_Optimization-C9A227?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/ML-E2655A?style=flat-square" alt="ML">
</p>

> 🎯 **Why it matters:** The right model for a device is not a scaled-down version of the cloud model; it is a different architecture.

## 📌 Problem

Search for a model architecture that maximises accuracy subject to measured hardware constraints on latency, memory and energy, using hardware-in-the-loop measurement rather than proxy metrics such as parameter count or FLOPs. Show how the resulting Pareto front differs from the one a proxy metric would have produced, which is the point of the project.

## 📡 Data

Any compact vision or audio task: CIFAR-10, Speech Commands, or MLPerf Tiny benchmark tasks which come with reference hardware targets.

## 🛠️ Tools

Python, PyTorch, a simple evolutionary or random search over a constrained space, ONNX and TFLite export, a target device (Raspberry Pi, ESP32 or an Android phone), automated measurement harness.

## 🧭 Where to start

FLOPs correlate poorly with latency on real hardware because memory movement and operator support dominate, and demonstrating that divergence on your own device is the cleanest result available. Keep the search space small and the measurement loop automated; a hundred honestly measured candidates beat ten thousand estimated ones. Report the search’s own compute cost, since a search that costs more than hand-designing three models is not a contribution.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
