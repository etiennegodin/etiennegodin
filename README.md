# Hello, I'm Étienne!

Montréal-based B.Sc. Computer Science student at Université de Montréal pivoting into Machine Learning after 8 years in feature-film and episodic VFX production at Framestore.

I'm a longtime iNaturalist user fascinated by plants and fungi. Its crowdsourced data is messy and shifts across places and species, which makes it a great playground for real-world ML.

**Looking for Summer 2027 internships** in Machine Learning, Computer Vision, or Data Science — [etiennegodin@duck.com](mailto:etiennegodin@duck.com)

[![Portfolio](https://img.shields.io/badge/Portfolio-etiennegodin.github.io-1C2B4A)](https://etiennegodin.github.io)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97_Hugging_Face-etiennegodin-FFD21E)](https://huggingface.co/etiennegodin)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-etiennegodin-0A66C2)](https://linkedin.com/in/etiennegodin)


## Featured Projects

### [plant-phenology](https://github.com/etiennegodin/plant-phenology) — Multi-Image Plant Phenology Vision System

[![Live Demo](https://img.shields.io/badge/%F0%9F%A4%97_Live_Demo-HF_Space-FFD21E)](https://huggingface.co/spaces/etiennegodin/inat-plant-phenology)
[![HF Dataset](https://img.shields.io/badge/%F0%9F%A4%97_Dataset-107k_Obs-1C2B4A)](https://huggingface.co/datasets/etiennegodin/inat-plant-phenology-cc-by-nc-107k)

End-to-end computer vision benchmark and Python package classifying co-occurring plant life-cycle stages (flowering, fruiting, flower budding) from multi-photo observations. I curated its 107k observations and 174k photos from raw GBIF records.

- **Generalizes beyond metadata shortcuts:** Reaches `0.858` Macro PR-AUC on held-out observers (vs. `0.771` for a metadata-only LightGBM trained on date, location, and taxonomy) and `0.773` vs. `0.491` on 26 unseen plant genera where seasonal and species priors break down.
- **Leak-checked data pipeline:** Built with DuckDB/SQL, with no observers shared between training and evaluation sets
- **Open models & live app:** Published two calibrated open-weight models [`plant-phenology-bioclip2`](https://huggingface.co/etiennegodin/plant-phenology-bioclip2) and [`plant-phenology-dinov3`](https://huggingface.co/etiennegodin/plant-phenology-dinov3), plus a [live app](https://huggingface.co/spaces/etiennegodin/inat-plant-phenology) that scores any iNaturalist observation URL.


`PyTorch` · `timm` · `open_clip` · `DuckDB` · `Hydra` · `MLflow` · `LightGBM`

### [inat-obs-scorer](https://github.com/etiennegodin/inat-obs-scorer) - Expert Review Prioritization Engine

A probabilistic ranking system that routes unresolved Québec plant observations to expert reviewers on iNaturalist after 7 days.

Achieved **3.29× lift at 94% precision** on held-out 2024 data (top 5% of the test set; *n* = 1,374).

Uses strict temporal validation, Bayesian-shrunk observer and taxon features, and species-confusion graph features. 

Includes configurable high-recall and balanced operating points.

`LightGBM` · `scikit-learn` · `SHAP` · `DuckDB` · `MLflow` · `Optuna` 


## Stack

```
Machine Learning & Vision: PyTorch · timm · open_clip · BioCLIP 2 · DINOv3 · LightGBM · scikit-learn · Optuna · SHAP
Data & MLOps:              Python · SQL · DuckDB · Parquet · MLflow · Hydra · FastAPI · Pandas
Tools:                     Git · Linux
```

## Background

**Lookdev Technical Director — Framestore** (Sep 2017 – Aug 2025, Montréal, QC)  
CG asset look development on film and episodic productions including *How to Train Your Dragon* (2025), *Fallout* S1 (2024), *Wonka* (2023), and *Captain Marvel* (2019).
