<div align="center">

# FDE-10 · Total Cost of Ownership for an AI Feature

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-09](FDE-09.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-11 →](FDE-11.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/FDE-0B1F3A?style=flat-square" alt="FDE">
  <img src="https://img.shields.io/badge/LLM_Optimization-2BB673?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/MLOps-C9A227?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** The decision to build or buy is made on cost over three years, and engineers are rarely able to produce the number.

## 📌 Problem

Build the same capability three ways, as a hosted API integration, as a self-hosted open model, and as a small fine-tuned task-specific model, then construct a complete cost model: inference, infrastructure, engineering effort, monitoring and the cost of errors. Find the request volume at which each option becomes cheapest, and state the assumptions that could overturn the conclusion.

## 📡 Data

A single well-defined task with measurable quality, such as classification, extraction or summarisation over an open dataset, so that the three implementations can be compared on identical quality terms.

## 🛠️ Tools

Python, a hosted API, vLLM or Ollama for self-hosting, PEFT for the fine-tuned variant, cloud pricing calculators, a spreadsheet or notebook model of costs, matplotlib.

## 🧭 Where to start

Quality must be held approximately equal across the three options or the comparison is meaningless; state the quality band you are comparing within. Engineering and maintenance effort dominates at low volume and is the cost that spreadsheets always omit, so estimate it from your own measured hours. Present the break-even volume as a curve with a sensitivity analysis, because the decision is a function of volume, not an opinion about technology.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
