# Hospital Patient Readmission & Cost Analysis

## Overview
This end-to-end data analytics project explores hospital admissions, treatment costs, patient demographics, and 30-day readmission rates across a dataset of 1,000 patient records. The workflow combines Python for exploratory data analysis, SQL for KPI querying, and interactive dashboards built in Power BI and Tableau to uncover operational trends and cost drivers.

## Key Business Questions
* Which medical diagnoses and hospital departments generate the highest treatment costs?
* What demographic or clinical factors correlate most strongly with 30-day patient readmissions?
* How do length of stay and treatment outcomes vary across different hospital facilities?

## Project Structure
* **`dataset/`** – Contains the raw patient records (`Healthcare_Dataset.csv`).
* **`notebooks/`** – Python Jupyter notebook (`EDA_Healthcare.ipynb`) covering data cleaning, statistical summaries, and visual trend analysis.
* **`SQL/`** – Structured SQL queries (`Healthcare_Patient_Analytics.sql`) for validating metrics, segmenting patient cohorts, and calculating department-level KPIs.
* **`powerbi/`** – Interactive Power BI report (`Healthcare_Patient_Analytics.pbix`) featuring an executive overview and cost breakdown.
* **`tableau/`** – Interactive Tableau workbook (`Healthcare_Patient_Analytics.twbx`) designed for monitoring hospital performance metrics.
* **`CASE_STUDY.md`** – Detailed summary of analytical findings, methodology, and actionable healthcare recommendations.

## Getting Started

### 1. Python Analysis
Install the required libraries from your terminal:
```bash
pip install -r requirements.txt
```
Open `notebooks/EDA_Healthcare.ipynb` in VS Code or Jupyter Notebook and run all cells to reproduce the exploratory visualizations.

### 2. SQL Queries
Import `dataset/Healthcare_Dataset.csv` into your preferred SQL environment (MySQL, PostgreSQL, or SQLite) and execute the scripts in `SQL/Healthcare_Patient_Analytics.sql`.

### 3. Interactive Dashboards
* Open `powerbi/Healthcare_Patient_Analytics.pbix` using **Power BI Desktop**.
* Open `tableau/Healthcare_Patient_Analytics.twbx` using **Tableau Desktop** or **Tableau Public**.
