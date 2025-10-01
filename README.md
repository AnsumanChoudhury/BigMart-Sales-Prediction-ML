# 🛒 BigMart Sales Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting the **sales of products in different BigMart outlets** using machine learning regression models.  
The dataset contains information about products and outlets such as **item weight, visibility, type, MRP, outlet size, outlet location, and type of outlet**.  
The goal is to build a model that helps retailers estimate future sales and make better business decisions.

---

## 📊 Key Steps in the Project

### 1. Exploratory Data Analysis (EDA)
- Checked for missing values and handled them appropriately.
- Plotted distributions for **Item_Outlet_Sales** → found it **right-skewed** with most sales on the lower side.
- Analyzed **Outlet_Establishment_Year** → found **no significant impact** on sales, so it was dropped.
- Visualized **Outlet_Size** distribution:
  - Most outlets are **Small**, followed by **Medium**, with **Large** being the least.
- Countplot analysis for outlet locations and types for better understanding of business spread.

### 2. Data Preprocessing
- Encoded categorical variables:
  - `Item_Identifier`, `Item_Fat_Content`, `Item_Type`, `Outlet_Identifier`, `Outlet_Size`, `Outlet_Location_Type`, `Outlet_Type`
- Removed unimportant features (`Outlet_Establishment_Year`).
- Created training & testing datasets.

### 3. Model Building
Tested multiple regression models:
- **Random Forest Regressor**
- **XGBoost Regressor**
- **LightGBM Regressor**

### 4. Model Evaluation
- Evaluated models using:
  - **RMSE (Root Mean Squared Error)**
  - **R² Score**
  - **Cross-Validation**

#### 🔎 Results:
- **Random Forest** → High variance, overfitted initially. After tuning, performance dropped.  
- **LightGBM** → Performed better than Random Forest.  
- **XGBoost** → **Best performance overall** with good generalization after hyperparameter tuning. ✅  

### 5. Feature Importance
- Plotted feature importance for **XGBoost**, which revealed:
  - **Item_MRP**, `Item_Visibility`, and encoded outlet features strongly impact sales.
- Found that mistakenly including log-transformed sales as a feature earlier led to inflated scores, corrected later.

### 6. Model Saving & Prediction
- Final model: **XGBoost Regressor**
- Saved trained model using `joblib`.
- Created structured code for easy one-by-one predictions with clearly defined input fields.

---

## 📈 Business Insights
- **Most outlets are small-sized**, meaning BigMart focuses more on compact stores than larger ones.
- **Outlet establishment year** had little impact on sales → business strategy for sales is not strongly dependent on outlet age.
- **Item MRP (price)** is a major factor affecting sales → pricing strategy plays a key role.
- Prediction models like **XGBoost** can be used by BigMart to:
  - Forecast sales for new items or outlets.
  - Plan inventory & supply chain better.
  - Optimize pricing strategies.

---

## ⚙️ Tech Stack
- **Programming Language:** Python 🐍  
- **Libraries Used:** pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, lightgbm, joblib  

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/BigMart-Sales-Prediction-ML.git
## Author- Ansuman Choudhury, Btech NIT Rourkela
