# Type 2 Diabetes Patient Cohort Analysis

## Project Overview

This healthcare analytics project uses real-world patient data to identify and analyze a Type 2 Diabetes patient cohort. The analysis combines SQL, Python, and Tableau to evaluate patient complexity, healthcare utilization, medication patterns, and healthcare spending.

The objective was to demonstrate an end-to-end healthcare analytics workflow similar to those used in Real-World Data (RWD), clinical research, and healthcare business intelligence environments.

---

## Tools Used

* SQLite
* SQL
* Python

  * pandas
  * sqlite3
  * matplotlib
* Tableau

---

## Dataset Overview

The dataset contains healthcare information across multiple clinical and administrative domains.

### Tables

* patients
* conditions
* medications
* encounters
* procedures
* observations
* providers

### Dataset Size

* 111 Patients
* 7,635 Condition Records

---

## Business Questions

This project explored several healthcare analytics questions:

1. How many patients have Type 2 Diabetes?
2. What medications are commonly prescribed to diabetic patients?
3. What conditions commonly occur alongside Type 2 Diabetes?
4. How frequently do diabetic patients interact with the healthcare system?
5. What providers are most frequently utilized?
6. How much healthcare spending is associated with diabetic patients?
7. Does greater clinical complexity lead to higher healthcare costs?

---

## SQL Analysis

The SQL phase included:

### Cohort Identification

Identified patients diagnosed with:

Diabetes mellitus type 2 (disorder)

### Medication Analysis

Evaluated medication utilization among diabetic patients.

### Encounter Utilization Analysis

Measured healthcare interactions and encounter frequency.

### Provider Utilization Analysis

Identified providers most frequently associated with diabetic patients.

### Cost Analysis

Calculated:

* Total claim cost by patient
* Average claim cost by patient
* High-cost patient identification

### Clinical Complexity Analysis

Measured the number of unique conditions per patient.

### Cost vs Complexity Analysis

Compared clinical complexity against healthcare spending.

---

## Python Analysis

Python was used to automate analysis and generate visualizations directly from the SQLite database.

### Python Workflow

* Connected to SQLite database
* Identified diabetes cohort
* Calculated clinical complexity
* Calculated total healthcare spending
* Merged analytical datasets
* Created visualizations using matplotlib
* Generated portfolio-ready findings

### Python Visualizations

#### Clinical Complexity by Patient

![Clinical Complexity](Visualization/clinical_complexity.png)

#### Medication Utilization Analysis

![Medication Analysis](Visualization/medication_analysis.png)

#### Cost vs Clinical Complexity

![Cost vs Complexity](Visualization/cost_vs_complexity_python.png)

---

## Tableau Dashboard

A Tableau dashboard was created to provide an interactive summary of findings.

### Dashboard Preview

![Diabetes Dashboard](Visualization/diabetes_dashboard.png)

### Dashboard Components

* KPI Cards
* Total Claim Cost by Patient
* Clinical Complexity by Patient
* Cost vs Complexity Scatter Plot
* Key Findings Summary

---

## Key Findings

### Cohort Size

* 6 patients met Type 2 Diabetes cohort criteria

### Medication Analysis

* 43 unique medications prescribed
* Metformin prescribed to 4 of 6 diabetic patients

### Common Conditions

All diabetic patients were diagnosed with:

* Metabolic Syndrome X
* Hypertriglyceridemia

### Healthcare Utilization

* Average encounters per patient: 151.7
* Ambulatory encounters were the most common encounter type

### Cost Analysis

* Total claim cost: $2,486,219.34
* Average claim cost per encounter: $2,732.11
* Highest-cost patient: $413,139

### Clinical Complexity

* Complexity ranged from 23 to 40 unique conditions per patient

### Cost vs Complexity

Clinical complexity did not perfectly correlate with healthcare spending. Patients with similar numbers of diagnosed conditions often generated significantly different healthcare costs, suggesting additional factors influence utilization and spending.

---

## Project Structure

```text
clinical-trial-feasibility-analysis/

├── SQL/
│   └── diabetes_analysis.sql
│
├── Python/
│   └── diabetes_analysis.ipynb
│
├── Visualization/
│   ├── diabetes_dashboard.png
│   ├── diabetes_dashboard.twbx
│   ├── clinical_complexity.png
│   ├── medication_analysis.png
│   └── cost_vs_complexity_python.png
│
├── Report/
│   └── project_findings.md
│
└── README.md
```

## Skills Demonstrated

### SQL

* Joins
* Aggregations
* GROUP BY
* HAVING
* Subqueries
* Common Table Expressions (CTEs)

### Python

* pandas
* SQLite integration
* Data manipulation
* Data visualization
* Exploratory data analysis

### Tableau

* Dashboard development
* KPI reporting
* Interactive visualization
* Business storytelling

### Healthcare Analytics

* Patient cohort identification
* Medication utilization analysis
* Healthcare utilization analysis
* Claims cost analysis
* Clinical complexity assessment
* Real-World Data (RWD) analytics

---

## Conclusion

This project demonstrates an end-to-end healthcare analytics workflow using SQL, Python, and Tableau. The analysis shows how healthcare claims and clinical data can be used to identify patient cohorts, evaluate treatment patterns, measure healthcare utilization, and explore drivers of healthcare spending.

The project reflects common analytical workflows used in healthcare analytics, clinical research, and real-world evidence environments.


