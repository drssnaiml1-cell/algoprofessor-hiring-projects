<div align="center">

# ARC-06 · Reproducibility Audit of Published Results

**AI Architect · Build project**

[← ARC-05](ARC-05.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-07 →](ARC-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/MLOps-0B1F3A?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Evaluation-2BB673?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
</p>

> 🎯 **Why it matters:** Irreproducible results waste more research effort than any other single factor, and auditing them teaches rigour faster than producing them.

## 📌 Problem

Select three published papers with released code in one narrow area and attempt to reproduce their headline numbers exactly. Document every discrepancy, every undocumented dependency, every missing hyperparameter and every environment assumption, then produce a reproducibility scorecard and a containerised, pinned, working version of whichever one you get closest to.

## 📡 Data

Whatever datasets the chosen papers use. Choose papers from venues with artefact badges and recent code, in an area where the compute fits a free-tier GPU; this choice determines whether the project is feasible, so make it early.

## 🛠️ Tools

Docker, conda or uv for pinned environments, Git, the authors’ repositories, MLflow or Weights & Biases for tracking, a written scorecard rubric.

## 🧭 Where to start

Timebox each paper to two weeks and record the attempt either way, because a documented failure to reproduce is a legitimate and useful result when the diagnosis is specific. Fix the random seed and report variance across seeds; many reported gains sit inside seed noise, and showing that is the most valuable thing this project can produce. Contact the authors politely if you hit a wall, and record the correspondence.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
