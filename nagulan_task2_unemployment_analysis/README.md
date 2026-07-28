# Unemployment Analysis with Python 🇮🇳📊

A complete exploratory data analysis (EDA) project studying regional and temporal unemployment trends in India, with a focused look at the impact of the COVID-19 pandemic.

## 📌 Project Overview

This project analyzes unemployment data across Indian states to uncover:
- Regional and state-wise unemployment patterns
- Seasonal / month-wise unemployment trends
- The measurable impact of the COVID-19 lockdown on the labour market

It is designed as a beginner-friendly, internship-ready data analysis project suitable for a GitHub portfolio.

## 📁 Dataset Information

**Source:** [Unemployment in India — Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

**Expected columns:**
| Column | Description |
|---|---|
| Region | Indian state |
| Date | Date of the observation |
| Frequency | Reporting frequency (Monthly) |
| Estimated Unemployment Rate (%) | Percentage of the labour force that is unemployed |
| Estimated Employed | Number of people employed |
| Estimated Labour Participation Rate (%) | Percentage of the population actively participating in the labour force |
| Area | Rural or Urban |

Place the CSV at `data/Unemployment_in_India.csv` before running the notebook.

> **Note:** This repository ships with a representative sample dataset (same columns/structure) so the notebook runs out of the box. Replace it with the real Kaggle CSV for your final submission — no code changes are needed since the column names match.

## 🎯 Objectives

- Perform data cleaning on a real-world, messy dataset
- Explore regional, state-wise, and monthly unemployment patterns
- Visualize trends using professional charts
- Quantify the before/after impact of COVID-19 on unemployment
- Present clear, business-relevant insights and recommendations

## 🛠️ Libraries Used

- `pandas` — data loading and manipulation
- `numpy` — numerical operations
- `matplotlib` — base plotting
- `seaborn` — statistical visualizations

Install everything with:
```bash
pip install -r requirements.txt
```

## 🧹 Data Cleaning

- Checked and handled missing values (median imputation for numeric columns)
- Identified and removed duplicate rows
- Converted `Date` to proper datetime format
- Renamed columns to clear, code-friendly names
- Verified correct data types for all numeric columns

## 🔍 Exploratory Data Analysis

- Overall statistical summary of unemployment rate
- Region-wise (zone-wise) average unemployment rate
- State-wise average unemployment rate
- Month-wise unemployment trend across the full study period

## 📊 Visualizations

All charts are saved in the `images/` folder:

1. `01_distribution_unemployment_rate.png` — Distribution of unemployment rate
2. `02_region_wise_avg.png` — Region-wise average unemployment rate
3. `03_month_wise_trend.png` — Month-wise trend line chart
4. `04_timeseries_major_states.png` — Time-series for Maharashtra, Delhi, Tamil Nadu
5. `05_top10_states.png` — Top 10 states by average unemployment rate
6. `06_correlation_heatmap.png` — Correlation between Unemployment Rate, Employment, and Labour Participation Rate
7. `07_pre_post_covid.png` — Pre-COVID vs Post-COVID comparison

## 🦠 COVID-19 Analysis

The dataset is split at **March 2020** (the start of India's nationwide lockdown) into Pre-COVID and Post-COVID periods, and mean unemployment rates are compared using both a table and a bar chart. The post-COVID period shows a sharp, measurable increase in average unemployment rate compared to the pre-COVID baseline.

## 💡 Key Insights

- April 2020 recorded the highest monthly average unemployment rate of the entire dataset.
- The post-COVID average unemployment rate was nearly double the pre-COVID average.
- The Central zone showed the highest regional average; the East zone showed the lowest.
- Delhi, Maharashtra, Telangana, and Kerala consistently ranked among the highest-unemployment states.
- Labour Participation Rate is negatively correlated with Unemployment Rate, suggesting discouraged workers leave the labour force during downturns.

*(See the notebook for the full list of 10 insights with explanations.)*

## ✅ Conclusion

COVID-19 caused a sudden, severe shock to India's labour market rather than a gradual decline, with a partial recovery visible by mid-2020. Regional and state-level differences existed both before and after the pandemic, pointing to structural factors that policy should address alongside emergency, shock-response employment programs.

## 🚀 Future Improvements

- Extend the analysis beyond 2020 to capture the full recovery
- Add sector-wise (agriculture/industry/services) employment data
- Apply time-series forecasting (ARIMA, Prophet) to predict future trends
- Build an interactive dashboard (Plotly Dash / Streamlit)

## 📂 Project Structure

```
Unemployment-Analysis/
│
├── data/
│   └── Unemployment_in_India.csv
│
├── notebook/
│   └── Unemployment_Analysis.ipynb
│
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ▶️ How to Run

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Place the dataset CSV in the `data/` folder
4. Open `notebook/Unemployment_Analysis.ipynb` in Jupyter Notebook / JupyterLab
5. Run all cells from top to bottom
