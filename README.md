# Intrusion Detection System Using Machine Learning

ML-based network intrusion detection on the **NSL-KDD** dataset. Classifies traffic as **Normal** or **Attack** and is evaluated on the official, held-out `KDDTest+` set, which contains attack types never seen during training.

## Results (official KDDTest+)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Random Forest | 77.75% | 96.84% | 62.97% | 76.32% | 95.96% |
| XGBoost | 78.86% | 96.81% | 65.01% | 77.79% | 96.01% |
| SVM (RBF) | 77.17% | 95.92% | 62.55% | 75.72% | 88.77% |
| **Autoencoder** | **83.29%** | 92.65% | **76.72%** | **83.94%** | 95.39% |

For comparison, a random 80/20 split of `KDDTrain+` gives 99%+ for the supervised models (RF 99.90%, XGBoost 99.94%, SVM 99.01%) and 92.31% for the Autoencoder. That is the same-distribution score, not real-world performance.

### Recall by attack family (KDDTest+)

| Model | DoS | Probe | R2L | U2R | Normal (specificity) |
|---|---|---|---|---|---|
| Random Forest | 80.3% | 78.8% | 6.1% | 13.4% | 97.3% |
| XGBoost | 86.0% | 69.6% | 8.1% | 17.9% | 97.2% |
| SVM | 79.6% | 76.9% | 7.5% | 17.9% | 96.5% |
| Autoencoder | 91.4% | 88.4% | 29.1% | 67.2% | 92.0% |

Test samples per family: Normal 9,711 / DoS 7,460 / R2L 2,885 / Probe 2,421 / U2R 67. U2R has very few samples, so its percentages are noisy.

## Key findings
- **Supervised models drop from ~99.9% to ~77-79%** on `KDDTest+`, because the test set contains 17 attack types absent from training. A random split hides this.
- **The Autoencoder generalizes best** on accuracy, F1 and attack recall. Trained only on normal traffic, it flags anything unusual, so it catches more unseen attacks (76.7% recall vs ~63-65%) at the cost of more false alarms (92.0% vs ~97% specificity). XGBoost has a slightly higher ROC-AUC (96.01% vs 95.39%).
- **R2L and U2R attacks are hard.** Supervised models detect only 6-18% of them. Overall accuracy hides this, so per-family recall matters.

## Methodology
- **Data:** `KDDTrain+` (125,973 records) for training, `KDDTest+` (22,544 records) for final evaluation. Binary labels: normal = 0, any attack = 1.
- **Preprocessing:** one-hot encoding of `protocol_type`, `service`, `flag` (unseen categories ignored) and standard scaling of numeric features. Both are fit on training data only.
- **Validation:** 20% of `KDDTrain+` held out for early stopping (XGBoost) and for the Autoencoder threshold (95th percentile of reconstruction error on validation normal traffic). `KDDTest+` is never used for tuning.
- **SVM** is trained on a 20,000-sample subset because RBF-SVM scales poorly.

## How to run
1. Clone this repository
2. Install packages: `pip install -r requirements.txt`
3. Download `KDDTrain+.txt` and `KDDTest+.txt` (NSL-KDD, e.g. from Kaggle) into a `data/` folder
4. Open `ids_project.ipynb` in Jupyter and run all cells in order

Outputs (models, confusion matrices, result tables) are written to `models/` and `outputs/`.

## Tech stack
Python 3.10+, scikit-learn, XGBoost, TensorFlow/Keras (Autoencoder), pandas, numpy, matplotlib, seaborn

## Limitations
- NSL-KDD is an old, synthetic benchmark; results do not transfer directly to live traffic.
- Binary classification only (no per-attack-type classifier).
- No hyperparameter search beyond early stopping; SVM uses a data subset.
- Possible next steps: multi-class detection, SHAP feature importance, class-imbalance handling for R2L/U2R, CICIDS2017 / UNSW-NB15, a small Flask/FastAPI demo.
