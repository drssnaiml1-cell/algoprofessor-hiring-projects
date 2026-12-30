<div align="center">

# CYB-11 · Provably Bounded Backdoor Risk in Models Trained on Third Party and Web Scraped Data

**Cyber Security Scientist · Research project**

[← CYB-10](CYB-10.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-12 →](CYB-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Cyber_Security-0B1F3A?style=flat-square" alt="Cyber Security">
  <img src="https://img.shields.io/badge/Machine_Learning_Security-2BB673?style=flat-square" alt="Machine Learning Security">
</p>

## 📌 Problem

Modern models are trained on data whose provenance cannot be verified, creating an opening for data poisoning that installs a backdoor triggered by an attacker chosen pattern. Existing defences are empirical and are repeatedly broken by adaptive attacks. The open problem is a training procedure that provides a certified bound on the influence any bounded fraction of poisoned samples can exert on the learned function, at accuracy levels competitive with standard training.

## 🧭 Where to start

Investigate certified defences based on partitioned ensembles or robust aggregation with formal influence bounds, and quantify the accuracy cost of certification. Evaluate against adaptive attacks designed with full knowledge of the defence. Report the certified radius achieved at each accuracy level rather than only empirical robustness.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
