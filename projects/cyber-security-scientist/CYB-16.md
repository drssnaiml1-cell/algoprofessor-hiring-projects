<div align="center">

# CYB-16 · Deepfake and Synthetic Media Attribution that Generalises to Unseen Generators

**Cyber Security Scientist · Research project**

[← CYB-15](CYB-15.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-17 →](CYB-17.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Media_Forensics-2BB673?style=flat-square" alt="Media Forensics">
</p>

## 📌 Problem

Detectors trained on outputs of known generative models collapse when a new generator or a new post processing pipeline appears, and social media compression removes the artefacts most detectors rely upon. Attribution, meaning identification of which generator produced a piece of media, is even less robust. The open problem is a forensic method whose signal derives from properties common to a class of generative processes rather than artefacts of a specific model, and that survives realistic distribution channels.

## 🧭 Where to start

Investigate detection based on physical or statistical inconsistencies that any synthesis process must produce, evaluated strictly on generators released after the training data was fixed. Include realistic social media compression and re encoding in the evaluation pipeline. Report performance separately for each unseen generator rather than pooled.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
