<div align="center">

# DSC-24 · Explainable Portfolio Construction with Counterfactual Guarantees for Regulatory Audit

**Data Scientist · Research project**

[← DSC-23](DSC-23.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-25 →](DSC-25.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Explainable_AI-0B1F3A?style=flat-square" alt="Explainable AI">
  <img src="https://img.shields.io/badge/Optimisation-2BB673?style=flat-square" alt="Optimisation">
</p>

## 📌 Problem

Regulators increasingly require that an automated investment decision be explainable to a client and defensible in an audit. Post hoc attribution methods applied to portfolio optimisers produce explanations that are unstable, meaning small input perturbations change the explanation while leaving the decision unchanged, which is fatal in a legal setting. The open problem is a portfolio construction method whose explanations are provably stable and counterfactually valid, in the sense that the stated reason, if reversed, would actually change the decision.

## 🧭 Where to start

Investigate optimisation formulations with built in sparsity and monotonicity structure so that explanation is intrinsic rather than post hoc. Define and measure explanation stability under bounded input perturbation. Test whether intrinsic explainability costs measurable risk adjusted return, and quantify that cost honestly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
