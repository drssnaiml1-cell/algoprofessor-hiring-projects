<div align="center">

# AGT-05 · Computer-Use Agent for Legacy Form Filling

**Agentic AI Scientist · Build project**

[← AGT-04](AGT-04.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-06 →](AGT-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Agentic_AI-0B1F3A?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Hundreds of thousands of Indian back-office hours go into re-keying data into systems with no API; screen-level automation is the only route in.

## 📌 Problem

Build an agent that completes a structured data-entry task in a browser-based legacy form using screenshots and element trees, where no API exists. It must read a source document, locate the correct fields, enter values, validate what it entered against the source, and abort safely with a report when confidence is low. Measure field-level accuracy, task completion, and the rate of silent wrong entries, which is the metric that matters.

## 📡 Data

Build a deliberately awkward target: a locally hosted multi-page form (PHP or Flask) mimicking a government portal, with inconsistent field labels, hidden required fields and a confirmation page. Source documents from FUNSD or RVL-CDIP scanned forms.

## 🛠️ Tools

Python, Playwright, a vision-language model for element grounding, accessibility-tree extraction as the cheap path, PaddleOCR or docTR for the source document, pytest for the regression suite.

## 🧭 Where to start

Prefer the accessibility tree and the DOM over pixels wherever they exist; use vision only where the page hides structure. The real engineering is verification: after filling, read the page back and diff against the source, and treat any mismatch as an abort rather than a retry. A silent wrong entry is far more expensive than a refusal, so weight your metric accordingly and say so.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
