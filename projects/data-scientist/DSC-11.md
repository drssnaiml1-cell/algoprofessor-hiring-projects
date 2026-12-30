<div align="center">

# DSC-11 · Do Explanations Agree With Each Other?

**Data Scientist · Build project**

[← DSC-10](DSC-10.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-12 →](DSC-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Trustworthy_AI-0B1F3A?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Explanations are being written into regulation; if two methods disagree on the same model, at most one of them is informative.

## 📌 Problem

Apply several explanation methods (SHAP, LIME, integrated gradients, permutation importance, attention and counterfactuals where applicable) to the same model and inputs, and measure their agreement systematically. Then test faithfulness with deletion and insertion curves, so you can say which explanations actually track the model’s behaviour rather than merely looking plausible.

## 📡 Data

A tabular dataset with a known or constructible ground-truth relationship, such as a synthetic set where you control the generating function, paired with a real dataset such as Adult or Home Credit to show the same analysis where truth is unknown.

## 🛠️ Tools

Python, SHAP, LIME, Captum, scikit-learn, DiCE for counterfactuals, scipy for rank correlation, seaborn.

## 🧭 Where to start

Synthetic data with a known generating function is the only setting where you can grade explanations against truth, so build that first and use the real dataset to show how the methods behave when truth is unavailable. Deletion and insertion curves are the standard faithfulness instruments and they frequently rank methods differently from how practitioners rank them. Correlated features break most attribution methods in a specific and demonstrable way, and demonstrating it is the heart of the project.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
