<div align="center">

# AGT-03 · Self-Healing Data Pipeline Agent

**Agentic AI Scientist · Build project**

[← AGT-02](AGT-02.md) &nbsp;·&nbsp; [All Agentic AI Scientist projects](README.md) &nbsp;·&nbsp; [AGT-04 →](AGT-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Agentic_AI-0B1F3A?style=flat-square" alt="Agentic AI">
  <img src="https://img.shields.io/badge/Data_Engineering-2BB673?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/MLOps-C9A227?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Pipeline breakage is the single largest hidden cost in enterprise data teams; an agent that diagnoses and proposes fixes sells itself.

## 📌 Problem

Build an agent that monitors a running ETL pipeline, detects a break (schema drift, null spike, late-arriving partition, type change, duplicate load), diagnoses the cause from logs and data profiles, and proposes a patch as a pull request. The agent must never apply a fix automatically; it must produce a ranked diagnosis with evidence and a diff for human approval.

## 📡 Data

Build a pipeline over the NYC TLC trip records or data.gov.in open datasets, then write a fault injector that creates each break class on a schedule. The injector and its fault catalogue are the dataset contribution.

## 🛠️ Tools

Python, Apache Airflow or Dagster, DuckDB, Great Expectations or Pandera for contracts, an LLM for diagnosis, GitPython plus the GitHub API for the pull request, Docker Compose.

## 🧭 Where to start

Give the agent structured evidence, not raw logs: a schema diff, a column-level profile before and after, and the last five successful run signatures. Agents reason badly over megabytes of log text and well over a compact structured delta. Measure diagnosis accuracy as top-1 and top-3 against the known injected fault, and measure how often the proposed patch actually makes the pipeline green when applied in a sandbox.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
