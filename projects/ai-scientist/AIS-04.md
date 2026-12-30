<div align="center">

# AIS-04 · Video Understanding Under Edge Constraints

**AI Scientist · Build project**

[← AIS-03](AIS-03.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-05 →](AIS-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Edge_AI-C9A227?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Camera deployments are everywhere and backhaul bandwidth is the binding constraint, so intelligence must sit at the edge.

## 📌 Problem

Build a video understanding pipeline for a specific event class, such as a safety violation, a fall, a queue forming, or unattended baggage, that runs in real time on a CPU-only or low-power edge device. Compare a frame-sampled image classifier, a lightweight temporal model and a full video transformer on accuracy, latency, power and false-alarm rate per hour, which is the metric operators actually care about.

## 📡 Data

UCF-101 or HMDB-51 for action baselines; UCSD Anomaly or Avenue for surveillance anomalies; a short self-recorded set with consent for the deployment scenario.

## 🛠️ Tools

Python, PyTorch, MoViNet or X3D or a MobileNet plus temporal pooling, ONNX Runtime or OpenVINO, Raspberry Pi 4/5 or Jetson Nano if available, otherwise a throttled CPU container with documented limits.

## 🧭 Where to start

False alarms, not accuracy, decide whether such a system is kept or switched off, so measure false alarms per hour of continuous footage and tune the operating point to that. Temporal context is often cheaper than it looks: sampling three frames and pooling beats a full video transformer per unit of compute on many event classes. If you record people, get written consent and say so in the README.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
