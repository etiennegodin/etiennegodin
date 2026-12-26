# Hello I'm Étienne!
Montreal-based former Lookdev Technical Director at Framestore with 8 years in film and episodic VFX. I’m transitioning into ML engineering and software development, drawn to the systems and logic behind complex production pipelines.

I've been a long-time iNaturalist user and am fascinated by plants and fungi. When I realized it's crowdsourced data could power real-world ML projects with messy observations and genuine constraints it felt natural to build on that passion.

Bachelor’s student in Computer Science at Université de Montréal.

---

## What I'm working on

### [inat-phenology-cv](https://github.com/etiennegodin/inat-phenology-cv)

[![Live Demo](https://img.shields.io/badge/%F0%9F%A4%97%20Live%20Demo-HF%20Space-FFD21E)](https://huggingface.co/spaces/etiennegodin/inat-phenology-cv)

An end-to-end multi-instance vision system that classifies flowering plant life-cycle stages (flowering, fruiting, budding) from multi-photo iNaturalist observations, built on a custom 106k-observation / 173k-photo benchmark I curated from raw GBIF records.

Covers the full ML lifecycle: a DuckDB/SQL data curation and photo-ingestion pipeline with leak-free splits, a custom 16-bit embedding cache for fast single-GPU training, Hydra/MLflow experiment orchestration with a live web demo that scores any iNaturalist observation URL.

Combines BioCLIP 2 and DINOv3 backbones with multi-image attention pooling - reaching 0.858 macro PR-AUC on held-out observers and generalizing strongly across new regions and unseen plant genera, far ahead of metadata-only LightGBM baselines.

`PyTorch` · `timm` · `open_clip` · `DuckDB` · `Hydra` · `MLflow` · `LightGBM`
### [inat-obs-scorer](https://github.com/etiennegodin/inat-obs-scorer)

A probabilistic ranking system that routes unresolved Québec plant observations to expert reviewers on iNaturalist after 7 days.

Achieved **3.29× lift at 94% precision** on held-out 2024 data (top 5% of the test set; *n* = 1,374).

Uses strict temporal validation, Bayesian-shrunk observer and taxon features, and species-confusion graph features. 

Includes configurable high-recall and balanced operating points.

`LightGBM` · `scikit-learn` · `SHAP` · `DuckDB` · `MLflow` · `Optuna` ·  `DVC` 

---

## Stack

```
Python · SQL · DuckDB · PyTorch · LightGBM · scikit-learn · Optuna · MLflow · SHAP · DVC · Git · Linux
```

## Background

Lookdev Technical Director, Framestore 

CG asset look development on film and episodic productions including How to Train Your Dragon, Fallout SE1, Captain Marvel.   

---

## Looking for

ML Engineering, Data Engineering, or Backend Engineering internships   
Seeking roles where I can apply years of production pipeline experience to scalable machine learning systems.

etiennegodin@duck.com · [linkedin.com/in/etiennegodin](https://linkedin.com/in/etiennegodin) · [github.com/etiennegodin](https://github.com/etiennegodin)
