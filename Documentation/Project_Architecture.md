# Project Architecture

The data pipeline and analytical architecture for this project flow from raw CSV extraction to final Power BI visualization.

## 🏗️ 1. Extraction
- **Source:** Raw flat file (`insurance_claims.csv`).
- **Storage:** Stored locally in `Dataset/Raw/`.

## 🔄 2. Transformation (Power Query)
- Loaded the raw dataset into Power BI Desktop.
- Applied rigorous data typing to prevent downstream calculation errors.
- Split the monolithic table into a Star Schema architecture to optimize query performance and filter propagation.
- **Output:** Cleaned dimensional tables exported to `Dataset/Cleaned/` for auditability.

## 🗄️ 3. Modeling (Star Schema)
- Established a central `Fact_Claims` table holding quantitative metrics (Claim Amounts).
- Connected dimension tables (`Dim_Customer`, `Dim_Policy`, `Dim_Vehicle`, `Dim_Date`) via 1:Many relationships.
- Hidden foreign keys in the fact table to ensure end-users only slice data using dimension attributes.

## 🧮 4. DAX Layer
- Created a dedicated `_Measures` table to organize all DAX calculations.
- Developed base measures (SUM, COUNT) and advanced time-intelligence/context-transition measures (CALCULATE, FILTER).

## 📊 5. Visualization Layer
- Built interactive reporting pages using the DAX measures.
- Applied the project design system (colors, fonts, navigation).
