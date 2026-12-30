<div align="center">

# PHY-18 · Long Tail Rare Event Perception with Data Efficient Generation of Safety Critical Scenarios

**Physical AI Scientist · Research project**

[← PHY-17](PHY-17.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-19 →](PHY-19.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Generative_Models-2BB673?style=flat-square" alt="Generative Models">
</p>

## 📌 Problem

Perception systems achieve excellent aggregate accuracy while failing on rare configurations such as unusual vehicle loads, atypical pedestrian postures or debris, and these rare cases dominate the residual safety risk. Collecting real examples is impractical because the events are rare by definition. The open problem is generating safety critical training scenarios that are both physically plausible and genuinely informative, with a principled criterion for which generated scenarios improve safety rather than merely increasing data volume.

## 🧭 Where to start

Investigate generation guided by a model of current perception failure boundaries, so that synthesis targets the region where the system is uncertain and consequences are severe. Validate that training on generated scenarios improves performance on held out real rare events, which requires assembling such a set. Report improvement on the tail rather than aggregate metrics.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
