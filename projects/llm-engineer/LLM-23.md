<div align="center">

# LLM-23 · Token Efficient Personalisation at Web Scale under Per Session Cost Constraints

**LLM Engineer · Research project**

[← LLM-22](LLM-22.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-24 →](LLM-24.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Token_Optimisation-0B1F3A?style=flat-square" alt="Token Optimisation">
  <img src="https://img.shields.io/badge/Recommender_Systems-2BB673?style=flat-square" alt="Recommender Systems">
</p>

## 📌 Problem

Language model driven personalisation improves engagement but multiplies serving cost by orders of magnitude relative to conventional recommenders, and at retail traffic volumes the cost per session determines whether the system can exist at all. The open problem is achieving the quality benefit of generative personalisation for the small fraction of sessions where it changes the outcome, identified before the expensive computation is performed.

## 🧭 Where to start

Investigate uplift estimation to predict which sessions benefit from generative treatment, combined with aggressive caching of user state representations and reuse across sessions. Evaluate with an online experiment measuring incremental revenue against incremental serving cost. Report the cost quality frontier and the break even operating point.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
