<div align="center">

# ARC-14 · Vector Retrieval over Trajectory Embeddings for Scenario Mining at Fleet Scale

**AI Architect · Research project**

[← ARC-13](ARC-13.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-15 →](ARC-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Vector_Databases-0B1F3A?style=flat-square" alt="Vector Databases">
  <img src="https://img.shields.io/badge/Spatiotemporal_Data-2BB673?style=flat-square" alt="Spatiotemporal Data">
</p>

## 📌 Problem

Fleet operators record enormous volumes of driving data and need to retrieve all instances resembling a scenario of interest, such as a specific type of near miss, in order to validate a software change. Text queries are imprecise and manual tagging does not scale. The open problem is an index over scenario embeddings that supports similarity retrieval at fleet scale with semantics that align with engineering notions of scenario equivalence rather than raw geometric similarity.

## 🧭 Where to start

Investigate learned scenario representations supervised by engineer provided equivalence judgements, indexed for approximate retrieval with support for compositional constraints such as actor type and manoeuvre. Evaluate retrieval quality against engineer labelled scenario sets. Report query latency and index maintenance cost under continuous fleet ingestion.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
