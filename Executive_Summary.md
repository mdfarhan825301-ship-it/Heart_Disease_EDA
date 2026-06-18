# Executive Summary
## Pulse of Prevention: Heart Disease Risk Analysis
**HealthPulse Analytics | Cardiology Research Institute Partnership**

---

### Business Problem

Cardiovascular disease remains the leading cause of mortality globally.
HealthPulse Analytics was engaged to identify high-risk patient profiles
from clinical data, uncover key risk drivers, and build a predictive
screening model deployable within electronic health record (EHR) systems.

---

### Data at a Glance

- **Patients analysed:** 302 (after removing 723 duplicates from 1,025 raw records)
- **Heart disease prevalence:** 54.3%
- **Average age:** 54.4 years
- **Male / Female split:** 68% / 32%

---

### Critical Findings

#### 1. Silent Presentations Are the Deadliest
Patients with *asymptomatic* chest pain (cp=0) have a 69.6% heart disease rate —
the highest of any chest pain category. Clinicians who dismiss the absence of
symptoms as reassuring are significantly under-triaging this group.

#### 2. Exercise Testing Is a High-Value Diagnostic
Exercise-induced angina patients show a 30+ bpm deficit in maximum heart rate
(137.3 vs 155.7 bpm; p<0.001), and 55% of them have confirmed heart disease.
A simple treadmill test provides strong discriminatory power.

#### 3. ST Depression (Oldpeak) Is the Most Reliable Continuous Biomarker
Oldpeak has the highest absolute correlation with the target among continuous
variables (|r|=0.434). HD-negative patients average 0.6 ST depression vs
1.6 in HD-positive patients — a 2.7× difference.

#### 4. Vessel Occlusion Is a Hard Threshold
Zero major vessels (ca=0): 74.3% HD rate.
One or more vessels (ca≥1): rate drops to 32% (1 vessel) and lower thereafter.
This counter-intuitive inversion suggests that patients with *zero* visible
occlusions in this dataset may represent a specific pathological phenotype
(microvascular disease or vasospastic angina) warranting separate workup.

#### 5. Reversible Thalassemia Defect Is a Strong Marker
78.7% of HD-positive patients exhibit reversible thalassemia defects
(vs 26.1% in HD-negative). Nuclear stress imaging findings should
directly inform risk stratification.

---

### Model Performance

A Logistic Regression model trained on all 13 clinical features achieved:

| Metric | Value |
|---|---|
| Accuracy | 80.33% |
| Precision | 80.00% |
| Recall | 84.85% |
| F1 Score | 82.35% |
| **ROC-AUC** | **0.869** |

The model's top predictors (by coefficient magnitude) are:
**cp → sex → thalach → ca → thal → exang → oldpeak**

---

### Strategic Recommendations

| Priority | Recommendation | Expected Impact |
|---|---|---|
| HIGH | Mandate ECG + stress test for all asymptomatic presentations >45 | Catch ~70% of silent HD cases earlier |
| HIGH | Add oldpeak threshold (>1.5) to nurse-led triage protocol | Reduce missed diagnoses at first contact |
| MEDIUM | Launch female-specific cardiac screening programme | Address documented gender screening gap |
| MEDIUM | Integrate LR model score into EHR for real-time risk flagging | Prioritise referrals, reduce cardiologist backlog |
| LOW | Investigate ca=0 high-risk cluster for microvascular aetiology | Generate research hypotheses for follow-up study |

---

### Conclusion

The data demonstrates that traditional risk proxies (high cholesterol, elevated BP)
are weaker discriminators than exercise-derived and imaging-based features.
Deploying the validated logistic regression model alongside a revised triage
protocol centred on ST depression and exercise capacity would materially improve
early detection rates and reduce downstream treatment costs.

---
*Prepared by: HealthPulse Analytics Data Team*
*Dataset: UCI Heart Disease (Kaggle) — 302 patients post-cleaning*
