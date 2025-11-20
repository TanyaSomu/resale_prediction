# resale_prediction
# 🏡 Resale Price Prediction – Regression Model Comparison

This project aims to build a machine learning model to predict **resale flat prices** using multiple regression algorithms.  
Three models are compared:

- **Linear Regression**
- **Decision Tree Regressor**
- **Random Forest Regressor**

The goal is to identify which model performs best based on evaluation metrics such as **R²**, **RMSE**, **MAE**, and **MSE**.

---

## 📂 Project Structure

project/
│
├── data/
│ ├── resale_data.csv # Raw dataset (example name)
│
├── notebooks/
│ ├── resale_prediction.ipynb # Complete model training notebook
│
├── results/
│ ├── plots/ # R², RMSE, MAE, MSE charts
│ ├── model_outputs.csv # Final evaluation table
│
└── README.md # Project documentation

## 🛠️ Technologies Used

- **Python 3**
- **Pandas**, **NumPy**
- **Matplotlib**
- **Scikit-Learn**
- **RandomizedSearchCV** for fast hyperparameter tuning
- **Regression models** (LR, DT, RF)

---

## 📘 Project Overview

### 1️⃣ **Data Preprocessing**
The dataset is cleaned by:
- Handling missing values
- Encoding categorical variables
- Normalizing numeric variables (if needed)
- Splitting into **train** and **test** sets

### 2️⃣ **Models Used**
#### ✔️ Linear Regression
Baseline model to interpret linear relationships.

#### ✔️ Decision Tree Regressor
Non-linear model with fast training, but prone to overfitting.

#### ✔️ Random Forest Regressor
Ensemble model using multiple decision trees; usually more stable and accurate.

### 3️⃣ **Hyperparameter Optimization**
To reduce the training time, **RandomizedSearchCV** with **3-fold CV** was used:

#### Decision Tree
- max_depth  
- min_samples_split  
- min_samples_leaf  
- max_features  

#### Random Forest
- max_depth  
- min_samples_split  
- min_samples_leaf  
- Warm-start + extra trees for stable results  
- max_samples to speed up training  

---

## 📊 Evaluation Metrics

| Metric | Meaning | Goal |
|--------|---------|------|
| **R² Score** | Goodness of fit | Higher is better |
| **RMSE** | Root Mean Squared Error | Lower is better |
| **MAE** | Mean Absolute Error | Lower is better |
| **MSE** | Mean Squared Error | Lower is better |

---

## 🖼️ Visualizations Generated

The notebook generates:

- **R² Comparison Bar Chart**
- **RMSE Comparison Bar Chart**
- **MAE Comparison Bar Chart**
- **MSE Comparison Bar Chart**
- **Actual vs Predicted Scatter Plots** (Parity Plots)
- **Residual Plot** for the best model
- **Random Forest Feature Importances**

These help clearly identify which model performs best.

---

## 🏆 Final Conclusion

After comparing all models:

- **Random Forest** generally provides the best performance  
  thanks to its ability to handle complex relationships and reduce overfitting.

Exact results depend on the tuned parameters and dataset.

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
