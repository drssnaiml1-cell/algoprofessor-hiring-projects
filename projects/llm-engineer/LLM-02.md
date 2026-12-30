<div align="center">

# LLM-02 · Speculative Decoding on Commodity Hardware

**LLM Engineer · Build project**

[← LLM-01](LLM-01.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-03 →](LLM-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** Latency is the product; speculative decoding is the cheapest known way to buy it back.

## 📌 Problem

Implement speculative decoding with a small draft model and a large target model, and characterise the actual speed-up as a function of draft model size, acceptance threshold, draft length and domain. Show where speculation loses: the configurations where verification overhead exceeds the tokens saved.

## 📡 Data

No data collection needed for the mechanism. Evaluate throughput and output equivalence on Alpaca instructions, HumanEval for code, and a long-form summarisation set, so that acceptance rate is measured across genuinely different token distributions.

## 🛠️ Tools

Python, PyTorch, Hugging Face assisted\_generation as the reference, then a hand-written implementation, vLLM for a production comparison, NVIDIA Nsight or simple CUDA event timers, a single T4 or L4 GPU.

## 🧭 Where to start

Write the naive version yourself before using the library one, because the acceptance-rejection step is where the subtlety lives and reading it in a library teaches you less. Verify output distribution equivalence, not just speed; a fast implementation that changes the output distribution is a bug, and the standard test is to compare greedy outputs exactly. Acceptance rate varies enormously by domain; code accepts far better than open prose, and explaining why is the interesting part of your report.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
