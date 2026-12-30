<div align="center">

# AGT-01 · Agent Reliability Harness: Measuring Tool-Calling Failure Modes

**Agentic AI Scientist · Build project**

[All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-02 →](AGT-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Agentic_AI-0B1F3A?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Enterprises will not deploy agents they cannot measure; the evaluation layer is becoming its own category of company.

## 📌 Problem

Build a harness that runs a tool-calling agent over a fixed task suite and produces a failure taxonomy rather than a single pass rate. Classify every failed trajectory into categories such as wrong tool selected, malformed arguments, hallucinated tool, correct tool with wrong order, premature termination, and infinite retry. Report pass rate, cost and mean steps per task alongside the taxonomy.

## 📡 Data

GAIA validation split (165 tasks, gated on Hugging Face) for general assistant tasks; τ-bench or τ²-bench retail and airline domains for policy-constrained tool use. Build a local toy suite of 60 tasks over a mock file system and calculator API as the first baseline so the project does not depend on gated access.

## 🛠️ Tools

Python, LangGraph or a hand-written loop, Pydantic for argument schemas, an open-weights model served by Ollama or vLLM plus one hosted model for comparison, SQLite for trajectory storage, Streamlit for the failure browser.

## 🧭 Where to start

Do not start with a framework. Write a 150-line agent loop yourself so you can log every tool call, its arguments and its result; frameworks hide exactly the data you need. The hard part is the classifier: hand-label 100 trajectories first, derive the taxonomy from what you actually see, then automate the labelling and report agreement with your hand labels. Fix the random seed and the task order, and run three repetitions per task, because agent pass rates are noisy.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
