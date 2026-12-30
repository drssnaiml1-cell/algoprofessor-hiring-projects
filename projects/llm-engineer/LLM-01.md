<div align="center">

# LLM-01 · Quantization Cliff Mapping for Indic Language Models

**LLM Engineer · Build project**

[All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-02 →](LLM-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/NLP-C9A227?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Serving costs decide whether a vernacular AI product is viable; nobody has mapped where Indic quality actually breaks under compression.

## 📌 Problem

Systematically quantize an open multilingual model at FP16, INT8, 4-bit NF4, GPTQ and AWQ, then measure quality degradation separately for English and at least four Indian languages across scripts. Find the point at which each language’s quality collapses, and test whether tokenizer fertility predicts which languages break first.

## 📡 Data

IndicGLUE and the IndicXTREME task suite for evaluation; FLORES-200 for translation quality; AI4Bharat models (IndicBERT-v3, Airavata) and a multilingual base such as Gemma or Qwen as subjects.

## 🛠️ Tools

Python, Hugging Face Transformers, bitsandbytes, AutoGPTQ, AutoAWQ, llama.cpp for GGUF variants, Kaggle or Colab free-tier T4 GPUs, matplotlib.

## 🧭 Where to start

Measure per-language token fertility first; it costs an hour and it will frame your whole result. Use task metrics, not perplexity, because perplexity moves smoothly while downstream accuracy falls off a cliff. Run each configuration three times with different evaluation sample draws and report spread. The expected finding, that low-resource and non-Latin-script languages degrade earlier and harder, is worth proving carefully on your own numbers rather than asserting.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
