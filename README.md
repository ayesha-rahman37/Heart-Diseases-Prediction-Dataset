# 🫀 Heart Disease — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis (EDA)** and **Data Visualization** on the **Heart Failure Prediction Dataset** from Kaggle.

The goal is to explore the dataset, find patterns, understand which features are most related to heart disease, and present the findings visually — without building any machine learning model.

---

## 📂 Dataset

| Property | Value |
|---|---|
| Source | [Kaggle — Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) |
| Author | fedesoriano |
| Rows | 918 patients |
| Columns | 12 (11 features + 1 target) |
| Target Column | `HeartDisease` (1 = Disease, 0 = No Disease) |

### Columns Description

| Column | Description |
|---|---|
| Age | Patient's age in years |
| Sex | M = Male, F = Female |
| ChestPainType | ATA, NAP, ASY, TA |
| RestingBP | Resting blood pressure (mm Hg) |
| Cholesterol | Serum cholesterol (mm/dl) |
| FastingBS | Fasting blood sugar (1 = >120 mg/dl, 0 = normal) |
| RestingECG | Resting ECG results (Normal, ST, LVH) |
| MaxHR | Maximum heart rate achieved |
| ExerciseAngina | Exercise-induced angina (Y/N) |
| Oldpeak | ST depression induced by exercise |
| ST_Slope | Slope of peak exercise ST segment (Up, Flat, Down) |
| HeartDisease | Target: 1 = Heart Disease, 0 = No Disease |

---

## 🔧 Libraries Used

```python
pandas       # Data loading, cleaning, analysis
numpy        # Numerical operations
matplotlib   # Base plotting library
seaborn      # Advanced visualizations
```

---

## 📊 What Was Done

### 1. Data Loading & Inspection
- Loaded CSV, checked shape (918 rows × 12 columns), column types

### 2. Missing Value Check
- No NaN values found in any column

### 3. Data Cleaning ⭐
- Found `RestingBP = 0` in 1 row → replaced with median
- Found `Cholesterol = 0` in **172 rows** (medically impossible) → replaced with group-wise median (grouped by HeartDisease)
- No duplicate rows found

### 4. Descriptive Statistics
- Mean, std, min, max for numeric columns
- Unique values and top categories for categorical columns

### 5. Visualizations (20 Sections)

| # | Visualization | Purpose |
|---|---|---|
| 1 | Countplot | Target distribution (HeartDisease 0/1) |
| 2 | Pie Chart | Disease vs No Disease percentage |
| 3 | Histogram (5 subplots) | Distribution of Age, RestingBP, Cholesterol, MaxHR, Oldpeak |
| 4 | Countplot (6 subplots) | Count of each categorical feature |
| 5 | Countplot with hue (6 subplots) | Each categorical feature vs HeartDisease |
| 6 | Boxplot (5 subplots) | Each numeric feature vs HeartDisease |
| 7 | Violin Plot (3 subplots) | Age, MaxHR, Oldpeak vs HeartDisease |
| 8 | Correlation Heatmap | Correlation between all numeric features |
| 9 | Correlation Bar Chart | Which features are most correlated with HeartDisease |
| 10 | Pairplot | All numeric feature pairs colored by HeartDisease |
| 11 | KDE Plot | Age & MaxHR distribution — Disease vs No Disease |
| 12 | Boxplot (outlier check) | Outlier detection across all numeric features |
| 13 | Bar Chart (Sex %) | Heart disease rate by sex (percentage) |
| 14 | Countplot (Age Group) | Heart disease count by age group |

---

## 📈 Key Findings

- ✅ Dataset is fairly **balanced** — 55.3% disease, 44.7% no disease
- 👨 **Male** patients have significantly higher disease rate than female
- 🤫 **Asymptomatic (ASY)** chest pain type has the highest disease count — "silent" heart disease
- 🏃 **ExerciseAngina = Y** and **ST_Slope = Flat** are strongly associated with disease
- 🎂 Risk increases sharply **after age 50**, peaking at 50–70 age group
- ❤️ **MaxHR** (negative) and **Oldpeak** (positive) are the strongest numeric indicators
- 💊 Cholesterol and RestingBP showed relatively **weak correlation** with the target

---

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/your-username/heart-disease-eda.git
cd heart-disease-eda
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the notebook:
```bash
jupyter notebook Heart_Disease_EDA.ipynb
```

---

## 📁 Project Structure

```
heart-disease-eda/
│
├── heart.csv                   # Dataset
├── Heart_Disease_EDA.ipynb     # Main EDA notebook (with all outputs)
└── README.md                   # Project description
```

---

## 👩‍💻 Author

**Ayesha**
BSc in Computer Science & Engineering
University of Asia Pacific (UAP), Bangladesh

---

> 📌 *This project is part of the Machine Learning and Data Science course. No ML model is built — this is purely EDA and visualization.*
