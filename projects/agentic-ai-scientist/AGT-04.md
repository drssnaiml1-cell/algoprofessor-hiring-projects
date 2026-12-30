<div align="center">

# AGT-04 · Cost-Aware Agent Router Under a Hard Budget

**Agentic AI Scientist · Build project**

[← AGT-03](AGT-03.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-05 →](AGT-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Agentic_AI-0B1F3A?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/RL-2BB673?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/LLM_Optimization-C9A227?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Inference spend is the main operating cost of an AI product; routing is the margin.

## 📌 Problem

Given a stream of heterogeneous requests and a hard monthly budget, learn a router that assigns each request to one of several models of differing cost and capability, or to a cached answer, so as to maximise answered quality subject to the budget. Treat it as a constrained bandit problem and compare against three fixed policies: always-cheap, always-expensive, and a static difficulty threshold.

## 📡 Data

LMSYS Chatbot Arena human preference data for request diversity and pairwise quality signal; GSM8K and MMLU subsets for verifiable correctness; your own measured price and latency table per model.

## 🛠️ Tools

Python, contextual bandit implementation (LinUCB and Thompson sampling), sentence-transformers for request embedding, Ollama or vLLM for local models plus one hosted API, Redis for the semantic cache, FastAPI.

## 🧭 Where to start

Difficulty prediction from the prompt alone is the crux, and it is harder than it looks. Start with a cheap proxy: prompt length, embedding distance to a labelled difficulty set, and whether a small model’s self-consistency over three samples agrees. Report a cost-quality Pareto curve, not a single number, and include the semantic cache as a router arm since it usually dominates everything else on repeated traffic.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
