<div align="center">

# AGT-07 · Grounded Answering with Refusal: Calibrating When Not to Answer

**Agentic AI Scientist · Build project**

[← AGT-06](AGT-06.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-08 →](AGT-08.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/LLM-0B1F3A?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** In regulated industries a confident wrong answer is a liability and a refusal is a feature.

## 📌 Problem

Build a RAG system that must answer only when the retrieved evidence supports an answer and must refuse otherwise, with a citation for every claim it makes. Construct an evaluation set containing answerable questions, unanswerable questions whose topic is in the corpus, and out-of-domain questions, then report the full operating curve of answer rate against grounded accuracy.

## 📡 Data

SQuAD 2.0 for unanswerable questions with the same distribution as answerable ones; a domain corpus such as public service regulations or an open bank product terms set, with hand-written unanswerable questions for realism.

## 🛠️ Tools

Python, a retrieval stack of your choice, an NLI model (DeBERTa-MNLI) for entailment checking, logit-based and self-consistency confidence estimates, FastAPI, Streamlit for the citation viewer.

## 🧭 Where to start

The citation requirement does most of the work: force the generator to emit claim-level spans and verify each span against its cited chunk with an entailment model, then refuse when verification fails. Calibration is the deliverable, so report a risk-coverage curve rather than a single threshold. Unanswerable-but-on-topic questions are the hard class and the only ones that distinguish a real system from a demonstration.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
