# Data Model Architecture

The core of this Power BI project is a robust Star Schema designed to ensure optimal calculation speed and straightforward DAX development.

## 🌟 Star Schema Overview
The architecture is centered around a single fact table containing transactional claims data, connected to four dimension tables via one-to-many active relationships.

### Fact Table
- **Fact_Claims**: Contains the metrics and foreign keys for every reported insurance claim.
  - *Key Metrics:* Total Claim Amount, Injury Claim, Property Claim, Vehicle Claim.
  - *Foreign Keys:* Policy_ID, Customer_ID, Vehicle_ID, Date_Key.

### Dimension Tables
- **Dim_Customer**: Contains demographic and profile information of the policyholder.
  - *Attributes:* Age, Gender, Education, Occupation, Hobbies.
- **Dim_Policy**: Contains the details of the insurance policy.
  - *Attributes:* Policy State, CSL, Umbrella Limit, Annual Premium.
- **Dim_Vehicle**: Contains information about the insured vehicle.
  - *Attributes:* Auto Make, Auto Model, Auto Year.
- **Dim_Date**: Standard calendar table used for all Time Intelligence DAX functions.
  - *Attributes:* Date, Year, Quarter, Month, Day, MonthName.

## 🔗 Relationships
- `Dim_Customer[Customer_ID]` (1) ─── (*) `Fact_Claims[Customer_ID]`
- `Dim_Policy[Policy_ID]` (1) ─── (*) `Fact_Claims[Policy_ID]`
- `Dim_Vehicle[Vehicle_ID]` (1) ─── (*) `Fact_Claims[Vehicle_ID]`
- `Dim_Date[Date]` (1) ─── (*) `Fact_Claims[Incident_Date]`

## ⚙️ Power Query (M) Transformations
During the ETL phase, the following major transformations were applied to the raw data (`insurance_claims.csv`):
1. **Normalization:** Extracted dimension attributes from the flat raw file to create separate dimension tables, ensuring referential integrity.
2. **Data Type Casting:** Explicitly set data types for financial values (`Fixed Decimal Number`) and dates.
3. **Derived Columns:** Generated custom conditional columns (e.g., categorizing vehicle age, bucketing claim severity).
4. **Duplicate Handling:** Ensured distinct keys in all dimension tables prior to loading into the Data Model.
