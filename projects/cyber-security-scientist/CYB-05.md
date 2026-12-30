<div align="center">

# CYB-05 · Supply Chain Security for Machine Learning Artefacts

**Cyber Security Scientist · Build project**

[← CYB-04](CYB-04.md) &nbsp;·&nbsp; [All Cyber Security Scientist projects](README.md) &nbsp;·&nbsp; [CYB-06 →](CYB-06.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI_Security-0B1F3A?style=flat-square" alt="AI Security">
  <img src="https://img.shields.io/badge/MLOps-2BB673?style=flat-square" alt="MLOps">
  <img src="https://img.shields.io/badge/Systems-C9A227?style=flat-square" alt="Systems">
  <img src="https://img.shields.io/badge/FDE-E2655A?style=flat-square" alt="FDE">
</p>

> 🎯 **Why it matters:** A model file is executable code in most formats, and teams download them from the internet without a second thought.

## 📌 Problem

Build a scanning and attestation pipeline for machine learning artefacts: detect unsafe serialisation formats, scan model files and dependencies for known vulnerabilities, verify signatures, and produce a signed bill of materials for a model. Demonstrate the risk concretely with a benign payload in a pickle-serialised model that executes on load, inside your own sandbox.

## 📡 Data

Public model repositories as the scanning target population, your own deliberately crafted unsafe artefact for the demonstration, and public vulnerability databases for the dependency scan.

## 🛠️ Tools

Python, picklescan and ModelScan, Safetensors as the safe alternative, Syft and Grype for software bills of materials, Sigstore or cosign for signing, GitHub Actions, Docker with network isolation.

## 🧭 Where to start

The pickle demonstration must run inside a locked-down container with no network access, and the report must say so explicitly. Scan a sample of public models and report what fraction use unsafe formats; the number is usually higher than people expect and it makes the case on its own. The signing and attestation half is less dramatic and more useful, since it is the part an organisation can actually adopt.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
