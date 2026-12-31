# Healthcare Predictive Analytics – Diabetes Prediction

## Project Overview

This project applies machine learning techniques to a synthetic healthcare screening dataset to classify diabetes-related outcomes.

Two Logistic Regression models were developed and compared:
- Standard Logistic Regression
- Balanced Logistic Regression

The project demonstrates data preprocessing, exploratory data analysis, feature scaling, classification, and model evaluation using Python.

## Objectives

- Explore and understand healthcare screening data.
- Identify and handle missing or invalid values.
- Perform exploratory data analysis (EDA).
- Build a Logistic Regression classification model.
- Compare standard and balanced classification approaches.
- Evaluate model performance using classification metrics.

## Dataset Information

- **Dataset:** `diabetes_screening.csv`
- **Records:** 1,000
- **Input features:** 8
- **Target variable:** `diabetes`
- **Dataset type:** Synthetic healthcare screening data.

### Features

- Pregnancies
- Glucose level
- Blood pressure
- Skin thickness
- Insulin level
- BMI
- Family history score
- Age

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Missing-value analysis
4. Exploratory Data Analysis
5. Train-test splitting (80:20)
6. Median imputation and feature standardization
7. Logistic Regression model development
8. Balanced Logistic Regression model development
9. Model evaluation and comparison

## Model Performance

| Metric | Standard Logistic Regression | Balanced Logistic Regression |
|---|---:|---:|
| Accuracy | 83.0% | 81.5% |
| Class 1 Precision | 79.7% | 71.6% |
| Class 1 Recall | 70.8% | 80.6% |
| Class 1 F1-score | 75.0% | 75.8% |

The balanced model improved class 1 recall and reduced false negatives from 21 to 14, while increasing false positives from 13 to 23.

The balanced model was selected as the preferred model for this screening-oriented educational experiment.

## Key Learnings

- Healthcare data preprocessing and missing-value handling.
- Exploratory data analysis and visualization.
- Building machine learning pipelines.
- Logistic Regression classification.
- Understanding accuracy, precision, recall and F1-score.
- Interpreting confusion matrices.
- Comparing standard and class-balanced models.

## Limitations

- The dataset is synthetic and may not represent real patient populations.
- Model performance on synthetic data does not establish real-world clinical performance.
- The model is intended only for educational purposes and is not suitable for medical diagnosis or treatment decisions.

## Author

**Ayesha Siddiqua**

M.Sc. Bioinformatics & Data Science

## Disclaimer

This project is developed for academic and learning purposes only. It is not a clinically validated diagnostic tool.
