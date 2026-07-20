# Insurance Claims & Risk Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-Data_Transformation-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

**GitHub Topics:** `powerbi` `data-analysis` `business-intelligence` `dax` `power-query` `dashboard` `insurance` `analytics` `portfolio-project`

![Complete Dashboard Overview](Images/dashboard-overview.png)

---

## 📌 Project Overview

This repository contains an enterprise-quality Power BI dashboard designed to analyze insurance claims, evaluate operational performance, detect potential fraud, and assess business risk. It demonstrates advanced data modeling techniques (Star Schema), Power Query ETL workflows, and sophisticated DAX measures to deliver actionable business intelligence.

### Business Problem
Insurance providers face challenges in identifying fraudulent claims, managing claim severity, and optimizing operational efficiency. Without a centralized view of policyholder behavior, claim lifecycles, and risk profiles, it is difficult to maintain a healthy loss ratio and prevent financial leakage.

### Objectives
- **Risk Assessment:** Calculate loss ratios and identify high-risk vehicle/customer segments.
- **Operational Efficiency:** Track claim frequency, severity, and processing times.
- **Fraud Detection:** Identify suspicious claim patterns and anomalies in reporting.
- **Strategic Decision Making:** Provide executives with a high-level view of portfolio performance.

### Dataset Description
The analysis is built on a comprehensive auto insurance claims dataset containing policy details, customer demographics, vehicle specifications, and claim incident reports.

---

## 🏗️ Project Architecture

### 1. Power Query & ETL
- **Data Cleaning:** Handled missing values, standardized formats, and removed duplicates.
- **Feature Engineering:** Extracted temporal features from dates, categorized vehicle ages, and bucketed claim amounts.
- **Transformations:** Merged normalized tables into a structured dimensional model.

### 2. Data Modeling (Star Schema)
The data model follows a strict Star Schema architecture for optimal Power BI performance:
- **Fact Table:** `Fact_Claims` (contains transactional claim data and financial metrics).
- **Dimension Tables:** `Dim_Customer`, `Dim_Policy`, `Dim_Vehicle`, `Dim_Date`.
- *See [Data_Model.md](Documentation/Data_Model.md) for full details.*

### 3. DAX Measures
Over 30 custom DAX measures were created for dynamic analysis, including:
- **Time Intelligence:** MoM and YoY calculations.
- **Financial KPIs:** Total Claim Amount, Average Claim Severity, Loss Ratio.
- **Fraud Analytics:** Fraud Reporting Rate.
- *See [DAX_Measures.md](Documentation/DAX_Measures.md) for full DAX code.*

---

## 📊 Dashboard Pages & Features

The dashboard consists of exactly three highly focused, interactive pages designed for different analytical needs.

### Page 1: Executive Overview
A high-level summary of the insurance portfolio, total claim values, and critical KPIs intended for C-suite decision-makers.

![Executive Overview](Images/executive-overview.png)

### Page 2: Claims Operations Analysis
Detailed breakdown of claim severity, frequency, and geographic distribution to assist operational managers in resource allocation.

![Claims Operations Analysis](Images/claims-operations-analysis.png)

### Page 3: Claims Fraud & Risk Analysis
Analysis of suspicious claims, fraud indicators, and high-risk policyholder segments used by risk mitigation and investigative teams.

![Claims Fraud & Risk Analysis](Images/claims-fraud-risk-analysis.png)

### Power BI Data Model
The underlying Star Schema powering the robust DAX calculations.

![Data Model](Images/data-model.png)

*(See [power-bi-model.png](Images/power-bi-model.png) for an expanded view of the relationships).*

---

## 💡 Key Business Insights

- **High-Risk Demographics:** Identified specific customer age groups and geographic regions correlated with higher claim severity.
- **Fraud Patterns:** Highlighted anomalies where claims were filed shortly after policy inception, indicating potential soft fraud.
- **Operational Bottlenecks:** Discovered specific claim types that consistently take longer to process, impacting customer satisfaction.
- *See [Business_Insights.md](Documentation/Business_Insights.md) for the comprehensive insights report.*

---

## 🛠️ Technologies Used

- **Power BI:** Dashboard design, interactive visualizations, and reporting.
- **Power Query:** Data extraction, transformation, and loading (ETL).
- **DAX (Data Analysis Expressions):** Advanced aggregations, time-intelligence, and dynamic filtering.
- **Data Modeling:** Star Schema design.

---

## 📂 Repository Structure

```text
insurance-claims-risk-analytics/
│
├── Dashboard/
│   └── Insurance-Claims-Risk-Analytics.pbix   # The final Power BI dashboard
│
├── Dataset/
│   ├── Raw/             # Original uncleaned datasets
│   └── Cleaned/         # Processed CSV files ready for import
│
├── Documentation/
│   ├── Business_Insights.md
│   ├── Dashboard_Design.md
│   ├── Data_Model.md
│   ├── DAX_Measures.md
│   └── Project_Architecture.md
│
├── Images/              # Clean Dashboard screenshots
├── Assets/              # Project design assets (fonts, colors)
└── Releases/            # Zipped final project
```

---

## 🚀 Installation & How to Open

1. **Download the Repository:** Clone this repo or download the `Insurance-Claims-Risk-Analytics.zip` from the `Releases/` folder.
2. **Install Power BI Desktop:** Ensure you have the latest version of [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3. **Open the File:** Navigate to the `Dashboard/` folder and double-click `Insurance-Claims-Risk-Analytics.pbix`.
4. **Data Refresh:** The data is fully imported into the PBIX file. If you wish to refresh the data, ensure the file paths in Power Query point to the `Dataset/Cleaned/` directory on your local machine.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
**Author:** Chaithanya Dasari (Portfolio Project)
