<div align="center">

# LLM-11 · Machine Translation Quality Estimation Without References

**LLM Engineer · Build project**

[← LLM-10](LLM-10.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-12 →](LLM-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Nobody can post-edit a million translated pages; the system must say which ones to check.

## 📌 Problem

Build a reference-free quality estimation model that predicts the quality of a machine translation into an Indian language, so that low-confidence outputs can be routed to human review. Evaluate correlation with human judgement, and demonstrate the operational payoff: the fraction of errors caught for a given review budget.

## 📡 Data

WMT quality estimation shared-task data including Indic pairs, FLORES-200 for parallel evaluation, plus your own small human-annotated set of 300 translations scored by two bilingual raters with agreement reported.

## 🛠️ Tools

Python, COMET and COMET-Kiwi for reference-free estimation, LaBSE embeddings for a cheap baseline, Transformers for a fine-tuned estimator, scipy for correlation, matplotlib.

## 🧭 Where to start

The cheap baseline, cosine similarity between source and translation in a multilingual embedding space, is surprisingly hard to beat and must be included or your result has no floor. Report Spearman correlation with human scores, and then convert it into the review-budget curve, since that is the form in which the finding is actionable. Collect your own human annotations even if small; shared-task scores for Indic pairs are sparse and your own set grounds the whole project.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
