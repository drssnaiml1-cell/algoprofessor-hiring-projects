<div align="center">

# LLM-22 · Token Efficient Multimodal Quality Reporting from Line Sensors and Inspection Imagery

**LLM Engineer · Research project**

[← LLM-21](LLM-21.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-23 →](LLM-23.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Multimodal_Systems-2BB673?style=flat-square" alt="Multimodal Systems">
</p>

## 📌 Problem

Automated shift reports that combine sensor trends and inspection imagery are valuable, but generating them for every line and every shift with full multimodal context is expensive enough that plants abandon the practice. The open problem is producing reports of unchanged decision usefulness at a small fraction of the token and image processing cost, with the reduction validated against the decisions engineers actually take from the report.

## 🧭 Where to start

Investigate change driven reporting in which only deviations from the established process state consume generation budget, with visual evidence selected by informativeness rather than recency. Validate by measuring whether engineers reach the same decisions from compressed and full reports. Report cost per shift against decision agreement.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
