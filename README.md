# Breast Cancer Classification

An educational supervised-learning experiment comparing four classifiers on the Wisconsin Diagnostic Breast Cancer dataset.

## Dataset
569 samples, 30 numeric features. Loaded directly using `sklearn.datasets.load_breast_cancer`; no CSV download required. [Dataset documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html).

## Approach
- Stratified 80/20 holdout; five-fold stratified cross-validation on training data.
- KNN, SVC, logistic regression and random forest; scaling inside pipelines.
- Select by training CV ROC-AUC; report holdout precision, recall, F1 and ROC-AUC.

## Limitations
Educational research only, not a clinical tool. The original notebook reported 97.6% SVC cross-validation accuracy but performed preprocessing before splitting; that result should not be treated as independently validated. This revision removes that leakage risk and uses a different evaluation protocol. External validation and calibration are not performed.

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
On Windows activate with `.venv\Scripts\activate`. Run cells from top to bottom.

## Verified results (revised notebook)

| Model | Mean CV accuracy | Mean CV ROC-AUC |
|---|---:|---:|
| Logistic regression | 97.4% | 0.996 |
| SVC | 97.1% | 0.995 |
| Random forest | 96.3% | 0.989 |
| KNN | 96.5% | 0.987 |

Logistic regression was selected by training CV ROC-AUC. On the 114-sample holdout it achieved approximately 96% accuracy, 0.93 malignant-class recall and 0.996 ROC-AUC. Executed with scikit-learn 1.8.0 and pandas 2.2.3. Results are specific to this split and protocol.
