# Predicting Cancer Association in Human Proteins

**Group J | Introduction to Machine Learning | BS Analytics and Sustainability Studies, 2024–28 (5th semester)**

A supervised machine-learning study exploring whether cancer-associated human proteins can be distinguished from proteins with no recorded disease annotation using structural, molecular, protein–protein interaction, and functional annotations.

## Research question
Can cancer-associated proteins be distinguished from non-cancer-associated proteins using their structural, molecular, protein–protein interaction, and functional features?

## Project overview
- Curated reviewed Swiss-Prot records from UniProt and merged BioGRID interaction annotations.
- Final cohort reported in the project: **15,697 proteins** — 618 cancer-associated (3.94%) and 15,079 with no recorded disease annotation (96.06%). Non-cancer disease records were excluded.
- Engineered **26 numeric features** spanning protein size/composition, secondary structure, experimental 3D structures, interaction patterns, binding/regulatory and functional annotations.
- Stratified train/test split and training-fold-only scaling; 5-fold stratified cross-validation.
- Threshold selection performed on out-of-fold training predictions, targeting 80% cancer recall.
- Models: Random baseline, Logistic Regression, Decision Tree, RBF SVM, XGBoost, and CatBoost.
- Evaluation: ROC-AUC, PR-AUC, sensitivity/recall, specificity, precision, F1, confusion matrices, ROC curves, feature importance and SHAP interpretation.

## Reported results (from the project report)
- Logistic Regression: highest test ROC-AUC (**0.8063**).
- CatBoost: highest test average precision / PR-AUC (**0.2546**).
- XGBoost: highest test recall (**77.42%**).

These are study-specific results, not evidence of causal biology or clinical utility. Please refer to the included report and rerun the notebook to validate results in your environment.

## Repository structure
The repository follows a consistent research-project layout inspired by the microloan default-risk analysis repository, separating data, notebooks, reusable code, outputs, documentation, and tests.

```text
.
├── assets/                     # Images and project assets
├── data/
│   ├── raw/                    # Original source files (not tracked)
│   │   └── README.md
│   └── processed/               # Derived datasets (not tracked)
├── docs/                        # Project documentation
├── notebooks/
│   └── cancer_protein_classification.ipynb
├── reports/
│   ├── figures/                 # Exported figures
│   ├── tables/                  # Exported result tables
│   └── Group_J_Mini_Project_Report.pdf
├── src/                          # Reusable project scripts (refactor target)
├── tests/                         # Test files
├── requirements.txt
├── .gitignore
└── README.md
```

## Data
The two input files supplied with the project are large TSVs and are intentionally not included in this repository: they can make Git clones unnecessarily large. Place them locally in `data/raw/`:

1. `structure_function.tsv` — UniProt structural/functional protein annotations
2. `structure_and_biogrid.tsv` — BioGRID interaction annotations

The original notebook currently uses a Google Drive/Colab file-search helper. For local execution, update its `BASE_DIR` and input paths to `data/raw/` (or use the notebook's candidate filename discovery). Keep source datasets out of version control unless you have checked their license, redistribution terms, and repository size.

## Quick start

### 1. Clone and set up
```bash
git clone https://github.com/WaliAbidi2315/cancer-protein-classification.git
cd cancer-protein-classification
python -m venv .venv
# Windows PowerShell
.venv\\Scripts\\Activate.ps1
# macOS / Linux
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Add datasets
Place both TSV files in `data/raw/`.

### 3. Run the notebook
```bash
jupyter notebook notebooks/cancer_protein_classification.ipynb
```

> **Reproducibility note:** The notebook uses a fixed random seed and stratified validation. Dependencies, dataset versions, source access dates, and environment versions should be recorded before claiming exact reproduction.

## Limitations and responsible use
- The positive cancer-associated class is small (3.94%), so imbalance-aware metrics and threshold choices matter.
- Disease labels depend on curated database annotations and keyword filtering; annotation coverage and label noise are possible.
- Associations in this model do not establish causal mechanisms.
- This project is a research/educational prototype and is **not** intended for clinical decisions, diagnosis, or treatment.

## Team
- Boopalan M.S.
- Sherick
- Wali Abidi

## Citation / acknowledgement
This repository packages the Group J course project notebook and report. Dataset attribution and redistribution requirements should be checked against UniProt and BioGRID before publishing raw data.
