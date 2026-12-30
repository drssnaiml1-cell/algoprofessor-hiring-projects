<div align="center">

# AIS-13 · The Price of Privacy: Differential Privacy on a Real Task

**AI Scientist · Build project**

[← AIS-12](AIS-12.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-14 →](AIS-14.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Trustworthy_AI-0B1F3A?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/AI_Security-C9A227?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/DL-E2655A?style=flat-square" alt="DL">
</p>

> 🎯 **Why it matters:** Privacy regulation is arriving in India, and the engineering question is what it costs in accuracy.

## 📌 Problem

Train models with differential privacy at several privacy budgets and quantify the cost: overall accuracy, and separately the accuracy for minority subgroups, which is where DP-SGD does its worst damage. Then demonstrate the threat it defends against by running a membership inference attack with and without privacy.

## 📡 Data

Adult or a medical tabular dataset for the subgroup analysis; CIFAR-10 or a small image task for the vision variant; the attack evaluation uses only your own trained models.

## 🛠️ Tools

Python, Opacus or TensorFlow Privacy, PyTorch, scikit-learn, an implementation of shadow-model membership inference, matplotlib.

## 🧭 Where to start

The disparate impact of differential privacy is the important finding: aggregate accuracy falls modestly while minority-subgroup accuracy falls sharply, and reporting only the aggregate hides a fairness harm created by a privacy mechanism. Report ε honestly along with the clipping norm and noise multiplier, since an ε without its accounting assumptions is not interpretable. Run the membership inference attack to show what the budget actually buys.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
