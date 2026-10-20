# Hello I'm Étienne!
Montreal-based former Lookdev Technical Director at Framestore with 8 years in film and episodic VFX. I’m transitioning into ML engineering and software development, drawn to the systems and logic behind complex production pipelines.

iNaturalist observations turned out to be a surprisingly rich problem to learn on: messy real-world data, genuine domain constraints, and a meaningful use case — the kind of problem I'm looking for, whatever the field.

Bachelor’s student in Computer Science at Université de Montréal (Fall 2026–present).

---

## What I'm working on

### [inat-phenology-cv](https://github.com/etiennegodin/inat-phenology-cv)
An end-to-end deep-learning project that classifies plant phenological stages from multiple iNaturalist photos per observation in Québec.

Attention-based multiple-instance learning (CLAM-MB) or cross-attention on swappable backbones (BioCLIP, BioCLIP 2, DINOv3) for each observation's bag of photos. 

Includes Hydra-configured experiments, MLflow tracking, Optuna tuning, Cleanlab label audits, and an inference pipeline that predicts from an iNaturalist URL.

`PyTorch` · `DuckDB` · `Hydra` ·  `MLflow` · `Optuna` · `Cleanlab`

### [inat-obs-scorer](https://github.com/etiennegodin/inat-obs-scorer)

A probabilistic ranking system that helps route Québec plant observations on iNaturalist to expert reviewers when they remain unresolved after 7 days.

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

Previously: Lookdev Technical Director at Framestore (8 years)  
Worked on look development for CG assets on film and episodic productions including *How to Train Your Dragon*, *Fallout SE1*, *Captain Marvel* and others    

---

## Looking for

ML Engineering, Data Engineering, or Backend Engineering internships   
Seeking roles where I can apply 8 years of production pipeline experience to scalable machine learning systems and data-intensive backends.

etiennegodin@duck.com · [linkedin.com/in/etiennegodin](https://linkedin.com/in/etiennegodin)
