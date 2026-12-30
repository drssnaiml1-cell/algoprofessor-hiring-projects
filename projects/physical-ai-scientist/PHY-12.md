<div align="center">

# PHY-12 · Low-Power Environmental Sensing Network

**Physical AI Scientist · Build project**

[← PHY-11](PHY-11.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-13 →](PHY-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/Data_Engineering-2BB673?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Sustainability-E2655A?style=flat-square" alt="Sustainability">
</p>

> 🎯 **Why it matters:** Air quality, water and noise monitoring in Indian cities is sparse because reference instruments are expensive.

## 📌 Problem

Build a low-cost sensor node and calibrate it against a reference-grade instrument, producing a corrected reading with a stated uncertainty. Address the hard parts: sensor drift over weeks, cross-sensitivity to temperature and humidity, and node-to-node variation, then build the ingestion and visualisation layer for a small network.

## 📡 Data

OpenAQ and CPCB reference station readings for colocation calibration; your own node logs collected over at least four weeks, which is the minimum to see drift.

## 🛠️ Tools

ESP32 with PMS5003, MQ-series, BME280 or SDS011 sensors, MQTT, InfluxDB or TimescaleDB, Grafana, Python with scikit-learn for the calibration model, 3D-printed or improvised enclosure.

## 🧭 Where to start

Colocation with a reference instrument is what separates a science project from a toy; arrange access early, since it determines whether this project has a result. Humidity cross-sensitivity on low-cost particulate sensors is large and systematic, and correcting for it is the main modelling contribution. Run for weeks, not days: drift is the finding, and it is invisible in a 48-hour deployment.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
