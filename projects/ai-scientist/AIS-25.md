<div align="center">

# AIS-25 · Multimodal Fusion of Imaging, Longitudinal Notes and Genomics under Systematically Missing Modalities

**AI Scientist · Research project**

[← AIS-24](AIS-24.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-26 →](AIS-26.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Deep_Learning-0B1F3A?style=flat-square" alt="Deep Learning">
  <img src="https://img.shields.io/badge/Multimodal_Learning-2BB673?style=flat-square" alt="Multimodal Learning">
</p>

## 📌 Problem

Real patient records are missing modalities in a manner that is informative rather than random, because the decision to order a scan or a genomic panel depends on clinical suspicion. Fusion models trained on complete cases therefore learn a biased relationship and degrade on the majority of patients who have partial data. The open problem is a fusion architecture that performs well under informative missingness, does not require imputation that fabricates clinical evidence, and quantifies how much the prediction depends on the modalities that are absent.

## 🧭 Where to start

Investigate modality dropout training combined with explicit modelling of the missingness mechanism, and prediction intervals that widen as informative modalities are absent. Evaluate on realistic missingness patterns extracted from the source records, not on artificially masked complete cases. Report performance as a function of available modality subset.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
