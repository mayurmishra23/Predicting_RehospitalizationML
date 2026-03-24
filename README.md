
# Predicting Rehospitalization Risk Using Machine Learning

## Project Summary

Rehospitalization is a critical healthcare quality indicator that reflects patient outcomes, staffing practices, and operational effectiveness of healthcare facilities. This project applies **machine learning** to predict **adjusted rehospitalization rates** using publicly available nursing home provider and claims data.

The project follows the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework, progressing from data understanding and exploration to feature engineering, modeling, evaluation, and interpretation. The final result is a **well-calibrated, interpretable Gradient Boosting model** that identifies actionable drivers of rehospitalization risk.

---

## Motivation

The primary goals of this project are to:

- Predict rehospitalization risk at the **facility level**
- Identify **key operational and staffing factors** that drive rehospitalizations
- Build a model that is **accurate, interpretable, and actionable**
- Demonstrate an end-to-end data science workflow suitable for real-world use

Rather than focusing solely on prediction accuracy, this project emphasizes **explainability and decision support**.

---

## Questions Addressed

1. What features are most important in predicting rehospitalization risk?
2. What non-obvious or creative insights can be derived from the data?
3. How accurate and reliable is the trained machine-learning model?
4. How can the model be used in a realistic predictive scenario?

---

## Repository Structure

```
Project1/
│
├── data/
│   ├── raw/
│   │   ├── NH_ProviderInfo_Feb2026.csv
│   │   └── NH_QualityMsr_Claims_Feb2026.csv
│   │
│   └── processed/
│       ├── claims_clean.csv
│       ├── features_ready.csv
│       ├── features_ready_final.csv
│       ├── modeling_table.csv
│       └── target.csv
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_data_understanding.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 03_feature_engineering_v2.ipynb
│   └── 04_modeling.ipynb
│
├── gradient_boosting_rehospitalization_model.pkl
├── model_features.pkl
└── README.md
```

---

## Data Description

### Raw Data (`data/raw/`)

- **NH_ProviderInfo_Feb2026.csv**  
  Contains nursing home facility-level information such as ownership, geographic location, bed counts, staffing levels, and quality ratings.

- **NH_QualityMsr_Claims_Feb2026.csv**  
  Contains claims-based quality measures and rehospitalization-related metrics.

### Processed Data (`data/processed/`)

- **claims_clean.csv** – Cleaned and filtered claims data
- **features_ready.csv** – Intermediate feature-engineered dataset
- **features_ready_final.csv** – Final feature set used for modeling
- **modeling_table.csv** – Combined modeling dataset
- **target.csv** – Adjusted rehospitalization rate (prediction target)

---

## Notebooks Overview

- **01_eda.ipynb** – Exploratory data analysis and distribution checks
- **02_data_understanding.ipynb** – Data inspection and feature understanding
- **03_feature_engineering.ipynb** – Initial feature creation
- **03_feature_engineering_v2.ipynb** – Refined feature engineering and leakage control
- **04_modeling.ipynb** – Model training, tuning, evaluation, SHAP analysis, calibration, and scenario testing

---

## CRISP-DM Workflow

### 1. Business Understanding
- Defined rehospitalization risk as the outcome of interest
- Framed the problem as a regression task

### 2. Data Understanding
- Explored raw provider and claims datasets
- Identified operational, staffing, and quality-related features

### 3. Data Preparation
- Cleaned missing and inconsistent values
- Engineered staffing ratios, turnover indicators, and adjusted measures
- Removed non-numeric and leakage-prone variables

### 4. Modeling
- Evaluated multiple models (Elastic Net, Ridge, Random Forest, Gradient Boosting)
- Selected **Gradient Boosting Regressor** as the final model

### 5. Evaluation
- R² ≈ 0.24
- RMSE ≈ 6.22
- Performed calibration analysis, risk banding, SHAP explainability, and partial dependence analysis

### 6. Deployment & Interpretation
- Saved trained model and feature schema
- Evaluated hypothetical predictive scenarios

---

## Model Performance Summary

| Metric | Value |
|------|------|
| R² | ~0.239 |
| RMSE | ~6.22 |
| Calibration | Strong (predicted ≈ observed across risk bands) |

---

## Predictive Scenario Example

A hypothetical facility that improves weekend nurse staffing, increases CNA skill mix, and reduces nurse turnover is predicted to experience a meaningful reduction in rehospitalization risk, potentially moving from a medium-risk to a low-risk category.

---

## Model Artifacts

- **gradient_boosting_rehospitalization_model.pkl** – Final trained model
- **model_features.pkl** – Required feature schema for inference

---

## Libraries Used

- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- shap

---

## Key Findings

- Rehospitalization risk is driven by staffing composition, turnover, weekend coverage, and quality measures
- Gradient Boosting provides strong performance with good interpretability
- The model is well-calibrated and suitable for decision support

---

## Acknowledgments

- Data source: CMS Nursing Home datasets
- Framework: CRISP-DM
- Developed as part of a data science learning project
