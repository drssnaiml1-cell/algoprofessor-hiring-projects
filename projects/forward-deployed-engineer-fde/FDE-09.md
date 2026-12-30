<div align="center">

# FDE-09 · Human-in-the-Loop Workflow with a Measured Handover

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-08](FDE-08.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-10 →](FDE-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/FDE-0B1F3A?style=flat-square" alt="FDE">
  <img src="https://img.shields.io/badge/Trustworthy_AI-2BB673?style=flat-square" alt="Trustworthy AI">
  <img src="https://img.shields.io/badge/ML-C9A227?style=flat-square" alt="ML">
  <img src="https://img.shields.io/badge/Systems-E2655A?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** Most valuable enterprise AI is not autonomy; it is a human doing twice the work with the machine’s help.

## 📌 Problem

Build a workflow where an AI system drafts and a human reviews, then measure the whole system rather than the model: throughput, end-to-end accuracy, reviewer time per item, and the automation rate achievable at a target quality. Design the confidence threshold that routes items to review, and measure the harm of over-trust, where reviewers approve wrong outputs because the machine looked confident.

## 📡 Data

A task with real review burden: document classification, invoice coding, support ticket triage or content moderation, using an open dataset plus a review interface you build and test with volunteers acting as reviewers under timed conditions.

## 🛠️ Tools

Python, FastAPI with a React or Streamlit review interface, a calibrated model with confidence output, Postgres for the audit trail, pandas for the time-and-motion analysis.

## 🧭 Where to start

Automation rate at a target quality is the business metric and it is what justifies the project, so make it the headline. Automation bias is real and measurable: seed a small number of deliberately wrong high-confidence outputs and count how many reviewers approve them, which is both an excellent experiment and a sobering one. Measure reviewer time directly, since the entire value proposition is time saved and it is routinely assumed rather than measured.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
