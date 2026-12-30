<div align="center">

# FDE-04 · Clinical Note Structuring with Verifiable Extraction

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-03](FDE-03.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-05 →](FDE-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Clinical text is the richest and least usable data in any hospital system.

## 📌 Problem

Extract structured fields from free-text discharge summaries, such as diagnoses, medications with dose and frequency, procedures and follow-up instructions, where every extracted value must be traceable to a character span in the source. Measure per-field precision and recall, and measure hallucination rate, defined as extracted values with no supporting span.

## 📡 Data

MIMIC-IV-Note (credentialed access, requires CITI training) or the de-identified n2c2 clinical NLP challenge sets. If access is not obtained in time, use synthetic discharge summaries generated from a template plus a public drug vocabulary, and state the substitution clearly.

## 🛠️ Tools

Python, spaCy and medspaCy, scispaCy or BioClinicalBERT, an LLM with constrained output as a comparison arm, RxNorm or the Indian national formulary for drug normalisation, rapidfuzz.

## 🧭 Where to start

Span-grounding is the entire discipline of this project: require the model to return offsets and reject any value whose offset does not contain it. Dose extraction is where errors become dangerous and where rule-based extraction still beats neural models, so include a rule baseline and be prepared for it to win. Report per-field numbers, since an average over fields hides that medications are extracted at 70 per cent while diagnoses reach 95.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
