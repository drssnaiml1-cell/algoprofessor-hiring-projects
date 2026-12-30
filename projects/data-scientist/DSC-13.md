<div align="center">

# DSC-13 · Fraud Rings: Detection on Transaction Graphs

**Data Scientist · Build project**

[← DSC-12](DSC-12.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-14 →](DSC-14.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Graph_ML-0B1F3A?style=flat-square" alt="Graph ML">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Organised fraud is invisible per transaction and obvious in the graph, which is why graph methods earn their cost here.

## 📌 Problem

Build a fraud detection system over a transaction or account graph that finds coordinated rings rather than isolated anomalous transactions. Compare graph neural networks against feature-engineered tabular models that encode graph statistics, and against classical community detection, measuring precision at a fixed investigation budget and the detection of entire rings rather than single accounts.

## 📡 Data

AMLSim or the PaySim money-laundering simulators which generate labelled rings, Elliptic bitcoin transaction graph, and DGFraud benchmark graphs.

## 🛠️ Tools

Python, PyTorch Geometric or DGL, NetworkX for classical community detection, LightGBM with graph-derived features as the baseline, Neo4j for exploration, matplotlib.

## 🧭 Where to start

Hand-crafted graph features in a gradient boosting model are a formidable baseline and frequently match graph neural networks on these datasets, so include them or your comparison is unconvincing. Evaluate at ring level: finding one member of a ring and missing eight is not a detection. Temporal leakage is severe in transaction graphs, so split by time and build the graph only from edges existing before the prediction point.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
