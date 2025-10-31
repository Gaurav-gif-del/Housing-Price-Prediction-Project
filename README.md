# 🏠 Housing Price Prediction – Advanced Data Analysis (Proposal Level 2)

## 📘 Project Overview
This project focuses on **predicting house prices** based on multiple housing attributes such as area, number of bedrooms, bathrooms, location features, and amenities.  
The goal is to build a robust data pipeline for data cleaning, preprocessing, visualization, and applying **Machine Learning models** for accurate price prediction.

This project demonstrates complete **end-to-end data analytics workflow**, from raw data to insights, dashboards, and predictive modeling.

---

## 📂 Dataset
**File Used:** `Housing.csv`  
**Columns:**
- `price`, `area`, `bedrooms`, `bathrooms`, `stories`
- `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`
- `parking`, `prefarea`, `furnishingstatus`

Dataset contains categorical & numerical features — ideal for regression & correlation analysis.

---
### Many outputs are in Output Folder.

## ⚙️ Steps & Work Summary
### 🧠 Python Workflow 
✔️ Data Loading & Cleaning  
✔️ Handling Missing Values & Outliers  
✔️ Encoding Categorical Variables  
✔️ Feature Engineering (New columns for better predictions)  
✔️ Correlation & Heatmaps  
✔️ Histogram, Pairplots, Boxplots  
✔️ Model Building – Linear Regression, Random Forest, Gradient Boosting  
✔️ Feature Importance, Model Evaluation (R², RMSE, MAE)  
✔️ Cross Validation  
✔️ Saving Models with Joblib  
✔️ Excel Export for Visualization  
✔️ Business Insights & Recommendations  


---

## 📊 Excel Work
**File:** `Housing_Price_Analysis.xlsx`

### 1️⃣ Pivot Tables
- Pivot 1 → *Average Price by Bedrooms & Bathrooms*  
- Pivot 2 → *Price by Area and Furnishing Status*  
- Pivot 3 → *Average Price vs Parking & Stories*

### 2️⃣ Combo Chart (Advanced)
- **X-axis:** Bedrooms  
- **Columns:** Average Area  
- **Line:** Average Price  
- Secondary Axis used for Price Trend (Professional Dashboard Look)

### 3️⃣ Extra Visuals
- Bar chart for Furnishing Status vs Average Price  
- Pie chart for Airconditioning / Mainroad Availability  

---

## 🧩 Machine Learning Models Used
| Model | Description | Accuracy (R²) |
|--------|--------------|---------------|
| Linear Regression | Baseline model | 0.68 |
| Random Forest Regressor | Ensemble model | 0.87 |
| Gradient Boosting Regressor | Tuned model | 0.89 |

---

## 💡 Key Insights
- Houses with **air conditioning** and **main road access** are priced significantly higher.  
- **Fully furnished** houses show ~25% higher average prices than unfurnished ones.  
- **Area** and **number of stories** are strong predictors of price.  

---

## 🧰 Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  
- **Excel:** Pivot Tables, Combo Charts, Data Visualization  
- **IDE:** Jupyter Notebook  
- **Version Control:** Git & GitHub  

---

🌟 Author

Gaurav Kumar
B.Tech (3rd Year) | Data Analytics Enthusiast
📧 Email: gsen8707@gmail.com



#DataAnalytics #MachineLearning #Python #Excel
#RandomForest #RegressionModel #HousingPricePrediction
#OasisInfobyte #InternshipProject #DataScience