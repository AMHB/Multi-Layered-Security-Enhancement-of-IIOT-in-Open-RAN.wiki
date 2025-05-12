# A Blockchain‑Enabled Multi‑Layered Zero‑Trust Security Framework for O‑RAN  

> **Repository contents**  
> • 📜 Paper (PDF)  
> • 📓 `notebooks/` – end‑to‑end Colab notebooks (Cells 1 – 9)  
> • `src/` – any auxiliary Python modules  
> • `data/` – **no raw TON‑IoT files** (links & scripts provided)  
> • `figures/` – auto‑generated plots for the paper (ROC, CM, etc.)

## What is this project?

A reproducible reference implementation of the multi‑layered security framework described in our IEEE ICC 2025 paper.  
The core ideas:

1. **Layer 1 – Intelligent Threat Detection**  
   * Federated + Transfer Learning (FL/TL) over 100 “virtual IIoT devices”  
   * Five model families: NeuralNetwork_TL, LightGBM_TL, RF/KNN/SVM_No_TL  
2. **Layer 2 – Decentralized Access Control**  
   * Blockchain‑backed Access Control Contract (ACC) enforcing zero‑trust.

<p align="center">
  <img src="figures/framework_overview.png" width="700">
</p>

## Quick links

* [[Getting Started]](./Getting-Started) – environment, data download, first run  
* [[Code Structure]](./Code-Structure) – how the notebooks map to the paper  
* [[Results]](./Results) – Table I metrics & Figures 1‑5  
* [[Access Control Layer]](./Access-Control-Layer) – ACC & policy‑enforcement demo  
* [[FAQ]](./FAQ) – common questions  
* [[Citing this work]](./Citing)

<br>
