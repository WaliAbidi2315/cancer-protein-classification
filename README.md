# Cancer Protein Classification

<div align="center">

<img src="assets/cover.svg" width="100%" alt="Cancer protein classification banner"/>

### Wali Abidi · Machine Learning & Bioinformatics Portfolio

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![pandas](https://img.shields.io/badge/pandas-data-150458)](https://pandas.pydata.org/) [![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E)](https://scikit-learn.org/) [![XGBoost](https://img.shields.io/badge/XGBoost-boosting-337AB7)](https://xgboost.ai/) [![CatBoost](https://img.shields.io/badge/CatBoost-modeling-FFCC00)](https://catboost.ai/) [![SHAP](https://img.shields.io/badge/SHAP-explainability-7B61A8)](https://shap.readthedocs.io/)

**Predicting cancer association in human proteins using structural, functional, and protein–protein interaction annotations.**

[Portfolio page](https://waliabidi2315.github.io/cancer-protein-classification/) · [Repository](https://github.com/WaliAbidi2315/cancer-protein-classification)

</div>

---

## Overview
This academic bioinformatics study explores whether intrinsic protein characteristics—molecular structure, functional-site annotations, and protein–protein interaction signals—can distinguish cancer-associated proteins from other reviewed human proteins. It combines UniProt Swiss-Prot records with BioGRID references and engineers numeric predictors for supervised binary classification.

## Research question
> Can cancer-associated human proteins be distinguished using structural, molecular, functional, and interaction-related features, without using disease-description text or drug/clinical literature signals as model predictors?

## Highlights
- **Curation:** Reviewed Swiss-Prot protein records and merged annotation exports with BioGRID references.
- **Leakage control:** Disease annotations used to construct the target are removed from predictors; drug/clinical literature-biased fields are excluded.
- **Feature engineering:** Custom parsers convert annotation text into counts, residue spans, normalized fractions, indicators, and transformed numeric variables.
- **Four feature configurations:** Structure-only, structure + mass + BioGRID, function + BioGRID, and combined features.
- **Class imbalance remedy:** The final cohort is 24.4:1 (15,079 non-cancer vs. 618 cancer-associated proteins). The pipeline uses inverse-frequency class weighting—`class_weight="balanced"` for Logistic Regression and RBF SVM, and `auto_class_weights="Balanced"` for CatBoost—without synthetic oversampling. Stratified splitting and 5-fold stratified CV preserve class proportions. Thresholds are tuned using out-of-fold training predictions to target 80% cancer recall.
- **Models:** Logistic Regression, RBF SVM, XGBoost, CatBoost, plus a random baseline.
- **Threshold study:** Model-specific thresholds selected using out-of-fold training predictions to target 80% cancer recall.
- **Interpretability:** Feature importance and SHAP-style attribution.

## Pipeline
![Cancer protein classification pipeline — stratified train/test branching, class weighting, cross-validation, OOF threshold selection and final evaluation](https://raw.githubusercontent.com/WaliAbidi2315/cancer-protein-classification/main/assets/pipeline.svg)
1. Load and inspect UniProt TSVs and BioGRID references.
2. Filter reviewed Swiss-Prot proteins and inspect missingness/duplicates.
3. Build binary cancer-association labels from disease annotations, then exclude source text from predictors.
4. Parse structural, mass, function, binding-site, regulatory and interaction fields into numeric features.
5. Stratified 80/20 split (seed 42); fit preprocessing on training only.
6. Benchmark LR, RBF SVM, XGBoost and CatBoost with class-imbalance handling.
7. Evaluate ROC-AUC, precision, recall/sensitivity, specificity, F1 and confusion matrices; examine threshold 0.30.
8. Interpret using feature importance and SHAP.

## Class imbalance and remedy
The notebook's final cohort contains **15,697 proteins**: **15,079 non-cancer (96.06%)** and **618 cancer-associated (3.94%)**, a roughly **24.4:1** imbalance. The pipeline addresses this using **inverse-frequency class weighting rather than synthetic resampling**: `class_weight="balanced"` in Logistic Regression and RBF SVM, and `auto_class_weights="Balanced"` in CatBoost. The project also uses a stratified train/test split and 5-fold stratified cross-validation. To avoid selecting a threshold from the held-out test data, probability thresholds are tuned on out-of-fold training predictions to target **80% cancer recall**. This recall-first target deliberately trades false positives for fewer missed positive-class cases; precision and specificity are reported alongside recall.

**Cohort discrepancy:** another report snapshot cites 20,429 reviewed proteins (618 cancer-associated, 3.03%). The notebook's final cohort is 15,697 after excluding non-cancer disease records. Use the final notebook cohort figures for the imbalance discussion and reconcile the older report snapshot before publication.

## Feature engineering
| Feature configuration | Count | Includes |
|---|---:|---|
| Structure only | 22 | Protein length, secondary-structure counts/spans/fractions, structured/unstructured features and 3D structure indicators |
| Structure + mass + BioGRID | 27 | Structural set, molecular mass transformations and BioGRID presence/count |
| Function + BioGRID | 23 | PPI signals, BioGRID, subunit state, DNA binding, binding/active sites, enzyme, pathway and regulatory features |
| Combined | 48 | Integrated structure, mass, function and interaction predictors |

Examples include log-length, helix/beta/turn segment counts and fractions, 3D/PDB indicators, log-mass, average residue mass, PPI degree, BioGRID ID count, binding/active-site counts and functional-site density.

## Reported model results (combined 48-feature set; threshold 0.30)
| Model | ROC-AUC | Accuracy | Precision | Recall | Specificity | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | **0.7779** | 0.4422 | 0.0471 | **90.32%** | 42.78% | 0.0895 |
| XGBoost | 0.7265 | 0.7019 | 0.0610 | 61.29% | 70.47% | 0.1109 |
| CatBoost | 0.7242 | 0.7183 | 0.0652 | 62.10% | **72.14%** | **0.1180** |
| RBF SVM | 0.7047 | 0.9697 | 0.0000 | 0.00% | 100.00% | 0.0000 |

**Interpretation:** Logistic Regression showed the best reported ranking and sensitivity at this cutoff. CatBoost/XGBoost had more specificity and precision but lower recall. SVM had zero recall at the 0.30 threshold in this reported run. Very low precision reflects the highly imbalanced positive class; these are experiment-specific results and must be validated against the current notebook/data.

## Key takeaways
- Combined feature sets performed better by reported ROC-AUC than individual feature configurations.
- A sensitivity-focused threshold catches more positive cases but also flags many non-cancer proteins.
- Reported importance highlighted protein architecture, mass/length, PPI/BioGRID signals, subunit information, and functional-site density.
- Annotation completeness may introduce research-attention bias.

## Dataset files
The data sources are UniProt human-protein TSV exports and BioGRID interaction/reference data. Expected files include:
- `structure.tsv` — structure annotations and disease text for target creation
- `structure_function.tsv` — extended structural/functional annotations
- `structure_and_biogrid.tsv` — mass and BioGRID reference fields

The README was updated to reflect your note that the datasets are uploaded. However, **the GitHub API listing I checked still did not show these TSV files in `data/raw/`**—only the folder README. Please verify the upload is visible in the repository before relying on this statement. Dataset redistribution/licensing should also be checked before publishing.

## Technology stack
| Tool | Purpose |
|---|---|
| Python | Data processing and modeling |
| pandas | TSV ingestion, cleaning, joins and feature preparation |
| NumPy | Numerical transformations |
| scikit-learn | Splits, scaling, baselines, LR/SVM, metrics and validation |
| XGBoost | Boosted-tree model |
| CatBoost | Boosted-tree model and importance analysis |
| SHAP | Model attribution/interpretability |
| Matplotlib / Seaborn | Charts and exploratory visualization |
| Jupyter Notebook / Google Colab | Analysis and experiment environment |

## Repository layout
```text
cancer-protein-classification/
├── assets/
│   ├── cover.svg                 # README banner
│   └── pipeline.svg              # Project workflow illustration
├── data/
│   ├── raw/                      # Source TSVs
│   └── processed/                 # Derived data
├── docs/
│   └── index.html                # Portfolio page
├── notebooks/
│   └── cancer_protein_classification.ipynb
├── reports/
│   ├── figures/                   # Generated visualizations
│   ├── tables/                     # Exported results
│   └── Group_J_Mini_Project_Report.pdf
├── src/                            # Reusable scripts (refactor target)
├── tests/                           # Tests
├── requirements.txt
├── .gitignore
└── README.md
```

## Run locally
```bash
git clone https://github.com/WaliAbidi2315/cancer-protein-classification.git
cd cancer-protein-classification
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Place required TSV files in `data/raw/` (or adjust notebook data-loading paths). The notebook currently contains Google Drive/Colab-oriented loading cells, so local execution may require changing `BASE_DIR` and file discovery. Launch:
```bash
jupyter notebook notebooks/cancer_protein_classification.ipynb
```

## Reproducibility
- Random seed reported as 42.
- Stratified 80/20 train/test split.
- StandardScaler fit on training data only for scale-sensitive models.
- Class weights used to address imbalance.
- Handoff report describes OOF training-prediction threshold selection; verify this is implemented in the notebook before rerunning.
- Record dataset version/access date and reconcile cohort-size discrepancies.

## Limitations & responsible use
1. **Class imbalance:** Cancer-associated proteins are a small minority; precision and false-positive burden matter.
2. **Annotation bias:** Proteins studied more extensively may have richer annotations.
3. **Label noise:** Disease-keyword classification can misclassify records or miss associations.
4. **No causality:** Predictive associations do not establish biological mechanisms.
5. **Not clinical:** Educational research only; not suitable for diagnosis, prognosis, treatment, or clinical decisions.

## Future work
- Add protein-domain and post-translational-modification features.
- Expand BioGRID identifiers into network-topology measures.
- Resolve cohort count, feature-count and metric discrepancies between documents.
- Run repeated stratified CV with mean/variance; calibrate and tune thresholds on validation data.
- Test on independent data and investigate annotation bias.

## Team
- Boopalan M.S.
- Sherick
- Wali Abidi

## Acknowledgements
Data sources: UniProt and BioGRID. Check source citations and redistribution terms when sharing datasets.

---
<div align="center">Academic ML and bioinformatics project · Portfolio</div>