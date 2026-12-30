<div align="center">

# AIS-20 · Risk Constrained Deep Reinforcement Learning for Multi Asset Execution under Market Impact

**AI Scientist · Research project**

[← AIS-19](AIS-19.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-21 →](AIS-21.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Reinforcement_Learning-0B1F3A?style=flat-square" alt="Reinforcement Learning">
  <img src="https://img.shields.io/badge/Constrained_Optimisation-2BB673?style=flat-square" alt="Constrained Optimisation">
</p>

## 📌 Problem

Reinforcement learning agents for order execution typically optimise expected implementation shortfall, but institutional mandates impose hard constraints on drawdown, leverage and position concentration that must hold with high probability rather than in expectation. Standard penalty based formulations satisfy constraints only on average and violate them precisely in the tail scenarios that matter. The open problem is a training procedure that yields policies with probabilistic constraint satisfaction guarantees under a market impact model whose parameters are themselves estimated with uncertainty.

## 🧭 Where to start

Explore constrained policy optimisation with conditional value at risk objectives, combined with a distributionally robust formulation over the impact model parameters. Test whether the resulting policy sacrifices less expected return than a naively conservative policy at equal tail risk. Backtest with a realistic simulator that includes queue position and partial fills, not a frictionless replay.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
