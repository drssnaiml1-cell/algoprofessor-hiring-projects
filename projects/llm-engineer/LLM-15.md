<div align="center">

# LLM-15 · Auditing a Language Model for Social Bias in the Indian Context

**LLM Engineer · Build project**

[← LLM-14](LLM-14.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-16 →](LLM-16.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Trustworthy_AI-0B1F3A?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/NLP-2BB673?style=flat-square" alt="NLP">
  <img src="https://img.shields.io/badge/LLM-C9A227?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Western bias benchmarks do not measure the axes that matter in India, and the measurement instruments themselves have to be built.

## 📌 Problem

Construct an evaluation instrument for social bias along axes relevant to India, such as region, language, gender and occupation stereotypes, and audit several open models with it. Measure bias in generation and in downstream task behaviour, report uncertainty, and then test whether a mitigation such as instruction prefixing or fine-tuning actually reduces it or merely hides it.

## 📡 Data

Build a templated probe set in the style of StereoSet and CrowS-Pairs but with Indian context, validated by at least three annotators; IndicSentiment and occupation-association templates for downstream measurement.

## 🛠️ Tools

Python, Transformers, open models of several sizes and families, scipy for significance testing, fairlearn, Gradio for the annotation interface.

## 🧭 Where to start

Instrument construction is most of the work and the most valuable part; a careless template set measures its own artefacts rather than the model. Validate items with multiple annotators and discard those without agreement. Report confidence intervals and compare against a shuffled-label control, because bias scores are noisy and small differences between models are routinely over-interpreted. Handle the material carefully and document the ethical considerations of constructing stereotype probes.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
