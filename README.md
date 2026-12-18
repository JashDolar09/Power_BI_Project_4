
# 👥 Power BI Project 4 – Accenture India Executive HR & Workforce Analytics Dashboard

### 11-Table Star Schema Data Modeling | Power Query | DAX Measures | 5-Page People Intelligence Report

An end-to-end **Microsoft Power BI HR & Workforce Analytics Solution** built on an 11-table Star Schema to evaluate employee headcount, attrition and retention drivers, payroll and compensation equity, performance and promotion rates, and end-to-end recruitment-to-retention efficiency across Accenture India.

---

## 👨‍💻 Author

**Jash Dolar**

- GitHub: [@JashDolar09](https://github.com/JashDolar09)

---

## 🎥 Project Explanation Video

A walkthrough video covering the 11-table Star Schema data model, Power Query transformations, DAX calculations, interactive slicers, and 5-page report navigation will be added below.

**Video Walkthrough:** https://drive.google.com/file/d/1I30zD-l19ujgdMJpPIVtW7BMzrCjMDiy/view?usp=sharing.

---

## 📌 Project Overview

This project demonstrates enterprise-grade People Analytics and Human Resources Business Intelligence using Microsoft Power BI Desktop.

Working across 11 relational CSV tables, the report tracks HR KPIs for:

- **50,000 Employees**
- **15 Departments**
- **10 Job Levels**
- **Major Indian Delivery Centers**

### 🌟 Core Power BI Capabilities Implemented

- **11-Table Star Schema Data Modeling:** Designed a multi-fact relational model with 1-to-many and 1-to-1 relationships, connecting 5 dimension tables with 6 HR fact tables.
- **Power Query (M Language) Engineering:** Standardized column headers, enforced data types, audited column quality, extracted Month Name, and computed Indian Financial Year (FY) periods.
- **HR & People DAX Measures:** Built 16+ custom DAX calculations covering Headcount, Active Employees, New Hires, Attrition %, Retention %, Total Payroll, Median/Highest Salary, Promotion Rate %, High Performers, and Training Completion %.
- **5-Page Executive Navigation:** Structured a cohesive 5-page report with an Accenture-branded purple and dark-navy sidebar and synchronized dropdown slicers.
- **Geospatial & Funnel Analytics:** Enabled city-level India bubble maps, recruitment-to-retention lifecycle funnels, attrition-vs-salary scatter plots, and department health scorecards.

---

## 📋 Project Information

| Attribute | Details |
|---|---|
| Project Name | Power BI Project 4 – Accenture India HR & Workforce Analytics Dashboard |
| BI Tool | Microsoft Power BI Desktop |
| Report File | `Accenture_HR_Dashboard.pbix` |
| Data Model Architecture | Multi-Fact Star Schema (11 Tables) |
| Employee Scope | 50,000 employees across 15 departments and 10 job levels |
| Data Preparation | Power Query Editor (M Language) |
| Calculations | DAX (Data Analysis Expressions) |
| Domain | Human Resources & People Analytics |
| Repository | [JashDolar09/Power_BI_Project_4](https://github.com/JashDolar09/Power_BI_Project_4) |

---

## 🗂️ Data Model & Dataset Architecture (11 Tables)

### 📐 Dimension Tables (5)

| Table Name | Key Columns | Description |
|---|---|---|
| DimEmployee | EmployeeID, EmployeeName, Gender, DepartmentID, JobLevelID, LocationID | Employee master (50,000 records) mapped to department, level, and city |
| DimDepartment | DepartmentID, DepartmentName | 15 organizational units |
| DimLocation | LocationID, City | Indian office delivery locations |
| DimJobLevel | JobLevelID, JobLevel | 10 career levels (Intern to Partner) |
| DimDate | DateKey, Date, Year, Quarter, Month, Month Name, Financial Year | Calendar table enriched with Month Name and Indian FY (Apr–Mar) |

**Departments Include:**

AI & ML, Analytics, Cloud, Consulting, Cyber Security, Data Science, Finance, HR, Legal, Marketing, Operations, PMO, SAP, Strategy, and Technology.

**Major Locations Include:**

Bengaluru, Mumbai, Hyderabad, Pune, Chennai, Gurugram, Noida, Kolkata, and other Indian delivery centers.

### 📊 Fact Tables (6)

| Table Name | Key Columns | Description |
|---|---|---|
| FactWorkforce | EmployeeID, IsActive, CurrentSalary, TenureYears, YearsExperience | Active headcount status (48K active), current compensation, and tenure |
| FactAttrition | EmployeeID, DepartmentID, LocationID, JobLevelID, Gender, AttritionReason | Attrition records (8,000 exits) categorized across 5 exit reasons |
| FactCompensation | EmployeeID, BaseSalary, Bonus, VariablePay | Detailed compensation structure (Total Payroll = 165bn) |
| FactPerformance | EmployeeID, PerformanceRating, PromotedFlag, HighPerformerFlag | Annual performance ratings (1–5), promotions (8.94%), and high performers (23K) |
| FactTraining | EmployeeID, CourseCategory, CompletedFlag | Learning and upskilling completion records (92.01% completion) |
| FactRecruitment | CandidateID, DateKey, DepartmentID, LocationID, EmployeeID, Source, Stage | Candidate hiring funnel (Applied, Interviewed, Offered, Joined, Retained) |

---

## 🔄 Power Query – Data Preparation & Transformation

Before loading data into the Power BI data model, the following transformations were performed in Power Query Editor.

### 1. Multi-File Import & Quality Profiling

- Imported all 11 CSV datasets into Power BI Desktop.
- Verified column quality.
- Achieved 100% Valid and 0% Error in the imported data.

### 2. Header Standardization

- Applied **Use First Row as Headers** across imported dimension and fact tables.
- Enforced clean and consistent field names.

### 3. Engineered Month Name in DimDate

- Extracted readable month names from `DimDate[Date]` for chronological trend reporting.

### 4. Engineered Financial Year in DimDate

Added an Indian Financial Year (April–March) custom column for executive filtering.

**Power Query M Formula:**

```powerquery
if [Month] >= 4 then
    Text.From([Year]) & "-" & Text.End(Text.From([Year] + 1), 2)
else
    Text.From([Year] - 1) & "-" & Text.End(Text.From([Year]), 2)
```

### 5. Data Type Enforcement & Relationship Modeling

- Set IDs and flags to Whole Number.
- Set salary and tenure fields to Decimal/Whole Number as appropriate.
- Configured Star Schema relationships in Power BI Model View.

---

## 🧮 DAX Measures Created

### 📊 Page 1 – Workforce Overview

```dax
Total Employees =
DISTINCTCOUNT('DimEmployee'[EmployeeID])

Active Employees =
CALCULATE(
    DISTINCTCOUNT('FactWorkforce'[EmployeeID]),
    'FactWorkforce'[IsActive] = 1
)

Average Tenure =
AVERAGE('FactWorkforce'[TenureYears])

New Hires =
CALCULATE(
    DISTINCTCOUNT('FactRecruitment'[CandidateID]),
    'FactRecruitment'[Stage] = "Joined"
)
```

### 🔄 Page 2 – Attrition & Retention Analysis

```dax
Total Attritions =
DISTINCTCOUNT('FactAttrition'[EmployeeID])

Attrition Rate % =
DIVIDE([Total Attritions], [Total Employees], 0)

Retention Rate % =
1 - [Attrition Rate %]
```

### 💰 Page 3 – Compensation & Salary Analytics

```dax
Total Payroll =
SUMX(
    'FactCompensation',
    'FactCompensation'[BaseSalary]
    + 'FactCompensation'[Bonus]
    + 'FactCompensation'[VariablePay]
)

Average Salary =
AVERAGE('FactWorkforce'[CurrentSalary])

Highest Salary =
MAX('FactWorkforce'[CurrentSalary])

Median Salary =
MEDIAN('FactWorkforce'[CurrentSalary])
```

### 🏆 Pages 4 & 5 – Performance, Promotion & Executive Summary

```dax
Avg Performance Rating =
AVERAGE('FactPerformance'[PerformanceRating])

Promoted Employees =
CALCULATE(
    DISTINCTCOUNT('FactPerformance'[EmployeeID]),
    'FactPerformance'[PromotedFlag] = 1
)

Promotion Rate % =
DIVIDE(
    SUM('FactPerformance'[PromotedFlag]),
    COUNTROWS('FactPerformance'),
    0
)

High Performers =
CALCULATE(
    DISTINCTCOUNT('FactPerformance'[EmployeeID]),
    'FactPerformance'[HighPerformerFlag] = 1
)

Training Completion % =
DIVIDE(
    SUM('FactTraining'[CompletedFlag]),
    COUNTROWS('FactTraining'),
    0
)
```

---

## 📚 Report Pages & Visual Breakdown

### 📊 Page 1: Workforce Overview Dashboard

Tracks total headcount, active employees, tenure, gender diversity, and hiring momentum across departments and cities.

**Slicers (6 Dropdowns):**

- Financial Year
- Quarter
- DepartmentName
- City
- JobLevel
- Gender

**KPI Cards:**

| KPI | Value |
|---|---:|
| Total Employees | 50K |
| Active Employees | 48K |
| Attrition Rate | 16.00% |
| Average Tenure | 10.26 |
| New Hires | 39.91K |

**Visualizations:**

1. Total Employees by Department – Clustered Column Chart
2. Workforce Composition by Gender – Donut Chart
3. Geographic Headcount Distribution – India Bubble Map by City
4. Quarterly Hiring Trend – Line Chart
5. Workforce Summary Matrix – DepartmentName with Total Employees, Attrition Rate %, and Average Tenure

---

### 🔄 Page 2: Attrition & Retention Analysis

Evaluates employee exits, retention rates, and attrition concentration across departments, job grades, gender, and cities.

**Slicers (5 Dropdowns):**

- Financial Year
- DepartmentName
- City
- JobLevel
- Gender

**KPI Cards:**

| KPI | Value |
|---|---:|
| Total Attritions | 8K |
| Active Employees | 48K |
| Attrition Rate | 16.00% |
| Retention Rate | 84.00% |

**Visualizations:**

1. Total Attritions by Department – Horizontal Bar Chart
2. Attrition by Job Level – Treemap across Consultant, Associate Director, Senior Manager, Partner, etc.
3. Attrition by Gender – Donut Chart
4. Attrition by Location – India Bubble Map by City
5. Department Attrition & Retention Matrix – Total Attritions, Attrition Rate %, and Retention Rate %

---

### 💰 Page 3: Compensation & Salary Analytics

Monitors total payroll expenditure, average/median/highest compensation, and pay parity across departments, grades, and gender.

**Slicers (4 Dropdowns):**

- DepartmentName
- City
- JobLevel
- Gender

**KPI Cards:**

| KPI | Value |
|---|---:|
| Total Payroll | 165bn |
| Average Salary | 3.14M |
| Highest Salary | 6M |
| Median Salary | 3.13M |
| Total Employees | 50K |

**Visualizations:**

1. Average Salary by Department – Horizontal Bar Chart
2. Average Salary by Job Level – Clustered Column Chart
3. Salary Pay Parity by Gender – Donut Chart
4. Geographic Compensation Distribution – India Bubble Map by City
5. Compensation Summary Matrix – DepartmentName with Total Payroll, Average Salary, and Highest Salary

---

### 🏆 Page 4: Performance & Promotion Analytics

Evaluates annual performance rating distribution, promotion rates, high-performer concentration, and learning completion.

**Slicers (4 Dropdowns):**

- DepartmentName
- City
- JobLevel
- Gender

**KPI Cards:**

| KPI | Value |
|---|---:|
| Average Performance Rating | 3.58 |
| Promotion Rate | 8.94% |
| High Performers | 23K |
| Training Completion | 92.01% |

**Visualizations:**

1. Performance Rating Distribution (1 to 5) – Clustered Column Chart
2. Promoted Employees by Department – Horizontal Bar Chart
3. Training Completion Analysis – Donut Chart
4. High Performers by Location – India Bubble Map by City
5. Talent Scorecard Matrix – DepartmentName with Total Employees, Average Performance Rating, Promoted Employees, Promotion Rate %, Training Completion %, and High Performers

---

### 🏛️ Page 5: Executive HR Summary Dashboard

Consolidates workforce, attrition, compensation, performance, and recruitment funnel KPIs for senior leadership.

**Slicers (4 Dropdowns):**

- DepartmentName
- City
- JobLevel
- Gender

**KPI Cards:**

| KPI | Value |
|---|---:|
| Attrition Rate | 16.00% |
| Promotion Rate | 8.94% |
| Average Salary | 3.14M |
| High Performers | 23K |
| Total Employees | 50K |

**Visualizations:**

1. Employee Lifecycle Funnel – Applied → Interviewed → Offered → Joined → Retained
2. Attrition % vs. Average Salary by Department – Scatter Chart sized by Total Employees
3. Total Payroll by Department – Treemap
4. Employee Distribution by City – India Bubble Map
5. Executive Department Health Scorecard – Matrix across Attrition Rate %, Average Salary, Average Performance Rating, Promotion Rate %, and Training Completion %

---

## 🎨 Dashboard Design & Brand Theme

| Element | Colour Name | Hex Code | Usage |
|---|---|---|---|
| Primary Brand | Accenture Electric Purple | `#A100FF` | Primary chart bars, active highlights, KPI accents |
| Navigation Sidebar | Deep Midnight Navy | `#1A0033` | Left page navigation panel and dark contrast accents |
| Canvas Background | Soft Cool Grey | `#F4F6F9` | Dashboard canvas background for card contrast |
| Card Surface | Pure White | `#FFFFFF` | KPI cards, dropdown slicers, active tab indicator, and visual containers |

---

## 📁 Repository Structure

```text
Power_BI_Project_4/
│
├── Dataset/
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimEmployee.csv
│   ├── DimJobLevel.csv
│   ├── DimLocation.csv
│   ├── FactAttrition.csv
│   ├── FactCompensation.csv
│   ├── FactPerformance.csv
│   ├── FactRecruitment.csv
│   ├── FactTraining.csv
│   └── FactWorkforce.csv
│
├── Sample Dashboard Image/
│   └── Reference UI layout designs for all 5 pages
│
├── Screen Shoot/
│   └── Final Power BI report and data model screenshots
│
├── Accenture_HR_Dashboard.pbix
│
└── README.md
```

---

## 🎯 Key Learning Outcomes

- Architected an 11-table Star Schema connecting 5 dimension tables and 6 HR fact tables for 50,000 employees.
- Engineered Indian Financial Year (Apr–Mar) and Month Name transformations in Power Query Editor.
- Developed 16+ dynamic DAX measures using `CALCULATE`, `DIVIDE`, `DISTINCTCOUNT`, `SUMX`, `MEDIAN`, and `AVERAGE`.
- Built an executive-ready 5-page Accenture HR BI report featuring lifecycle funnels, scatter analysis, treemaps, India bubble maps, and multi-metric matrices.

---

## 🚀 GitHub Version History

### Initial Commit

- Added `Accenture_HR_Dashboard.pbix`.
- Uploaded 11 source CSV datasets.
- Added reference page designs.

### Documentation & Screenshots Commit

- Added final 5-page report screenshots.
- Created structured `README.md` documentation.

---