<div align="center">

# DSC-33 · Demand Forecasting under Censored Observation and Endogenous Pricing Decisions

**Data Scientist · Research project**

[← DSC-32](DSC-32.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-34 →](DSC-34.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Econometrics-2BB673?style=flat-square" alt="Econometrics">
</p>

## 📌 Problem

Sales data censors demand whenever an item is out of stock, and the prices at which sales were observed were themselves set by an algorithm responding to forecast demand, creating a feedback loop that biases every subsequent forecast. Models trained naively on sales therefore learn the behaviour of the pricing system rather than of customers. The open problem is demand estimation that corrects for both censoring and endogenous pricing using only the historical operational record.

## 🧭 Where to start

Explore joint modelling of the demand process and the historical decision policy, with identification supported by exploration naturally present in the record such as pricing errors and stockout timing. Validate on a period containing deliberate randomised pricing. Quantify the profit consequence of ignoring the feedback loop.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
