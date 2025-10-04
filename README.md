# Bank Churn Prediction (Deep Learning)

## 📌 Project Overview
Deep learning model to predict customer churn for a retail bank. Uses an Artificial Neural Network (ANN) to improve recall on churners versus classic ML baselines. 

## 🎯 Objective
- Anticipate churn earlier and reduce false negatives.
- Provide actionable insight for targeted retention.

## 🛠️ Tools & Technologies
- Python 3, NumPy, Pandas
- Scikit-learn, imbalanced-learn
- **TensorFlow/Keras** for ANN training
- Matplotlib/Seaborn, Jupyter Notebook
- Dependency versions in `requirements.txt` (includes TensorFlow and SciKeras)

## 📂 Project Structure
```
bank_churn_prediction/
│── notebooks/
│ └── INN_Bank_Churn_Prediction_Full_Code_Version_DonW_Final.ipynb
│── report/
│ └── Bank_Churn_Prediction_using_Deep_Learning_FullPage_Case_Study.pdf
│── requirements.txt
│── README.md
```

## 🔍 Data & Preprocessing
- Normalization of numeric features.
- One-hot encoding of categoricals.
- Class imbalance handling during training and evaluation.

## 🧠 Model Architecture (ANN)
- Input layer → multiple hidden layers with **ReLU**.
- **Dropout** to reduce overfitting.
- Output: **sigmoid** for binary classification.
- Optimizer: **Adam**; trained with backpropagation.

## ✅ Evaluation
- Compared ANN vs. baseline ML models.
- ANN achieved ~**86% accuracy** with improved **recall** on churners.

## 💡 Business Value
Improved recall reduces missed at-risk customers, enabling earlier outreach and better retention of valuable clients.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/bank-churn-prediction.git
   cd bank-churn-prediction
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook:
   ```bash
   jupyter notebook notebooks/INN_Bank_Churn_Prediction_Full_Code_Version_DonW_Final.ipynb
   ```
   