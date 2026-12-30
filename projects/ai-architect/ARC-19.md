<div align="center">

# ARC-19 · Vector Retrieval for Multimodal Product Search with Fairness across Sellers and Long Tail Coverage

**AI Architect · Research project**

[← ARC-18](ARC-18.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-20 →](ARC-20.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Vector_Databases-0B1F3A?style=flat-square" alt="Vector Databases">
  <img src="https://img.shields.io/badge/Information_Retrieval-2BB673?style=flat-square" alt="Information Retrieval">
</p>

## 📌 Problem

Embedding based product search concentrates traffic on a small set of items whose representations happen to sit centrally in the embedding space, which starves long tail sellers and reduces catalogue diversity over time as the ranking system trains on its own output. The open problem is a retrieval system that maintains relevance while providing measurable exposure guarantees to long tail inventory and resisting the self reinforcing concentration dynamic.

## 🧭 Where to start

Investigate exposure aware index construction and retrieval with amortised fairness constraints over sessions rather than per query, and simulate the multi period feedback dynamic. Evaluate relevance and exposure concentration jointly over a simulated horizon. Report the relevance cost of each level of exposure guarantee.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
