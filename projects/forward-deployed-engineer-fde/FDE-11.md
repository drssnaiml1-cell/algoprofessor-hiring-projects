<div align="center">

# FDE-11 · Shipping to Real Users: A Measured Pilot

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-10](FDE-10.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-12 →](FDE-12.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/FDE-0B1F3A?style=flat-square" alt="FDE">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/MLOps-E2655A?style=flat-square" alt="MLOps">
</p>

> 🎯 **Why it matters:** Every AI system is theory until someone who did not build it depends on it.

## 📌 Problem

Take any system you have built and run a genuine pilot with real users over at least three weeks. Instrument it, define success before launch, collect usage and outcome data, run a structured feedback cycle, and report what the users actually did as opposed to what the team expected. Include the failures, the support burden and the features nobody used.

## 📡 Data

Usage telemetry you collect with informed consent, task outcome data, and structured user feedback. The pilot design, consent process and analysis plan must be written before launch and committed to the repository.

## 🛠️ Tools

Whatever the system requires, plus PostHog or a simple event logging table, a feedback mechanism in the product, a status page or support channel, and pandas for the analysis.

## 🧭 Where to start

Define success before launch and commit it to the repository with a timestamp, or the analysis will drift toward whatever the data happens to show. Instrument the funnel, since the most common finding is that users abandon at a step the team never considered difficult. Report the support burden in hours, because an AI feature that generates two hours of support per day is a net loss however impressive the model is, and that insight is the most professionally valuable lesson this project offers.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
