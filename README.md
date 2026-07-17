# Titanic Data Analysis 

## 1. Project Overview

This project presents a complete data analysis pipeline for the **Titanic dataset**, one of the most widely-used benchmark datasets in data science and machine learning education. The analysis covers data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and predictive modelling using logistic regression.

The sinking of the Titanic on 15 April 1912 killed over 1,500 of the ~2,224 passengers and crew aboard. The goal of this project is to identify the key factors that influenced survival and to build a predictive model for survival outcomes.

---

## 2. Repository Structure

```
MIDSEM/
├── RAPHEAL ADJEI (01254390B).ipynb     # Main Jupyter notebook (Tasks 1–6)
├── RAPHEAL ADJEI (01254390B) Report.docx  # Word report (10 sections)
├── titanic.csv                          # Dataset file
└── README.md                            # This file
```

---

## 3. Dataset

| Property | Value |
|---|---|
| Source | Kaggle — Titanic: Machine Learning from Disaster |
| Records | 891 passengers |
| Original Variables | 12 |
| Cleaned Variables | 11 (Cabin dropped due to 77% missing) |
| Target Variable | `Survived` (0 = No, 1 = Yes) |

**Key Variables:**
- `Pclass` — Ticket class (1st, 2nd, 3rd)
- `Sex` — Gender (male, female)
- `Age` — Age in years
- `Fare` — Passenger fare (British pounds)
- `SibSp` — Siblings/spouses aboard
- `Parch` — Parents/children aboard
- `Embarked` — Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)

---

## 4. Requirements

### Python Packages

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

### Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 5. How to Run

1. Ensure `titanic.csv` is in the same directory as the notebook.
2. Open `RAPHEAL ADJEI (01254390B).ipynb` in Jupyter Notebook or JupyterLab.
3. **Kernel → Restart & Run All** (or run cells sequentially).
4. All 6 tasks will execute and display results inline.

---

## 6. Project Tasks

### Task 1: Data Acquisition
- Imported the Titanic dataset using pandas.
- Displayed dimensions (891 × 12), column names, first five rows, and data types.

### Task 2: Data Cleaning and Preprocessing
- **Missing values detected:** Age (19.87%), Cabin (77.10%), Embarked (0.22%).
- **Imputation decisions:**
  - Age → Median (robust to skewness)
  - Embarked → Mode (most frequent port: Southampton)
  - Cabin → Dropped (excessive missingness)
- **Duplicates:** None found.
- Final dataset: 891 rows × 11 columns.

### Task 3: Data Visualisation
Six visualisations with titles, axis labels, and interpretations:
1. **Histogram** — Distribution of passenger ages (right-skewed, peak at 20–30)
2. **Bar chart** — Passenger class distribution (55% in 3rd class)
3. **Boxplot** — Age by passenger class (1st class passengers older on average)
4. **Scatter plot** — Age vs Fare coloured by survival
5. **Correlation heatmap** — All numerical variable correlations
6. **Pairplot** — Multivariate relationships among Survived, Age, Fare, Pclass

### Task 4: Statistical Analysis
- **Descriptive statistics** — Mean, std, quartiles for all numerical variables.
- **Frequency distributions** — Survival (38.4% survived), sex (64.8% male), class (55.1% 3rd).
- **Correlation matrix:**
  - Strongest positive: SibSp ↔ Parch (r = +0.415)
  - Strongest negative: Pclass ↔ Fare (r = −0.550)
- **Key findings:** Survival strongly associated with class, sex, and fare.

### Task 5: Machine Learning
- **Algorithm:** Logistic Regression (scikit-learn)
- **Features:** Pclass, Age, SibSp, Parch, Fare, Sex (encoded), Embarked (encoded)
- **Split:** 80% train / 20% test, stratified, random_state = 42
- **Results:**
  - Accuracy: ~80%
  - Precision (survived): ~0.79
  - Recall (survived): ~0.67
  - F1-score (weighted): ~0.80
- **Confusion matrix** and **classification report** displayed.

### Task 6: Discussion and Conclusion
- Major findings, statistical insights, and ML results interpreted.
- Limitations discussed: missing data imputation, single model, no cross-validation.
- Recommendations: feature engineering, ensemble methods, advanced imputation.

---

## 7. Key Results Summary

| Metric | Value |
|---|---|
| Overall survival rate | 38.4% |
| Female survival rate | 74.2% |
| Male survival rate | 18.9% |
| 1st class survival | 63.0% |
| 3rd class survival | 24.2% |
| Model accuracy | ~80% |

---

## 8. Word Report

The file `RAPHEAL ADJEI (01254390B) Report.docx` contains a formatted academic report with:

1. Cover Page
2. Table of Contents
3. Introduction
4. Dataset Description
5. Methodology
6. Results
7. Discussion
8. Conclusion
9. References
10. Appendix (all Python code)

---

## 9. References

1. Fawcett, T. (2006). An introduction to ROC analysis. *Pattern Recognition Letters*, 27(8), 861–874.
2. Hosmer, D.W., Lemeshow, S., & Sturdivant, R.X. (2013). *Applied Logistic Regression* (3rd ed.). Wiley.
3. Kaggle Inc. (2012). Titanic: Machine Learning from Disaster. https://www.kaggle.com/c/titanic
4. McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*.
5. Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.
6. Hunter, J.D. (2007). Matplotlib: A 2D Graphics Environment. *Computing in Science & Engineering*, 9(3), 90–95.
7. Waskom, M. (2021). Seaborn: statistical data visualization. *Journal of Open Source Software*, 6(60), 3021.

---