<div align="center">

# DSC-02 · Offline RL for Inventory Decisions from Historical Logs

**Data Scientist · Build project**

[← DSC-01](DSC-01.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-03 →](DSC-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Most businesses have years of decision logs and no simulator; offline RL is the only honest way to use them.

## 📌 Problem

Learn an inventory or pricing policy purely from a fixed historical dataset without environment interaction, and address the core difficulty of offline RL, which is that the learned policy wants to take actions the data never contains. Compare behaviour cloning, conservative Q-learning and a simple optimisation baseline, and evaluate with off-policy estimators rather than a simulator you built to flatter your own policy.

## 📡 Data

M5 retail sales for demand and price history, Corporación Favorita for a second domain; construct the offline RL dataset by defining state, action and reward over the logs and publishing that construction.

## 🛠️ Tools

Python, d3rlpy or CORL for offline algorithms, Gymnasium for a sanity-check simulator, pandas, scikit-learn for the behaviour policy estimate, matplotlib.

## 🧭 Where to start

Off-policy evaluation is the hard and honest part; use doubly robust and weighted importance sampling estimators and report their confidence intervals, which will be wide, because reporting a wide interval is correct and a point estimate is not. A newsvendor or base-stock optimisation baseline is strong and classical; if your RL policy does not beat it, that is a publishable finding and you should say so plainly. Dataset construction decisions determine the result, so document and ablate them.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
