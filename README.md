PART 1: READY-TO-PASTE GITHUB README.md

You can copy everything below and paste it directly into your GitHub repo.

🚗 Predicting Used Car Prices Using Machine Learning
📊 End-to-End Regression & Business Analytics Project

By Jaswanth Reddy Lanka | MSBA @ UMass Amherst

📌 Project Overview

Used car pricing is influenced by a complex mix of vehicle specifications, performance factors, and market characteristics. The goal of this project was to build a data-driven pricing engine that can accurately estimate a car’s market value and identify the key drivers of used car prices.

In this project, I developed and compared multiple regression models — OLS Regression, Random Forest, and XGBoost — to predict used car prices and generate actionable business insights for buyers, sellers, and dealerships.

This project demonstrates a full analytics workflow:

Exploratory Data Analysis

Feature engineering

Statistical modeling

Machine learning

Model evaluation

Business interpretation

🎯 Business Objectives

Identify the most influential factors affecting used car prices

Build reliable machine learning regression models

Compare linear vs ensemble approaches

Deliver insights to support fair pricing, inventory valuation, and decision-making

🗂 Dataset Overview

205 vehicles, 26 features

Numerical: engine size, horsepower, mileage, dimensions, curb weight

Categorical: fuel type, drivetrain, body style, engine type, cylinders

Target variable: Price

The dataset is clean, well-structured, and suitable for regression modeling.


Predicting Used Car Prices (1)

🔍 Exploratory Data Analysis

Key analysis performed:

Distribution analysis of all numerical and categorical features

Detection of skewness and outliers

Log transformation of Price to stabilize variance

Correlation and bivariate analysis

📈 Important insights from EDA:

Strong positive drivers: curb weight, engine size, horsepower, car volume

Strong negative drivers: city & highway mileage

Larger, heavier, more powerful vehicles consistently command higher prices.

🧠 Feature Engineering

To improve predictive power, I engineered several new business-meaningful features:

CarVolume = Length × Width × Height

PowerToWeight ratio = Horsepower / Curb Weight

AvgMileage = (City MPG + Highway MPG) / 2

Categorical variables were encoded using:

Binary mapping

One-hot encoding

Multicollinearity was treated using VIF analysis to stabilize regression performance.

🤖 Models Built
1. OLS Linear Regression (Statistical Baseline)

R² ≈ 0.89

Used for interpretability and inference

Confirmed key price drivers such as:

Engine location

Power-to-weight

Car volume

Cylinder configuration

Mileage

2. Random Forest Regressor

Captured non-linear relationships

Low training error, good generalization

3. XGBoost Regressor ✅ (Best Model)

Best overall performance

Lowest RMSE, MAE, and MAPE

Strong ability to model complex feature interactions

predicting_used_car_prices_thro…

🏆 Model Performance Summary
Model	Strengths
OLS Regression	High interpretability, strong baseline
Random Forest	Robust non-linear modeling
XGBoost (Best)	Highest predictive accuracy & generalization

XGBoost emerged as the most reliable pricing engine.

💡 Key Business Insights

Vehicle size and power dominate pricing

Mileage significantly reduces market value

Drivetrain and engine placement affect premium positioning

Body type and fuel systems influence depreciation

💼 Business Value

This solution can support:

✔ Dealership inventory valuation

✔ Fair and transparent customer pricing

✔ Real-time valuation tools for marketplaces

✔ Revenue forecasting and pricing optimization

✔ Data-driven acquisition strategy

🚀 Future Improvements

Larger multi-year dataset

Regional pricing adjustment

Hyperparameter optimization

Stacked ensemble models

Integration into a web-based pricing app

🛠 Tech Stack

Python | Pandas | NumPy | Scikit-learn | Statsmodels | XGBoost | Seaborn | Matplotlib | Feature Engineering | Regression | Machine Learning

📂 Project Structure

Notebook / Python scripts

Cleaned datasets

Visualizations

Business summary

🔗 Author

Jaswanth Reddy Lanka
MSBA Candidate – UMass Amherst
Aspiring Data Analyst / Data Scientist

🔗 LinkedIn: https://www.linkedin.com/in/jaswanth-reddy-lanka/
