# Future Interns – Task 2
# Customer Retention & Churn Analysis

## 1. Project Overview

This project analyzes customer churn and retention patterns for a subscription-based telecommunications company using the IBM Telco Customer Churn dataset.

The objective is to identify customer churn patterns, understand factors associated with customer loss, analyze customer tenure and lifetime value, and provide actionable recommendations to improve customer retention.

## 2. Dataset Information

- **Dataset:** IBM Telco Customer Churn
- **Total Records:** 7,043 customers
- **Total Columns:** 23 in the updated cleaned dataset
- **Data Type:** Customer subscription and service information
- **Target Variable:** Churn

The dataset contains customer demographics, services, contract types, payment methods, monthly charges, total charges, tenure, and churn status.

## 3. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## 4. Data Cleaning and Preparation

The following preprocessing activities were performed:

- Checked dataset structure and data types.
- Checked missing values.
- Converted `TotalCharges` into numeric format.
- Handled 11 missing values created during numeric conversion by filling them with 0.
- Checked duplicate records.
- Created a `TenureGroup` column to group customers based on their tenure.
- Created an estimated customer lifetime value column.

## 5. Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

## 6. Customer Churn Analysis

Out of 7,043 customers, 1,869 customers have left the company, representing a churn rate of 26.54%.

The remaining 5,174 customers are retained, representing a retention rate of 73.46%.

## 7. Key Findings

### Contract Type

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

Month-to-month customers show the highest churn rate, while two-year contract customers show the lowest.

### Internet Service

| Internet Service | Churn Rate |
|---|---:|
| DSL | 18.96% |
| Fiber optic | 41.89% |
| No internet | 7.40% |

Fiber optic customers have the highest observed churn rate.

### Payment Method

| Payment Method | Churn Rate |
|---|---:|
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Electronic check | 45.29% |
| Mailed check | 19.11% |

Electronic check users have the highest churn rate.

### Customer Tenure

| Customer Status | Average Tenure |
|---|---:|
| Retained | 37.57 months |
| Churned | 17.98 months |

Customers who leave the company generally have shorter tenure.

### Monthly Charges

| Customer Status | Average Monthly Charges |
|---|---:|
| Retained | 61.27 |
| Churned | 74.44 |

Churned customers have higher average monthly charges than retained customers.

### Senior Citizen Analysis

| Customer Group | Churn Rate |
|---|---:|
| Non-senior citizens | 23.61% |
| Senior citizens | 41.68% |

Senior citizens show a higher observed churn rate.

### Partner Analysis

| Partner Status | Churn Rate |
|---|---:|
| No | 32.96% |
| Yes | 19.66% |

Customers without partners have a higher observed churn rate.

### Dependents Analysis

| Dependents Status | Churn Rate |
|---|---:|
| No | 31.28% |
| Yes | 15.45% |

Customers without dependents have a higher observed churn rate.

### Gender Analysis

| Gender | Churn Rate |
|---|---:|
| Female | 26.92% |
| Male | 26.16% |

Churn rates are relatively similar across genders.

## 8. Customer Lifetime Value Analysis

An estimated lifetime revenue measure was calculated using:

**Estimated CLV = Monthly Charges × Tenure**

| Customer Status | Average Estimated CLV |
|---|---:|
| Retained | 2549.77 |
| Churned | 1531.61 |

Retained customers have a higher average estimated lifetime revenue than churned customers.

Note: This is a simplified revenue estimate, not a predictive customer lifetime value model or actual profit calculation.

## 9. Tenure-Based Cohort Analysis

Customers were grouped according to their tenure with the company.

| Tenure Group | Retained (%) | Churned (%) |
|---|---:|---:|
| 0–12 Months | 52.56 | 47.44 |
| 13–24 Months | 71.29 | 28.71 |
| 25–48 Months | 79.61 | 20.39 |
| 49–60 Months | 85.58 | 14.42 |
| 61–72 Months | 93.39 | 6.61 |

### Key Insights

- Customers with 0–12 months of tenure have the highest churn rate (47.44%).
- Customers with 61–72 months of tenure have the lowest churn rate (6.61%).
- Churn rates decrease as customer tenure increases.
- Early-stage customers require greater attention and retention support.

**Limitation:** The dataset does not contain customer signup dates. Therefore, traditional signup-month cohort analysis could not be performed. Tenure-based customer segmentation was used instead.

## 10. Visualizations

The following visualizations were created using Python:

1. Customer churn and retention distribution.
2. Churn by contract type.
3. Churn rate by internet service.
4. Churn rate by payment method.
5. Average tenure by churn status.
6. Average monthly charges by churn status.
7. Senior citizen churn analysis.
8. Partner status churn analysis.
9. Dependents churn analysis.
10. Gender churn analysis.
11. Estimated customer lifetime value.
12. Churn rate by tenure group.

## 11. Business Recommendations

Based on the analysis, the following recommendations are proposed:

1. **Improve Early Customer Retention:** Provide onboarding support and engagement programs for customers during their first year.

2. **Promote Long-Term Contracts:** Encourage month-to-month customers to consider one-year or two-year plans through suitable benefits.

3. **Investigate Fiber Optic Churn:** Review service quality, customer support, and pricing concerns among fiber optic customers.

4. **Improve Payment Experience:** Investigate why electronic check users show higher churn and encourage convenient automatic payment options.

5. **Special Retention Offers:** Develop suitable retention programs for senior citizen customers.

6. **Review Monthly Charges:** Evaluate pricing concerns and offer suitable subscription plans.

7. **Build Customer Loyalty:** Introduce engagement and loyalty programs to strengthen long-term customer relationships.

These recommendations are based on observed patterns and should be tested before implementation.

## 12. Conclusion

This project analyzed customer churn and retention patterns using the IBM Telco Customer Churn dataset.

The analysis identified important patterns related to contract type, internet service, payment method, customer tenure, monthly charges, and customer demographics.

The overall churn rate is 26.54%, and the tenure-based analysis highlights that customers in their first 12 months have the highest churn rate.

The findings can help the business identify customer segments that may need additional attention and develop data-driven customer retention strategies.

## 13. Project Files

- `Future_Interns_Task_2_Customer_Churn_Analysis.ipynb` – Google Colab analysis notebook.
- `Cleaned_Telco_Churn.csv` – Cleaned customer dataset.
- `Task2_Final_Report.md` – Project report.
- `README.md` – Project documentation.

## 14. Repository

GitHub: https://github.com/Brunda-29/FUTURE_DS_02

---

**Internship:** Future Interns – Data Science & Analytics

**Task:** Task 2 – Customer Retention & Churn Analysis
