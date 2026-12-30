<div align="center">

# AIS-22 · Federated Continual Learning across Hospitals with Non Identical Label Spaces and Vendor Shift

**AI Scientist · Research project**

[← AIS-21](AIS-21.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-23 →](AIS-23.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Federated_Learning-2BB673?style=flat-square" alt="Federated Learning">
</p>

## 📌 Problem

Hospitals cannot share patient data, yet a model trained at one institution degrades at another because of scanner vendor differences, population differences and differing diagnostic coding practices. Federated averaging assumes a shared label space and a stationary task, both of which fail in practice as new conditions are added over time at different sites. The open problem is a federated protocol that supports heterogeneous and evolving label spaces, resists catastrophic forgetting of earlier conditions, and provides a per site guarantee that participation does not degrade local performance.

## 🧭 Where to start

Investigate personalised federated architectures with a shared representation and site specific heads, combined with rehearsal free continual learning through parameter isolation or gradient projection. Evaluate with a genuinely multi site dataset with vendor metadata, and report the worst case site rather than only the average. Include a formal privacy accounting statement.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
