<div align="center">

# AIS-07 · Federated Learning Across Simulated Hospitals

**AI Scientist · Build project**

[← AIS-06](AIS-06.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-08 →](AIS-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/ML-0B1F3A?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Systems-E2655A?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** Clinical data cannot leave the hospital, so the model must travel instead; this is the structural constraint of health AI.

## 📌 Problem

Simulate several hospitals with non-identically distributed data and train a shared model without centralising any images. Compare FedAvg, FedProx and a personalised variant against centralised training and against each site training alone. Quantify the cost of privacy: the accuracy gap to centralised training, the communication volume, and the effect of adding differential privacy noise.

## 📡 Data

Partition a public dataset by a realistic shift axis rather than at random: CheXpert or NIH ChestX-ray14 split by scanner or by patient demographic, or CAMELYON17 which is natively multi-centre.

## 🛠️ Tools

Python, Flower or NVIDIA FLARE, PyTorch, Opacus for differential privacy, Docker Compose to run clients as separate processes, matplotlib.

## 🧭 Where to start

Partition by a real shift, never randomly; random partitions make federated learning look effortless and teach nothing. Run the alone-baseline for every site, because the honest question a hospital asks is whether federation beats what it can do by itself, and for large sites it sometimes does not. Report communication in megabytes per round, since bandwidth is a genuine deployment constraint in district hospitals.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
