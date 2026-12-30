<div align="center">

# LLM-09 · Structured Output Generation with Guaranteed Validity

**LLM Engineer · Build project**

[← LLM-08](LLM-08.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-10 →](LLM-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-0B1F3A?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/LLM_Optimization-C9A227?style=flat-square" alt="LLM Optimization">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every enterprise integration needs the model’s output to be valid JSON against a schema, every time, not usually.

## 📌 Problem

Compare approaches to constrained generation that guarantee schema-valid output: prompt-and-retry, function calling, grammar-constrained decoding (GBNF), and finite-state constrained decoding. Measure validity rate, semantic accuracy, tokens consumed, latency and the degradation in answer quality that constraints impose, on a schema complex enough to be realistic.

## 📡 Data

Build an extraction task over real documents: invoices from CORD or FUNSD, or clinical report extraction from open discharge summaries, with a nested JSON schema containing arrays, enums, optional fields and numeric constraints.

## 🛠️ Tools

Python, Outlines or Guidance or LM Format Enforcer, llama.cpp GBNF grammars, Pydantic for schema and validation, vLLM structured output, jsonschema.

## 🧭 Where to start

Constrained decoding does not improve correctness, it only guarantees form, and distinguishing those two is the point of the project. Measure the quality tax: on some schemas, forcing a rigid field order measurably degrades extraction accuracy, and quantifying that is a genuinely useful finding. Include retry cost in the comparison, because prompt-and-retry looks competitive until you count the tokens of the third attempt.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
