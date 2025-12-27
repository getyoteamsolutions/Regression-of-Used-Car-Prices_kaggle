# Regression of Used Car Prices (Kaggle)

## Problem Statement
The objective of this project is to predict the **selling price of used cars** using multiple car-related features such as brand, fuel type, transmission, mileage, engine details, ownership, and other specifications.

This is a **regression problem**, where the target variable is the car price.

---

## Dataset
- Source: Kaggle Used Car Price Dataset  
- The dataset contains both **numerical and high-cardinality categorical features**
- Missing values are present in several categorical columns

---

## Evaluation Metric
**RMSE (Root Mean Squared Error)**

RMSE is used because:
- The target variable is continuous
- It penalizes large prediction errors
- It is commonly used in real-world regression problems

---

## Exploratory Data Analysis (EDA)
Key observations from EDA:
- Missing values were present in categorical columns such as fuel type and clean title
- Several categorical columns had **high cardinality**
- Price distribution was skewed
- Certain features showed strong influence on the target variable

---

## Data Preprocessing
The following preprocessing steps were performed:

- Handling missing values in categorical features
- Encoding categorical variables using:
  - `OrdinalEncoder`
  - `category_encoders`
- Feature scaling using **StandardScaler**
- Train-validation split using **K-Fold Cross Validation (3 folds)**

---

## Model Training
Two tree-based regression models were trained and evaluated:

### 1. LightGBM Regressor
- Trained using K-Fold cross-validation
- Tuned with custom hyperparameters
- Early stopping used to prevent overfitting

### 2. XGBoost Regressor
- Trained using K-Fold cross-validation
- Optimized using RMSE as evaluation metric
- Model parameters passed during initialization (compatible with latest XGBoost versions)

---

## Cross-Validation Strategy
- **3-Fold K-Fold Cross Validation**
- RMSE calculated for each fold
- Final performance evaluated using overall RMSE

---

## Key Learnings
- Tree-based models handled non-linear relationships better than linear approaches
- Proper categorical encoding significantly improved model performance
- Feature scaling was important before applying gradient boosting models
- Cross-validation provided a more reliable estimate of model performance

---

## Tools & Libraries Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- category_encoders

---

## Project Type
- Machine Learning
- Regression
- Tabular Data
