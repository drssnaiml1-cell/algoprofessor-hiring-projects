<div align="center">

# AIS-09 · Low-Resource ASR for an Under-Served Dialect

**AI Scientist · Build project**

[← AIS-08](AIS-08.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-10 →](AIS-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/DL-0B1F3A?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Speech is the interface for the next three hundred million users, and the dialects they speak have no training data.

## 📌 Problem

Fine-tune a multilingual speech recognition model for a specific regional dialect or accent with under 10 hours of labelled audio, and quantify the gain from each intervention: fine-tuning, a domain language model for decoding, and targeted data collection. Report word and character error rate against the zero-shot baseline, broken down by speaker age, gender and recording condition.

## 📡 Data

Common Voice Indic subsets, Shrutilipi, IndicVoices (gated), plus 2–5 hours you record with consented speakers under a documented protocol with a read script and spontaneous prompts.

## 🛠️ Tools

Python, Whisper or IndicConformer, Transformers with CTC or seq2seq fine-tuning, KenLM for shallow fusion, torchaudio, jiwer for error rates, Audacity for annotation.

## 🧭 Where to start

Collect a small evaluation set of your target dialect before you do anything else; without it you cannot tell whether anything helped. A language model in decoding is frequently a larger gain than more fine-tuning hours, and it is far cheaper, so measure both. Report per-speaker breakdown, because an aggregate error rate hides that the model fails on elderly speakers and on the one person who speaks quickly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
