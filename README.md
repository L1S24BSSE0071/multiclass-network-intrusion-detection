# Multi-Class Network Intrusion Detection System

[![CI](https://github.com/L1S24BSSE0071/multiclass-network-intrusion-detection/actions/workflows/ci.yml/badge.svg)](https://github.com/L1S24BSSE0071/multiclass-network-intrusion-detection/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

An Information Security lab project that classifies network traffic into five categories — **Normal, DoS, Probe, R2L, and U2R** — using supervised machine learning on the KDD Cup 99 / NSL-KDD dataset.

## Pipeline

1. Data loading and exploratory analysis
2. Label mapping from individual attacks to the 5 categories
3. Preprocessing (label encoding + standard scaling)
4. Class-imbalance handling with SMOTE
5. Model training: Random Forest, XGBoost, and SVM
6. Evaluation: accuracy, F1-macro, confusion matrices, per-class report
7. Explainability: feature importance and SHAP analysis
8. Stratified 5-fold cross-validation and best-model saving

## Results (held-out test set, 22,544 samples)

| Model | Accuracy | F1-macro |
|-------|----------|----------|
| Random Forest | 0.9189 | 0.6965 |
| **XGBoost** | **0.9325** | **0.7479** |
| SVM | 0.9176 | 0.6872 |

Training set: 125,973 samples (126,926 after SMOTE), 41 features. XGBoost was the best model and is the one saved by the notebook.

## Dataset

The notebook expects `kdd_train.csv` and `kdd_test.csv` (NSL-KDD train/test files with header row, 42 columns) in the same folder as the notebook. They are not committed to this repository because of their size; download the NSL-KDD dataset from its official source at the University of New Brunswick (Canadian Institute for Cybersecurity) and rename the files accordingly.

## How to run

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows; Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
pip install jupyter
jupyter notebook multiclass_IDS_KDD.ipynb
```

Then run all cells. The notebook also works in Google Colab (the first cell installs the extra packages there).

## License

This project is licensed under the [MIT License](LICENSE). The NSL-KDD dataset itself remains under its own terms from the University of New Brunswick.
