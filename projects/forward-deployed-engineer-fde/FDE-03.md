<div align="center">

# FDE-03 · Document Intelligence for Indian Handwritten and Mixed-Script Forms

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-02](FDE-02.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-04 →](FDE-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/NLP-C9A227?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Indian records are handwritten, multi-script and photographed on phones; no global OCR stack handles that well.

## 📌 Problem

Build an end-to-end extraction pipeline for photographed Indian forms containing printed and handwritten fields in at least two scripts, producing structured output with per-field confidence. Evaluate per-field accuracy, not document accuracy, and report performance separately for printed, handwritten and Devanagari fields.

## 📡 Data

FUNSD and CORD for layout; IIIT Indic handwriting collections and IAM for handwriting; a self-collected set of 200 filled forms photographed under varied lighting, with the template designed by you to avoid personal data.

## 🛠️ Tools

Python, PaddleOCR or docTR, LayoutLMv3 or Donut for layout-aware extraction, a vision-language model as a comparison arm, OpenCV for dewarping and perspective correction, Levenshtein-based field metrics.

## 🧭 Where to start

Preprocessing earns more accuracy here than model choice: perspective correction, shadow removal and binarisation on a phone photograph often matter more than swapping the recogniser, so ablate preprocessing explicitly. Design your own blank form and fill it with synthetic persona data so you never handle real personal information. Report confidence calibration, because downstream human review is routed by confidence and a badly calibrated score makes the whole system useless.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
