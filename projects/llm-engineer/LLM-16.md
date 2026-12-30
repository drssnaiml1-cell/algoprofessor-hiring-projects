<div align="center">

# LLM-16 · Running a Language Model Entirely on a Phone

**LLM Engineer · Build project**

[← LLM-15](LLM-15.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-17 →](LLM-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/LLM_Optimization-2BB673?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Private, offline language intelligence on a handset changes what is possible where networks are poor.

## 📌 Problem

Deploy a small language model fully on-device for a useful narrow task, and characterise the experience honestly: tokens per second, time to first token, memory headroom, thermal behaviour during sustained generation, and battery cost per interaction. Compare quantization levels and model sizes to find what is actually usable on a mid-range Indian phone.

## 📡 Data

No training data needed for the deployment study; evaluate task quality on a small domain task suite you build, with an on-device versus hosted comparison on the same prompts.

## 🛠️ Tools

llama.cpp with Android NDK, MLC-LLM or ExecuTorch, GGUF quantized models from 0.5B to 3B, Android Studio, a mid-range test phone, battery historian.

## 🧭 Where to start

Thermal throttling is the defining constraint: the first thirty seconds of generation are fast and the next five minutes are not, so measure sustained throughput, not a burst. Memory headroom decides whether the operating system kills your app, and a model that fits on paper often does not survive alongside the rest of the phone. State the quality gap against a hosted model plainly instead of implying parity.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
