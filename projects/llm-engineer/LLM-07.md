<div align="center">

# LLM-07 · Chunking Is the Model: A Controlled Study

**LLM Engineer · Build project**

[← LLM-06](LLM-06.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-08 →](LLM-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM-0B1F3A?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Data_Engineering-C9A227?style=flat-square" alt="Data Engineering">
</p>

> 🎯 **Why it matters:** Chunking is treated as a configuration detail and is often the largest single lever in a RAG system.

## 📌 Problem

Hold the embedding model, retriever and generator fixed, and vary only the chunking strategy: fixed token windows at several sizes, sentence windows with overlap, recursive structural splitting, semantic splitting by embedding distance, and layout-aware splitting that respects headings, tables and clauses. Measure end-to-end answer quality and retrieval recall for each, per document type.

## 📡 Data

A deliberately mixed corpus: scanned circulars and tabular annexures from data.gov.in, a textbook in markdown, and a set of legal judgments. Mixed structure is the point, since every strategy wins on some document type.

## 🛠️ Tools

Python, LlamaIndex or Unstructured.io for parsing, PyMuPDF, Chroma or Qdrant, sentence-transformers, RAGAS, plotly.

## 🧭 Where to start

Tables are where every naive chunker fails, and they are usually where the answer lives, so include table-heavy documents on purpose. Semantic chunking is expensive and often loses to a well-tuned recursive splitter, which is a result worth publishing honestly rather than burying. Report cost per thousand documents for each strategy, since ingestion cost is the reason production systems do not use the fanciest method.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
