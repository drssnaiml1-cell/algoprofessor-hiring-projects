<div align="center">

# FDE-12 · Retrieval Augmented Driving Scene Understanding with Verified Grounding for Incident Analysis

**Forward Deployed Engineer (FDE) · Research project**

[← FDE-11](FDE-11.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-13 →](FDE-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Vision_Language_Models-2BB673?style=flat-square" alt="Vision Language Models">
</p>

## 📌 Problem

Post incident analysis and regulatory reporting require a defensible narrative of what a vehicle perceived and why it acted, but vision language models produce plausible narratives that are not grounded in the actual internal state of the system. The open problem is a narrative generation architecture in which every statement is verifiably grounded in recorded sensor evidence and internal decision variables, suitable for use in a legal or regulatory proceeding.

## 🧭 Where to start

Explore grounding through retrieval over a structured record of perception outputs and planner state, with mechanical verification that each generated claim corresponds to a retrievable record. Construct an evaluation with deliberately misleading scenes. Report ungrounded assertion rate as the primary metric.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
