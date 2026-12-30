<div align="center">

# LLM-08 · Multilingual RAG Over Code-Mixed Indian Queries

**LLM Engineer · Build project**

[← LLM-07](LLM-07.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-09 →](LLM-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM-0B1F3A?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Three hundred million Indians will ask their first question to an AI system in Hinglish or Marathi, not in English.

## 📌 Problem

Build a retrieval system whose corpus is in English or Hindi but whose queries arrive code-mixed and transliterated, as real Indian users type them. Compare three strategies: translate the query, use a multilingual embedding space directly, and index multilingual translations of the corpus. Measure retrieval quality per language and per transliteration style, and measure the cost of each strategy.

## 📡 Data

IndicCorp v2 and IndicQA for Indic question answering; FLORES-200 for parallel evaluation; a code-mixed query set you collect from volunteers with a documented protocol and consent, which is a legitimate dataset contribution.

## 🛠️ Tools

Python, LaBSE or multilingual-e5 embeddings, IndicTrans2 for translation, Qdrant, IndicNLP library for transliteration normalisation, Streamlit.

## 🧭 Where to start

Transliteration variance is the real adversary: the same Marathi word arrives in five Roman spellings and exact-match retrieval dies instantly. Normalise aggressively and report retrieval quality before and after normalisation, which is usually the biggest single gain in the project. Collect real queries rather than generating them; synthetic code-mixing is too clean and will flatter your system.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
