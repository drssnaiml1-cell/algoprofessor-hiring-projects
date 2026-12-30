<div align="center">

# ARC-05 · Feature Store with Point-in-Time Correctness

**AI Architect · Build project**

[← ARC-04](ARC-04.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-06 →](ARC-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/MLOps-2BB673?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Training-serving skew is the most expensive silent bug in applied machine learning, and the feature store exists to prevent it.

## 📌 Problem

Build a feature store supporting offline training and online serving from the same definitions, and demonstrate point-in-time correctness: that a training example built for time t contains only information available before t. Then deliberately break it and quantify how much apparent accuracy the leakage creates, which is the number that justifies the whole architecture.

## 📡 Data

A temporal prediction task over an open dataset with timestamps: Favorita demand, credit card fraud, or a churn task constructed from MovieLens activity.

## 🛠️ Tools

Python, Feast or a hand-built implementation, DuckDB or Postgres for the offline store, Redis for the online store, pandas with as-of joins, pytest for the correctness tests.

## 🧭 Where to start

Build the leakage demonstration first; it is the motivation for everything else and it is dramatic. The as-of join is the technical core, so implement it yourself at least once before reaching for a framework. Write a test that compares a feature vector computed offline with the same vector computed online for the same entity and time, and run it in continuous integration, because that test is the entire value of a feature store.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
