<div align="center">

# DSC-15 · Recommendation Beyond Accuracy: Diversity, Novelty and Feedback Loops

**Data Scientist · Build project**

[← DSC-14](DSC-14.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-16 →](DSC-16.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Graph_ML-0B1F3A?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Recommenders shape what people see, and optimising only for clicks produces a system that eats its own tail.

## 📌 Problem

Build a recommender over an interaction graph and evaluate it on accuracy together with diversity, novelty, catalogue coverage and popularity bias. Then simulate the feedback loop over several retraining rounds, where the model’s own recommendations generate the next round’s training data, and measure how quickly the catalogue collapses toward popular items.

## 📡 Data

MovieLens 1M or 25M, Amazon Reviews categories, or H&M transactions which include a genuine temporal dimension.

## 🛠️ Tools

Python, RecBole or LightFM, PyTorch Geometric for the graph variant, implicit for matrix factorisation baselines, pandas, matplotlib.

## 🧭 Where to start

The feedback-loop simulation is the contribution and it is straightforward to build: recommend, sample simulated user responses biased toward what was shown, retrain, repeat, and plot catalogue coverage falling round by round. Popularity-biased baselines score deceptively well on offline accuracy metrics, which is itself the point. Report the Gini coefficient of exposure across items, since it makes the concentration effect legible at a glance.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
