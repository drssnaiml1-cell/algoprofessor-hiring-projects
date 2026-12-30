<div align="center">

# LLM-04 · Parameter-Efficient Fine-Tuning Bake-Off Under One GPU-Hour

**LLM Engineer · Build project**

[← LLM-03](LLM-03.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-05 →](LLM-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every team that fine-tunes faces this exact choice and almost none of them measure it on their own task.

## 📌 Problem

Under a strict compute budget of one GPU-hour per method, compare full fine-tuning (where feasible), LoRA, QLoRA, DoRA, prompt tuning and plain few-shot prompting on the same domain task. Report quality, trainable parameter count, peak memory, training time and inference overhead, and identify at which dataset size each method becomes the right choice.

## 📡 Data

A domain task with real asymmetry: Indian legal clause classification from InLegalNER or the IL-TUR benchmark, or medical question answering from MedMCQA. Subsample to 100, 500, 2,000 and 10,000 examples to get the data-size axis.

## 🛠️ Tools

Python, PEFT, TRL, bitsandbytes, Unsloth for speed, Weights & Biases or MLflow for experiment tracking, Colab or Kaggle T4.

## 🧭 Where to start

The dataset-size axis is the contribution; a single-size comparison has been done many times. Hold the evaluation set absolutely fixed and tune each method’s learning rate with the same small search, otherwise you are comparing your tuning effort rather than the methods. Report the crossover points explicitly, and include the inference-time cost of adapters, which is routinely omitted and matters in production.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
