```mermaid
flowchart LR

A[Breast Cancer Datasets]
A --> B[Clinical Tabular Data]
A --> C[MRI Images]

B --> D[Preprocessing]
C --> E[Image Preprocessing]

D --> F[Feature Engineering]
F --> G[Machine Learning]

E --> H[Transfer Learning CNN]

G --> I[Model Evaluation]
H --> I

I --> J[Performance Comparison]

J --> K[Explainability]

K --> L[SHAP]
K --> M[Grad-CAM]

L --> N[Final Analysis]
M --> N

N --> O[Multimodal AI Perspective]
```
