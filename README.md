# Future Interns – Task 2: Customer Retention & Churn Analysis

## Project Overview

This project analyzes customer churn and retention patterns using the IBM Telco Customer Churn dataset.

The goal is to identify customer segments with higher churn rates, understand retention trends, analyze customer tenure, and provide actionable recommendations to reduce customer loss.

## Dataset Information

- **Dataset:** IBM Telco Customer Churn
- **Total Customers:** 7,043
- **Original Columns:** 21
- **Updated Cleaned Dataset Columns:** 23
- **Target Variable:** Churn

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## Project Workflow

1. Dataset loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Customer churn and retention analysis
5. Contract and internet service analysis
6. Payment method analysis
7. Customer tenure analysis
8. Estimated Customer Lifetime Value analysis
9. Tenure-based cohort analysis
10. Business insights and recommendations

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

## Key Findings

- Month-to-month contract customers have the highest churn rate (42.71%).
- Two-year contract customers have the lowest churn rate (2.83%).
- Fiber optic customers have a churn rate of 41.89%.
- Electronic check users have the highest payment-method churn rate (45.29%).
- Churned customers have a lower average tenure (17.98 months) than retained customers (37.57 months).
- Churned customers have higher average monthly charges (74.44) than retained customers (61.27).

## Tenure-Based Cohort Analysis

| Tenure Group | Retained (%) | Churned (%) |
|---|---:|---:|
| 0–12 Months | 52.56 | 47.44 |
| 13–24 Months | 71.29 | 28.71 |
| 25–48 Months | 79.61 | 20.39 |
| 49–60 Months | 85.58 | 14.42 |
| 61–72 Months | 93.39 | 6.61 |

**Main Insight:** Customers in their first 12 months have the highest churn rate (47.44%), while customers with 61–72 months of tenure have the lowest churn rate (6.61%).

**Limitation:** Signup dates are not available in the dataset, so traditional signup-month cohort analysis could not be performed. Tenure-based customer segmentation was used instead.

## Business Recommendations

1. Improve onboarding and engagement for new customers.
2. Encourage month-to-month customers to consider long-term contracts.
3. Investigate service quality and pricing concerns among fiber optic customers.
4. Improve the payment experience for electronic check users.
5. Introduce suitable retention offers for senior citizen customers.
6. Review pricing and subscription plans.
7. Develop customer loyalty and engagement programs.

## Project Files

- `Future_Interns_Task_2_Customer_Churn_Analysis.ipynb` – Analysis notebook.
- `Cleaned_Telco_Churn.csv` – Updated cleaned dataset.
- `Task2_Final_Report.md` – Detailed project report.
- `README.md` – Project documentation.

## Conclusion

The analysis identified important customer churn patterns and retention trends. The findings highlight the importance of early customer engagement, suitable subscription plans, and improved customer experience.

## GitHub Repository

https://github.com/Brunda-29/FUTURE_DS_02

**Internship:** Future Interns – Data Science & Analytics

**Task:** Task 2 – Customer Retention & Churn Analysis
