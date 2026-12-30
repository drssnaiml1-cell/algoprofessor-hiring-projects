<div align="center">

# PHY-04 · Crossing the Simulation-to-Reality Gap

**Physical AI Scientist · Build project**

[← PHY-03](PHY-03.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-05 →](PHY-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Physical_AI-0B1F3A?style=flat-square" alt="Physical AI">
  <img src="https://img.shields.io/badge/RL-2BB673?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/DL-E2655A?style=flat-square" alt="DL">
</p>

> 🎯 **Why it matters:** Robotics learning is cheap in simulation and expensive in reality, and the gap between them is where the field actually lives.

## 📌 Problem

Train a control policy in simulation and transfer it to a physical system, measuring the performance gap and then closing it with domain randomisation, system identification or a small amount of real-world fine-tuning. Quantify how much each technique contributes, and characterise what specifically differs between your simulator and your hardware.

## 📡 Data

Simulation in MuJoCo, PyBullet or Isaac Gym; physical target a low-cost robot arm, a differential-drive rover or an inverted pendulum built from a servo kit. If no hardware is available, substitute a second simulator with different physics parameters as the reality proxy and state the substitution.

## 🛠️ Tools

Python, Gymnasium, MuJoCo or PyBullet, Stable-Baselines3, ROS 2 for the hardware interface, an Arduino or ESP32 for low-level control, a camera for state estimation.

## 🧭 Where to start

Measure the gap before attempting to close it, with the same policy and the same metric in both settings; most projects skip this and lose their own result. Domain randomisation over the wrong parameters achieves nothing, so identify which physical parameters your policy is actually sensitive to by ablation, then randomise those. Latency between the control loop and the hardware is an underestimated source of the gap and is worth measuring directly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
