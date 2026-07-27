# 🚗 Car Price Prediction with Machine Learning

A complete, beginner-friendly machine learning project that predicts the **selling price of a used car** based on features such as brand, age, mileage, fuel type, seller type, and transmission — built as an internship / portfolio project.

---

## 📌 Project Overview

Used car pricing is influenced by many factors: how old the car is, how far it's been driven, its brand, its fuel type, and more. This project builds and compares regression models that learn these patterns from historical listing data and predict a fair selling price for a car.

**Dataset:** Vehicle Dataset from CarDekho (`car data.csv`), containing used car listings with year, present (showroom) price, kilometers driven, fuel type, seller type, transmission, and number of previous owners.

> **Note:** `data/car data.csv` in this repo is a realistic, structurally-identical synthetic dataset (same columns, realistic value ranges, and intentional messiness like duplicates/missing values/inconsistent text) generated to make this project fully reproducible without a Kaggle account. To use the original dataset, download **"Vehicle dataset"** from Kaggle and replace the file, keeping the same column names.

---

## 🎯 Objective

Build a regression model that accurately predicts a used car's `Selling_Price` using its available features, and identify which features matter most.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Environment | Jupyter Notebook |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |

---

## 📁 Project Structure

```
Car-Price-Prediction/
├── data/
│   └── car data.csv              # Raw dataset
├── notebook/
│   └── Car_Price_Prediction.ipynb  # Full analysis & modeling notebook
├── images/
│   ├── 01_selling_price_distribution.png
│   ├── 02_price_vs_fuel.png
│   ├── 03_price_vs_age.png
│   ├── 04_correlation_heatmap.png
│   └── 05_feature_importance.png
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🧭 Workflow

1. **Load & Explore** — inspect shape, data types, summary statistics, and missing values.
2. **Clean** — remove duplicates, standardize inconsistent text (e.g. `petrol` vs `Petrol`), impute missing values.
3. **Feature Engineering** — derive `Car_Age` from `Year`, extract `Brand` from `Car_Name`.
4. **EDA** — visualize price distribution, price vs. fuel type, price vs. age, and feature correlations.
5. **Encode** — One-Hot Encode categorical features.
6. **Split** — 80/20 train/test split.
7. **Model** — train Linear Regression, Random Forest, and Gradient Boosting Regressors.
8. **Evaluate** — compare models using MAE, RMSE, and R².
9. **Interpret** — visualize feature importance for the best model.

---

## 📊 Model Results

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
|---|---|---|---|
| **Gradient Boosting Regressor** | **0.68** | **1.23** | **0.915** |
| Random Forest Regressor | 0.87 | 1.45 | 0.882 |
| Linear Regression | 1.32 | 1.91 | 0.794 |

**🏆 Best model: Gradient Boosting Regressor** — it achieved the lowest error and highest R², because it can capture non-linear relationships (like how age and original price interact) that Linear Regression cannot.

The most important predictive features were the car's **original showroom price (`Present_Price`)** and its **age (`Car_Age`)**.

---

## 💡 Business Insights

- **Depreciation is steep and predictable** — car age alone explains a large share of the drop in resale value.
- **Original price sets the ceiling** — a car's showroom price is the strongest anchor for its resale value.
- **Mileage matters, but less than age** — useful for negotiating trade-in values between cars of similar age.
- **Transmission and fuel type create smaller, targeted premiums** — automatic and diesel variants command modest premiums.

---

## 🚀 Future Improvements

- Swap in the full real Kaggle CarDekho dataset for production use.
- Add hyperparameter tuning (`GridSearchCV` / `RandomizedSearchCV`).
- Try XGBoost or LightGBM.
- Add richer features: service history, accident history, engine size, seats, city/location.
- Deploy as a simple Streamlit or Flask web app for interactive predictions.
- Use k-fold cross-validation for a more robust performance estimate.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/Car-Price-Prediction.git
cd Car-Price-Prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter Notebook
jupyter notebook notebook/Car_Price_Prediction.ipynb
```

---

## 📄 License

This project is open-source and available for learning and portfolio purposes.
