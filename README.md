<div align="center">

# 🧠 Breast Cancer Prediction  
### Machine Learning & Deep Learning for Medical Diagnosis  

<br>

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/scikitlearn/scikitlearn-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/tensorflow/tensorflow-original.svg" width="50"/>
<img src="https://www.tensorflow.org/images/colab_logo_32px.png" />
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="50"/>
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/github/github-original.svg" width="50"/>

<br><br>

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)](https://scikit-learn.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-red.svg)](https://www.tensorflow.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-GradientBoosting-purple.svg)](https://xgboost.readthedocs.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)]()

</div>

---

## 📖 Overview

This project develops an intelligent classification system to predict whether a breast tumor is **Benign (B)** or **Malignant (M)** using Machine Learning and Deep Learning models.

The main objective is to compare classical ML approaches with Artificial Neural Networks to determine performance differences on structured medical data.

---

## 🏥 Medical Context

<div align="center">
  <img src="https://images.unsplash.com/photo-1581594693702-fbdc51b2763b?q=80&w=800" width="450"/>

</div>

Breast cancer remains one of the leading causes of cancer-related deaths worldwide.  
Early detection significantly improves survival rates.  
Artificial Intelligence can assist medical professionals in decision-making processes.

---

## 📊 Dataset Description

The dataset includes numerical features computed from digitized images of breast mass cell nuclei.

### Feature Categories:
- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Symmetry
- Fractal Dimension

Each feature is provided as:
- Mean
- Standard Error
- Worst Value

### Target Variable:
- `M` → Malignant  
- `B` → Benign  

Binary Supervised Classification.

---

## 🔄 Project Pipeline

```mermaid
flowchart TD

A[Data Acquisition]

A --> B1[Tabular Dataset<br/>500k Patients - 40 Features]
A --> B2[MRI Image Dataset<br/>12,064 Images - 4 Classes]

%% ---------------- TABULAR ----------------
B1 --> C1[Data Preprocessing]
C1 --> D1[Missing Values Handling]
D1 --> E1[RobustScaler]
E1 --> F1[SMOTE]
F1 --> G1[Feature Selection<br/>Mutual Information]
G1 --> H1[Train / Validation / Test Split]

H1 --> I1[Machine Learning Models]

I1 --> J1[Logistic Regression]
I1 --> J2[Random Forest]
I1 --> J3[XGBoost]
I1 --> J4[LightGBM]

J1 --> K1[Hyperparameter Optimization]
J2 --> K1
J3 --> K1
J4 --> K1

%% ---------------- IMAGES ----------------
B2 --> C2[Image Preprocessing]
C2 --> D2[Resize Images]
D2 --> E2[Normalization]
E2 --> F2[Data Augmentation]
F2 --> G2[Train / Validation / Test Split]

G2 --> H2[Transfer Learning]

H2 --> I2[EfficientNetB0]
H2 --> I3[DenseNet121]
H2 --> I4[ResNet50]
H2 --> I5[MobileNetV2]

%% ---------------- EVALUATION ----------------
K1 --> L[Model Evaluation]
I2 --> L
I3 --> L
I4 --> L
I5 --> L

L --> M[Performance Comparison]

M --> N[Explainable AI]

N --> O1[SHAP]
N --> O2[Grad-CAM]

O1 --> P[Results & Discussion]
O2 --> P

P --> Q[Future Multimodal Fusion]
```
```

## 🤖 Models Implemented

- Machine Learning

- Logistic Regression

- Support Vector Machine

- Random Forest

## 📈 Evaluation Metrics

- Accuracy

- Precision

- Recall

- F1-Score

- ROC-AUC

- Confusion Matrix

- Stratified Cross-Validation

## 🛠 Tech Stack

- Python

- Pandas

- NumPy

- Scikit-learn

- TensorFlow / Keras

- XGBoost

- Matplotlib

- Seaborn

- Jupyter Notebook

## 🚀 Installation


or ``conda``::

    git clone https://github.com/your-username/breast-cancer-prediction.git
    cd breast-cancer-prediction
    pip install -r requirements.txt
    jupyter notebook

    
## 🎓 Research Contribution

Comparative study between ML and DL

Robust evaluation via cross-validation

Feature importance analysis

Reproducible AI pipeline

## 📄 License

MIT License

<div align="center">
👨‍💻 Developed by Jean KONAN

Master 2 – Big Data & Artificial Intelligence

</div>
