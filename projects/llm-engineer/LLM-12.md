<div align="center">

# LLM-12 · Preference Optimisation for a Narrow Assistant

**LLM Engineer · Build project**

[← LLM-11](LLM-11.md) &nbsp;·&nbsp; [All LLM Engineer projects](README.md) &nbsp;·&nbsp; [LLM-13 →](LLM-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/LLM-2BB673?style=flat-square" alt="LLM">
  <img src="https://img.shields.io/badge/Generative_AI-C9A227?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/Evaluation-E2655A?style=flat-square" alt="Evaluation">
</p>

> 🎯 **Why it matters:** Alignment from preferences is now standard practice, and doing it end to end at small scale teaches more than reading about it.

## 📌 Problem

Collect your own preference data for a narrow assistant task, train a reward model, then align a small language model using DPO and compare against supervised fine-tuning alone and against the base model. Measure win rate with a blind human evaluation and with an automated judge, and report how the two disagree, which is itself the most interesting result.

## 📡 Data

Generate response pairs from a base model for 500–1,000 prompts in your chosen narrow domain, then collect preferences from volunteers under a documented annotation guideline with an agreement check. HH-RLHF and UltraFeedback serve as comparison data.

## 🛠️ Tools

Python, TRL for DPO and reward modelling, PEFT with LoRA, a 1B–3B base model, Gradio for the annotation interface, scipy for agreement statistics.

## 🧭 Where to start

Annotation quality is the ceiling on everything downstream, so write the guideline first and measure inter-annotator agreement before training; agreement below about 0.6 means your preference signal is mostly noise. Automated judges have a documented bias toward longer answers, so control for response length in your comparison or your win rate is measuring verbosity. Check for the standard DPO failure of degenerate lengthening and report length statistics alongside win rate.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
