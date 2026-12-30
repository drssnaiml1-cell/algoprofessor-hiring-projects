<div align="center">

# LLM-06 · Retrieval Evaluation Before Generation: A Diagnostic Suite

**LLM Engineer · Build project**

[← LLM-05](LLM-05.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-07 →](LLM-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM-0B1F3A?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Most RAG failures are retrieval failures wearing a generation costume, and most teams debug the wrong layer.

## 📌 Problem

Build a diagnostic suite that separates retrieval failure from generation failure in a RAG system. For each question, record whether the answer-bearing chunk was retrieved at all, whether it was ranked within the context window, and whether the generator used it. Produce a confusion matrix over these three stages and show which stage dominates the error budget on your corpus.

## 📡 Data

Natural Questions or HotpotQA for questions with gold supporting passages; then repeat the analysis on a domain corpus with hand-written gold spans, such as public service regulations or an open insurance policy set, where chunk boundaries behave differently.

## 🛠️ Tools

Python, LangChain or LlamaIndex, FAISS or Qdrant, BM25 via rank\_bm25, sentence-transformers, RAGAS for reference metrics, pandas.

## 🧭 Where to start

Gold supporting passages are what make this project tractable; choose a dataset that has them. The useful plot is recall@k against k for your retriever compared with BM25, and it will frequently humble a dense-only pipeline on domain text. Then check attribution: ask whether the generated answer is actually entailed by the retrieved chunks, because a correct answer from parametric memory is a retrieval failure that your accuracy metric will hide.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
