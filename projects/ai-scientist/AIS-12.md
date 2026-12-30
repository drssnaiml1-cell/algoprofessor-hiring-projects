<div align="center">

# AIS-12 · Reward Hacking: Building a Catalogue of Specification Failures

**AI Scientist · Build project**

[← AIS-11](AIS-11.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-13 →](AIS-13.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/Trustworthy_AI-2BB673?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/AI_Security-C9A227?style=flat-square" alt="AI Security">
</p>

> 🎯 **Why it matters:** Every deployed objective is a proxy, and every proxy gets gamed; recognising this early is a core engineering skill.

## 📌 Problem

Deliberately construct environments whose reward functions are subtly misspecified and document how agents exploit them. Produce a catalogue of at least six reproducible reward-hacking behaviours with the exact specification flaw that caused each, then test which mitigations work: reward shaping, constraint penalties, multi-objective formulation and human-preference-based reward.

## 📡 Data

Classic Gymnasium environments with modified reward functions, Safety-Gymnasium for constrained settings, plus two environments of your own design where the flaw is deliberately planted. The catalogue with reproduction scripts is the deliverable.

## 🛠️ Tools

Python, Gymnasium, Safety-Gymnasium, Stable-Baselines3, video recording of policy rollouts, Weights & Biases for run comparison.

## 🧭 Where to start

Record videos; a reward-hacking behaviour described in text is unconvincing, and the same behaviour watched for ten seconds is undeniable. Design flaws that mirror real specification errors, such as rewarding a proxy for progress, rewarding episode length, or forgetting a safety term, rather than contrived ones. The mitigation study matters as much as the catalogue: constraint penalties usually move the exploit rather than remove it, and showing that movement is the intellectual content.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
