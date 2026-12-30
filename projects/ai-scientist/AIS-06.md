<div align="center">

# AIS-06 · Grading Under Label Noise: Ordinal Severity from Retinal Images

**AI Scientist · Build project**

[← AIS-05](AIS-05.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-07 →](AIS-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/DL-0B1F3A?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Screening at population scale is the only way diabetic retinopathy gets caught in India, and graders disagree.

## 📌 Problem

Build an ordinal severity grader for retinal fundus images that treats the task as ordered rather than categorical, and handle the inter-grader disagreement present in the labels explicitly. Compare plain cross-entropy, ordinal regression and label-smoothing-by-adjacency, and report quadratic weighted kappa with confidence intervals plus a confusion matrix showing where adjacent-grade errors concentrate.

## 📡 Data

IDRiD (516 images, graded), APTOS 2019 and EyePACS for scale, Messidor-2 as an external test set. Train on one source and test on another, which is the only test that means anything clinically.

## 🛠️ Tools

Python, PyTorch, timm (EfficientNet, ConvNeXt), Albumentations with retina-appropriate augmentation, CLAHE preprocessing, scikit-learn for kappa, Grad-CAM for lesion-level sanity checking.

## 🧭 Where to start

Quadratic weighted kappa, not accuracy, because grade 2 called grade 3 is not the same error as grade 0 called grade 4. The decisive experiment is cross-dataset: train on EyePACS, test on Messidor-2, and expect a large drop caused by camera and population shift. Check that saliency falls on actual lesions, because a model that reads the camera vignette instead of the retina will score well and fail in clinic.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
