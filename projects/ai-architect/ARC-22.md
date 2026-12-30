<div align="center">

# ARC-22 · Vector Retrieval over Legislative and Regulatory Corpora with Temporal and Jurisdictional Correctness

**AI Architect · Research project**

[← ARC-21](ARC-21.md) &nbsp;·&nbsp; [All AI Architect projects](README.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Vector_Databases-0B1F3A?style=flat-square" alt="Vector Databases">
  <img src="https://img.shields.io/badge/Legal_Informatics-2BB673?style=flat-square" alt="Legal Informatics">
</p>

## 📌 Problem

Legal and regulatory retrieval must return the provision that was in force at a specified date in a specified jurisdiction, and semantic similarity retrieval returns superseded or foreign provisions that read identically to the correct one. In compliance and legal aid settings this produces confidently wrong advice. The open problem is index and query semantics that enforce temporal and jurisdictional validity as hard constraints while preserving retrieval quality across the amendment history of a provision.

## 🧭 Where to start

Investigate representations that link amended versions of a provision into a temporal chain, with validity constraints enforced during traversal rather than by post filtering. Evaluate with queries whose correct answer differs by date and jurisdiction. Report the error rate of unconstrained retrieval as motivation.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
