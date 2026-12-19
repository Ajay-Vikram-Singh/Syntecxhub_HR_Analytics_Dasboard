# HR Analytics Dashboard – Attrition Analysis

An interactive **Power BI** dashboard that analyses employee attrition across demographics, job roles, compensation and work conditions, helping HR teams see *who* is leaving and *why*.

🔗 **Project link:** [https://aka.ms/AA14p950](https://aka.ms/AA14p950)

---

## 📸 Dashboard Preview

### Dashboard layout
![HR Analytics Dashboard Layout](images/dashboard_layout.png)

### Dashboard background
![Dashboard Background](images/dashboard_background.jpg)

### Full dashboard screenshot
![HR Analytics Dashboard Screenshot](images/dashboard_screenshot.png)

> **Note:** Save a screenshot of your report (Power BI Desktop → *File → Export → Export to PDF*, or a Snipping Tool capture) as `images/dashboard_screenshot.png` so the last image displays.

---

## 📌 Overview

The report is a single page (1280 × 720) titled **"HR ANALYTICS DASHBOARD – ATTRITION ANALYSIS"**. It is built on one table, `HR_Analytics`, and uses the *AccessibleTidal* theme with a custom background image.

## 🎯 Key Metrics (KPI Cards)

| KPI | Description |
|---|---|
| Count of Employees | Total employee headcount |
| Attrition | Total number of employees who left |
| Attrition Rate | Attrition as a share of headcount |
| Avg Age | Average employee age |
| Monthly Income | Monthly income of employees |
| Avg Tenure | Average years at the company |

## 📊 Visualizations

| Visual | Type | What it shows |
|---|---|---|
| Attrition Count by Gender | Donut chart | Attrition split by gender |
| Attrition by Education Field | Donut chart | Attrition across education fields |
| Attrition Count and Rate by Age Group | Line + stacked column combo | Attrition count and rate per age group |
| Job Role × Job Level | Matrix | Attrition count by job role and level |
| Attrition by Salary Slab | Bar chart | Attrition across salary bands |
| Attrition by Department | Bar chart | Attrition per department |
| Attrition by Marital Status | Donut chart | Attrition by marital status |
| Attrition by Business Travel | Column chart | Impact of travel frequency on attrition |
| Education by Attrition Count | Funnel chart | Attrition by education level |

## 🎛️ Interactive Filters (Slicers)

- Age Group
- Business Travel
- Department
- Education Field
- Job Role

## 🗂️ Data Fields Used

`EmpID`, `Attrition Count`, `AttritionRate`, `Age`, `AgeGroup`, `Gender`, `MaritalStatus`, `Education`, `EducationField`, `Department`, `JobRole`, `JobLevel`, `MonthlyIncome`, `SalarySlab`, `BusinessTravel`, `YearsAtCompany`

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- DAX (calculated columns and measures such as `AttritionRate`, `AgeGroup`, `SalarySlab`)
- Data modelling and interactive visual design

## 🚀 How to Use

1. Download or clone this repository.
2. Open `HR_Analytics_Dashboard.pbix` in **Power BI Desktop**.
3. Use the slicers on the right to filter by age group, department, job role, education field and business travel.
4. Click any chart element to cross-filter the rest of the dashboard.

Or view the project online: [https://aka.ms/AA14p950](https://aka.ms/AA14p950)

## 📁 Repository Structure

```
├── HR_Analytics_Dashboard.pbix
├── README.md
└── images/
    ├── dashboard_layout.png
    ├── dashboard_background.jpg
    └── dashboard_screenshot.png
```

## 💡 Insights You Can Explore

- Which age groups and salary slabs have the highest attrition
- Whether frequent business travel is linked to higher attrition
- Which departments and job roles lose the most employees
- How education field, marital status and gender relate to attrition
