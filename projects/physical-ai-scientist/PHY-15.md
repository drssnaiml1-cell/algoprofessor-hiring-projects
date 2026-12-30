<div align="center">

# PHY-15 · Continual Personalisation of Ambient Activity Recognition without Cloud Retraining or Catastrophic Forgetting

**Physical AI Scientist · Research project**

[← PHY-14](PHY-14.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-16 →](PHY-16.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Deep_Learning-0B1F3A?style=flat-square" alt="Deep Learning">
  <img src="https://img.shields.io/badge/On_Device_Learning-2BB673?style=flat-square" alt="On Device Learning">
</p>

## 📌 Problem

Activity recognition in the home degrades as residents change habits, furniture moves and new devices are installed, yet retraining in the cloud requires exporting intimate sensor data and on device retraining is limited by memory and energy. Naive on device updates cause catastrophic forgetting of activities that occur rarely but matter most, such as a fall. The open problem is on device continual adaptation with a guarantee that rare safety relevant classes are not degraded by adaptation to common classes.

## 🧭 Where to start

Explore memory bounded continual learning with class conditional replay of compressed exemplars and a protection mechanism for designated safety classes. Evaluate over a multi month deployment with genuine environmental change rather than simulated drift. Report retention of safety class recall as the primary constraint.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
