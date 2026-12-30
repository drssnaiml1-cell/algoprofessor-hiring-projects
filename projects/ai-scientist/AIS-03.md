<div align="center">

# AIS-03 · Detecting and Attributing AI-Generated Media

**AI Scientist · Build project**

[← AIS-02](AIS-02.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-04 →](AIS-04.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Generative_AI-0B1F3A?style=flat-square" alt="Generative AI">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/AI_Security-C9A227?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/DL-E2655A?style=flat-square" alt="DL">
</p>

> 🎯 **Why it matters:** Provenance is becoming regulation, not a nicety; detection and watermarking are both live markets.

## 📌 Problem

Build a detector that distinguishes AI-generated from camera-captured images and, where possible, attributes the generator family. Test it honestly: on in-distribution generators, on a generator held out from training, and after realistic post-processing such as JPEG recompression, resizing, screenshotting and social-media re-encoding. Separately, implement an invisible watermark and measure its survival under the same transformations.

## 📡 Data

CNNDetection data, the FakeImageDataset, or GenImage; add your own generations from two or three model families; hold one family out entirely as the generalisation test.

## 🛠️ Tools

Python, PyTorch, timm backbones, frequency-domain features (FFT, DCT) as a second view, Invisible-Watermark or a DWT-DCT implementation, Albumentations for the post-processing pipeline, scikit-learn.

## 🧭 Where to start

Report held-out-generator performance as the headline and in-distribution performance as a footnote, because the in-distribution number is near-perfect and meaningless. Expect a sharp drop; quantifying that drop is the contribution. Frequency artefacts survive mild compression and die under heavy recompression, so your post-processing sweep is where the real curve appears.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
