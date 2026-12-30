<div align="center">

# AIS-02 · Controllable Generation for Indian Design Contexts

**AI Scientist · Build project**

[← AIS-01](AIS-01.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-03 →](AIS-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-0B1F3A?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
</p>

> 🎯 **Why it matters:** Global image models render Indian clothing, scripts, signage and faces badly, and that gap is a product.

## 📌 Problem

Fine-tune a diffusion model with LoRA for a specific Indian visual domain, such as regional textile patterns, Devanagari or Modi-script signage, or traditional architectural elements, and build structural control with ControlNet so the output respects layout. Evaluate against the base model with a human preference study and an automated faithfulness metric, and document where the base model fails.

## 📡 Data

Curate your own LoRA training set of 200–800 images with documented provenance and licence, drawing from open museum collections, Openverse or Wikimedia Commons. Dataset curation and its licence audit are part of what we review.

## 🛠️ Tools

Python, Diffusers, Kohya\_ss or PEFT for LoRA training, ControlNet (canny, depth, scribble), CLIP score, a small preference study with at least 20 raters and inter-rater agreement, Gradio.

## 🧭 Where to start

Script rendering is the hardest case and the most valuable: diffusion models cannot spell Devanagari, so if you choose signage, evaluate with character-level accuracy by OCR rather than by eye. Keep the licence audit honest, because a model trained on scraped copyrighted art cannot be released, and we will ask to see the audit. Run the preference study blind and report agreement, or it carries no weight.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
