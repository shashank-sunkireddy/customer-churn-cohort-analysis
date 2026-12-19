# Customer Churn & Tenure-Cohort Analysis
*Personal portfolio project by Shashank Reddy Sunkireddy — Python, SQL, Excel, Power BI (DAX).*
![Dashboard](images/dashboard.png)
## Question
Which customers churn, when, and how much monthly revenue is at risk?
## Data
IBM Telco Customer Churn public sample dataset (7,043 records; 7,032 after removing 11 blank TotalCharges). Sample data — findings describe this dataset, not a real company.
## Method
Cleaned TotalCharges to numeric; built tenure cohorts; churn/revenue by contract, internet service and payment method; transparent points-based risk score (contract, early tenure, fibre, e-check, no security/support, high charges) — no black-box model.
## Key insights
- Overall churn **26.6%**; churned customers represent **£139,131/month** of £455,661 monthly revenue.
- Early tenure is the danger zone: **53.3%** churn in months 0–6 vs **9.5%** after 49+ months.
- Month-to-month contracts churn **42.7%** vs **2.8%** on two-year contracts.
- Fibre-optic customers churn **41.9%** (also the highest charges, avg £91.50) vs 7.4% with no internet.
- Electronic-check payers churn **45.3%** vs ~15–17% for automatic payments.
- High-risk band: 2,973 customers, **50.7%** churn, ~**£108k/month** revenue at risk — the priority retention list.
## Recommendation
Onboarding/retention focus in first 6 months, move month-to-month + e-check customers to contract/automatic payment, review fibre pricing/value.
## Files
`analysis.py` (reproducible), `sql/queries.sql`, `powerbi-dax.md`, `churn_analysis.xlsx`, `data/*.csv`, `images/dashboard.png`
