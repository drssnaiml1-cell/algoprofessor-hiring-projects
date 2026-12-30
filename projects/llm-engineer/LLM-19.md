<div align="center">

# LLM-19 · Token Efficient Clinical Summarisation with Guaranteed Preservation of Safety Critical Content

**LLM Engineer · Research project**

[← LLM-18](LLM-18.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-20 →](LLM-20.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Large_Language_Models-2BB673?style=flat-square" alt="Large Language Models">
</p>

## 📌 Problem

Summarising a long patient record for a handover reduces cognitive load, but an omission of an allergy, an anticoagulant or a recent adverse event can be fatal. Aggressive token reduction improves cost and latency while increasing omission risk, and current summarisation metrics do not measure safety critical omission at all. The open problem is a compression method with a guarantee that a defined class of safety critical facts is preserved, together with a metric that makes omission of such facts visible.

## 🧭 Where to start

Investigate a two stage design in which a deterministic extractor guarantees inclusion of a safety critical fact set while a generative model compresses the remainder, with verification that every extracted fact appears in the output. Define a clinician validated safety critical ontology. Report token reduction against safety critical recall, which should be reported at one hundred percent or the method is inadmissible.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
