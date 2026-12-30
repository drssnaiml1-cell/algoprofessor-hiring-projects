<div align="center">

# DSC-03 · Bandits for Live Decisions Under Delayed Feedback

**Data Scientist · Build project**

[← DSC-02](DSC-02.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-04 →](DSC-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/RL-0B1F3A?style=flat-square" alt="RL">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every recommendation, notification and pricing decision is a bandit problem, and feedback never arrives instantly.

## 📌 Problem

Build a contextual bandit system for a live-style decision problem where the reward arrives after a delay, and compare epsilon-greedy, UCB, Thompson sampling and an offline-trained supervised policy. Study how performance degrades as delay increases and as the reward becomes sparser, and implement one practical mitigation such as delayed-reward imputation or batched updates.

## 📡 Data

Criteo display advertising or the Criteo conversion logs which contain real attribution delays; MovieLens for a recommendation variant with a simulated delay process.

## 🛠️ Tools

Python, Vowpal Wabbit or a hand-written bandit implementation, river for online learning, numpy, simulation harness with a configurable delay distribution, matplotlib.

## 🧭 Where to start

Replay evaluation on logged bandit data is subtle and must be done with a correct estimator; read the rejection-sampling replay method before writing code or your numbers will be optimistic and wrong. Delay changes the ranking of algorithms, and finding the delay at which Thompson sampling loses its advantage is a clean, quantitative result. Report cumulative regret with confidence bands over many simulation seeds, not a single run.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
