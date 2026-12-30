<div align="center">

# DSC-25 · Counterfactual Fair Risk Prediction under Differential Measurement Error across Demographic Groups

**Data Scientist · Research project**

[← DSC-24](DSC-24.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-26 →](DSC-26.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Fairness-2BB673?style=flat-square" alt="Fairness">
  <img src="https://img.shields.io/badge/Causal_Inference-C9A227?style=flat-square" alt="Causal Inference">
</p>

## 📌 Problem

Clinical risk models exhibit disparities that are frequently attributed to biased data, but a major and under modelled cause is differential measurement error, where a variable such as a diagnostic label or a physiological measurement is recorded with different reliability across demographic groups. Standard fairness constraints applied to such data can worsen real world outcomes because they equalise a mismeasured quantity. The open problem is a risk model that corrects for group dependent measurement error and defines fairness on the corrected latent quantity.

## 🧭 Where to start

Consider latent variable models with group specific measurement models identified through validation subsamples or instrumental structure, with sensitivity analysis over unidentified parameters. Demonstrate on a condition with documented diagnostic disparity. Report how conclusions about fairness change once measurement error is modelled explicitly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
