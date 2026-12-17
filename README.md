# Fast-Charging EV Battery Thermal Management System (BTMS)

An ongoing research project at **BITS Pilani, Rajasthan**, under the guidance of **Prof. Srinibas Tripathy**, on developing efficient Battery Thermal Management Systems (BTMS) for **Extreme Fast Charging (XFC)** of lithium-ion batteries.

Fast charging is limited by heat: Joule heat grows with the square of current, so going from 2C to 6C multiplies it about **9×**. This project builds a verified CFD workflow to compare cooling strategies under such loads.

---

## Phase 1 – CFD Workflow Verification (Completed)

Two published BTMS studies were reproduced in **Ansys Fluent 2026 R1** to verify the simulation workflow before designing new systems.

### Study A – Liquid-Cooled 5×5 Pack (Active Cooling)
- 25 Samsung 30Q 18650 cells in aluminium casings with water cross-flow at **5C discharge**
- Geometry built in **Fusion 360 / SpaceClaim**; conformal swept mesh of **486,936 cells**
- Steady, laminar conjugate heat-transfer model
- Pack maximum temperature: **28.24 °C vs 27.89 °C published (+0.35 K)**
- Energy and mass imbalance both **below 1%**; within-cell gradient confirmed by hand calculation

### Study B – PCM + Annular Fins on a Single Cell (Passive Cooling)
- 18650 cell with **RT-42 paraffin PCM** and **0–8 aluminium fins** at **2C and 3C**
- **2D axisymmetric model** of about **14,000 cells**, compared with 847,210 cells in the paper's 3D model
- All **20 transient cases automated with Python + PyFluent**, including mesh generation, setup, solving and post-processing
- **19 of 20 cases within ±0.6 K** of the published 3D results
- PCM + 4 fins cut the 3C peak temperature from **85.9 °C to 39.1 °C (about 54%)**

### Key Findings
- **Latent heat is barely used:** at most **5.2%** of the PCM melts in a single discharge, and none at 2C. Fins and sensible heat do most of the cooling.
- Fins are the most effective single element in air: 8 fins reduced the 3C peak from **85.9 °C to 42.0 °C**.
- **6 inconsistencies** were found and documented in the reference PCM paper.

---

## Literature Review Highlights
- Active liquid cooling keeps module temperatures below **28 °C at 5C** with very low temperature variation
- **4 mm NePCM with 1–2 wt% Al₂O₃** shows promising passive cooling performance
- **Multi-hybrid PCM + heat pipe + TEC + liquid cooling** showed the highest thermal performance among the systems reviewed

---

## Next Steps
- Mesh-independence studies (GCI) for both models
- Move from discharge to **fast-charging loads (4C–6C)** at Indian ambient temperatures of **25–45 °C**
- Simulate repeated charge–rest cycles to test whether the PCM fully resolidifies between fast charges
- Compare five cooling designs on the same 5×5 pack for peak temperature, uniformity, pumping power and cost
- **NSGA-II multi-objective optimisation** of thermal performance, weight, cost and cooling power
- Build and test single-cell and **2×2 module prototypes** for experimental validation

---

## Tools
`Ansys Fluent` `PyFluent` `Python` `Fusion 360` `SpaceClaim` `CFD-Post`

## Keywords
`EV` `BTMS` `XFC` `CFD` `PCM` `NePCM` `Thermal Management` `Lithium-Ion Batteries` `NSGA-II`

**Institution:** BITS Pilani, Rajasthan
**Supervisor:** Prof. Srinibas Tripathy
**Author:** Abhik Pal
