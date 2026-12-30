<div align="center">

# CYB-17 · Secure and Efficient Vector Database Access Control for Multi Tenant Retrieval Systems

**Cyber Security Scientist · Research project**

[← CYB-16](CYB-16.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-18 →](CYB-18.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Vector_Databases-0B1F3A?style=flat-square" alt="Vector Databases">
  <img src="https://img.shields.io/badge/Access_Control-2BB673?style=flat-square" alt="Access Control">
</p>

## 📌 Problem

Enterprise retrieval systems serve many tenants and many permission levels from a shared vector index, and applying access control as a post filter over nearest neighbour results silently degrades recall for restricted users while leaking information about the existence of inaccessible documents. The open problem is an index design that enforces access control during search with bounded recall loss and no existence leakage across permission boundaries.

## 🧭 Where to start

Explore permission aware graph construction and partitioning strategies with formal analysis of information leakage through result set characteristics and query latency. Measure recall degradation as a function of permission selectivity. Include timing side channel analysis in the security evaluation.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
