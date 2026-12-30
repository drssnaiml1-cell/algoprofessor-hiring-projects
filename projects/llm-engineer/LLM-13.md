<div align="center">

# LLM-13 · LLMOps: Prompt Versioning, Regression Testing and Rollback

**LLM Engineer · Build project**

[← LLM-12](LLM-12.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-14 →](LLM-14.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/MLOps-0B1F3A?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Evaluation-C9A227?style=flat-square" alt="Evaluation">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Prompt changes ship to production with less testing than a CSS change, and they break more.

## 📌 Problem

Build the operational layer around a language model application: versioned prompts, a regression test suite with golden outputs, an evaluation gate in continuous integration, canary deployment and one-command rollback. Demonstrate it by shipping a prompt change that silently breaks a behaviour and showing that the gate catches it before release.

## 📡 Data

A task suite you build for your chosen application, with 150–300 cases covering normal inputs, edge cases, adversarial inputs and known past failures. The regression suite is the deliverable artefact.

## 🛠️ Tools

Python, Promptfoo or DeepEval or LangSmith, Git for prompt versioning, GitHub Actions, an LLM judge with a human-labelled calibration set, FastAPI, Docker.

## 🧭 Where to start

Non-determinism makes golden-output testing hard, so test properties and judged quality rather than exact strings, and pin temperature to zero where the model allows it. Calibrate your LLM judge against 100 human labels and report agreement, otherwise the gate is measuring a model’s opinion of a model. The induced-regression demonstration is what proves the system works, so design that experiment early.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
