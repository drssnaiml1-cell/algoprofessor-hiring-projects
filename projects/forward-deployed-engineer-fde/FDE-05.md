<div align="center">

# FDE-05 · On-Device Plant Disease Diagnosis for Low-End Phones

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-04](FDE-04.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-06 →](FDE-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Edge_AI-2BB673?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** The farmer who needs this most has a four-thousand-rupee phone and no reliable network.

## 📌 Problem

Build a plant disease classifier that runs offline on a low-end Android phone within a stated size and latency budget, and confront the field-reality gap: models trained on clean laboratory leaf images collapse on photographs taken in a field. Measure the drop, then close it with domain augmentation, field data collection, or an explicit out-of-distribution rejection path.

## 📡 Data

PlantVillage for training, PlantDoc or field imagery for realistic testing; 200–400 field photographs you collect locally with crop and condition recorded.

## 🛠️ Tools

Python, PyTorch with MobileNetV3 or EfficientNet-Lite, quantization-aware training, TensorFlow Lite or ExecuTorch, Android Studio, a real low-end device for measurement.

## 🧭 Where to start

The PlantVillage-to-field drop is the project; report both numbers side by side and resist the temptation to publish only the clean one. An out-of-distribution rejection path, where the app says it does not know rather than guessing, is worth more to a farmer than two points of accuracy, so build and measure it. Report actual on-device latency and model size on a real phone, not desktop estimates.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
