<div align="center">

# FDE-06 · Financial Document Intelligence Over Regulatory Filings

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-05](FDE-05.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-07 →](FDE-07.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/NLP-0B1F3A?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Data_Engineering-E2655A?style=flat-square" alt="Data Engineering">
</p>

> 🎯 **Why it matters:** Every analyst in the country reads the same filings by hand, and the extraction layer underneath is still unsolved.

## 📌 Problem

Build a system that extracts structured financial facts from Indian regulatory filings and annual reports, including values locked in tables and footnotes, and verifies internal consistency such as whether the extracted statements balance. Report per-field accuracy against a hand-built gold set and measure how often the consistency check catches an extraction error.

## 📡 Data

Annual reports and filings from BSE and NSE corporate filings, SEC EDGAR for comparison with a structured XBRL ground truth, and FinQA or TAT-QA for table reasoning benchmarks.

## 🛠️ Tools

Python, PyMuPDF and Camelot or pdfplumber for table extraction, LayoutLMv3 or a vision-language model, a constrained-output LLM, XBRL parsing for EDGAR comparison, pandas.

## 🧭 Where to start

Tables in Indian annual reports are a parsing nightmare of merged cells, footnote markers and multi-year columns, and this is where the project lives or dies, so start there. The internal consistency check is the cleverest part available to you: assets equal liabilities plus equity is a free label that catches extraction errors without any annotation. EDGAR’s XBRL gives you a large automatically labelled set for pretraining and calibration, which no Indian source provides.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
