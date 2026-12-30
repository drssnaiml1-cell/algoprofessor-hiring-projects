<div align="center">

# PHY-09 · Keyword Spotting Under a Hundred Kilobytes

**Physical AI Scientist · Build project**

[← PHY-08](PHY-08.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-10 →](PHY-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/LLM_Optimization-C9A227?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/Physical_AI-E2655A?style=flat-square" alt="Physical AI">
</p>

> 🎯 **Why it matters:** Always-on voice triggers must run on a microcontroller at milliwatts, which is a different engineering discipline from cloud AI.

## 📌 Problem

Build an always-on keyword spotter for a custom wake word in an Indian language that runs on a microcontroller within a hard budget of roughly 100 KB of flash and 50 KB of RAM. Report accuracy, false accepts per hour of continuous background audio, latency and measured current draw, and show the full compression path from the floating-point model to the deployed one.

## 📡 Data

Google Speech Commands for the method, plus 500–1,000 utterances of your custom wake word recorded by at least 15 consented speakers, with background noise recorded in the actual deployment environment.

## 🛠️ Tools

Python, TensorFlow Lite for Microcontrollers or Edge Impulse, a depthwise-separable CNN, quantization-aware training to INT8, Arduino Nano 33 BLE Sense or ESP32-S3, a multimeter or power profiler for current measurement.

## 🧭 Where to start

False accepts per hour on real background audio, not accuracy on a test set, is the metric that determines whether the device is tolerable to live with; collect hours of genuine ambient recording to measure it. Negative data, speech that is not the wake word, matters more than positive data beyond a few hundred samples. Measure current draw on the real board; estimated figures are routinely wrong by a factor of several.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
