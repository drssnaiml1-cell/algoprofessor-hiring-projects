<div align="center">

# AIS-10 · Cross-Lingual Transfer: Where Does It Stop Working?

**AI Scientist · Build project**

[← AIS-09](AIS-09.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-11 →](AIS-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Budgets assume that fine-tuning in English transfers to Indian languages; the boundary of that assumption is worth knowing precisely.

## 📌 Problem

Fine-tune a multilingual model on a task in English only, then evaluate zero-shot on Indian languages, and systematically explain the variation in transfer using language typology, script, pretraining corpus share and tokenizer fertility. Then measure how many target-language examples are needed to close the gap for each language.

## 📡 Data

IndicXTREME and IndicGLUE task suites spanning classification, NER and QA; XTREME for comparison beyond India.

## 🛠️ Tools

Python, Transformers, MuRIL, IndicBERT-v3 and XLM-R as subjects, scikit-learn for the regression analysis, statsmodels, seaborn.

## 🧭 Where to start

Treat this as a controlled scientific study rather than a leaderboard attempt: the deliverable is the explanatory regression of transfer gap on language properties, with the data for each point measured by you. Pretraining corpus share is usually the dominant predictor and it is public for these models, so collect it. The few-shot curve per language turns the finding into a budget recommendation, which is what makes the project useful rather than merely interesting.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
