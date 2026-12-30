<div align="center">

# LLM-10 · Tokenizer Economics for Indian Languages

**LLM Engineer · Build project**

[← LLM-09](LLM-09.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-11 →](LLM-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/LLM_Optimization-2BB673?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Indian users pay several times more per sentence than English users for identical service; the tokenizer is the tax.

## 📌 Problem

Measure tokenizer fertility across 12 or more Indian languages for the major open and hosted tokenizers, convert it into cost and effective context length per language, then train your own SentencePiece tokenizer on Indic corpora and quantify the improvement. Show the downstream consequence: how much more content fits in a fixed context window, and how fertility correlates with task accuracy.

## 📡 Data

IndicCorp v2 for monolingual text across 22 languages, FLORES-200 for parallel sentences, which lets you compare fertility on identical meaning across languages.

## 🛠️ Tools

Python, Hugging Face tokenizers, SentencePiece, tiktoken, IndicNLP library for script normalisation, pandas and seaborn.

## 🧭 Where to start

FLORES is the right instrument because the sentences are translations of each other, so differences in token count are differences in tokenizer treatment and not in content. Separate script effects from morphology: Hindi and Marathi share a script but differ in agglutination, and Malayalam will be the worst case. Convert everything into rupees per million characters, which turns a linguistics observation into an argument a product manager understands.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
