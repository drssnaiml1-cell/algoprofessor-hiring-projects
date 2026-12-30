<div align="center">

# DSC-36 · Learner Knowledge Tracing with Causal Validity for Intervention Rather than Prediction

**Data Scientist · Research project**

[← DSC-35](DSC-35.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-37 →](DSC-37.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Educational_Data_Mining-2BB673?style=flat-square" alt="Educational Data Mining">
</p>

## 📌 Problem

Knowledge tracing models predict whether a learner will answer the next item correctly, and are then used to select the next item, which is a causal decision made with a predictive model. Predictive accuracy does not imply that the recommended item causes learning, and improvements in prediction have not translated into learning gains in controlled trials. The open problem is a knowledge model whose parameters support valid intervention decisions, validated by learning outcomes rather than next item accuracy.

## 🧭 Where to start

Explore models with an explicit causal structure over practice and mastery, identified through the randomisation naturally present in item scheduling or through embedded experimentation. Validate with a randomised trial measuring learning gain, not held out prediction. Report the divergence between predictive ranking and intervention value.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
