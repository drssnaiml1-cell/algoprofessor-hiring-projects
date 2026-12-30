<div align="center">

# AIS-24 · Offline Reinforcement Learning for Treatment Sequencing with Safety Constrained Policy Certification

**AI Scientist · Research project**

[← AIS-23](AIS-23.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-25 →](AIS-25.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Offline_Policy_Learning-2BB673?style=flat-square" alt="Offline Policy Learning">
</p>

## 📌 Problem

Treatment sequencing policies must be learned from observational records because experimentation is unethical, but offline reinforcement learning is prone to recommending actions that are rare in the data and whose value is therefore extrapolated rather than estimated. In clinical use this can produce a policy that appears superior in evaluation while recommending unsafe deviations. The open problem is a certification procedure that produces a lower confidence bound on the value of a learned policy under unmeasured confounding, at a level of rigour a clinical review board would accept.

## 🧭 Where to start

Explore pessimistic offline learning combined with sensitivity analysis over unmeasured confounding strength, producing a certified improvement region rather than a point estimate. Restrict the action space to a clinician validated support set. Evaluate on a well documented critical care cohort and report the fraction of recommendations that fall outside observed practice.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
