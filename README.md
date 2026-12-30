# Salifort Motors: Employee Turnover Prediction & Analysis

## 📌 Project Overview
This project is part of the **Google Advanced Data Analytics Capstone**. The objective is to analyze employee HR data from Salifort Motors, identify key factors associated with employee turnover, and build a machine learning classification model to predict whether an employee is likely to leave the company.

The analysis follows the **Google PACE Framework (Plan, Analyze, Construct, Execute)** to translate exploratory data analysis and predictive modeling into actionable HR retention strategies.

---

## 🎯 Business Objectives
- **Understand Turnover Patterns:** Analyze historical HR records to uncover trends across satisfaction, workload, and tenure.
- **Identify Key Predictors:** Determine which workplace and employee characteristics are most strongly associated with attrition.
- **Predict Employee Attrition:** Build and evaluate a Random Forest classification model to identify employees at risk of leaving.
- **Deliver Actionable Recommendations:** Provide data-driven retention strategies for HR leadership.

---

## 🛠️ Tools & Technologies
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (`RandomForestClassifier`)

---

## 📊 Project Workflow (Google PACE Framework)

### 1. Plan
Defined the business problem, analytical scope, and key business questions focused on reducing employee turnover and recruitment costs at Salifort Motors.

### 2. Analyze
- **Data Cleaning:** Inspected 14,999 records across 10 features. Verified zero missing values and removed 3,008 duplicate rows, resulting in a clean dataset of **11,991 unique records** (83.4% stayed, 16.6% left).
- **Exploratory Data Analysis (EDA):** Visualized turnover distributions across satisfaction levels, tenure (`years_at_company`), project volume (`number_of_projects`), and monthly working hours (`avg_monthly_hours`).

### 3. Construct
- **Preprocessing:** Applied a stratified 80/20 train-test split (`stratify=y`) to preserve class proportions and performed post-split one-hot encoding (`pd.get_dummies`) to prevent data leakage.
- **Modeling:** Trained a baseline Random Forest Classifier (`n_estimators=100`, `random_state=42`) and evaluated results using accuracy, precision, recall, F1-score, and a confusion matrix.

### 4. Execute
Synthesized analytical insights and model outputs into clear, practical retention recommendations for HR stakeholders.

---

## 📈 Model Performance & Key Results

### Random Forest Classification Report (Test Set: 2,399 Employees)
- **Overall Accuracy:** **98.58%**
- **Turnover Class (`Left = 1`):**
  - **Precision:** 0.99
  - **Recall:** 0.92 (correctly identified 368 of 398 actual departures)
  - **F1-Score:** 0.96
- **Retention Class (`Stayed = 0`):**
  - **Precision:** 0.99 | **Recall:** 1.00 | **F1-Score:** 0.99

### Top 5 Features Associated with Turnover
1. **Satisfaction Level (`0.334`):** Employees who left showed substantially lower median satisfaction than those who stayed.
2. **Number of Projects (`0.173`):** Attrition spikes among both underutilized staff (2 projects) and overloaded staff (6–7 projects).
3. **Years at Company (`0.167`):** Turnover peaks among mid-tenure employees (3–5 years).
4. **Average Monthly Hours (`0.156`):** Extreme working hours are closely linked with higher departure rates.
5. **Last Performance Rating (`0.131`):** High-performing employees experiencing high workload or low satisfaction remain a critical retention risk.

---

## 💡 Recommendations for HR Management
1. **Proactive Satisfaction Monitoring:** Implement regular employee pulse surveys and manager check-ins to address dissatisfaction early.
2. **Workload & Project Balancing:** Rebalance project assignments away from extremes (2 projects or 6+ projects) and monitor excessive overtime.
3. **Mid-Tenure Retention Pathways:** Introduce career progression, mentorship, and promotion reviews around the 3-to-5-year tenure mark.
4. **Predictive Retention Outreach:** Use the Random Forest model as an early-warning tool to prioritize supportive HR interventions for at-risk staff.

## 📂 Project Deliverables
* **Technical Analysis & ML Model:** `Salifort_Motors_Turnover_Analysis.ipynb` — Complete Python Exploratory Data Analysis (EDA), feature engineering, and Random Forest predictive modeling (98.58% accuracy).
* **Executive Presentation:** `Salifort_Motors_Presentation.pdf` — 8-slide business storytelling deck summarizing key attrition drivers and actionable HR retention strategies for leadership.
* **Business Requirement Document (BRD):** `Salifort_Motors_BRD.pdf` — Formal functional specifications, business rules, stakeholder matrix, and As-Is/To-Be workflows for the proposed HR Attrition Alert Dashboard.


