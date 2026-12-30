<div align="center">

# ARC-01 · Streaming Lakehouse with Exactly-Once Guarantees

**AI Architect · Build project**

[All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-02 →](ARC-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Systems-2BB673?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/FDE-C9A227?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every analytics company eventually rebuilds this layer; understanding its failure modes is a durable skill.

## 📌 Problem

Build a streaming ingestion pipeline from an event source into a lakehouse table, and prove the delivery guarantee you claim. Inject failures deliberately: kill the consumer mid-batch, replay a partition, deliver duplicates and out-of-order events, then show whether the sink ends up correct. Compare at-least-once with deduplication against transactional exactly-once on correctness, latency and cost.

## 📡 Data

A synthetic event generator you write, modelled on a real schema such as ride bookings or payment events, running at a controlled rate; NYC TLC or Olist e-commerce data replayed as a stream to give realistic distributions.

## 🛠️ Tools

Python, Apache Kafka or Redpanda, Spark Structured Streaming or Flink, Delta Lake or Apache Iceberg, MinIO for object storage, Docker Compose, Prometheus and Grafana.

## 🧭 Where to start

The chaos experiments are the project; a pipeline that has never been killed mid-batch has not been tested. Build a correctness oracle first: an independent count of what was produced, so you can prove what arrived. Exactly-once is a property of the whole path including the sink, and discovering where your claimed guarantee actually breaks is the finding worth reporting.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
