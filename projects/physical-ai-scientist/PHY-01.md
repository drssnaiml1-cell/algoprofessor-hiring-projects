<div align="center">

# PHY-01 · 3D Scene Reconstruction from a Phone Walkthrough

**Physical AI Scientist · Build project**

[All Physical AI Scientist projects](README.md) &nbsp;·&nbsp; [PHY-02 →](PHY-02.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Physical_AI-C9A227?style=flat-square" alt="Physical AI">
</p>

> 🎯 **Why it matters:** Spatial capture from consumer phones is becoming the input layer for construction, insurance and retail.

## 📌 Problem

Reconstruct a navigable 3D representation of an indoor space from a single handheld phone video using neural radiance fields or 3D Gaussian splatting, then extract a measurable artefact such as room dimensions, floor area or object inventory. Evaluate reconstruction quality against tape-measure ground truth, and characterise how capture protocol (speed, loop closure, lighting, texture) affects error.

## 📡 Data

Self-captured video of three or four rooms with manually measured ground-truth dimensions; ScanNet or Matterport3D for pretraining comparison and for sanity-checking your pipeline.

## 🛠️ Tools

Python, COLMAP for structure from motion, Nerfstudio or gsplat for 3D Gaussian splatting, Open3D for mesh and measurement extraction, a phone camera, Colab GPU.

## 🧭 Where to start

Capture protocol dominates everything; a badly captured scene cannot be rescued by any method, so your controlled capture experiments are the real science here. Measure metric accuracy, in centimetres against tape, rather than reporting PSNR, because PSNR tells a client nothing. Textureless walls break structure from motion, which is exactly the common indoor case, so document that failure rather than avoiding it.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
