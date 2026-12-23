# Hospital 30-Day Readmission & Inpatient Diabetes Care Analytics

End-to-end clinical data analytics project evaluating **~70,000 unique diabetic inpatient encounters** to identify key drivers of 30-day hospital readmissions, evaluate the impact of inpatient HbA1c testing and medication titration, and highlight high-risk discharge pathways.

---

## Dashboard Preview

### Page 1: Hospital Utilization & Readmission Overview
![Hospital Utilization & Readmission Overview](images/dashboard_page1.png)<img width="1920" height="1020" alt="Readmission Overview" src="https://github.com/user-attachments/assets/76495e85-0867-4646-9d6e-4203f9af47a3" />


### Page 2: Clinical Drivers & Medication Management
![Clinical Drivers & Medication Management](images/dashboard_page2.png)<img width="1920" height="1020" alt="Clinical Drivers" src="https://github.com/user-attachments/assets/b7891606-ff83-4e73-969c-ebc9218f1482" />


---

## Business & Clinical Problem
Hospital 30-day readmissions strain bed capacity and trigger significant financial penalties. For diabetic inpatients, unmanaged glycemic levels, polypharmacy, and suboptimal discharge planning often drive preventable early returns.

**Goal:** Build a reproducible data pipeline (Python → PostgreSQL → Power BI) to answer:
1. Which primary diagnosis groups (ICD-9) and age brackets drive the highest 30-day readmission rates?
2. Does performing an inpatient **HbA1c test** and adjusting diabetes medication reduce 30-day returns?
3. Which **discharge destinations** (e.g., Home vs. Skilled Nursing Facilities) carry elevated readmission risk?

---

## Tech Stack
* **Python (Pandas, NumPy):** Raw data cleaning, `?` placeholder handling, ICD-9 diagnosis grouping, and parsing `IDS_mapping.csv` into relational lookup tables.
* **PostgreSQL:** Relational star schema design (`clean_diabetic_patients` + 3 dimension tables), foreign key constraints, indexing, and analytical querying using CTEs, JOINs, and window functions.
* **Power BI Desktop (DAX):** Interactive 2-page executive dashboard with dynamic benchmark lines, conditional formatting, and page navigation.
* **Advanced Excel:** Data cleaning audit trail, row-retention tracking, and clinical data dictionary.

---

## Dataset & Data Cleaning Pipeline
**Source:** [UCI Diabetes 130-US Hospitals (1999–2008)](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) (`diabetic_data.csv` & `IDS_mapping.csv` — 101,766 raw encounters across 50 columns).

### Key Data Quality Steps (`scripts/clean_diabetes_data.py`)
1. **Handled Hidden Missingness:** Converted `?` text placeholders into true `NaN` values and dropped sparse/constant columns (`weight`, `payer_code`, `examide`, `citoglipton`).
2. **Removed Invalid Records:** Filtered out `Unknown/Invalid` gender entries.
3. **Excluded Non-Readmissible Encounters (Clinical Logic):** Removed patients whose `discharge_disposition_id` indicated death or hospice (`11, 13, 14, 19, 20, 21`) to avoid artificially skewing readmission rates.
4. **Patient-Level Deduplication:** Kept the first encounter per `patient_nbr` to prevent repeat admissions from biasing patient-level statistics.
5. **Feature Engineering:** Mapped raw ICD-9 `diag_1` codes into clinical categories (`Circulatory`, `Respiratory`, `Diabetes`, `Digestive`, etc.) and created binary flags (`is_readmitted_30d`, `has_a1c_measured`).
6. **Relational Lookup Parsing (`scripts/split_ids_mapping.py`):** Split stacked `IDS_mapping.csv` sections into `dim_admission_type.csv`, `dim_discharge_disposition.csv`, and `dim_admission_source.csv`.

---

## Key Analytical Findings
*(Replace the placeholders below with your exact outputs from PostgreSQL / Power BI)*

* **Overall Cohort:** `~69,973` unique patients | **`X.X%`** 30-day readmission rate | **`X.X` days** average length of stay | **`XX.X%`** HbA1c testing rate.
* **Top Risk Diagnoses:** Patients admitted for **Circulatory** and **Diabetes** conditions accounted for the largest share of early readmissions, exceeding the hospital average benchmark.
* **HbA1c Testing & Medication Adjustment:** Patients who received an inpatient HbA1c test paired with targeted therapy adjustments showed measurable differences in 30-day readmission rates compared to untested cohorts.
* **Discharge Pathways:** Transfers to post-acute/Skilled Nursing Facilities (SNF) showed higher average lengths of stay and elevated readmission rates compared to routine home discharges.
* **Polypharmacy Risk:** Readmission rates trended upward as the total number of inpatient medications increased (`20+ meds` high-polypharmacy tier).

---

## Actionable Recommendations
1. **Standardize Inpatient HbA1c Protocols:** Flag admitted diabetic patients without a recent HbA1c value for mandatory testing and medication review prior to discharge.
2. **Targeted Transitional Care:** Prioritize 48-hour post-discharge follow-up calls for high-risk cohorts—specifically patients on `20+` medications, insulin titration (`Up`/`Down`), and those discharged to SNFs.
3. **Discharge Education:** Integrate pharmacist-led medication reconciliation for patients with regimen changes (`change = 'Ch'`) to reduce adherence-related returns.

---

## Author
**Sharvari Tijare** — B.Pharm Graduate | Aspiring Clinical Data Analyst  
*Skills:* Python (Pandas) · SQL (PostgreSQL) · Power BI (DAX) · Advanced Excel  
*Connect:* [LinkedIn](https://www.linkedin.com/) | [GitHub](https://github.com/)
