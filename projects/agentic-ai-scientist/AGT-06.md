<div align="center">

# AGT-06 · GraphRAG Against Vector RAG on Multi-Hop Questions

**Agentic AI Scientist · Build project**

[← AGT-05](AGT-05.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-07 →](AGT-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM-0B1F3A?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Graph_ML-2BB673?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/NLP-C9A227?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Data_Engineering-E2655A?style=flat-square" alt="Data Engineering">
</p>

> 🎯 **Why it matters:** Connecting entities across documents is where retrieval stops being search and starts being reasoning.

## 📌 Problem

Construct a knowledge graph from a document corpus by entity and relation extraction, then answer multi-hop questions by graph traversal plus generation. Compare rigorously against a strong vector RAG baseline and a hybrid, measuring accuracy by hop count, index construction cost and query latency.

## 📡 Data

HotpotQA and FRAMES for multi-hop questions with reasoning chains; optionally build a domain graph over Indian corporate filings or research paper citations and write 100 multi-hop questions by hand.

## 🛠️ Tools

Python, Neo4j or NetworkX, spaCy plus an LLM for relation extraction, Microsoft GraphRAG as a reference implementation, Qdrant for the baseline, Cypher.

## 🧭 Where to start

Build the graph on a small corpus first and inspect it by eye; extraction errors compound invisibly through traversal and you must see them early. Report cost honestly, because graph construction is often one or two orders of magnitude more expensive per document than embedding and that is the deciding factor in practice. Break results down by hop count: the expected shape is parity at one hop and a widening graph advantage from two hops upward, and if you do not see it, your extraction is the suspect, not the method.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
