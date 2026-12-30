<div align="center">

# AIS-23 · Uncertainty Calibrated Segmentation of Small and Ambiguous Lesions with Clinically Meaningful Rejection

**AI Scientist · Research project**

[← AIS-22](AIS-22.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-24 →](AIS-24.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Deep_Learning-2BB673?style=flat-square" alt="Deep Learning">
</p>

## 📌 Problem

Segmentation networks report confident predictions on lesions that expert radiologists themselves annotate inconsistently, and confidence is poorly calibrated exactly where lesions are small, low contrast or near a boundary. A clinical system must know when to abstain and escalate to a human, but current abstention thresholds are tuned on aggregate calibration and therefore fail on the rare, difficult cases where escalation matters. The open problem is a segmentation model whose uncertainty is calibrated conditionally on lesion size and difficulty, with a rejection policy validated against inter observer variability rather than a single ground truth.

## 🧭 Where to start

Explore models trained against multiple annotator masks that predict the distribution of plausible segmentations rather than a single consensus, coupled with conformal prediction to obtain finite sample coverage guarantees on the region of interest. Report calibration stratified by lesion size decile. Measure the reduction in radiologist workload at fixed sensitivity.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
