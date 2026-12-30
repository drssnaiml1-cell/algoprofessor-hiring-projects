<div align="center">

# PHY-03 · Livestock and Yield Monitoring from Low-Cost Sensors

**Physical AI Scientist · Build project**

[← PHY-02](PHY-02.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-04 →](PHY-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Data_Engineering-C9A227?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Physical_AI-E2655A?style=flat-square" alt="Physical AI">
</p>

> 🎯 **Why it matters:** Rural asset financing needs verification, and verification needs cheap sensing rather than expensive surveys.

## 📌 Problem

Build a monitoring system from inexpensive sensors, such as a camera for livestock counting and body condition, or environmental sensors for a storage or dairy chain, that produces a verifiable record. Evaluate counting or estimation accuracy against manual ground truth, quantify sensor failure and drift, and handle the realistic case of intermittent connectivity.

## 📡 Data

Self-collected imagery or sensor logs with manual ground truth, plus LILA BC camera-trap collections or open livestock datasets for pretraining. The collection protocol and the ground-truth process are part of what we review.

## 🛠️ Tools

Python, YOLO or a counting-by-density model, ESP32 or Raspberry Pi with DHT and MQ sensors, MQTT, SQLite with a store-and-forward sync layer, Grafana.

## 🧭 Where to start

Intermittent connectivity is a design requirement, not an inconvenience: build store-and-forward from the start and test it by physically disconnecting the device. Sensor drift over weeks is real and will show up in your logs if you run long enough, so run long enough. Ground truth is laborious and non-negotiable; count by hand, record who counted, and report the agreement between two human counts as your accuracy ceiling.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
