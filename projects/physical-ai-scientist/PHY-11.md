<div align="center">

# PHY-11 · Federated Learning on Actual Phones

**Physical AI Scientist · Build project**

[← PHY-10](PHY-10.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-12 →](PHY-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_AI-0B1F3A?style=flat-square" alt="Edge AI">
  <img src="https://img.shields.io/badge/ML-2BB673?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Trustworthy_AI-C9A227?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/Systems-E2655A?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** On-device personalisation is how consumer AI improves without harvesting personal data.

## 📌 Problem

Implement on-device training or fine-tuning on real mobile phones for a personalisation task, such as adapting a keyboard model or a gesture classifier to an individual user. Measure the practical constraints that simulations ignore: battery drain, thermal throttling, training time on a mid-range device, and the accuracy gain personalisation actually delivers per user.

## 📡 Data

A task with genuine per-user variation: typing or swipe patterns collected from volunteers with consent, accelerometer gesture data, or a personalised keyword set. Per-user data heterogeneity is the point.

## 🛠️ Tools

Python and Kotlin, TensorFlow Lite on-device training or ExecuTorch, Flower for the federated layer, Android Studio, battery and thermal profiling via Android’s own tooling.

## 🧭 Where to start

On-device training is dominated by constraints that never appear in a simulator: the phone throttles, the user closes the app, the battery is at 20 per cent. Build the scheduler that waits for charging and idle, since that is the realistic deployment pattern. Report per-user gains with their spread, because personalisation that helps the average user and harms a quarter of them is not a success.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
