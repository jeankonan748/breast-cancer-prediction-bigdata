# Explainable AI for Breast Lesion Classification

**Master 2 research project — Big Data Analytics / Artificial Intelligence**

This repository contains the code, notebooks and documentation for a comparative study of explainable artificial intelligence approaches for breast lesion classification using two independent data sources:

1. **Tabular data** — supervised machine learning and SHAP.
2. **Mammographic images** — deep learning and Grad-CAM using CBIS-DDSM.

The two sources are treated as **independent experimental workstreams**. No patient-level association between the tabular CSV and CBIS-DDSM is assumed. Multimodal fusion is outside the main experimental scope and is discussed only as a future research direction.

> **Scientific status:** the tabular file `breast_cancer_40_features_1M.csv` is provisionally retained. Its original Kaggle page, provenance, license, variable definitions and data-generation process must be verified before its results are used as scientific evidence. The number of rows must not be interpreted as the number of independent patients without supporting documentation.

## Research scope

**Working title**

*Classification des lésions mammaires par intelligence artificielle explicable : étude comparative des approches d’apprentissage automatique sur données tabulaires et d’apprentissage profond sur images mammographiques.*

**General research question**

To what extent can machine-learning and deep-learning methods classify breast lesions from tabular data and mammographic images, respectively, and how can explainable-AI methods help interpret the resulting predictions?

### Experimental workstreams

| Workstream | Input | Methods | Explainability |
|---|---|---|---|
| Tabular classification | Provisional 40-feature CSV | Logistic Regression, Random Forest, XGBoost, LightGBM (subject to audit) | SHAP |
| Mammography classification | CBIS-DDSM | CNN and selected transfer-learning architectures | Grad-CAM |
| Cross-workstream discussion | Results from independent datasets | Contextual comparison, limitations and error analysis | SHAP / Grad-CAM |

The comparison is methodological, not a head-to-head comparison on a shared patient cohort.

## Data sources

### Tabular source — pending provenance audit

- Local filename: `breast_cancer_40_features_1M.csv`
- Initial file inspection: 500,000 rows and 41 columns were observed in the supplied archive.
- Target column reported in the file: `diagnosis`.
- Original Kaggle dataset URL and documentation: **to be added after verification**.

### Mammography source — CBIS-DDSM

- Kaggle dataset: [CBIS-DDSM Breast Cancer Image Dataset](https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset)
- Scientific description: Lee et al. (2017), [A curated mammography data set for use in computer-aided detection and diagnosis research](https://doi.org/10.1038/sdata.2017.177).
- The exact downloaded Kaggle version, file inventory, image/CSV path matching and participant identifiers must be audited before model training.

**Data handling:** datasets, patient-level data, original image archives and large model artifacts are not stored in this repository. Data access and processing are performed through Kaggle inputs. Respect the source dataset's license and terms.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── requirements.txt
├── configs/
│   └── README.md
├── notebooks/
│   └── README.md
├── src/
│   ├── data/
│   ├── preprocessing/
│   ├── classifiers/
│   ├── explainability/
│   ├── evaluation/
│   └── utils/
├── models/
│   └── README.md
├── results/
│   └── README.md
└── docs/
    ├── data_dictionary.md
    ├── experimental_protocol.md
    ├── experiment_log.md
    └── references.md
```

Notebooks will be created and executed in Kaggle, then committed here with their outputs cleaned of private data and unnecessary large artifacts. Reusable Python modules are maintained in `src/`.

## Methodological principles

1. Audit provenance, structure, class labels, missingness, duplicates and possible synthetic generation before modeling.
2. Define the observational unit and target explicitly for each source.
3. Prevent target leakage; variables that encode the diagnosis are not predictors.
4. Fit preprocessing and feature-selection steps using training data only.
5. For mammography, keep participants disjoint across training, validation and test partitions whenever identifiers permit; investigate duplicate and related images.
6. Keep the final test set isolated from model selection and hyperparameter tuning.
7. Report class counts and relevant metrics, including sensitivity/recall, specificity, precision, F1-score, ROC-AUC and confusion matrices where applicable.
8. Use SHAP and Grad-CAM as model-analysis tools, not as clinical validation.
9. Record random seeds, package versions, data versions, split strategy and experiment configuration.

## Execution environment

Model development and resource-intensive training are performed in Kaggle Notebooks. The repository stores source code, notebooks and research documentation. Kaggle input datasets are mounted read-only; generated artifacts should be exported deliberately and only when appropriate.

## Research documentation

- [Data dictionary](docs/data_dictionary.md)
- [Experimental protocol](docs/experimental_protocol.md)
- [Experiment log](docs/experiment_log.md)
- [References](docs/references.md)

## Current status

- [x] Research scope separated into tabular and mammography workstreams.
- [x] Multimodal fusion moved to future perspectives.
- [ ] Verify the original Kaggle provenance of the 500,000-row tabular CSV.
- [ ] Audit the exact Kaggle CBIS-DDSM download and metadata/image matching.
- [ ] Establish leakage-safe splits and baseline experiments.
- [ ] Train, evaluate and explain the models.
- [ ] Document limitations and reproducibility details.

## Citation

For CBIS-DDSM, cite:

Lee, R. S., et al. (2017). *A curated mammography data set for use in computer-aided detection and diagnosis research*. Scientific Data, 4, 170177. https://doi.org/10.1038/sdata.2017.177
