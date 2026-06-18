# 🫀 Pulse of Prevention: Heart Disease Risk Analysis & Patient Profiling
**HealthPulse Analytics | Healthcare Data Science Portfolio Project**

---

## Overview

End-to-end Exploratory Data Analysis (EDA) and predictive modelling project analysing
heart disease risk across 302 de-duplicated patient records (cleaned from 1,025 raw rows).
The project covers the full analytics lifecycle: data cleaning → feature engineering →
statistical testing → visualisation → logistic regression → stakeholder recommendations.

---

## Repository Structure

```
heart-disease-risk-analysis/
├── README.md
├── requirements.txt
├── data/
│   └── heart.csv                          # Source dataset
├── src/
│   └── heart_disease_analysis.py          # Full analysis pipeline
├── reports/
│   ├── Executive_Summary.md
│   └── Insights_and_Recommendations.md
└── visuals/
    ├── 01_demographic_overview.png
    ├── 02_clinical_analysis.png
    ├── 03_correlation_feature_importance.png
    ├── 04_risk_factor_deep_dive.png
    ├── 05_model_evaluation.png
    └── 06_executive_dashboard.png
```

---

## Dataset

| Property | Value |
|---|---|
| Source | UCI Heart Disease / Kaggle |
| Raw rows | 1,025 |
| After deduplication | 302 |
| Features | 13 input + 1 target |
| Missing values | None |
| Target balance | 54.3% HD+ / 45.7% HD- |

### Feature Dictionary

| Column | Type | Description |
|---|---|---|
| age | int | Age in years |
| sex | binary | 1=Male, 0=Female |
| cp | int 0–3 | Chest pain type (0=Typical Angina … 3=Asymptomatic) |
| trestbps | int | Resting blood pressure (mmHg) |
| chol | int | Serum cholesterol (mg/dL) |
| fbs | binary | Fasting blood sugar > 120 mg/dL |
| restecg | int 0–2 | Resting ECG results |
| thalach | int | Maximum heart rate achieved |
| exang | binary | Exercise-induced angina |
| oldpeak | float | ST depression induced by exercise |
| slope | int 0–2 | Slope of peak exercise ST segment |
| ca | int 0–4 | Number of major vessels coloured by fluoroscopy |
| thal | int 0–3 | Thalassemia type |
| target | binary | **1 = Heart Disease, 0 = No Disease** |

---

## Quick Start

```bash
pip install -r requirements.txt
python src/heart_disease_analysis.py
```

---

## Model Results

| Metric | Score |
|---|---|
| Accuracy | 80.33% |
| Precision | 80.00% |
| Recall | 84.85% |
| F1 Score | 82.35% |
| ROC-AUC | **0.869** |

---

## Key Findings (Top 3)

1. **Chest pain type (cp)** is the single strongest model predictor — counter-intuitively,
   *asymptomatic* patients have the highest heart disease rate (69.6%).
2. **Exercise-induced angina + low max HR** together flag high-risk patients with
   statistical significance (t-test p < 0.001).
3. **Major vessel count (ca ≥ 1)** represents a hard clinical threshold — disease rate
   triples once any vessel is occluded.

---

## Stakeholders

| Group | Role |
|---|---|
| Healthcare Providers | Primary consumers of risk profiles & screening protocols |
| Management Team | Dashboard KPIs, ROI of predictive screening |
| Policymakers | Population-level intervention design |
| Patients | Beneficiaries of early detection |
| Cardiology Research Institute | Dataset provider, validation partner |
| Data Analysts | Model maintenance and iteration |
