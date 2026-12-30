<div align="center">

# CYB-19 · Data Engineering for Petabyte Scale Security Telemetry with Retroactive Threat Hunting Guarantees

**Cyber Security Scientist · Research project**

[← CYB-18](CYB-18.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-20 →](CYB-20.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Large_Scale_Systems-2BB673?style=flat-square" alt="Large Scale Systems">
</p>

## 📌 Problem

When a new indicator of compromise is published, an organisation must determine whether it appeared in its environment during the preceding months, which requires querying historical telemetry that is too voluminous to retain in a queryable form and too expensive to rehydrate from archive. The open problem is a storage and indexing architecture that guarantees the ability to answer defined classes of retroactive questions within a bounded time and cost, at a retention cost that organisations can actually afford.

## 🧭 Where to start

Explore sketch based and probabilistic summaries with formal false negative guarantees for the supported query classes, combined with tiered storage and query planning across tiers. Characterise which classes of retroactive question can and cannot be answered from summaries. Report cost per terabyte per month against retroactive query coverage.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
