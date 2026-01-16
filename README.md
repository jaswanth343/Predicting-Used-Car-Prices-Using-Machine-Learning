# 🚗 Predicting Used Car Prices Using Machine Learning
### End-to-End Regression & Business Analytics Project  
**By Jaswanth Reddy Lanka | MSBA @ UMass Amherst**

---

## 📌 Project Overview
Used car prices vary widely due to differences in vehicle specifications, performance, and market conditions. This project builds a **data-driven pricing engine** that predicts used car market value and identifies the **key drivers** influencing price.

I developed and compared multiple regression models — **OLS Regression, Random Forest, and XGBoost** — to deliver accurate predictions and actionable business insights for buyers, sellers, dealerships, and online marketplaces.

---

## 🎯 Objectives
- Identify the most influential factors affecting used car prices  
- Develop machine learning regression models to predict market value  
- Evaluate model performance for accuracy and reliability  
- Provide insights to support fair and informed pricing decisions  

---

## 🗂 Dataset Overview
- **205 entries** with **26 variables** describing used cars  
- Includes: engine specs, fuel type, horsepower, dimensions, mileage, and drivetrain  
- Contains numerical + categorical variables (encoded for modeling)  
- Target variable: **Price** (also transformed to `Log_Price` to reduce skewness)

---

## 🔍 Exploratory Data Analysis (EDA)
Key steps:
- Univariate analysis for numerical and categorical variables  
- Checked skewness of **Price** and applied **log transformation**  
- Bivariate analysis to understand relationships with price  
- Correlation analysis for key predictors  

### Key findings:
✅ **Strong positive drivers:** curb weight, engine size, horsepower, car width/volume  
✅ **Strong negative drivers:** city MPG & highway MPG (fuel efficiency)  
✅ Larger, heavier, more powerful cars typically cost more.

---

## 🧠 Feature Engineering
Created meaningful features to improve prediction:
- **CarVolume** = Length × Width × Height  
- **PowerToWeight** = Horsepower / CurbWeight  
- **AvgMileage** = (CityMPG + HighwayMPG) / 2  

Categorical handling:
- Binary mapping for 2-category variables (FuelType, Aspiration, EngineLocation, etc.)  
- One-hot encoding for multi-category variables (CarBody, DriveWheel, EngineType, FuelSystem, etc.)  
- Used `drop_first=True` to avoid dummy variable trap  

Multicollinearity handling:
- Performed **VIF analysis**  
- Dropped high-VIF variables to stabilize regression coefficients  

---

## 🤖 Models Built & Evaluated

### 1) OLS Regression (Baseline - Statistical Model)
- Strong explanatory power (R² ≈ 0.89)
- Best for interpretability & identifying significant features

### 2) Random Forest Regressor
- Captures non-linear relationships
- Strong predictive performance with slight overfitting

### 3) XGBoost Regressor ✅ (Best Model)
- Best test performance (lowest RMSE / MAE / MAPE)
- Strong generalization on unseen data
- Most reliable for real-world price estimation

---

## 📊 Model Comparison (Summary)
| Model | Strength | Limitation |
|------|----------|------------|
| OLS Regression | Interpretability + strong baseline | Weak for non-linear patterns |
| Random Forest | Handles non-linear relationships well | Can slightly overfit |
| **XGBoost (Best)** | Highest predictive accuracy | Requires tuning |

✅ **Best Overall Model: XGBoost**

---

## 💡 Key Insights (What drives used car prices?)
- **Power & performance:** Horsepower and PowerToWeight strongly increase price  
- **Vehicle size:** CarVolume and CurbWeight are major drivers  
- **Mileage effect:** Higher AvgMileage decreases resale value  
- **Configuration factors:** Engine location, cylinder count, drivetrain type impact pricing  

---

## 💼 Business Value
This project can help:
- Dealerships optimize **inventory valuation**  
- Marketplaces offer **real-time price estimation tools**  
- Buyers/sellers negotiate using **data-driven pricing justification**  
- Businesses improve forecasting of **revenue and demand**  

---

## 🚀 Future Improvements
- Expand dataset with more listings and regions  
- Add real-world factors (accidents, owner count, brand reputation)  
- Hyperparameter tuning (Grid Search / Bayesian Optimization)  
- Explore stacking/blending models for higher accuracy  
- Add time-based trends for dynamic pricing  

---

## 🛠 Tech Stack
**Python | Pandas | NumPy | Scikit-learn | Statsmodels | XGBoost | Matplotlib | Seaborn**

---

## 📌 Author
**Jaswanth Reddy Lanka**  
MSBA Candidate @ UMass Amherst | Data Analyst / Aspiring Data Scientist  

🔗 LinkedIn: https://www.linkedin.com/in/jaswanth-reddy-lanka/  
🔗 GitHub: https://github.com/jaswanth343

---
⭐ If you found this useful, feel free to star the repo and connect with me on LinkedIn!
