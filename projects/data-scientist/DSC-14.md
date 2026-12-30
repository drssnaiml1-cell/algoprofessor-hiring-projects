<div align="center">

# DSC-14 · Knowledge Graph Completion for a Domain Corpus

**Data Scientist · Build project**

[← DSC-13](DSC-13.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-15 →](DSC-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Graph_ML-0B1F3A?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Data_Engineering-E2655A?style=flat-square" alt="Data Engineering">
</p>

> 🎯 **Why it matters:** Structured knowledge is the asset that outlives any particular model.

## 📌 Problem

Build a domain knowledge graph by extracting entities and relations from text, then train link prediction models to infer missing relations. Evaluate with proper filtered ranking metrics, and critically, validate a sample of the top predicted new links by hand to find out how many are genuinely correct rather than merely plausible to the model.

## 📡 Data

FB15k-237 and WN18RR as standard benchmarks; then construct your own graph over a domain corpus, such as Indian agricultural practices, academic citations, or company-supplier relations extracted from filings.

## 🛠️ Tools

Python, PyKEEN or DGL-KE for embedding models (TransE, RotatE, ComplEx), spaCy plus an LLM for extraction, Neo4j, pandas.

## 🧭 Where to start

Standard benchmarks have known test leakage issues, which is exactly why RotatE and ComplEx look so strong; use the filtered setting and understand what it corrects for. The manual validation of predicted links is the honest part of this project and almost nobody does it, which is why it is worth doing: hit rate at 10 on a benchmark tells you much less than 50 hand-checked predictions. Extraction errors propagate into the graph and then into the predictions, so audit extraction quality separately.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
