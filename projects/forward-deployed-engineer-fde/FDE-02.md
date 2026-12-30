<div align="center">

# FDE-02 · Open-Vocabulary Detection Without Retraining

**Forward Deployed Engineer (FDE) · Build project**

[← FDE-01](FDE-01.md) &nbsp;·&nbsp; [All Forward Deployed Engineer (FDE) projects](README.md) &nbsp;·&nbsp; [FDE-03 →](FDE-03.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Generative_AI-C9A227?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** Every factory, warehouse and campus wants to detect its own objects and none of them want to annotate 10,000 images.

## 📌 Problem

Build a detection system that finds novel object categories specified in natural language at inference time, using an open-vocabulary detector, and evaluate honestly against a small supervised detector trained on 50, 200 and 1,000 annotated images of the same classes. Find the annotation budget at which supervised training overtakes zero-shot, which is the number a real deployment needs.

## 📡 Data

LVIS for long-tail vocabulary evaluation; a self-collected campus or workshop dataset of 300–600 images annotated by you with documented guidelines and an inter-annotator agreement check on a 50-image overlap.

## 🛠️ Tools

Python, GroundingDINO or OWLv2 or YOLO-World, Ultralytics for the supervised baseline, CVAT or Label Studio for annotation, pycocotools for mAP, OpenCV.

## 🧭 Where to start

Prompt sensitivity will dominate your zero-shot results: “a bolt” and “a hex bolt on a workbench” give different detections, so sweep prompt phrasing and report the variance rather than cherry-picking. The annotation crossover point is the headline, and it typically arrives sooner than people expect for narrow industrial classes. Do the inter-annotator check; it sets a ceiling on any mAP you can claim.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
