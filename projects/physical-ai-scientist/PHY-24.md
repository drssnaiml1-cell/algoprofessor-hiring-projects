<div align="center">

# PHY-24 · Vision Based Autonomous Inspection of Transmission Infrastructure with Rare Defect Sensitivity

**Physical AI Scientist · Research project**

[← PHY-23](PHY-23.md) &nbsp;·&nbsp; [All Physical AI Scientist projects](README.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Vision-0B1F3A?style=flat-square" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Remote_Inspection-2BB673?style=flat-square" alt="Remote Inspection">
</p>

## 📌 Problem

Aerial inspection of transmission lines produces enormous imagery in which the defects of interest, such as a cracked insulator or a damaged conductor strand, occupy a minute portion of the frame and occur rarely. Detectors trained on aggregate metrics miss these while performing well on common conditions. The open problem is detection at very small object scale with high recall on rare defect classes, under variable weather, background and viewing geometry.

## 🧭 Where to start

Investigate high resolution processing strategies that preserve small object detail without prohibitive computation, combined with tail aware training and hard negative mining from the vast background. Evaluate with recall at fixed inspector review budget. Report performance per defect class rather than pooled, since class frequency varies by orders of magnitude.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
