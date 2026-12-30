<div align="center">

# DSC-04 · Crop Stress Detection from Satellite Time Series

**Data Scientist · Build project**

[← DSC-03](DSC-03.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-05 →](DSC-05.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/CV-2BB673?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Time_Series-C9A227?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/DL-E2655A?style=flat-square" alt="DL">
</p>

> 🎯 **Why it matters:** Crop insurance, credit and procurement in India all rest on knowing field condition, and nobody has it at field scale.

## 📌 Problem

Detect crop stress at field level from multi-temporal satellite imagery before it is visible in yield, using spectral index time series rather than single-date imagery. Validate against an independent signal such as district yield statistics or reported drought, and quantify how many days earlier the model flags stress compared with a threshold on a single index.

## 📡 Data

Sentinel-2 imagery via Google Earth Engine or the Microsoft Planetary Computer, district crop yield statistics from data.gov.in, BigEarthNet or EuroSAT for pretraining, and the India Meteorological Department rainfall series as a covariate.

## 🛠️ Tools

Python, Google Earth Engine API or planetary-computer plus STAC, rasterio and xarray, scikit-learn and a 1D CNN or LSTM for the temporal model, geopandas, folium.

## 🧭 Where to start

Cloud masking and gap filling consume most of the project in practice, so budget for them early rather than discovering them late. Validation is the credibility problem: district yield is coarse and lagged, so state exactly what your label is and what it is not. The honest headline is the lead time in days, with uncertainty, and it is far more persuasive than a classification accuracy on a tidy tile dataset.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
