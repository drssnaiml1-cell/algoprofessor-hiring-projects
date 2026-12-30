<div align="center">

# DSC-06 · Backtest Integrity: Quantifying How Projects Fool Themselves

**Data Scientist · Build project**

[← DSC-05](DSC-05.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-07 →](DSC-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Nearly every published retail trading strategy is an artefact of bad backtesting, and demonstrating that rigorously is more valuable than another strategy.

## 📌 Problem

Take a simple, defensible trading rule and quantify how much its apparent performance changes under each methodological flaw added one at a time: survivorship bias, look-ahead bias, zero transaction costs, no slippage, in-sample parameter selection, and multiple-testing of many rule variants. Produce a table showing the cumulative inflation of the Sharpe ratio from flaws alone.

## 📡 Data

NSE bhavcopy historical equity data including delisted securities, Yahoo Finance via yfinance for convenience, and a documented reconstruction of the index constituent history, which is what makes survivorship correction possible.

## 🛠️ Tools

Python, pandas, vectorbt or backtrader, numpy, a deflated Sharpe ratio implementation, matplotlib.

## 🧭 Where to start

Build the flawed backtest first and the corrected one second, so you can measure each correction’s effect. Multiple testing is the largest and least appreciated effect: searching 500 parameter combinations guarantees an impressive best result from pure noise, and demonstrating this with random data is the most convincing experiment in the project. The deliverable is the inflation table and a reusable, honest backtest harness, not a profitable strategy.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
