# Intrusion Detection System Using Machine Learning
ML-based IDS using NSL-KDD dataset

## 📌 Overview
A machine learning-based IDS that detects malicious 
network traffic and classifies it as Normal or Attack
using the NSL-KDD dataset.

## 📊 Results
| Model | Accuracy | F1-Score | ROC-AUC |
|-------|----------|----------|---------|
| Random Forest | 99.91% | 99.90% | 100% |
| XGBoost | 99.92% | 99.91% | 100% |
| SVM | 99.00% | 98.92% | 99.88% |
| Autoencoder | 92.07% | 91.24% | 98.53% |

## 📁 Dataset
- NSL-KDD Dataset (from Kaggle)
- 125,973 network traffic samples
- Binary classification: Normal vs Attack

## 🚀 How to Run
1. Clone this repository
2. Install packages:
pip install -r requirements.txt
3. Open IDS_Project.ipynb in Jupyter Notebook
4. Run all cells in order

## 🛠️ Tech Stack
- Python 3.10
- scikit-learn
- XGBoost
- TensorFlow (Autoencoder)
- pandas & numpy
- matplotlib & seaborn

## 📌 Models Used
- ✅ Random Forest
- ✅ XGBoost
- ✅ Support Vector Machine (SVM)
- ✅ Autoencoder (Anomaly Detection)
