<div align="center">

# PHY-21 · Generalist Embodied Driving Agents with Verified Operational Design Domain Awareness

**Physical AI Scientist · Research project**

[← PHY-20](PHY-20.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-22 →](PHY-22.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Artificial_General_Intelligence-0B1F3A?style=flat-square" alt="Artificial General Intelligence">
  <img src="https://img.shields.io/badge/Embodied_AI-2BB673?style=flat-square" alt="Embodied AI">
</p>

## 📌 Problem

End to end foundation models for driving demonstrate broad competence but have no reliable internal notion of the boundary of their competence, so they behave confidently in conditions they have never encountered. Safe deployment requires the system to recognise that it has left its operational design domain and to hand over or achieve a minimal risk condition. The open problem is a verified competence boundary detector for a generalist driving policy, where the boundary is defined by behavioural evidence rather than by a hand written condition list.

## 🧭 Where to start

Investigate learned out of domain detection over the policy’s internal representations, calibrated against demonstrated performance degradation, with the handover behaviour treated as a verified fallback controller. Evaluate on deliberately out of domain conditions withheld from training. Report detection latency relative to the time required for a safe handover.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
