# Hospital Patient Data Analysis

*984 Patient Records | Excel → SQL (SSMS) → Power BI → Reporting*

---

## 1. Project Overview

### Objective

Analyze hospital patient records to uncover patterns in cost, readmissions, patient satisfaction, and demographics — supporting data-driven decisions on resource allocation and care quality.

### Guiding Questions

- Which conditions drive the highest cost and longest stays?
- Which conditions carry the highest readmission risk?
- How does satisfaction vary across conditions?
- What do patient demographics look like across the hospital?

### Dataset Snapshot

| Field | Detail |
|---|---|
| **Records** | 984 patients |
| **Fields** | Patient ID, Age, Gender, Condition, Procedure, Cost, Length of Stay, Readmission, Outcome, Satisfaction |
| **Conditions covered** | 15 medical conditions |
| **Cost range** | $100 – $25,000 (fixed per condition) |
| **Age range** | 25 – 78 years |
| **Data quality** | No missing values or duplicates; 16 non-sequential Patient IDs documented and preserved as-is |

---

## 2. Tools & Workflow

A four-stage analytics pipeline:

| Stage | Purpose |
|---|---|
| **Excel** | Data quality check, cleaning, initial exploration |
| **SQL (SSMS)** | 15 structured queries answering business questions |
| **Power BI** | Interactive dashboard with DAX measures & visuals |
| **PowerPoint** | Documentation & stakeholder-ready reporting |

> Each stage builds on the last: Excel confirms data integrity, SQL answers targeted business questions, Power BI turns those answers into an interactive visual layer, and PowerPoint packages everything for stakeholders.

---

## 3. Phase 1: Data Quality Review (Excel)

### Checks Performed

- No missing (null) values across any of the 10 fields
- No duplicate records
- Categorical fields (Gender, Condition, Outcome, Readmission) checked for consistent spelling/casing
- Numeric ranges (Age, Cost, Length of Stay, Satisfaction) checked for outliers

### Finding: Patient ID Gaps

16 Patient IDs are missing from the 1–1000 sequence, spaced at a near-regular 61-record interval.

**Missing IDs:** 60, 121, 182, 243, 295, 356, 417, 478, 539, 600, 661, 722, 784, 845, 906, 967

### Decision & Rationale

The gap was documented but the data was left unmodified. Fabricating records for the missing 16 IDs would misrepresent real patients and introduce false data into the analysis.

---

## 4. Phase 2: SQL Analysis (SSMS)

15 queries were written to answer the business questions above, grouped by technique:

**Filtering & Sorting**
- Patients aged 60+
- Readmitted patients
- High-cost records (>$15,000)

**Aggregation**
- Average cost by condition
- Outcome counts
- Total cost by gender
- Average length of stay by condition

**HAVING Clauses**
- Conditions with low average satisfaction
- Procedures performed on 50+ patients

**CASE Logic**
- Age group buckets
- High/Low cost flags

**Window Functions**
- Patients above the average cost
- Cost rank within condition
- Longest stay per condition

**Business Metric**
- Readmission rate (%) by condition

---

## 5. Phase 2: Key SQL Findings

| Question | Result |
|---|---|
| Patients aged 60+ | 393 patients (40% of total) |
| Patients readmitted | 264 patients (26.8%) |
| Records above $15,000 | 198 records |
| Highest-cost condition | Cancer — $25,000 avg (6x overall average) |
| Highest readmission risk | Heart Attack: 100% \| Heart Disease: 98.46% |
| Lowest satisfaction | Heart Attack & Stroke: 2.0 / 5 |
| Patients above avg. cost | 394 patients (40%) above the $8,367 average |
| Longest single stay | 76 days (Cancer patient) |

---

## 6. Phase 3: Power BI Dashboard Design

### DAX Measures Built

- Total Patients, Total Cost, Average Cost
- Average Length of Stay, Average Satisfaction
- Readmission Rate % (CALCULATE + DIVIDE)
- % Recovered / % Stable (Outcome split)
- % Female / % Male (Gender split)
- Age Group & Cost Category (calculated columns)

### Data Connection

Connected via SQL Server connector (Import mode) directly to the Hospital patient table in SSMS.

### Report Canvas Layout

- **Row 1:** KPI Cards (5) + Slicer panel
- **Row 2:** Cost by Condition | Readmission by Condition
- **Row 3:** Age Group | Gender Donut | Outcome Pie
- **Row 4:** Satisfaction by Condition (full width), Patients procedures
- **Row 5:** Age Group vs. Length of Stay

### Interactivity

Slicers for Gender, Condition, Outcome, and Readmission let stakeholders filter the entire report dynamically.

---

## 7. Phase 3: Live Dashboard

### Overview Tab

![Hospital Patients Analysis - Overview Dashboard](./images/dashboard_overview.jpg)

Key metrics at a glance: 984 total patients, $8.23M total cost, $8.37K average cost, 37.66-day average length of stay, cost and readmission breakdowns by condition, gender split, and patient outcomes — with slicers for Gender, Age Group, and Outcome.

### Analysis Tab

![Hospital Patients Analysis - Analysis Dashboard](./images/dashboard_analysis.jpg)

Deeper breakdown of satisfaction rate by condition, the full procedure mix (15 procedures), length of stay by age group, readmission rate, and satisfaction rate distribution.

### Average Cost by Condition (highest to lowest)

| Condition | Avg. Cost |
|---|---|
| Cancer | $25,000 |
| Prostate Cancer | $20,000 |
| Heart Attack | $18,000 |
| Heart Disease | $15,000 |
| Childbirth | $12,000 |
| Stroke | $10,000 |
| Appendicitis | $8,000 |
| Kidney Stones | $6,000 |
| Osteoarthritis | $4,000 |
| Fractured Leg | $3,000 |
| Diabetes | $2,000 |
| Hypertension | $1,000 |
| Respiratory Infection | $800 |
| Fractured Arm | $500 |
| Allergic Reaction | $100 |

---

## 8. Key Insights

### 1. Cardiac care drives readmissions
Heart Attack (100%) and Heart Disease (98.5%) patients are readmitted almost universally, while every other condition sits at 50% or below.

### 2. Cost is concentrated in a few conditions
Cancer, Prostate Cancer, Heart Attack, Heart Disease, and Childbirth account for the bulk of high-cost cases (all above $10,000 per patient).

### 3. Satisfaction correlates with acute conditions
Heart Attack and Stroke patients report the lowest satisfaction (2.0/5) — likely tied to the severity and urgency of these conditions.

### 4. The patient base skews older
The 51–70 age group makes up 50% of all patients, suggesting the hospital's core population is an older demographic requiring tailored care planning.

---

## 9. Recommendations

- Implement enhanced post-discharge follow-up programs for Heart Attack and Heart Disease patients to reduce the near-universal readmission rate.
- Review care pathways and resource allocation for high-cost conditions (Cancer, Heart Attack, Heart Disease) to identify cost-efficiency opportunities without compromising care quality.
- Investigate satisfaction drivers for Heart Attack and Stroke patients — consider expanded patient communication or support services during acute episodes.
- Plan staffing and capacity around the 51–70 age cohort, the hospital's largest patient segment, to ensure adequate resourcing for age-related care needs.

---

