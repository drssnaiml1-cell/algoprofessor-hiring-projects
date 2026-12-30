<div align="center">

# AGT-10 · Toward Self Improving Trading Agents with Bounded Autonomy and Verified Safety Envelopes

**Agentic AI Scientist · Research project**

[← AGT-09](AGT-09.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-11 →](AGT-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Artificial_General_Intelligence-0B1F3A?style=flat-square" alt="Artificial General Intelligence">
  <img src="https://img.shields.io/badge/Safe_Autonomy-2BB673?style=flat-square" alt="Safe Autonomy">
</p>

## 📌 Problem

Systems that autonomously propose, test and deploy their own trading strategies represent a step toward general capability in a narrow but high consequence domain. The barrier is not capability but containment, because an agent that modifies its own objective or exploits a simulator artefact can accumulate catastrophic exposure before human review. The open problem is a formal safety envelope within which an agent may self improve, together with a proof that no sequence of permitted self modifications can exit the envelope.

## 🧭 Where to start

Investigate runtime verification and shielding applied to an agent that edits its own strategy code, with a monotone invariant on aggregate exposure that is checked before deployment rather than after. Study the tension between envelope tightness and the rate of discovered improvement. Include a deliberate red team attempt at specification gaming as part of the evaluation.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
