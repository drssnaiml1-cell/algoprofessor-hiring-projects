<div align="center">

# ARC-17 · Data Engineering for Synchrophasor Streams with Ordering, Loss and Time Synchronisation Faults

**AI Architect · Research project**

[← ARC-16](ARC-16.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-18 →](ARC-18.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Real_Time_Systems-2BB673?style=flat-square" alt="Real Time Systems">
</p>

## 📌 Problem

Wide area monitoring depends on synchronised measurements arriving at high rates from geographically dispersed units, and in practice packets are lost, arrive out of order and carry timestamps corrupted by satellite timing faults or spoofing. Downstream algorithms silently produce wrong system states. The open problem is a stream processing architecture that detects timing faults, reconstructs a consistent system view under loss, and communicates the resulting uncertainty to downstream applications.

## 🧭 Where to start

Explore timing fault detection from measurement physics rather than from the timestamps themselves, combined with reconstruction that carries explicit uncertainty. Evaluate under injected loss, reordering and timing attack scenarios at realistic rates. Report the accuracy of downstream state estimation with and without the proposed handling.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
