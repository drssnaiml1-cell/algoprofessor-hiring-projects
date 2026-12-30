<div align="center">

# ARC-04 · Vector Database Benchmarking for Real Workloads

**AI Architect · Build project**

[← ARC-03](ARC-03.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-05 →](ARC-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
</p>

> 🎯 **Why it matters:** Every AI product now carries a vector store, and the choice is usually made from a blog post rather than a measurement.

## 📌 Problem

Benchmark several vector databases on a workload that resembles production: mixed insert and query traffic, metadata filtering, deletions, and index rebuilds, at a scale of several million vectors. Measure recall against exact search, query latency percentiles, index build time, memory footprint and behaviour under concurrent writes, which is where published benchmarks go quiet.

## 📡 Data

Big-ANN benchmark datasets such as SIFT1M, GIST1M and Deep1B subsets; or embeddings you generate from a text corpus, which gives realistic clustering that random vectors do not.

## 🛠️ Tools

Python, Qdrant, Milvus, Weaviate and pgvector, FAISS as the in-process reference, Docker Compose, locust or a custom async load generator, Grafana.

## 🧭 Where to start

Recall must be measured against exact nearest neighbours that you compute yourself, otherwise you are comparing speeds of systems returning different answers. Filtered search is the realistic case and the one where implementations diverge dramatically, so make it a first-class part of the benchmark. Concurrent write and query load is where most systems degrade, and it is the scenario most published comparisons omit.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
