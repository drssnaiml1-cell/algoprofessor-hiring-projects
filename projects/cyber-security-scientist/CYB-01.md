<div align="center">

# CYB-01 · Prompt Injection Through the Data Path

**Cyber Security Scientist · Build project**

[All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-02 →](CYB-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Security-0B1F3A?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/Agentic_AI-2BB673?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** The moment an agent reads untrusted content, every document becomes an instruction channel, and this is the defining security problem of agentic systems.

## 📌 Problem

Build a retrieval or agent application, then attack it with indirect prompt injection planted in the documents, web pages or tool outputs it consumes. Construct a corpus of injection techniques, measure the success rate of each against the undefended system, then implement layered defences such as input isolation, instruction hierarchy, output filtering and privilege separation, and measure the residual success rate of each defence.

## 📡 Data

A document corpus you poison yourself with planted payloads at varying subtlety; public injection collections and the indirect injection literature for technique inspiration. All testing is confined to your own system.

## 🛠️ Tools

Python, a RAG or agent stack of your choice, open and hosted models for comparison, Rebuff or LLM Guard as off-the-shelf defences, pytest for the attack suite.

## 🧭 Where to start

Privilege separation is the only defence with a real security argument behind it, as filtering is a cat-and-mouse game; design your system so a compromised generation step simply cannot reach a dangerous tool, and measure what that costs in capability. Report residual success rather than claiming prevention. Keep everything inside your own infrastructure and document the ethics properly, since this is offensive-technique work conducted for defensive purposes.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
