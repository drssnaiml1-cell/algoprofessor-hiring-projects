<div align="center">

# AIS-08 · Segmentation with Few Labels: Foundation Models Meet Clinical Masks

**AI Scientist · Build project**

[← AIS-07](AIS-07.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-09 →](AIS-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Generative_AI-C9A227?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/ML-E2655A?style=flat-square" alt="ML">
</p>

> 🎯 **Why it matters:** Annotating medical masks costs clinician hours, the scarcest resource in the system.

## 📌 Problem

Adapt a vision foundation model such as SAM 2 or MedSAM to a clinical segmentation task with very few labelled masks, and compare against a U-Net trained from scratch and a U-Net with transfer learning, at 5, 20 and 100 labelled masks. Evaluate with Dice and Hausdorff distance, and additionally measure clinician-relevant error: boundary error on the structures that matter.

## 📡 Data

Medical Segmentation Decathlon tasks, 2018 Data Science Bowl nuclei, CVC-ClinicDB polyps, or BraTS brain tumours.

## 🛠️ Tools

Python, PyTorch, MONAI, segment-anything-2, nnU-Net as a strong baseline, SimpleITK, 3D Slicer for mask inspection.

## 🧭 Where to start

nnU-Net is a brutally strong baseline and beating it is not expected; your contribution is characterising the low-label regime where promptable foundation models win. Prompting strategy matters more than fine-tuning at five labels, so sweep point, box and mask prompts systematically. Hausdorff distance exposes the ragged boundaries that Dice forgives, and ragged boundaries are precisely what makes a mask clinically unusable.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
