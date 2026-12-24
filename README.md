# Hello I'm Étienne!
Montreal-based former Lookdev Technical Director at Framestore with 8 years in film and episodic VFX. I’m transitioning into ML engineering and software development, drawn to the systems and logic behind complex production pipelines.

I've been a long-time iNaturalist user and am fascinated by plants and fungi. When I realized it's crowdsourced data could power real-world ML projects with messy observations and genuine constraints it felt natural to build on that passion.

Bachelor’s student in Computer Science at Université de Montréal.

---

## What I'm working on

### [inat-phenology-cv](https://github.com/etiennegodin/inat-phenology-cv)
An end-to-end multi-instance vision system that classifies plant phenology (flowering, fruiting, budding) from variable-length sets of iNaturalist photos (106k observations / 173k photos).

Achieved 0.828 macro PR-AUC normalized excess (0.858 raw PR-AUC) on held-out observers and 0.705 on completely unseen species, outperforming a metadata-only LightGBM baseline by +0.12 to +0.48 across geographic and taxonomic OOD splits (verified via paired observer-cluster bootstrap).

Pairs swappable vision backbones (BioCLIP 2, DINOv3) with attention pooling (CLAM-MB and patch cross-attention) and a sharded 2-byte memmap embedding cache for fast ablations on single-GPU budgets.

Includes a leak-free DuckDB/SQL GBIF curation pipeline, Hydra/MLflow experiment tracking, and URL-to-prediction inference.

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
