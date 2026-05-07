# Heart Disease Prediction: A Statistical and Machine Learning Analysis

## 🔗 View Full Analysis

Interactive report with full model results, visualizations, and evaluation:

[Click here to view the HTML report](outputs/heart_disease.html)

---

## Project Overview

This project predicts the presence of heart disease using clinical data and machine learning models, aiming to identify key risk factors and support early clinical decision-making.

The analysis combines exploratory data analysis, hypothesis testing, and three classification models evaluated through a comprehensive set of performance metrics.

---

## Dataset

The analysis uses the **Heart Disease UCI dataset**, containing clinical measurements from patients across four collection sites — Cleveland, Hungary, Switzerland, and VA Long Beach.

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)

Key variables include:

- Age and sex
- Chest pain type
- Resting blood pressure
- Cholesterol levels
- Maximum heart rate achieved
- ST depression (oldpeak)
- Thalassemia type (thal)
- Exercise induced angina
- Resting ECG results

---

## Methodology

The project follows a structured analytical workflow:

1. **Data Cleaning**
   - Removal of non-predictor columns
   - Exclusion of variables with excessive missing values
   - Median imputation for missing continuous variables
   - Removal of erroneous zero cholesterol entries
   - Dropping rows with missing categorical values
   - Removal of empty string entries across categorical variables

2. **Exploratory Data Analysis**
   - Distribution analysis of continuous variables
   - Disease rate by categorical variable
   - Correlation analysis

3. **Statistical Testing**
   - T-tests for continuous variables
   - Chi-squared tests and Cramér's V for categorical variables

4. **Predictive Modeling**
   - Logistic Regression with odds ratio interpretation
   - Decision Tree with visual interpretation
   - Random Forest with feature importance analysis

5. **Model Evaluation**
   - Confusion matrix
   - Precision, Recall and F1 Score
   - ROC Curve and AUC
   - Side by side model comparison

---

## Key Findings

- **Thal and chest pain type** are the strongest predictors of heart disease, consistent across all three models and statistical tests
- **Maximum heart rate and oldpeak** consistently rank among the most influential predictors, reflecting reduced cardiovascular capacity in disease patients
- **Fasting blood sugar** shows no meaningful association with heart disease across any analytical method
- **Asymptomatic chest pain combined with thal defects** represents the highest risk profile identified in the dataset

Overall, heart disease risk appears to be primarily driven by a combination of physiological stress indicators and symptomatic patterns rather than demographic characteristics alone.

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 84.4% | 89.7% | 76.1% | 82.4% | 0.899 |
| Random Forest | 81.3% | 83.3% | 76.1% | 79.6% | 0.879 |
| Decision Tree | 76.0% | 70.9% | 84.8% | 77.2% | 0.865 |

Logistic regression achieved the strongest overall performance. The decision tree achieved the highest recall, making it most suitable for clinical screening where missing a disease case is the priority concern.

---

## Limitations

- Dataset reduced from 920 to 323 patients during cleaning due to missing and incomplete records
- Cleveland cohort accounts for 93% of remaining data, limiting generalizability
- Median imputation applied to continuous variables — more sophisticated approaches such as MICE would be warranted in a production environment

---

## Tools and Technologies

- **Programming Language:** R  
- **Data Manipulation:** tidyverse (dplyr, tidyr)  
- **Statistical Analysis:** base R, rcompanion  
- **Modeling:** caret, randomForest, rpart  
- **Visualization:** ggplot2, rpart.plot  
- **Evaluation:** pROC, caret  
- **Diagnostics:** car  

---

## Project Structure

```
heart-disease-prediction/
│
├── data/
│   └── heart_disease_uci.csv
│
├── notebooks/
│   └── heart_disease.Rmd
│
├── outputs/
│   └── heart_disease.html
│
├── README.md
└── .gitignore

```

---

## How to Run

1. Clone the repository
2. Open `notebooks/heart_disease.Rmd` in RStudio
3. Install required packages
4. Knit the file to reproduce the analysis

---

## Author

Master's student in **Data Science and Machine Learning - Hellenic Open University**, focusing on statistical analysis, predictive modeling, and business analytics.

