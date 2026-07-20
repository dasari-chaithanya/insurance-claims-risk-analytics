# Key DAX Measures

This document outlines the core Data Analysis Expressions (DAX) used throughout the dashboard to perform aggregations, financial calculations, and time intelligence logic.

## 💰 Financial KPIs

### Total Claim Amount
Calculates the aggregate sum of all reported claims.
```dax
Total Claim Amount = SUM(Fact_Claims[total_claim_amount])
```

### Average Claim Severity
Determines the average cost per claim, a critical metric for assessing portfolio risk.
```dax
Avg Claim Severity = AVERAGE(Fact_Claims[total_claim_amount])
```

### Loss Ratio (Proxy)
Compares total claims against the annual premium. *(Note: True loss ratio requires earned premium, this serves as an annualized proxy).*
```dax
Loss Ratio = 
DIVIDE(
    [Total Claim Amount],
    SUM(Dim_Policy[policy_annual_premium]),
    0
)
```

## 📉 Operational & Frequency KPIs

### Total Claims
Counts the absolute number of incidents.
```dax
Total Claims = COUNT(Fact_Claims[incident_date])
```

### Fraud Reporting Rate
Calculates the percentage of claims flagged as fraudulent.
```dax
Fraud Reporting Rate = 
DIVIDE(
    CALCULATE([Total Claims], Fact_Claims[fraud_reported] = "Y"),
    [Total Claims],
    0
)
```

## ⏳ Time Intelligence

### Claims MoM (Month-over-Month)
Calculates the absolute change in claim volume compared to the previous month.
```dax
Claims MoM = 
VAR CurrentMonth = [Total Claims]
VAR PreviousMonth = CALCULATE([Total Claims], DATEADD(Dim_Date[Date], -1, MONTH))
RETURN CurrentMonth - PreviousMonth
```

### Claims MoM % 
Calculates the percentage change in claim volume month-over-month.
```dax
Claims MoM % = 
VAR CurrentMonth = [Total Claims]
VAR PreviousMonth = CALCULATE([Total Claims], DATEADD(Dim_Date[Date], -1, MONTH))
RETURN DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0)
```
