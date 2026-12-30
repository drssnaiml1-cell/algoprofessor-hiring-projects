<div align="center">

# ARC-09 · Real Time Streaming Data Engineering for Continuous Physiological Monitoring with Late and Out of Order Events

**AI Architect · Research project**

[← ARC-08](ARC-08.md) &nbsp;·&nbsp; [All AI Architect projects](README.md) &nbsp;·&nbsp; [ARC-10 →](ARC-10.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Engineering-0B1F3A?style=flat-square" alt="Data Engineering">
  <img src="https://img.shields.io/badge/Streaming_Systems-2BB673?style=flat-square" alt="Streaming Systems">
</p>

## 📌 Problem

Bedside monitoring produces high rate physiological streams that arrive late, out of order and with device specific clock drift, while alarm models require windowed features computed correctly. Current pipelines either wait for completeness, which delays alarms, or emit early results that later prove wrong, which produces alarm fatigue. The open problem is a stream processing design that emits early alarm estimates with a stated revision probability and provides bounded consistency guarantees under clock skew.

## 🧭 Where to start

Consider watermark based processing with speculative emission and formally characterised revision semantics, plus device clock reconciliation from signal content rather than timestamps alone. Evaluate on real intensive care waveform data. Measure alarm latency, false alarm rate and revision frequency jointly.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
