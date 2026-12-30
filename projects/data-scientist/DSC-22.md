<div align="center">

# DSC-22 · Water Resource Intelligence from Satellite and Ground Data

**Data Scientist · Build project**

[← DSC-21](DSC-21.md) &nbsp;·&nbsp; [All Data Scientist projects](README.md) &nbsp;·&nbsp; [DSC-23 →](DSC-23.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Science-0B1F3A?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Time_Series-2BB673?style=flat-square" alt="Time Series">
  <img src="https://img.shields.io/badge/CV-C9A227?style=flat-square" alt="CV">
  <img src="https://img.shields.io/badge/Sustainability-E2655A?style=flat-square" alt="Sustainability">
</p>

> 🎯 **Why it matters:** Groundwater depletion is India’s slowest-moving and most serious resource crisis, and the measurement is sparse.

## 📌 Problem

Build a monitoring and forecasting system for a water resource: surface water extent for reservoirs and tanks from satellite imagery, or groundwater level from well observations combined with rainfall and extraction proxies. Produce a forecast with uncertainty at a horizon useful for allocation decisions, and validate against withheld observations.

## 📡 Data

India-WRIS reservoir and groundwater data, Central Ground Water Board well level observations, JRC Global Surface Water and Sentinel-2 for surface extent, IMD rainfall as the driving covariate.

## 🛠️ Tools

Python, Google Earth Engine for water indices (NDWI, MNDWI), xarray, LightGBM and a temporal model in PyTorch, geopandas, statsmodels, folium.

## 🧭 Where to start

Well observation records are irregular, sparse and contain transcription errors, so a careful data-cleaning and gap-handling protocol is a real part of the contribution and should be documented, not hidden. Rainfall-to-groundwater response has a lag that varies by aquifer, and estimating that lag per location is more informative than a single national model. Report uncertainty, because an allocation decision made on a confident wrong forecast causes real harm.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
