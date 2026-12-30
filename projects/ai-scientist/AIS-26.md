<div align="center">

# AIS-26 · Few Shot Cross Region Transfer for Crop Disease Recognition under Extreme Long Tail Distributions

**AI Scientist · Research project**

[← AIS-25](AIS-25.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-27 →](AIS-27.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Transfer_Learning-2BB673?style=flat-square" alt="Transfer Learning">
</p>

## 📌 Problem

Disease recognition models trained on curated leaf image collections collapse in the field because of background clutter, illumination variation, co occurring stresses and a long tail in which the economically damaging diseases are the rarest in the training data. Collecting labelled data for every disease in every region is infeasible. The open problem is a recognition system that transfers to an unseen agroclimatic region with a handful of local examples while maintaining sensitivity on the rare tail classes that drive economic loss.

## 🧭 Where to start

Investigate representation learning on unlabelled field imagery combined with tail aware few shot adaptation and explicit modelling of co occurring stress, since a nutrient deficiency and a fungal infection can present similarly. Construct a genuinely cross region evaluation with no overlap in fields. Report per class recall on the tail, weighted by economic loss per disease.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
