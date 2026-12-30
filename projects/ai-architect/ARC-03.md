<div align="center">

# ARC-03 · Change Data Capture Without Downtime

**AI Architect · Build project**

[← ARC-02](ARC-02.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-04 →](ARC-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
</p>

> 🎯 **Why it matters:** Keeping an analytical store in step with a live transactional database is the plumbing beneath every real-time dashboard.

## 📌 Problem

Implement change data capture from a transactional database into an analytical store, and measure replication lag, correctness after schema evolution, and behaviour during a primary failover. Compare log-based capture against query-based polling on lag, database load and completeness, especially for deletes, which polling misses entirely.

## 📡 Data

A transactional workload you generate against PostgreSQL or MySQL, seeded from an open order or booking dataset, with a load generator producing inserts, updates, deletes and periodic schema changes.

## 🛠️ Tools

PostgreSQL with logical replication, Debezium, Kafka, ClickHouse or DuckDB as the analytical sink, Docker Compose, Python for the load generator, Grafana.

## 🧭 Where to start

Deletes and updates are where query-based polling fails, and demonstrating that failure with a concrete data divergence is more convincing than any architecture diagram. Schema evolution mid-stream is the second failure, so plan an ALTER TABLE into your experiment. Report lag percentiles under load, not the mean, because the tail is what breaks a dashboard’s credibility.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
