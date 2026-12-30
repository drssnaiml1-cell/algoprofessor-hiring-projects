<div align="center">

# AIS-05 · Self-Supervised Pretraining on Unlabelled Domain Imagery

**AI Scientist · Build project**

[← AIS-04](AIS-04.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-06 →](AIS-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
</p>

> 🎯 **Why it matters:** Labels are the expense; learning from the unlabelled majority is how specialised vision becomes affordable.

## 📌 Problem

Pretrain a vision backbone with self-supervision (SimCLR, DINO or masked autoencoding) on a domain-specific unlabelled image collection, then fine-tune on a small labelled subset. Compare against ImageNet-pretrained transfer and against training from scratch, across labelled-set sizes of 50, 200 and 1,000, to find where domain self-supervision pays for its compute.

## 📡 Data

Any domain with abundant unlabelled imagery and scarce labels: crop imagery, microscopy from Broad Bioimage, industrial surfaces from MVTec AD, or satellite tiles from EuroSAT and BigEarthNet.

## 🛠️ Tools

Python, PyTorch, Lightning, lightly or solo-learn for SSL methods, timm, Colab or Kaggle GPU with gradient accumulation for small batches.

## 🧭 Where to start

Contrastive methods need large batches you do not have, so prefer DINO or masked autoencoding, or use a memory bank; this single choice decides whether the project works on free-tier hardware. The honest finding is often that ImageNet transfer wins below a few thousand labels and domain SSL wins above it, or only when the domain is visually far from ImageNet, and establishing which applies to your domain is the result. Report GPU-hours; the compute cost is part of the comparison.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
