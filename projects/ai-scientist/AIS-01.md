<div align="center">

# AIS-01 · Synthetic Data That Actually Transfers

**AI Scientist · Build project**

[All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-02 →](AIS-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-0B1F3A?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Synthetic data is sold as the answer to data scarcity and usually fails to transfer; proving when it does is worth a company.

## 📌 Problem

Generate synthetic training images for a narrow classification or detection task with a diffusion model, then measure whether a model trained on synthetic data transfers to real test data. Sweep the real-to-synthetic mixing ratio and find the point where synthetic data starts to hurt. Diagnose the failure mode: is it distribution shift, label noise, or collapse of diversity?

## 📡 Data

A small real dataset to be augmented: PlantVillage crop disease classes, or an industrial defect set such as MVTec AD. Generate with Stable Diffusion plus LoRA or ControlNet conditioning on real samples.

## 🛠️ Tools

Python, Diffusers, PEFT for LoRA, ControlNet, timm for the classifier, CLIP and FID or KID for distribution metrics, Colab or Kaggle GPU.

## 🧭 Where to start

Measure diversity, not just fidelity. The usual failure is that a LoRA fine-tuned on 50 real images generates 5,000 near-duplicates, so FID looks acceptable while transfer fails; report a nearest-neighbour duplication rate against the real set. The mixing-ratio curve is your headline result, and the interesting part is the downturn, not the peak.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
