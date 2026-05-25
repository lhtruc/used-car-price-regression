# Used Car Price Regression 🚗

## Setup & Installation

- **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

- **Select your Python environment (e.g., in VS Code or Jupyter).**

- **Run the analysis: Open and run all cells in Report.ipynb.**
---

## 1. Project Overview
The used car market is highly complex, with prices influenced by numerous technical, historical, and market-related factors.  Traditional car valuation often relies on personal experience, leading to inaccurate and unfair pricing. 

This project treats used car price estimation as a supervised machine learning regression problem.  The primary objective is to build a data-driven machine learning pipeline to predict used car resale prices more objectively and consistently. 

**Institution:** Ho Chi Minh University of Technology and Engineering (HCM-UTE) 
**Course:** Introduction to Data Science 
**Contributors:** Le Huu Truc & To Phat Dat 

---

## 2. Dataset
 The dataset utilized is from the **Car Price Prediction Challenge** on Kaggle. It contains detailed information about used cars listed on the market.

*  **Original Dataset Size:** 19,237 observations and 18 variables.
*  **Target Variable:** `Price` (Continuous numerical value).
*  **Features:** Manufacturer, Model, Production year, Category, Mileage, Engine volume, Cylinders, Fuel type, Gear box type, and more.

---

## 3. Data Pre-processing & Feature Engineering
To ensure robust model training, the dataset went through several cleaning and engineering steps:

*  **Missing Value Handling:** Missing values in the `Levy` column (represented by "-") were replaced with the column's mean value to preserve dataset size.
*  **Duplicate Removal:** 313 duplicate rows were dropped to prevent skewed model evaluation.
*  **Data Cleaning:** Non-numeric characters (like "km") were removed from the `Mileage` column. 
* **Feature Engineering:**
  *  Created `Car_Age` from `Prod. year` to better represent vehicle depreciation.
  *  Extracted `Is_Turbo` (Binary) from `Engine volume` to capture turbo engine information.
*  **Outlier Handling:** The Interquartile Range (IQR) method was applied to remove extreme values, particularly for mass-market focus.  This reduced the dataset to 10,899 clean observations.

---

## 4. Modeling
 The project evaluates seven different regression models to compare linear relationships versus complex, non-linear patterns:

1.  **Linear Models:** Linear Regression, Ridge Regression, Lasso Regression.
2.  **Tree-Based Models:** Decision Tree Regressor.
3.  **Ensemble Models:** Random Forest, Gradient Boosting, XGBoost.

 Categorical variables (e.g., Manufacturer, Model, Fuel type) were transformed using **Ordinal Encoding**, which yielded better results than One-Hot Encoding due to the high cardinality of certain features.

---

## 5. Results & Evaluation
 Models were evaluated using three primary metrics: **MAE** (Mean Absolute Error), **RMSE** (Root Mean Squared Error), and **R-squared (R2)**. 

 The tree-based ensemble models significantly outperformed the linear models, proving that predicting car prices requires capturing non-linear feature interactions.

### Performance Comparison
| Model | R-squared | MAE | RMSE |
| :--- | :--- | :--- | :--- |
| **XGBoost** |  **0.8243** |  **3017.07** |  **4730.94** |
| Random Forest |  0.8061 |  3209.77 |  4970.37 |
| Gradient Boosting |  0.7560 |  3962.68 |  5576.02 |
| Linear Regression |  0.3239 |  7288.94 |  9281.60 |

**Key Findings:**
*  **XGBoost** is the best-performing model, explaining approximately 82.43% of the variance in the test data.
*  5-fold Cross-Validation on XGBoost confirmed its stability (Average R2: 0.8054 ± 0.0123).
*  Important predictive features include `Car_Age`, `Mileage`, `Manufacturer`, `Model`, and `Engine volume`.
*  A car's price is determined by a complex combination of features rather than a single rule (e.g., some older cars still hold high value depending on brand and condition).

---

## 6. Limitations & Future Work
*  **Limitations:** The model is highly suitable for mass-market vehicles but may be less reliable for luxury, rare, or highly customized cars.  Furthermore, the dataset lacks critical real-world variables such as accident history, maintenance records, and regional market nuances.
*  **Future Work:** Further improvements could include Hyperparameter tuning (e.g., via Optuna), testing LightGBM or CatBoost, and using SHAP for deeper model explainability.