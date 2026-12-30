<div align="center">

# CYB-22 · Industrial Control System Intrusion Detection that Distinguishes Attack from Physical Process Fault

**Cyber Security Scientist · Research project**

[← CYB-21](CYB-21.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-23 →](CYB-23.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Cyber_Security-0B1F3A?style=flat-square" alt="Cyber Security">
  <img src="https://img.shields.io/badge/Cyber_Physical_Systems-2BB673?style=flat-square" alt="Cyber Physical Systems">
</p>

## 📌 Problem

An anomaly in a control system may indicate an intrusion or an ordinary equipment fault, and the correct response differs completely between the two. Current detectors flag the anomaly without discriminating, so operators either ignore alerts or halt production unnecessarily. The open problem is discrimination between malicious manipulation and physical fault using the joint evidence of process physics and network behaviour, under the constraint that no traffic may be blocked or delayed.

## 🧭 Where to start

Investigate joint modelling of process invariants and network semantics, with the discrimination framed as hypothesis testing between a fault model and an attacker model. Evaluate on a physical or high fidelity control testbed with both injected faults and injected attacks. Report the confusion between the two classes explicitly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
