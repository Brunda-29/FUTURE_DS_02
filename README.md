# Future Interns – Data Science & Analytics
# Task 2: Customer Retention & Churn Analysis

## 1. Project Overview

This project focuses on analyzing customer retention and churn patterns using the IBM Telco Customer Churn dataset.

The main objective is to identify customer segments with higher churn rates, understand factors associated with customer loss, analyze customer tenure and estimated lifetime value, and provide actionable business recommendations to improve customer retention.

## 2. Dataset Information

- **Dataset Name:** IBM Telco Customer Churn
- **Total Customers:** 7,043
- **Original Dataset Columns:** 21
- **Updated Cleaned Dataset Columns:** 23
- **Target Variable:** Churn
- **Data Source:** Public IBM Telco Customer Churn sample dataset

The dataset contains customer demographics, subscription details, internet services, payment methods, monthly charges, total charges, tenure, and churn status.

## 3. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## 4. Data Cleaning and Preparation

The following data preparation activities were performed:

- Loaded the dataset using Pandas.
- Examined dataset structure and data types.
- Checked missing values.
- Converted `TotalCharges` into numeric format.
- Handled 11 missing values generated during numeric conversion by filling them with 0.
- Checked duplicate records; no duplicate rows were found.
- Created a `TenureGroup` column to categorize customers based on their tenure.
- Created an estimated customer lifetime value column.

## 5. Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

The company retained approximately 73.46% of its customers, while 26.54% of customers left.

## 6. Customer Churn Analysis

The dataset contains two customer groups:

- **Retained customers:** 5,174
- **Churned customers:** 1,869

The overall churn rate is 26.54%.

This indicates that customer retention is an important area for business improvement.

## 7. Key Findings and Analysis

### 7.1 Contract Type Analysis

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

**Insight:** Month-to-month customers have the highest churn rate, while two-year contract customers have the lowest.

### 7.2 Internet Service Analysis

| Internet Service | Churn Rate |
|---|---:|
| DSL | 18.96% |
| Fiber optic | 41.89% |
| No internet | 7.40% |

**Insight:** Fiber optic customers show a higher churn rate compared with other internet service groups.

### 7.3 Payment Method Analysis

| Payment Method | Churn Rate |
|---|---:|
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Electronic check | 45.29% |
| Mailed check | 19.11% |

**Insight:** Electronic check users have the highest observed churn rate.

### 7.4 Customer Tenure Analysis

| Customer Status | Average Tenure |
|---|---:|
| Retained | 37.57 months |
| Churned | 17.98 months |

**Insight:** Customers who leave the company generally have shorter tenure than retained customers.

### 7.5 Monthly Charges Analysis

| Customer Status | Average Monthly Charges |
|---|---:|
| Retained | 61.27 |
| Churned | 74.44 |

**Insight:** Churned customers have higher average monthly charges than retained customers.

### 7.6 Senior Citizen Analysis

| Customer Group | Churn Rate |
|---|---:|
| Non-senior citizens | 23.61% |
| Senior citizens | 41.68% |

**Insight:** Senior citizen customers have a higher observed churn rate.

### 7.7 Partner Analysis

| Partner Status | Churn Rate |
|---|---:|
| No | 32.96% |
| Yes | 19.66% |

**Insight:** Customers without partners show a higher observed churn rate.

### 7.8 Dependents Analysis

| Dependents Status | Churn Rate |
|---|---:|
| No | 31.28% |
| Yes | 15.45% |

**Insight:** Customers without dependents show a higher observed churn rate.

### 7.9 Gender Analysis

| Gender | Churn Rate |
|---|---:|
| Female | 26.92% |
| Male | 26.16% |

**Insight:** Churn rates are relatively similar across genders.

## 8. Customer Lifetime Value Analysis

A simplified estimated lifetime revenue measure was calculated using:

**Estimated CLV = Monthly Charges × Tenure**

| Customer Status | Average Estimated CLV |
|---|---:|
| Retained | 2549.77 |
| Churned | 1531.61 |

**Insight:** Retained customers have higher average estimated lifetime revenue than churned customers.

**Note:** This is a simplified revenue estimate. It is not a predictive customer lifetime value model and does not represent actual profit.

## 9. Tenure-Based Cohort Analysis

Customers were grouped according to their tenure with the company to understand how churn varies across different stages of the customer relationship.

| Tenure Group | Retained (%) | Churned (%) |
|---|---:|---:|
| 0–12 Months | 52.56 | 47.44 |
| 13–24 Months | 71.29 | 28.71 |
| 25–48 Months | 79.61 | 20.39 |
| 49–60 Months | 85.58 | 14.42 |
| 61–72 Months | 93.39 | 6.61 |

### Key Observations

- Customers with 0–12 months of tenure have the highest churn rate of 47.44%.
- Customers with 61–72 months of tenure have the lowest churn rate of 6.61%.
- Churn rates decrease as customer tenure increases.
- Early-stage customers require more attention and retention support.

**Data Limitation:** The dataset does not contain customer signup dates. Therefore, traditional signup-month cohort retention analysis could not be performed. Tenure-based customer segmentation was used instead.

## 10. Data Visualizations

The following charts were created using Python:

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
11. Estimated customer lifetime value by churn status.
12. Customer churn rate by tenure group.

These visualizations help communicate important customer retention patterns.

## 11. Business Recommendations

Based on the analysis, the following recommendations are proposed:

### 1. Improve Early Customer Retention
Provide onboarding assistance, regular follow-ups, and engagement programs for customers during their first year.

### 2. Promote Long-Term Contracts
Encourage month-to-month customers to consider one-year or two-year plans through suitable benefits and incentives.

### 3. Investigate Fiber Optic Churn
Review service quality, pricing, and customer support concerns among fiber optic customers.

### 4. Improve Payment Experience
Investigate the reasons behind higher churn among electronic check users and promote convenient payment options.

### 5. Introduce Suitable Retention Offers
Develop appropriate customer support and retention programs for senior citizen customers.

### 6. Review Monthly Charges
Evaluate pricing concerns and provide suitable subscription plans based on customer requirements.

### 7. Strengthen Customer Loyalty
Introduce engagement and loyalty programs to improve long-term customer relationships.

These recommendations are based on observed associations in the dataset. They do not establish that any individual factor directly causes churn.

## 12. Conclusion

This project analyzed customer churn and retention patterns using the IBM Telco Customer Churn dataset.

The analysis identified important patterns related to contract type, internet service, payment methods, customer tenure, monthly charges, and customer demographics.

The overall customer churn rate is 26.54%, while the retention rate is 73.46%.

The tenure-based analysis revealed that customers in their first 12 months have the highest churn rate at 47.44%. This highlights the importance of early customer engagement and retention strategies.

The findings and recommendations can help businesses understand customer behavior, identify higher-risk customer segments, and make data-driven retention decisions.

## 13. Project Files

- `Future_Interns_Task_2_Customer_Churn_Analysis.ipynb` – Google Colab analysis notebook.
- `Cleaned_Telco_Churn.csv` – Cleaned customer dataset.
- `Task2_Final_Report.md` – Final project report.
- `README.md` – Project documentation.

## 14. GitHub Repository

**Repository:** https://github.com/Brunda-29/FUTURE_DS_02

---

**Internship:** Future Interns – Data Science & Analytics

**Task:** Task 2 – Customer Retention & Churn Analysis
