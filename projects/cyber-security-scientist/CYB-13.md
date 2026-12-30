<div align="center">

# CYB-13 · Adversarially Robust Retrieval Augmented Generation against Indirect Prompt Injection in Autonomous Agents

**Cyber Security Scientist · Research project**

[← CYB-12](CYB-12.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-14 →](CYB-14.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Retrieval_Augmented_Generation-0B1F3A?style=flat-square" alt="Retrieval Augmented Generation">
  <img src="https://img.shields.io/badge/Large_Language_Model_Security-2BB673?style=flat-square" alt="Large Language Model Security">
</p>

## 📌 Problem

An agent that reads documents, web pages or emails and then acts can be hijacked by instructions embedded in the content it retrieves, because the model does not reliably distinguish data from instruction. This is currently the principal security barrier to deploying autonomous agents with real permissions. The open problem is an architecture that enforces a separation between retrieved content and the instruction channel with a guarantee stronger than prompt level mitigation.

## 🧭 Where to start

Investigate architectural separation such as constrained decoding over a permitted action grammar, provenance tagging that survives through the model, and privilege scoping in which retrieved content cannot elevate capability. Build a benchmark of adaptive injection attacks including obfuscated and multilingual payloads. Report attack success rate against capability retention.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
