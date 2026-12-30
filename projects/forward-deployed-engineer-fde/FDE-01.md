<div align="center">

# FDE-01 · Speech-to-Speech Translation for Indian Classroom Content

**Forward Deployed Engineer (FDE) · Build project**

[All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-02 →](FDE-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-0B1F3A?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/DL-C9A227?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** India’s education content is overwhelmingly English and its learners are overwhelmingly not.

## 📌 Problem

Build a pipeline that takes a recorded lecture in English and produces the same lecture in an Indian language with natural prosody, preserving technical terminology and speaker timing. Compare a cascaded pipeline (ASR, machine translation, TTS) against a direct speech-to-speech approach on quality, latency and terminology preservation, and handle the terminology problem explicitly with a glossary.

## 📡 Data

AI4Bharat NPTEL lecture data for in-domain audio; IndicVoices (gated) and Common Voice for speech; IndicTrans2 and Indic Parler-TTS as components.

## 🛠️ Tools

Python, Whisper or IndicConformer for ASR, IndicTrans2, Indic Parler-TTS or AI4Bharat TTS, pydub and ffmpeg for alignment, BLEU and chrF for translation, UTMOS or a small MOS study for speech quality.

## 🧭 Where to start

Technical terms are where cascaded pipelines embarrass themselves: “gradient descent” becomes something unrecognisable. Build a protected glossary and force it through translation, then measure term accuracy separately from BLEU, because BLEU will not notice. Timing matters for classroom use, so measure drift between the original and dubbed track and state whether your output is actually usable over a 40-minute lecture.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
