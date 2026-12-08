# Case Study: Hospital Patient Readmission & Cost Analysis

## Business Objective
Healthcare networks face constant pressure to control rising treatment expenses while minimizing preventable 30-day patient readmissions. This case study examines 1,000 patient visits across five hospital facilities during 2024 to identify key cost drivers, high-risk patient segments, and resource bottlenecks.

---

## Data Profile
* **Primary Dataset:** `dataset/Healthcare_Dataset.csv`
* **Scope:** 1,000 inpatient and outpatient records spanning January–December 2024
* **Attributes Analyzed:** Patient demographics (`Age`, `Gender`), clinical details (`Diagnosis`, `Department`, `Hospital`, `LengthOfStay`, `Outcome`, `Readmission30Days`), and financial metrics (`Cost`, `BillingAmount`, `InsuranceType`).

---

## Analytical Methodology
Using Python (`pandas`, `matplotlib`, and `seaborn`) inside `notebooks/EDA_Healthcare.ipynb`, the analysis followed five stages:
1. **Data Preparation:** Standardized date formats, validated numerical fields, and audited records for missing or inconsistent entries.
2. **Exploratory Data Analysis (EDA):** Evaluated variable distributions, outliers, and statistical correlations across clinical and financial features.
3. **KPI Summarization:** Calculated facility-level averages for treatment costs, length of stay (LOS), and readmission rates.
4. **Temporal & Departmental Trends:** Tracked monthly patient volume fluctuations, quarterly spending, and departmental workloads.
5. **Cohort Segmentation:** Compared mortality and readmission rates across age brackets, diagnoses, and insurance categories.

---

## Executive Findings

### 1. Cost Drivers & Length of Stay
* **Baseline Treatment Cost:** Visits average **$7,000**, ranging from **$2,000 to $15,000**.
* **Length of Stay Impact:** Treatment cost correlates strongly with hospital stay duration; each additional inpatient day adds roughly **$400–$600** to total expenses.
* **Cost Concentration:** Roughly **20% of patients account for nearly 50% of total healthcare costs**, highlighting a clear opportunity for targeted case management.

### 2. Patient Volume & Facility Utilization
* **Monthly Throughput:** Facilities averaged **~83 visits per month**, peaking during **September and October** at **90+ visits**.
* **Demographic Split:** Adults make up **~81.7%** (817 visits) of total volume, while pediatric patients represent **18.3%** (183 visits).
* **Facility & Department Leaders:** **Michigan Health Center** and **Royal Women's Hospital** handle the highest patient volumes, whereas **Detroit Lakes Medical** maintains the lowest average visit cost. Across all facilities, **Cardiology** and **Emergency** departments absorb roughly **50%** of patient traffic.

### 3. Clinical Diagnoses & Outcomes
* **Most Frequent Conditions:**
  1. Infection (~80 cases)
  2. Fracture (~70 cases)
  3. Heart Failure (~65 cases)
  4. Asthma (~60 cases)
  5. Pneumonia (~55 cases)
* **Discharge Status:** **40%** of patients fully recovered, **35%** showed clinical improvement, **15%** were transferred to other facilities, and **10%** resulted in mortality.
* **Age-Related Mortality Risk:** Mortality rates climb steadily with patient age—rising from **~4%** (ages 0–50) to **~8%** (ages 51–65), **~12%** (ages 66–80), and **~18%** (ages 80+).

### 4. 30-Day Readmission Patterns
* **Overall Rate:** Approximately **35%–40%** of discharged patients are readmitted within 30 days.
* **High-Risk Conditions:** Readmission rates exceed **45%** among patients treated for **Stroke (~50%)**, **Diabetes (~48%)**, and **Pneumonia (~46%)**.
* **Insurance Disparities:** Uninsured/Self-Pay patients experience the highest readmission rate (**~42%**), followed by **Medicaid (~38%)**, **Medicare (~32%)**, and **Private Insurance (~30%)**.

---

## Strategic Recommendations

1. **Optimize Inpatient Length of Stay:** Introduce early discharge planning and care-pathway reviews for stays exceeding **12 days**, particularly within high-cost categories like Heart Failure and Stroke.
2. **Launch Targeted Post-Discharge Follow-Ups:** Deploy structured 7-day and 14-day nurse check-ins for high-readmission cohorts—specifically **Stroke**, **Diabetes**, **Self-Pay**, and **Medicaid** patients.
3. **Align Staffing with Seasonal & Departmental Demand:** Expand **Cardiology** and **Emergency** shift coverage ahead of the **September–October** volume surge, and strengthen geriatric care protocols for patients aged **66+**.
4. **Enhance Financial Counseling & Care Navigation:** Pair Self-Pay and Medicaid patients with social workers prior to discharge to connect them with affordable outpatient medication and follow-up clinics.

---

## How to Reproduce This Work
1. Install dependencies from the project root:
   ```bash
   pip install -r requirements.txt
   ```
2. Launch Jupyter and open `notebooks/EDA_Healthcare.ipynb`:
   ```bash
   jupyter notebook notebooks/EDA_Healthcare.ipynb
   ```
3. Run all cells sequentially to regenerate the KPI summary tables, monthly/quarterly trend plots, and facility breakdowns.

## Future Enhancements
* Develop a **machine learning classification model** (e.g., Logistic Regression or XGBoost) to flag high-risk readmission patients prior to discharge.
* Build an automated **Streamlit web app** for real-time departmental KPI tracking.
