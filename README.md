# Transformer-Based Surrogate Modeling of Van der Pol Dynamics

This repository contains the source code, training configurations, and experimental logs for surrogate modeling of Van der Pol (VDP) systems.

## Project Overview
We investigate the expressivity and robustness of Transformer architectures in capturing the complex oscillations of VDP dynamics, particularly focusing on recursive gating mechanisms and hybrid surrogate models.

## Repository Structure
* **`vdp_transformer_baseline_gating.ipynb`** (Method 1): 
  - Implementation of core Transformer architectures.
  - Evaluation of recursive gated variants and baseline expressivity.
* **`vdp_gated_hybrid_transformer.ipynb`** (Method 2): 
  - Implementation of the gated hybrid surrogate model.
  - Robustness testing and out-of-distribution (OOD) generalization analysis.

## Key Features
- High-fidelity trajectory prediction for VDP systems.
- Robustness analysis under parameter shifts.
- Built with PyTorch and NumPy.

## Authors
* **Yanglin Luo**
* **Qin Yan**
