<div align="center">

# LLM-05 · Distilling a Task-Specific Small Model from a Large Teacher

**LLM Engineer · Build project**

[← LLM-04](LLM-04.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-06 →](LLM-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM_Optimization-0B1F3A?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Generative_AI-C9A227?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** The margin in applied AI comes from replacing a large general model with a small specialised one that is good enough.

## 📌 Problem

Take one narrow, high-volume task and distil a large teacher into a model under one billion parameters that matches the teacher within a stated tolerance at a fraction of the cost. Compare response distillation, rationale distillation (train on teacher reasoning traces) and direct supervised fine-tuning on human labels, and report the quality-cost frontier.

## 📡 Data

Choose a task with verifiable answers: support-ticket routing, Indic sentiment from IndicSentiment, or structured extraction from invoices. Generate the teacher’s labelled set yourself and publish it with the teacher version and prompts recorded, because an undocumented synthetic set is not reusable.

## 🛠️ Tools

Python, Transformers, TRL, a hosted or large open model as teacher, a small base such as Qwen 0.5B or SmolLM, ONNX Runtime or llama.cpp for deployment measurement, FastAPI.

## 🧭 Where to start

Rationale distillation usually beats response distillation at small scale, which is counterintuitive and worth demonstrating rather than assuming. Filter the teacher’s outputs before training on them; unfiltered teacher noise is the most common reason distillation underperforms, and a simple self-consistency filter over three teacher samples is cheap and effective. State the tolerance before you train, not after, or the result stops being a result.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
