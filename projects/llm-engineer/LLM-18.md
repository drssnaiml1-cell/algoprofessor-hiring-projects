<div align="center">

# LLM-18 · Clinically Grounded Retrieval Augmented Generation with Verifiable Citation and Contradiction Detection

**LLM Engineer · Research project**

[← LLM-17](LLM-17.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-19 →](LLM-19.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Large_Language_Models-2BB673?style=flat-square" alt="Large Language Models">
</p>

## 📌 Problem

Language models used for clinical decision support generate fluent answers that cite guidelines which either do not contain the claim or have since been superseded. Retrieval augmentation reduces but does not eliminate the problem, because the generator can still produce an assertion not entailed by any retrieved passage. The open problem is a generation architecture in which every clinical assertion is mechanically linked to supporting evidence, contradictions among retrieved sources are surfaced rather than silently resolved, and guideline recency is enforced.

## 🧭 Where to start

Investigate sentence level attribution with a natural language inference verifier in the decoding loop, plus explicit modelling of guideline versioning in the retrieval index. Construct an evaluation set containing deliberately contradictory and outdated sources. Report unsupported assertion rate as the primary metric rather than only answer accuracy, and validate with practising clinicians.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
