# Task A1 Dataset — Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Shape:** 569 samples × 30 numeric features; binary target (`malignant` = 212, `benign` = 357)
- **Licence:** CC BY 4.0

## How to Load

No manual download is required. The notebook loads the dataset directly via `scikit-learn`:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
