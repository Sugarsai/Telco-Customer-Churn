# Telco Customer Churn | Power BI Dashboard

An interactive Power BI dashboard analyzing why customers leave a telecom company. It covers 7,043 customers, from data cleaning in Power Query to DAX measures, slicers, and a recommendations page.

<img width="1171" height="666" alt="Screenshot 2026-12-03 234145" src="https://github.com/user-attachments/assets/014f1625-901f-449e-9019-487c05c7e7ad" />


[View the full-quality PDF](Telco_Churn_Dashboard.pdf)

## Key Metrics

| Metric | Value |
|---|---|
| Total customers | 7,043 |
| Churn rate | 26.5% |
| Monthly revenue lost to churn | $139K |
| Average tenure | 32.37 months |

## Key Findings

1. **Contract type is the biggest driver.** Month-to-month customers churn at **42.7%**, against 11.3% on one-year and 2.8% on two-year contracts.
2. **The first year is the danger zone.** Customers in their first 12 months churn at **47.4%**, falling to 9.5% after 48 months.
3. **Electronic check customers churn the most** at 45.3%, against 15.2% to 19.1% for other payment methods.
4. **Fiber optic customers churn at 41.9%**, against 19.0% for DSL and 7.4% for customers without internet service.
5. **The highest-risk segment is month-to-month fiber optic customers**, who churn at **54.6%** (found by combining two slicers).

## Recommendations

- Offer discounts or perks to move month-to-month customers onto one- or two-year contracts.
- Build an onboarding and check-in program for months 1 to 12, such as a welcome offer and a follow-up call.
- Encourage a switch from electronic check to automatic payment with a small billing incentive.
- Investigate price and service quality on fiber optic plans through customer surveys and support data.
- Focus retention spending on the high-risk segments above.

**Caveat:** these patterns show association, not proof of cause, and the segments overlap (a customer can be month-to-month, on fiber, and paying by electronic check at once).

<img width="1168" height="667" alt="Screenshot 2026-12-03 234321" src="https://github.com/user-attachments/assets/ffc41518-9297-44ec-bb73-4e79076fd00e" />


## What I Built

**Data preparation (Power Query)**
- Loaded the 7,043-row, 21-column dataset and checked data quality with column profiling
- Fixed `TotalCharges`, which loaded as text with blank values for brand-new customers (tenure 0), by converting it to a number and replacing the blanks with 0
- Converted `SeniorCitizen` from 0/1 to No/Yes for readability
- Created a `Tenure Group` column (0-12, 13-24, 25-48, 49-72 months) with a conditional column

**DAX measures**
- `Total Customers`, `Churned Customers`, `Churn Rate`
- `Monthly Revenue`, `Monthly Revenue Lost`
- `Avg Tenure (Months)`, `Avg Monthly Charge`

**Dashboard design**
- Page 1: KPI cards, four churn breakdowns (contract, tenure group, payment method, internet service), and slicers for contract, internet service, and senior-citizen status
- Page 2: key insights and recommendations
- Consistent navy palette, with red reserved for the highest-churn category in each chart, and chart titles that state the finding

## Dataset

[Telco Customer Churn](https://www.kaggle.com/blastchar/telco-customer-churn) on Kaggle: 7,043 customers with account information, services used, demographics, and a `Churn` column showing whether the customer left.

## Files

- `Telco_Churn_Dashboard.pbix`: the Power BI file
- `Telco_Churn_Dashboard.pdf`: full-quality PDF export
