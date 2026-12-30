<div align="center">

# AIS-30 · Physics Constrained Deep Learning Surrogates for Power Flow with Feasibility Guarantees

**AI Scientist · Research project**

[← AIS-29](AIS-29.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-31 →](AIS-31.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Deep_Learning-0B1F3A?style=flat-square" alt="Deep Learning">
  <img src="https://img.shields.io/badge/Scientific_Machine_Learning-2BB673?style=flat-square" alt="Scientific Machine Learning">
</p>

## 📌 Problem

Learned surrogates accelerate power flow computation by orders of magnitude, which enables real time security assessment, but a surrogate that returns a physically infeasible solution is worse than useless because the operator cannot distinguish it from a valid one. The open problem is a surrogate that guarantees satisfaction of physical and operational constraints by construction, or that certifies infeasibility of its own output, at speeds that support real time contingency screening.

## 🧭 Where to start

Investigate architectures with constraint satisfaction embedded through projection layers or implicit solution structure, with formal analysis of the guarantee. Evaluate on realistically sized transmission networks under contingency conditions. Report the speedup achieved against exact solvers at equal feasibility.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
