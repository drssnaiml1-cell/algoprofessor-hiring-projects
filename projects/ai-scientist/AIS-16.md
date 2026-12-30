<div align="center">

# AIS-16 · Temporal Graph Learning for Dynamic Networks

**AI Scientist · Build project**

[← AIS-15](AIS-15.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-17 →](AIS-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Graph_ML-0B1F3A?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Time_Series-C9A227?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/ML-E2655A?style=flat-square" alt="ML">
</p>

> 🎯 **Why it matters:** Real networks change, and most graph machine learning pretends they do not.

## 📌 Problem

Model a network that evolves over time, such as a social, transport or communication graph, and predict future links or node states using temporal graph methods. Compare static graph neural networks on snapshots, discrete-time temporal models and continuous-time methods, and evaluate strictly on future data with no access to later edges.

## 📡 Data

Temporal Graph Benchmark datasets, SNAP temporal networks such as Reddit, Wikipedia edits and email networks, or a transport network you build from GTFS feeds.

## 🛠️ Tools

Python, PyTorch Geometric Temporal or DyGLib, TGN and TGAT implementations, NetworkX, pandas, matplotlib.

## 🧭 Where to start

The simplest baseline, predicting that recent edges recur, is extremely strong on temporal link prediction and must be included or your results are not interpretable. Negative sampling choice silently determines the ranking of methods in this literature, so use the benchmark’s prescribed sampling and say what it is. Evaluate on strictly future edges, and check for the common bug of including the target edge in the graph used to compute its own embedding.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
