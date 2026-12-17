
<div align="center">

<!-- Industrial Editorial Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=171717&height=180&section=header&text=DAIKIBO%20INDUSTRIALS&fontSize=39&fontColor=F97316&fontAlignY=40&animation=fadeIn&desc=INDUSTRIAL%20DATA%20%2F%20BUSINESS%20INTELLIGENCE&descSize=13&descColor=E5E5E5&descAlignY=65"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Roboto+Mono&weight=400&size=17&duration=2800&pause=900&color=F97316&center=true&vCenter=true&width=650&lines=ANALYSE.+VISUALISE.+CLASSIFY.;Factory+Downtime+Intelligence;Workforce+Equality+Analysis;Deloitte+Data+Analytics+Virtual+Internship"/>

<br/>

![Deloitte](https://img.shields.io/badge/DELOITTE-Virtual_Internship-86BC25?style=flat-square&labelColor=171717)
![Tableau](https://img.shields.io/badge/Tableau-Analytics-E97627?style=flat-square&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft_Excel-Data_Analysis-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-openpyxl-3776AB?style=flat-square&logo=python&logoColor=white)

<br/>

*Turning industrial telemetry and workforce data into meaningful business insights.*

</div>

---

## 01 / Project Overview

**Daikibo Industrials** is a data analytics case study completed as part of the **Deloitte Australia Data Analytics Virtual Internship on Forage**.

The project focuses on analysing two important business areas:

- **Manufacturing Operations:** Identifying factory downtime patterns through machine telemetry data.
- **Workforce Equality:** Classifying employee compensation equality scores across different job roles and factories.

The objective was to transform raw business data into structured insights using data analysis, visualization, and classification techniques.

---

## 02 / Project at a Glance

<div align="center">

<table>
<tr>
<td align="center" width="50%">
<h2>01</h2>
<b>Factory Downtime Analysis</b>
<br/>
<sub>Tableau · Industrial Analytics</sub>
</td>
<td align="center" width="50%">
<h2>02</h2>
<b>Gender Pay Equality</b>
<br/>
<sub>Excel · Data Classification</sub>
</td>
</tr>
<tr>
<td align="center">
<b>4 Factories</b>
<br/>
<sub>Global manufacturing locations</sub>
</td>
<td align="center">
<b>11 Job Roles</b>
<br/>
<sub>Compensation classification</sub>
</td>
</tr>
</table>

</div>

---

## 03 / Analysis Workflow

```mermaid
flowchart TD
    A(["Daikibo Business Data"]) --> B["Data Collection"]
    B --> C{"Analysis Tasks"}

    C --> D["Factory Telemetry JSON"]
    C --> E["Employee Equality Excel"]

    D --> F["Create Unhealthy Calculated Field"]
    F --> G["Factory Downtime Chart"]
    G --> H["Device Type Downtime Chart"]
    H --> I["Interactive Tableau Dashboard"]

    E --> J["Analyse Equality Scores"]
    J --> K["Apply Classification Rules"]
    K --> L["Fair / Unfair / Highly Discriminative"]

    I --> M(["Business Insights"])
    L --> M

    style A fill:#171717,color:#f97316,stroke:#f97316
    style I fill:#292524,color:#ffffff,stroke:#f97316
    style L fill:#292524,color:#ffffff,stroke:#f97316
    style M fill:#f97316,color:#171717,stroke:#171717
```

---

## 04 / Task 01 — Factory Downtime Analysis

<sub>INDUSTRIAL OPERATIONS · TABLEAU</sub>

### Objective

Analyse telemetry data collected from Daikibo's manufacturing machines to identify which factories and device types experience the most downtime.

### Data Preparation

Imported `daikibo-telemetry-data.json` into Tableau with all schema levels selected.

Created a calculated field named `Unhealthy`:

```sql
IF [Status] = "unhealthy" THEN 10 ELSE 0 END
```

Each unhealthy machine status represents 10 minutes of potential downtime.

### Visualizations Created

**01. Downtime per Factory**

A bar chart comparing the downtime recorded across different factories.

**02. Downtime per Device Type**

A second bar chart identifying which machine categories contribute to downtime.

**03. Interactive Dashboard**

Combined both visualizations into a Tableau dashboard.

Selecting a factory filters the device-type chart, allowing more focused analysis.

### Factories Analysed

| Factory | Location |
|:---|:---|
| Daikibo Factory Meiyo | Tokyo, Japan |
| Daikibo Factory Seiko | Japan |
| Daikibo Berlin | Germany |
| Daikibo Shenzhen | China |

---

## 05 / Task 02 — Gender Pay Equality Classification

<sub>HUMAN RESOURCES ANALYTICS · EXCEL</sub>

### Objective

Evaluate employee compensation equality scores across factories and job roles, assigning each record to one of three classification categories.

### Classification Framework

| Equality Score | Classification |
|:---:|:---|
| -10 to +10 | <img src="https://img.shields.io/badge/FAIR-2E8B57?style=flat-square"/> |
| -20 to -11 or +11 to +20 | <img src="https://img.shields.io/badge/UNFAIR-E6A23C?style=flat-square"/> |
| Below -20 or above +20 | <img src="https://img.shields.io/badge/HIGHLY%20DISCRIMINATIVE-C0392B?style=flat-square"/> |

### Implementation

- Opened `Task_5_Equality_Table.xlsx`.
- Analysed employee equality scores.
- Applied the classification rules.
- Added a fourth column named `Equality class`.
- Classified records across all factories and job roles.

### Job Roles Covered

`C-Level` · `VP` · `Director` · `Sr. Manager` · `Manager` · `Jr. Manager` · `Sr. Engineer` · `Engineer` · `Jr. Engineer` · `Operational Support` · `Machine Operator`

---

## 06 / Tools & Technologies

<div align="center">

<table>
<tr>
<td align="center" width="33%">
<img src="https://skillicons.dev/icons?i=python" width="45"/>
<br/><b>Python</b>
<br/><sub>Spreadsheet processing</sub>
</td>
<td align="center" width="33%">
<img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white"/>
<br/><b>Tableau Desktop</b>
<br/><sub>Data visualization</sub>
</td>
<td align="center" width="33%">
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
<br/><b>Microsoft Excel</b>
<br/><sub>Data classification</sub>
</td>
</tr>
</table>

</div>

### Libraries

- `openpyxl` — Excel spreadsheet editing and classification.

---

## 07 / Repository Structure

```text
Daikibo-Industrials/
│
├── daikibo-telemetry-data.json
│   └── Raw factory machine telemetry
│
├── Task_5_Equality_Table.xlsx
│   └── Employee compensation equality data
│
└── README.md
```

---

## 08 / Key Learnings

Through this project, I gained practical experience in:

- Analysing structured and semi-structured datasets.
- Working with industrial machine telemetry.
- Creating calculated fields in Tableau.
- Building interactive business dashboards.
- Applying classification logic to employee data.
- Processing Excel spreadsheets using Python.
- Converting raw data into meaningful business information.

---

## 09 / About the Internship

<div align="center">

<img src="https://img.shields.io/badge/DELOITTE-86BC25?style=for-the-badge&logo=deloitte&logoColor=white"/>

**Deloitte Australia Data Analytics Virtual Internship**

Completed through **Forage**.

</div>

This project was developed as part of a virtual internship experience designed to simulate real-world data analytics tasks involving business operations and workforce analytics.

---

## 10 / Developer

<div align="center">

### JAHANGIR ALI

**Data Science Enthusiast | Aspiring Machine Learning Engineer**

Interested in data analytics, machine learning, and transforming raw information into actionable insights.

<br/>

<a href="https://github.com/jahangir-zahid">
<img src="https://img.shields.io/badge/GitHub-View%20Profile-171717?style=for-the-badge&logo=github"/>
</a>

</div>

---

<div align="center">

<sub>DAIKIBO INDUSTRIALS · DATA ANALYTICS CASE STUDY</sub>

<br/><br/>

**DATA → ANALYSIS → INSIGHTS**

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=171717&height=65&section=footer"/>

</div>
