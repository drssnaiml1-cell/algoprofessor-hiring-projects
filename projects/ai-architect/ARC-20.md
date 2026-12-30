<div align="center">

# ARC-20 · Data Engineering for Real Time Inventory Truth across Fragmented Retail Systems

**AI Architect · Research project**

[← ARC-19](ARC-19.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-21 →](ARC-21.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Distributed_Consistency-2BB673?style=flat-square" alt="Distributed Consistency">
</p>

## 📌 Problem

Available to promise inventory is computed from many systems with independent latencies and reconciliation cycles, so the number shown to a customer is frequently wrong, producing either lost sales or cancelled orders. Strong consistency across these systems is impractical. The open problem is a reconciliation architecture that produces a probabilistic inventory position with calibrated confidence, and an order acceptance policy that optimises against that distribution rather than a point estimate.

## 🧭 Where to start

Explore probabilistic state reconciliation with sources of differing latency and reliability, feeding an acceptance policy that trades lost sales against cancellations at explicit cost weights. Evaluate against realised cancellation and stockout rates. Report the improvement over point estimate acceptance under equal inventory.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
