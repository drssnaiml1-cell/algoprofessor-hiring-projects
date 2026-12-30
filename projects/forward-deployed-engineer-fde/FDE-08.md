<div align="center">

# FDE-08 · Deploying Into a System You Do Not Control

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-07](FDE-07.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-09 →](FDE-09.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/FDE-0B1F3A?style=flat-square" alt="FDE">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/Data_Engineering-C9A227?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Agentic_AI-E2655A?style=flat-square" alt="Agentic AI">
</p>

> 🎯 **Why it matters:** Enterprise reality is a legacy system with no API, an administrator who will not grant access, and a security review.

## 📌 Problem

Build an AI capability that integrates with a system you cannot modify, such as an ERP, a shared spreadsheet workflow, an email inbox or a web portal, and solve the integration constraints: authentication, rate limits, data egress rules, audit logging and graceful failure. Document the architecture decisions forced by constraints rather than chosen freely.

## 📡 Data

Use a realistic stand-in you set up: an open-source ERP such as ERPNext, a Moodle instance, or an IMAP mailbox, populated with synthetic data. Treat it as an immovable third-party system and do not modify it.

## 🛠️ Tools

Python, FastAPI, the target system’s APIs or Playwright where none exists, Celery or a task queue for retries and rate limiting, structured logging, Docker, Postgres.

## 🧭 Where to start

Design for the failure path first: what happens when the legacy system is down, slow, or returns something unexpected, since in enterprise deployment this is most of the engineering. Idempotency is essential because you will retry, and retrying a non-idempotent write creates duplicate records that someone has to clean up by hand. Keep an audit log of every action the system took on the external system, as this is the first thing a security review asks for.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
