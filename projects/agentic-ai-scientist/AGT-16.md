<div align="center">

# AGT-16 · Retrieval Augmented Maintenance Assistants Grounded in Machine Specific Configuration and History

**Agentic AI Scientist · Research project**

[← AGT-15](AGT-15.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-17 →](AGT-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Industrial_Knowledge-2BB673?style=flat-square" alt="Industrial Knowledge">
</p>

## 📌 Problem

Maintenance technicians need procedures that account for the specific configuration, revision level and repair history of the machine in front of them, whereas retrieval over generic manuals returns procedures that are correct for a different revision and can be dangerous when applied. The open problem is retrieval and generation that is conditioned on verified machine identity and configuration state, with refusal when the applicable documentation cannot be confirmed.

## 🧭 Where to start

Investigate retrieval keyed on a machine digital identity with configuration aware filtering and explicit applicability verification before a procedure is presented, plus refusal behaviour when applicability is uncertain. Evaluate with a corpus containing multiple revisions of similar procedures. Report the rate of presenting inapplicable procedures, which is the safety relevant metric.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
