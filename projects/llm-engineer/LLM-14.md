<div align="center">

# LLM-14 · Serving Benchmark: Throughput, Latency and the Cost per Thousand Requests

**LLM Engineer · Build project**

[← LLM-13](LLM-13.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-15 →](LLM-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/MLOps-C9A227?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Serving configuration, not model choice, determines whether an AI feature is profitable.

## 📌 Problem

Benchmark language model serving stacks under realistic load patterns and produce a cost model in rupees per thousand requests. Measure how continuous batching, tensor parallelism, quantization and prefix caching each change the throughput-latency frontier, and identify where each one stops paying.

## 📡 Data

Request traces you construct with realistic input and output length distributions, derived from a public conversation dataset such as LMSYS-Chat-1M, plus a bursty arrival process rather than uniform load.

## 🛠️ Tools

Python, vLLM, SGLang, TGI or llama.cpp server, locust or vegeta for load generation, NVIDIA SMI for utilisation, a single cloud GPU instance with a known hourly price, matplotlib.

## 🧭 Where to start

Report the whole latency-throughput frontier, since a single throughput number is meaningless without the latency it was achieved at. Time-to-first-token and inter-token latency are perceived very differently by users and must be reported separately. Bursty arrivals expose queueing behaviour that uniform load hides, and the queueing behaviour is what causes production incidents.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
