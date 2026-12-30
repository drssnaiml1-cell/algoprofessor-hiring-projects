<div align="center">

# AIS-18 · Deforestation and Land-Use Change Monitoring

**AI Scientist · Build project**

[← AIS-17](AIS-17.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-19 →](AIS-19.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/CV-0B1F3A?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/DL-2BB673?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Sustainability-C9A227?style=flat-square" alt="Sustainability">
  <img src="https://img.shields.io/badge/Data_Science-E2655A?style=flat-square" alt="Data Science">
</p>

> 🎯 **Why it matters:** Carbon markets, compliance and conservation all need verified land-cover change, and verification is the bottleneck.

## 📌 Problem

Build a change detection system over multi-temporal satellite imagery that identifies land-cover change, distinguishes genuine change from seasonal variation and atmospheric artefacts, and produces alerts with a confidence estimate. Validate against an independent change record and report false alert rate, which determines whether anyone acts on the output.

## 📡 Data

Sentinel-2 and Sentinel-1 radar imagery via Google Earth Engine or the Planetary Computer, Hansen Global Forest Change as a reference label source, Forest Survey of India reports for Indian validation.

## 🛠️ Tools

Python, Google Earth Engine or planetary-computer with STAC, rasterio and xarray, a Siamese U-Net or transformer change detector, torchgeo, geopandas, folium.

## 🧭 Where to start

Seasonal phenology is the dominant source of false alerts; a deciduous forest in the dry season looks like clearance to a naive detector, and handling this with multi-season baselines or radar is the core of the work. Sentinel-1 radar penetrates cloud and is therefore the key to monsoon-season monitoring in India. Report false alerts per thousand hectares per month, since that is the quantity that determines whether a forest department can act on your system.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
