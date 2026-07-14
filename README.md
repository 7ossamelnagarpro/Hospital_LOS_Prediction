# 🏥 Hospital Length of Stay Prediction

## Machine Learning Classification Project

Predicting patient hospitalization duration categories using machine learning techniques.

---

## 📌 Project Overview

Length of Stay (LOS) prediction is an important healthcare analytics problem that helps hospitals improve:

- Bed management
- Resource allocation
- Staff planning
- Patient flow optimization

In this project, a machine learning classification system was developed to predict patient stay duration categories based on hospital and patient-related information.

## 🎯 Project Objective

The main objective of this project is to build a classification model that predicts the expected patient Length of Stay category.

The target variable consists of multiple hospitalization duration classes:

- 0-10 Days
- 11-20 Days
- 21-30 Days
- 31-40 Days
- 41-50 Days
- 51-60 Days
- 61-70 Days
- 71-80 Days
- 81-90 Days
- 91-100 Days
- More than 100 Days

## 📂 Dataset Description

The dataset contains hospital admission records with patient, hospital, and operational features.

### Dataset Information

- Problem Type: Multi-class Classification
- Number of Records: 318,438
- Number of Features: 17
- Target Variable: Stay_Days

### Feature Categories

#### Patient Information
- Age
- Patient Visitors
- City Code
- Patient ID

#### Hospital Information
- Hospital
- Hospital Type
- Hospital City
- Hospital Region
- Ward Type
- Ward Facility
- Bed Grade

#### Admission Information
- Type of Admission
- Illness Severity
- Admission Deposit

## 🛠 Technologies Used

### Programming Language
- Python

### Data Analysis
- Pandas
- NumPy

### Data Visualization
- Matplotlib

### Machine Learning
- Scikit-learn
- XGBoost

### Model Saving
- Joblib

### Development Environment
- Jupyter Notebook
- VS Code

---

## 🔄 Project Workflow

The project follows a complete machine learning workflow:



---

## 📊 Exploratory Data Analysis (EDA)

The dataset was analyzed to understand:

- Data distribution
- Missing values
- Duplicate records
- Feature relationships
- Target variable distribution
- Class imbalance


### Data Quality Findings

- Missing values were found in:
    - Bed_Grade
    - City_Code_Patient

- Duplicate records were checked and handled.

- The target variable (`Stay_Days`) showed class imbalance, where some hospitalization duration categories contained fewer samples.


### Business Impact

Class imbalance can affect model performance, especially for minority classes.

Therefore, evaluation focused on:

- Precision
- Recall
- F1-score
- Confusion Matrix

---

## ⚙️ Data Preprocessing

The preprocessing pipeline included:

### Missing Value Handling

Missing numerical values were handled using appropriate imputation techniques.

### Feature Encoding

Categorical variables were transformed using encoding methods to make them suitable for machine learning algorithms.

### Data Splitting

The dataset was divided into:

- Training Data: 254,750 records
- Testing Data: 63,688 records

A preprocessing pipeline was created to ensure consistent transformations during training and prediction.

---

## 🤖 Machine Learning Models

Three classification models were developed and compared:

### 1. Logistic Regression

Used as a baseline model to establish initial performance.


### 2. Random Forest

An ensemble learning algorithm capable of capturing complex feature relationships.


### 3. XGBoost

A gradient boosting algorithm selected as the final model due to its superior overall performance.

---

## 📈 Model Performance

The developed models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score

Because the target variable contains imbalanced classes, F1-score was considered an important evaluation metric.

### Model Comparison

| Model | Accuracy | Macro F1-score | Weighted F1-score |
|---|---:|---:|---:|
| Logistic Regression | 40.23% | 20.00% | 35.98% |
| Random Forest | 35.12% | 27.96% | 35.20% |
| XGBoost | **42.29%** | 24.71% | **38.52%** |

---

## 🏆 Final Model Selection

XGBoost was selected as the final model.

### Reasons:

- Achieved the highest accuracy among tested models.
- Achieved the highest weighted F1-score.
- Provided better overall prediction performance on the test dataset.
- Captured complex relationships between hospital and patient features.

### Final Model Performance:

- Accuracy: **42.29%**
- Weighted F1-score: **38.52%**

---

## 🔍 Feature Importance Analysis

The XGBoost model was analyzed to understand the most influential features affecting patient Length of Stay prediction.

### Top Important Features

| Feature | Importance |
|---|---:|
| Ward_Type_Q | 0.105 |
| Patient_Visitors | 0.086 |
| Ward_Type_P | 0.050 |
| Ward_Type_S | 0.041 |
| Type of Admission - Trauma | 0.031 |
| Hospital City Features | 0.030 |
| Hospital Features | 0.026 |
| Bed Grade | 0.018 |

### Key Insights

- Ward type was the strongest predictor, indicating that hospital ward characteristics strongly influence patient stay duration.

- Patient visitors showed significant contribution, suggesting a relationship between patient care requirements and hospitalization duration.

- Admission type such as Trauma and Emergency had an important impact on prediction.

- Hospital-related features indicate differences in operational factors between hospitals.

> Feature importance represents model contribution and does not imply direct causation.

---

## 📁 Project Structure
Hospital_LOS_Prediction/

│
├── data/
│ └── hospital_data.csv
│
├── models/
│ ├── xgboost_model.pkl
│ ├── preprocessor.pkl
│ └── label_encoder.pkl
│
├── notebooks/
│ └── Hospital_LOS_Prediction.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-link>

python -m venv .venv

.venv\Scripts\activate

source .venv/bin/activate

pip install -r requirements.txt

notebooks/Hospital_LOS_Prediction.ipynb


---

## 2) Future Improvements

أضف:

```markdown
---

## 🔮 Future Improvements

Possible improvements for this project include:

### Model Improvements

- Hyperparameter optimization using:
    - Grid Search
    - Random Search
    - Bayesian Optimization

- Testing additional algorithms:
    - LightGBM
    - CatBoost
    - Neural Networks


### Handling Class Imbalance

Future experiments could include:

- SMOTE
- Advanced resampling techniques
- Class-specific optimization


### Deployment

The model can be extended into an application using:

- Streamlit dashboard
- FastAPI API
- Cloud deployment


### Explainable AI

Additional interpretability techniques can be added:

- SHAP values
- Partial Dependence Plots

---

## 👤 Author

**Hossam Elnagar**

Data Analyst | Machine Learning Enthusiast

Skills:

- Python
- SQL
- Power BI
- Machine Learning
- Data Analysis


Connect with me:

- LinkedIn: <your-linkedin>
- GitHub: <your-github>

Hospital_LOS_Prediction

│
├── data
│
├── models
│   ├── xgboost_model.pkl
│   ├── preprocessor.pkl
│   └── label_encoder.pkl
│
├── notebooks
│   └── Hospital_LOS_Prediction.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore

