<div align="center">

# PHY-14 · Ultra Low Power On Device Vision for Autonomous Weeding with Energy Constrained Inference

**Physical AI Scientist · Research project**

[← PHY-13](PHY-13.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-15 →](PHY-15.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Edge_Deep_Learning-0B1F3A?style=flat-square" alt="Edge Deep Learning">
  <img src="https://img.shields.io/badge/Model_Compression-2BB673?style=flat-square" alt="Model Compression">
</p>

## 📌 Problem

Autonomous weeding platforms must classify and act on plants at vehicle speed using battery power, in variable outdoor illumination and with soil occlusion. Accuracy sufficient for selective herbicide application requires model capacity that exceeds the energy budget, and standard compression degrades exactly the fine grained discrimination between crop and morphologically similar weed. The open problem is a compression and scheduling method that preserves fine grained discrimination while meeting a hard joules per hectare budget.

## 🧭 Where to start

Consider input adaptive computation in which easy scenes exit early and difficult scenes receive more capacity, combined with quantisation aware training that protects the discriminative subspace. Measure energy on the actual embedded hardware rather than estimating from operation counts. Report herbicide volume reduction as the operational outcome.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
