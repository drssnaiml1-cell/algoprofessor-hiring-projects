<div align="center">

# AIS-21 · Generative Market Simulation with Verifiable Stylised Fact Preservation for Strategy Stress Testing

**AI Scientist · Research project**

[← AIS-20](AIS-20.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-22 →](AIS-22.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Deep_Learning-0B1F3A?style=flat-square" alt="Deep Learning">
  <img src="https://img.shields.io/badge/Generative_Models-2BB673?style=flat-square" alt="Generative Models">
</p>

## 📌 Problem

Backtests on historical data cover a single realised path and therefore systematically understate tail risk. Generative market simulators promise counterfactual paths, but current models reproduce first and second moments while failing to preserve higher order stylised facts such as volatility clustering, leverage effects, fat tails and the intraday activity signature. Strategies tuned on such simulators fail in live trading. The open problem is a generative model with explicit, testable preservation of a specified set of stylised facts and a calibrated measure of how far a synthetic path may be trusted.

## 🧭 Where to start

Explore generative architectures with stylised facts encoded as differentiable constraint terms or as discriminator features, combined with a formal battery of statistical tests as the evaluation protocol rather than visual inspection. Demonstrate transfer by tuning a strategy on synthetic data and evaluating on held out real periods.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
