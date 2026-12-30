<div align="center">

# AIS-17 · Downscaling Climate Projections to District Level

**AI Scientist · Build project**

[← AIS-16](AIS-16.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-18 →](AIS-18.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/DL-0B1F3A?style=flat-square" alt="DL">
  <img src="https://img.shields.io/badge/Data_Science-2BB673?style=flat-square" alt="Data Science">
  <img src="https://img.shields.io/badge/Sustainability-C9A227?style=flat-square" alt="Sustainability">
  <img src="https://img.shields.io/badge/CV-E2655A?style=flat-square" alt="CV">
</p>

> 🎯 **Why it matters:** Adaptation decisions are made at district level and climate models produce output at a resolution far too coarse to inform them.

## 📌 Problem

Build a statistical or deep learning downscaling model that maps coarse climate model output to local-scale rainfall or temperature, validate it against station observations, and quantify where it fails, particularly on extremes, which are the values adaptation planning actually depends on.

## 📡 Data

CMIP6 model output, IMD gridded rainfall and temperature for India, ERA5 reanalysis as predictor fields, and station data where available for independent validation.

## 🛠️ Tools

Python, xarray and netCDF4, a U-Net or super-resolution convolutional network in PyTorch, scikit-learn for statistical downscaling baselines, cartopy for maps, dask for out-of-core processing.

## 🧭 Where to start

Extremes are where downscaling matters and where mean-squared-error training fails, since the loss function rewards smoothing precisely the values you care about; evaluate on extreme quantiles separately and consider a loss that reflects that. Validate on held-out years, not held-out pixels, since adjacent pixels are not independent and pixel splits produce meaningless skill scores. State clearly what is projection and what is reconstruction, because conflating them overstates what the model can claim.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
