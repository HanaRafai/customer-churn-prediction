# Customer Churn Prediction 📊

### A Machine Learning Approach Using XGBoost and Multilayer Perceptron

\<p align="center">
&#x20; \<strong>Predicting customer churn through machine learning and model comparison.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python"/>
&#x20; \<img src="[https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)" alt="Scikit-learn"/>
&#x20; \<img src="[https://img.shields.io/badge/XGBoost-189E64?style=for-the-badge](https://img.shields.io/badge/XGBoost-189E64?style=for-the-badge)" alt="XGBoost"/>
&#x20; \<img src="[https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge\&logo=tensorflow\&logoColor=white)" alt="TensorFlow"/>
&#x20; \<img src="[https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white](https://img.shields.io/badge/Keras-D00000?style=for-the-badge\&logo=keras\&logoColor=white)" alt="Keras"/>
&#x20; \<img src="[https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge\&logo=googlecolab\&logoColor=white)" alt="Google Colab"/>
\</p>

---

## 📌 Overview

Customer churn is an important challenge for businesses because losing existing customers can affect revenue and long-term growth.

This project develops a machine learning solution to predict whether a customer is likely to leave a telecommunications service. Two classification approaches, **XGBoost** and **Multilayer Perceptron (MLP)**, are implemented and evaluated using the IBM Telco Customer Churn dataset.

Developed as part of the **CSC3173 – Artificial Intelligence Programming** module at the **University of Peradeniya**.

## 🎯 Project Objectives

- Explore customer characteristics and identify churn patterns.
- Perform exploratory data analysis (EDA) and data preprocessing.
- Develop XGBoost and MLP classification models.
- Apply hyperparameter tuning to improve model selection.
- Evaluate and compare models using multiple classification metrics.

## 📂 Dataset

**IBM Telco Customer Churn Dataset**

| Description                 | Details           |
| --------------------------- | ----------------- |
| Original records            | 7,043             |
| Records after preprocessing | 7,032             |
| Predictor features          | 19                |
| Target variable             | Churn             |
| Classification              | Binary (Yes / No) |

The dataset includes customer demographics, subscribed services, account information and churn status.

## ⚙️ Methodology

The project follows an end-to-end machine learning workflow:

1. **Exploratory Data Analysis** – Examined the dataset, feature distributions and customer churn patterns.
2. **Data Preprocessing** – Converted `TotalCharges` to numeric, handled missing values, removed customer IDs, encoded categorical features and scaled numerical features.
3. **Model Development** – Implemented XGBoost Classifier and a Keras-based Multilayer Perceptron.
4. **Hyperparameter Tuning** – Applied RandomizedSearchCV with cross-validation for XGBoost and evaluated multiple MLP configurations using validation performance.
5. **Model Evaluation** – Compared the trained models using accuracy, precision, recall, F1-score and ROC-AUC.

## 🤖 Models Implemented

### 1. XGBoost Classifier

- Gradient-boosted decision tree classification.
- Hyperparameter search using RandomizedSearchCV.
- Five-fold stratified cross-validation.
- Best cross-validation F1-score: **0.5971**.

### 2. Multilayer Perceptron (MLP)

- Neural network implemented using TensorFlow/Keras.
- Two hidden layers with 128 and 64 neurons.
- ReLU activation in hidden layers and sigmoid output.
- Dropout and early stopping for training control.

## 📈 Model Performance

The following table presents the test-set performance of both models.

| Evaluation Metric |    XGBoost |        MLP |
| ----------------- | ---------: | ---------: |
| Accuracy          |     79.74% | **80.10%** |
| Precision         |     64.50% | **66.91%** |
| Recall            | **52.94%** |     49.73% |
| F1-score          | **58.15%** |     57.06% |
| ROC-AUC           | **83.98%** |     83.42% |

### 🔍 Key Findings

- XGBoost achieved the highest F1-score and ROC-AUC.
- MLP achieved slightly higher accuracy and precision.
- XGBoost demonstrated better recall in identifying customers who churn.
- XGBoost was selected as the preferred model based on the F1-score.

## 🛠️ Technologies & Tools

| Category                | Technologies          |
| ----------------------- | --------------------- |
| Programming Language    | Python                |
| Data Analysis           | Pandas, NumPy         |
| Machine Learning        | Scikit-learn, XGBoost |
| Deep Learning           | TensorFlow, Keras     |
| Visualization           | Matplotlib, Seaborn   |
| Development Environment | Google Colab          |

## 📁 Repository Structure

```text
customer-churn-prediction/
│
├── Customer_Churn_XGBoost_MLP.ipynb
├── Customer_Churn_Report.pdf
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook or Google Colab

### Installation

Install the required libraries:

```bash
pip install pandas numpy scikit-learn xgboost tensorflow matplotlib seaborn
```

### Run the Project

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/customer-churn-prediction.git
```

2. Navigate to the project directory:

```bash
cd customer-churn-prediction
```

3. Download the IBM Telco Customer Churn dataset from Kaggle.

4. Open the Jupyter Notebook and update the dataset path if necessary.

5. Run the notebook cells to reproduce the analysis and model evaluation.

## 📄 Project Deliverables

- **Jupyter Notebook:** Complete implementation, experiments and model evaluation.
- **Project Report:** Documentation of the methodology, results and findings.

## 🎓 Academic Context

**Course:** CSC3173 – Artificial Intelligence Programming
**Institution:** University of Peradeniya
**Project:** Customer Churn Prediction

---

\<p align="center">   \<strong>Exploring Machine Learning through practical implementation and experimentation.\</strong> \</p>
