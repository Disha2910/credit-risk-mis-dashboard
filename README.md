
<img width="1747" height="1022" alt="Dashboard" src="https://github.com/user-attachments/assets/cfa891b4-d422-4d8e-b85c-c43dfc27a6c3" />

# Credit Risk & Applicant Profile MIS Dashboard

Excel dashboard built on credit bureau data for 51,336 loan applicants.

## Objective
Find which customer groups have higher or lower credit scores and delinquency.

## Data
Kaggle: External_Cibil_Dataset (credit bureau data, India). The dataset has no date column, so there is no trend analysis.

## Steps
- Cleaned data in Power Query (22 columns kept, -99999 replaced with null)
- Helper columns: Age_Group, Income_Band, Score_Band, Utilization_Band, Delinquent_Flag
- KPI sheet using COUNTIFS and AVERAGEIFS
- PivotTables, charts and slicers on an interactive dashboard

## Key Findings
- Married customers score 8 points higher than Single (682 vs 674)
- Score rises with age: 673 (18-25) to 690 (46+)
- Customers with a missed payment score 8 points lower (674 vs 682)
- Higher card utilization goes with a lower score (685, 681, 675), for card holders only
- Income and gender barely affect the score

## Tools
Excel: Power Query, PivotTables, slicers, formulas
