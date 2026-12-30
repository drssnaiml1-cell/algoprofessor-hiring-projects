<div align="center">

# AIS-15 · Molecular Property Prediction with Honest Splits

**AI Scientist · Build project**

[← AIS-14](AIS-14.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-16 →](AIS-16.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Graph_ML-0B1F3A?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Computational screening shortens drug and materials discovery, but only if the evaluation reflects discovery rather than interpolation.

## 📌 Problem

Predict molecular properties with graph neural networks and evaluate under scaffold splits rather than random splits, which is the difference between predicting a known chemical neighbourhood and predicting a new one. Compare against fingerprint-based classical models, and add uncertainty estimates so the model can indicate which predictions a chemist should not trust.

## 📡 Data

MoleculeNet tasks including ESOL, FreeSolv, BBBP, Tox21 and HIV; OGB molecular property benchmarks with standard scaffold splits provided.

## 🛠️ Tools

Python, PyTorch Geometric, RDKit for fingerprints and scaffolds, DeepChem, scikit-learn with random forests on Morgan fingerprints as the baseline, matplotlib.

## 🧭 Where to start

Random splits inflate results on molecular data dramatically, so report both random and scaffold splits side by side and let the gap speak. Morgan fingerprints with a random forest beat graph neural networks on several MoleculeNet tasks and this is well documented; reproducing it honestly is better science than hiding it. Uncertainty is what makes such a model usable in a laboratory, since a chemist needs to know which 20 of 1,000 candidates to actually synthesise.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
