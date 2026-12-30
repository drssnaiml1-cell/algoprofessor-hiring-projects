<div align="center">

# CYB-03 · Adversarial Robustness: What Actually Survives an Adaptive Attack

**Cyber Security Scientist · Build project**

[← CYB-02](CYB-02.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-04 →](CYB-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Security-0B1F3A?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/CV-C9A227?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Most published defences fall to an attacker who knows the defence, and learning to attack properly is how one learns to defend.

## 📌 Problem

Implement several defences against adversarial examples, including adversarial training, input transformation and randomised smoothing, and evaluate each against an adaptive attacker who knows the defence. Show which defences are genuinely robust and which merely obscure gradients, and report the clean-accuracy cost of real robustness.

## 📡 Data

CIFAR-10 and a subset of ImageNet for the standard setting; RobustBench for reference numbers and pretrained robust models to compare against.

## 🛠️ Tools

Python, PyTorch, torchattacks or Foolbox, AutoAttack as the standard-setting evaluation, RobustBench, Colab or Kaggle GPU.

## 🧭 Where to start

Gradient masking is the classic trap: a defence shows excellent accuracy under PGD and collapses under AutoAttack, and reproducing that collapse yourself teaches more than any amount of reading. Always report accuracy under AutoAttack at a stated perturbation budget, since it is the community’s agreed evaluation floor. Adversarial training genuinely works and genuinely costs clean accuracy and compute; quantify that trade-off rather than treating robustness as free.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
