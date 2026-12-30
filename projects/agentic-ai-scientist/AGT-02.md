<div align="center">

# AGT-02 · Planner–Executor Separation: Does Splitting the Brain Actually Help?

**Agentic AI Scientist · Build project**

[← AGT-01](AGT-01.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-03 →](AGT-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Agentic_AI-0B1F3A?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every agent vendor claims a planning layer; almost nobody publishes the controlled comparison.

## 📌 Problem

Implement one agent in two architectures over the same task suite and the same tool set: a single monolithic ReAct-style loop, and a planner that emits a task graph which a cheaper executor model carries out. Hold the task suite, tools and total token budget fixed. Measure success rate, total cost, latency and recovery behaviour after an induced tool failure.

## 📡 Data

A task suite you construct: 80 multi-step tasks over a mock e-commerce database (orders, refunds, inventory) seeded with Faker, plus 20 tasks requiring web retrieval from a locally cached document set. Publish the suite in the repository as the project’s reusable artefact.

## 🛠️ Tools

Python, LangGraph or CrewAI for the multi-agent variant, a large model for planning and a 7B–8B open model for execution via Ollama, Docker Compose for the mock services, Prometheus or plain JSON logs for metrics.

## 🧭 Where to start

The honest comparison is the whole project; architecture is the easy part. Equalise the budget, otherwise the planner variant simply wins by spending more. Inject failures deliberately: return a 500 from one tool, return stale data from another, and see which architecture notices. Expect the monolith to win on short tasks and the split to win only when the task graph has more than four dependent steps; report that crossover point, it is your result.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
