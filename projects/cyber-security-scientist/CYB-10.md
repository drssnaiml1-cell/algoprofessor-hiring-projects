<div align="center">

# CYB-10 · Intrusion Detection for Consumer Internet of Things under Encrypted Traffic and Severe Class Imbalance

**Cyber Security Scientist · Research project**

[← CYB-09](CYB-09.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-11 →](CYB-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Cyber_Security-0B1F3A?style=flat-square" alt="Cyber Security">
  <img src="https://img.shields.io/badge/Network_Analytics-2BB673?style=flat-square" alt="Network Analytics">
</p>

## 📌 Problem

Consumer devices are frequently compromised and recruited into botnets, but detection must operate on encrypted traffic without payload inspection, on a gateway with limited compute, and against attacks that appear at a rate of a few events among billions of benign flows. Published detectors report excellent results on balanced benchmarks that bear no relation to this operating point. The open problem is a gateway detector that maintains a usable alert rate at realistic base rates while resisting evasion through traffic shaping.

## 🧭 Where to start

Consider side channel features from encrypted flows combined with device behavioural fingerprints and a detection threshold analysed under realistic base rates. Include an adaptive adversary that shapes traffic to mimic benign patterns. Report precision at operationally acceptable alert volumes per household per week.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
