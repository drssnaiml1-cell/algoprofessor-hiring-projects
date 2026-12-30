<div align="center">

# CYB-02 · Data Poisoning and Backdoors in the Training Supply Chain

**Cyber Security Scientist · Build project**

[← CYB-01](CYB-01.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-03 →](CYB-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Security-0B1F3A?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
</p>

> 🎯 **Why it matters:** Models are trained on scraped data and downloaded weights, and almost nobody verifies either.

## 📌 Problem

Demonstrate a backdoor attack on a model you train, where a small fraction of poisoned training examples causes a targeted misclassification on inputs carrying a trigger while leaving clean accuracy intact. Then evaluate defences: activation clustering, spectral signatures, fine-pruning and data provenance checks, measuring detection rate against poisoning fraction and trigger subtlety.

## 📡 Data

CIFAR-10 or GTSRB traffic signs for the vision backdoor, or a text classification set for the NLP variant; you create the poisoned subsets, and the poisoning recipe is part of the deliverable.

## 🛠️ Tools

Python, PyTorch, the Adversarial Robustness Toolbox or BackdoorBox, timm, scikit-learn for the defence analysis, matplotlib.

## 🧭 Where to start

The alarming result is how small the poisoning fraction can be while remaining effective, often well under one per cent, and establishing that curve on your own data is the core experiment. Defences work well against the obvious triggers used in papers and much worse against subtle blended ones, so vary trigger subtlety deliberately. Confine everything to your own models and datasets, and write the responsible-disclosure framing into the report.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
