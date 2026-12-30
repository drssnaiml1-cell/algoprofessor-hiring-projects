<div align="center">

# AGT-08 · Voice-First Advisory in the Farmer’s Own Language

**Agentic AI Scientist · Build project**

[← AGT-07](AGT-07.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-09 →](AGT-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Agentic_AI-C9A227?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Literacy and script are the real barriers to rural digital services, not connectivity.

## 📌 Problem

Build a voice-first question answering system for agricultural advisory in an Indian language, grounded in authoritative sources so it cannot invent agronomic advice. Evaluate end to end, from spoken question to spoken answer, measuring task success, groundedness and the latency a user actually experiences, and include a refusal path for questions outside the knowledge base.

## 📡 Data

Kisan Call Centre transcripts and state agricultural university advisories as the grounding corpus, ICAR package-of-practices documents, IndicVoices or Common Voice for ASR adaptation, plus 100 spoken questions recorded with consented speakers.

## 🛠️ Tools

Python, Whisper or IndicConformer for ASR, a retrieval stack over the advisory corpus, IndicTrans2 if the corpus language differs from the query language, Indic TTS, Twilio or an IVR simulator, FastAPI.

## 🧭 Where to start

Errors compound through the chain, so measure each stage separately as well as end to end; a 15 per cent word error rate becomes a 40 per cent task failure and only stage-wise measurement shows you where to spend. Agronomic advice must be grounded with citations and must refuse when unsupported, because wrong pesticide advice has physical consequences. Latency over a voice channel is a hard product constraint; state your budget and measure against it.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
