<div align="center">

# AIS-27 · Physics Informed Hybrid Crop Modelling for Yield Prediction under Unprecedented Climate Conditions

**AI Scientist · Research project**

[← AIS-26](AIS-26.md) &nbsp;·&nbsp; [All AI Scientist projects](README.md) &nbsp;·&nbsp; [AIS-28 →](AIS-28.md)

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Machine_Learning-0B1F3A?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Physics_Informed_Learning-2BB673?style=flat-square" alt="Physics Informed Learning">
</p>

## 📌 Problem

Statistical yield models extrapolate poorly into climate conditions outside the historical record, which is precisely the regime that now matters. Mechanistic crop growth models extrapolate more safely but are inaccurate at the field scale because their parameters are calibrated regionally. The open problem is a hybrid formulation in which the learned component is constrained to remain physically admissible, so that predictions under unprecedented heat, water stress or carbon dioxide concentration remain bounded by plant physiology.

## 🧭 Where to start

Explore embedding the mechanistic model as a differentiable structural prior with learned residuals that are constrained by physiological limits, and evaluate specifically on withheld extreme seasons rather than random splits. Quantify extrapolation error growth as a function of distance from the training climate envelope.

## 📦 Submit

- [ ] A GitHub repository for this project, with code we can run
- [ ] A README that says what is new in your solution
- [ ] Results compared with a simple baseline

Use the [project README template](../../templates/PROJECT_README.md). When 5 projects are done, [apply](../../APPLY.md) to [ceo@algoprofessor.com](mailto:ceo@algoprofessor.com).
