<div align="center">

# ARC-02 · Data Contracts and Automated Quality Gates

**AI Architect · Build project**

[← ARC-01](ARC-01.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-03 →](ARC-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/MLOps-2BB673?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Data_Science-C9A227?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Bad data reaches production far more often than bad models, and it is cheaper to stop at the boundary.

## 📌 Problem

Implement data contracts between a producer and a consumer, enforced automatically in continuous integration and at runtime, covering schema, semantics, distribution and freshness. Build a fault catalogue of at least ten realistic data defects, and measure what fraction each layer of checking catches and how long each check costs.

## 📡 Data

Any multi-source open dataset with genuine messiness: data.gov.in municipal datasets, OpenAQ air quality feeds, or GTFS transit feeds, with a fault injector you write to create each defect class.

## 🛠️ Tools

Python, Great Expectations or Soda or Pandera, dbt for transformation tests, Apache Airflow or Dagster, DuckDB, Pydantic, GitHub Actions.

## 🧭 Where to start

Distributional checks are where the interesting engineering lives: a column that is still a valid float but whose mean has moved three standard deviations is the defect that silently corrupts a model. Measure false alarms too, since a quality gate that fires every day is switched off within a fortnight. Report the catch rate per defect class rather than a single aggregate, because schema checks catch everything easy and nothing important.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
