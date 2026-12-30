<div align="center">

# AIS-11 · Hate Speech and Abuse Detection in Code-Mixed Social Text

**AI Scientist · Build project**

[← AIS-10](AIS-10.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-12 →](AIS-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Platform safety in India fails at exactly the point where language mixes, and the failure is measurable.

## 📌 Problem

Build a classifier for abusive and hateful content in code-mixed Hindi-English or Marathi-English social media text, with explicit attention to the hardest cases: sarcasm, reclaimed slurs, transliteration variants used to evade filters, and targeted versus generic abuse. Report per-class performance, evaluate on an adversarial set of deliberate obfuscations, and audit for bias against dialect markers.

## 📡 Data

HASOC shared-task datasets for Indo-Aryan hate speech, HatEval, and the Dravidian-CodeMix collections. Build a small adversarial set yourself by applying systematic obfuscations, which is a reusable contribution.

## 🛠️ Tools

Python, MuRIL or IndicBERT-v3 fine-tuning, transliteration normalisation via indic-transliteration, Transformers, fairlearn or a hand-rolled subgroup analysis, SHAP for error inspection.

## 🧭 Where to start

Character-level obfuscation defeats word-level models completely and the fix is normalisation plus character-aware encoding, so measure your adversarial drop before and after. Audit for the known failure of these models: text containing dialect or community markers is over-flagged even when benign, and demonstrating this on your own classifier is a more valuable finding than a higher F1. Keep the annotation guideline in the repository and disclose that the labels encode a particular judgement about what counts as abuse.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
