# Data dictionary and source audit

This document is the controlled record of the datasets used in the research.

## 1. Tabular dataset

| Field | Current information | Verification status |
|---|---|---|
| Local filename | `breast_cancer_40_features_1M.csv` | Observed in supplied archive |
| Rows | 500,000 | Initial file inspection |
| Columns | 41 | Initial file inspection |
| Candidate predictors | 40 | Requires semantic audit |
| Target | `diagnosis` | Column name observed; label mapping to verify |
| Original Kaggle URL | Not yet supplied/verified | Pending |
| Author / license | Not yet verified | Pending |
| Data-generation process | Not yet verified | Pending |
| Independent observational unit | Not yet established | Pending |

Do not describe the 500,000 rows as 500,000 patients unless the source documentation establishes this.

## 2. Mammography dataset: CBIS-DDSM

| Field | Current information | Verification status |
|---|---|---|
| Collection | CBIS-DDSM | Scientific source identified |
| Kaggle page | https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset | Selected |
| Scientific article | https://doi.org/10.1038/sdata.2017.177 | Identified |
| Exact downloaded version | To record | Pending |
| CSV files present | To inventory | Pending |
| Image files present | To inventory | Pending |
| Participant identifiers | To inspect | Pending |
| Image-to-case mapping | To audit | Pending |
| Target definition | To derive from verified pathology field | Pending |

## 3. Audit log

Append dated entries when a source is inspected. Record exact file names, sizes, checksums where practical, versions, class mappings and limitations.