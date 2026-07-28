# 🌸 Iris Flower Classification

A complete, beginner-friendly, end-to-end machine learning project that
classifies iris flowers into three species — **Setosa**, **Versicolor**, and
**Virginica** — based on their sepal and petal measurements.

This project was built as part of a Machine Learning / Data Science
internship to demonstrate a full ML workflow: data loading, exploratory data
analysis (EDA), visualization, model training, evaluation, and comparison.

---

## 📌 Project Overview

The goal of this project is to build and compare multiple classification
models that can accurately predict the species of an iris flower from four
simple physical measurements:

- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

This is a classic "Hello World" problem in machine learning, making it ideal
for demonstrating core data science and ML skills in a portfolio.

---

## 📊 Dataset Information

- **Source:** Built-in Iris dataset from `sklearn.datasets` (`load_iris`) —
  no external CSV file is used.
- **Samples:** 150 total (50 per species)
- **Features:** 4 numeric features (all measured in centimeters)
- **Target classes:** 3 species — `Setosa`, `Versicolor`, `Virginica`
- **Data quality:** No missing values; a well-balanced, clean benchmark dataset.

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data manipulation and analysis |
| `numpy` | Numerical computations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical data visualization |
| `scikit-learn` | Dataset, model training, and evaluation |

---

## 🔍 EDA Summary

- The dataset contains **no missing values**.
- Some naturally occurring duplicate rows exist (real biological data), and
  were kept since they are valid measurements, not data errors.
- All three species are **perfectly balanced** (50 samples each).
- **Petal length** and **petal width** show the strongest correlation with
  species and the clearest separation between classes.
- **Sepal width** overlaps heavily across species and is the weakest
  individual predictor.

---

## 📈 Visualizations

All plots are generated inside the notebook and saved to the `images/` folder:

| File | Description |
|---|---|
| `images/pairplot.png` | Scatter plots of every feature pair, colored by species |
| `images/boxplots.png` | Box plots of each feature, grouped by species |
| `images/histograms.png` | Distribution of each feature across species |
| `images/correlation_heatmap.png` | Correlation between all numeric features |
| `images/confusion_matrices.png` | Confusion matrix for each trained model |
| `images/model_comparison.png` | Bar chart comparing all models across metrics |

---

## 🤖 Models Used

Four classification models were trained and evaluated:

1. **Logistic Regression** — a linear model that estimates class probabilities.
2. **Random Forest Classifier** — an ensemble of decision trees that vote on the final prediction.
3. **Decision Tree Classifier** *(bonus model)* — a single tree of yes/no splits.
4. **K-Nearest Neighbors (KNN)** *(bonus model)* — classifies based on the most similar training samples.

Data was split using an **80/20 train-test split** with `random_state=42`
and `stratify=y` to preserve class balance in both sets.

---

## 🏆 Results

Each model was evaluated on the held-out test set using **Accuracy**,
**Precision**, **Recall**, and **F1-score** (weighted averages across all
three classes). The full comparison table, bar chart, and confusion matrices
are generated inside the notebook (see `notebook/Iris_Flower_Classification.ipynb`
and the `images/` folder).

On this small, well-separated dataset, all models achieve strong performance,
with the best model typically reaching **very high or perfect accuracy** on
the test set. The notebook automatically identifies and prints the
best-performing model based on the comparison table.

---

## ✅ Conclusion

This project demonstrates a complete, professional machine learning
workflow — from raw data to a compared, evaluated set of models — using
clean, well-documented, beginner-friendly code. Petal measurements proved to
be the most informative features for distinguishing iris species, and
multiple classical ML algorithms were able to achieve high classification
accuracy on this dataset.

**Real-world applications** of this same workflow include medical diagnosis
(e.g., tumor classification), agricultural crop/disease classification,
fraud detection, and automated quality control — anywhere a decision needs
to be made by classifying an item into one of several known categories based
on its measurable features.

---

## 🚀 Future Improvements

- Add hyperparameter tuning (e.g., `GridSearchCV`) to further optimize each model.
- Add k-fold cross-validation for a more robust performance estimate.
- Try additional algorithms (e.g., Support Vector Machines, Naive Bayes).
- Deploy the best model as a simple web app (e.g., using Streamlit or Flask).
- Add feature scaling/normalization and compare its effect on model performance.

---

## 📁 Project Structure

```
Iris-Flower-Classification/
│
├── notebook/
│   └── Iris_Flower_Classification.ipynb   # Main Jupyter notebook
│
├── images/                                # All generated plots
│   ├── pairplot.png
│   ├── boxplots.png
│   ├── histograms.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrices.png
│   └── model_comparison.png
│
├── README.md                              # Project documentation (this file)
├── requirements.txt                       # Python dependencies
└── .gitignore                             # Files/folders excluded from git
```

---

## ▶️ How to Run

1. Clone this repository or download the project folder.
2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook notebook/Iris_Flower_Classification.ipynb
   ```
5. Run all cells from top to bottom (**Kernel → Restart & Run All**).

---

## 👤 Author

Prepared as part of a Machine Learning / Data Science internship project.

## 📄 License

This project is open-source and free to use for learning purposes.
