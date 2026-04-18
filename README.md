# Telco Churn Customer Retention & Revenue Risk Analysis
SQL + Power BI Project | Customer Churn Analysis | From Raw Data to Business Retention Strategy

### Table of Contents
- [Project Overview](#project-overview)
- [Tools & Technologies](#tools--technologies)
- [Dataset Overview](#dataset-overview)
- [Data Cleaning](#data-cleaning)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Power BI Dashboard](#power-bi-dashboard)
- [Key Metrics](#key-metrics)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Dataset Source](#dataset-source)

### Project Overview
* This project analyses telecom customer data to uncover patterns in customer churn, retention, and revenue risk.
 The goal is to:
> - Identify key drivers of customer churn
> - Analyse revenue loss due to churn
> - Segment high-risk and high-value customers
> - Support data-driven retention strategies

### Tools & Technologies
SQL – Data extraction, transformation, and analysis
Power BI – Dashboard creation and data storytelling

### Dataset Overview
* The dataset contains telecom customer information such as:
> - Customer ID
> - Contract Type (Month-to-month, One year, Two year)
> - Internet Service (DSL, Fiber optic, None)
> - Tenure (Customer lifespan)
> - Payment Method
> - Monthly Charges
> - Churn Status (Yes/No)
> - Churn Category & Reason
> - Total Customers: 7,043

### Data Cleaning
- Key cleaning steps performed:
> - Removed duplicate records
> - Handled missing/null values
> - Standardised categorical values (e.g., contract type, payment method)
> - Created calculated fields:
  1. Churn Rate %
  2. Revenue Lost
  3. Customer Segments (High risk, Low risk)
> - Ensured consistent formats for dates and numeric values

### Exploratory Data Analysis
1. Total Customers,Church Churned & Churn Rate
```SQL
SELECT 
    COUNT(*) AS total_customers,
    SUM(CASE WHEN `Churn Label` = 'Yes' THEN 1 ELSE 0 END) AS churned_customers,
    ROUND(
        100.0 * SUM(CASE WHEN `Churn Label` = 'Yes' THEN 1 ELSE 0 END) / COUNT(*), 
        2
    ) AS churn_rate_percentage
FROM datasta.telco_customer_churn;
```
2. Churn by Contract Type
```SQL
SELECT 
    contract,
    COUNT(*) AS total_customers,
    SUM(churn = 'Yes') AS churned
FROM datasta.telco_customer_churn;
GROUP BY contract
ORDER BY churned DESC;
```
3. Churn by contract type
```SQL
SELECT
    `Contract`,
    COUNT(*)                                         AS total,
    SUM(`Churn Value`)                               AS churned,
    ROUND(SUM(`Churn Value`) * 100.0 / COUNT(*), 2)  AS churn_rate_pct,
    ROUND(AVG(`Monthly Charges`), 2)                 AS avg_monthly_charges
FROM datasta.telco_customer_churn
GROUP BY `Contract`
ORDER BY churn_rate_pct DESC;
```
4. Churn by payment method
```SQL
SELECT
    `Payment Method`,
    COUNT(*)                                               AS total,
    SUM(`Churn Value`)                                     AS churned,
    ROUND(SUM(`Churn Value`) * 100.0 / COUNT(*), 2)       AS churn_rate_pct
FROM datasta.telco_customer_churn
GROUP BY `Payment Method`
ORDER BY churn_rate_pct DESC;
```
5. Churn by internet service type
```SQL
SELECT
    `Internet Service`,
    COUNT(*)                                               AS total,
    SUM(`Churn Value`)                                     AS churned,
    ROUND(SUM(`Churn Value`) * 100.0 / COUNT(*), 2)       AS churn_rate_pct
FROM datasta.telco_customer_churn
GROUP BY `Internet Service`
ORDER BY churn_rate_pct DESC;
```
6. Churn by Payment Method
```SQL
SELECT
    `Payment Method`,
    COUNT(*)                                               AS total,
    SUM(`Churn Value`)                                     AS churned,
    ROUND(SUM(`Churn Value`) * 100.0 / COUNT(*), 2)       AS churn_rate_pct
FROM datasta.telco_customer_churn
GROUP BY `Payment Method`
ORDER BY churn_rate_pct DESC;
```
7. Number of services subscribed per customer vs churn
```SQL
SELECT
    service_count,
    COUNT(*)                                               AS total,
    SUM(`Churn Value`)                                     AS churned,
    ROUND(SUM(`Churn Value`) * 100.0 / COUNT(*), 2)       AS churn_rate_pct
FROM (
    SELECT
        `Churn Value`,
        (
            (CASE WHEN `Phone Service`     = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Multiple Lines`    = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Internet Service` != 'No'  THEN 1 ELSE 0 END) +
            (CASE WHEN `Online Security`   = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Online Backup`     = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Device Protection` = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Tech Support`      = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Streaming TV`      = 'Yes' THEN 1 ELSE 0 END) +
            (CASE WHEN `Streaming Movies`  = 'Yes' THEN 1 ELSE 0 END)
        ) AS service_count
    FROM datasta.telco_customer_churn
) sub
GROUP BY service_count
ORDER BY service_count;
```

### Power BI Dashboard
The dashboard provides an interactive view of customer churn and revenue impact:
KPIs (Top Section):
> - Total Customers: 7,043
> - Customers Churned: 1,869
> - Churn Rate: 26.5%
> - Monthly Revenue Lost: 139K
> - Avg Churn Score: 58.7
Filters:
> - Contract Type
> - Internet Service
> - Tenure Group
Visuals:
1. Churn Rate by Contract Type
2. Churn Rate by Customer Tenure
3. Churn by Category (Donut Chart)
4. Churn Rate by Gender
5. Churn by Internet Service
6. Churn by Payment Method
7. Revenue & CLTV Risk Overview
8. Retention Segmentation Table
<img width="1208" height="681" alt="Telco_dashboard 1" src="https://github.com/user-attachments/assets/8a1cb60e-88fb-427a-b44e-22865223a30b" />
<img width="1204" height="656" alt="Telco_dashboard 2" src="https://github.com/user-attachments/assets/8f5ff166-99dc-4af5-8729-1a3b8bf4c8b0" />

### Key Metrics
- Total Customers: 7,043
- Churned Customers: 1,869
- Churn Rate: 26.5% (High)
- Monthly Revenue Lost: 139K
- Total Monthly Revenue: 456.12K
- Revenue Retained: 316.99K (69.5%)
- CLTV at Risk: $7.8M
- Priority Customers: 1,192

### Key Insights
1. Month-to-month contracts drive churn
> - Highest churn (1.3K+) comes from flexible contracts
> - Long-term contracts significantly reduce churn
2. New customers are most at risk
> - 0–12 months tenure shows the highest churn rate (~47%)
> - Early-stage engagement is critical
3. Fiber optic users churn the most
> - Indicates possible service dissatisfaction or pricing issues
4. Electronic check users have highest churn
> - Suggests lower commitment or friction in payment experience
5. High-value customers are at risk
> - $7.8M CLTV is exposed
> - 1,192 customers are both high-risk and high-value
6. Competitor & pricing issues are key drivers
> - Competitor offers and high charges are major churn reasons

### Recommendations
1. Promote long-term contracts
> - Offer incentives for yearly or 2-year plans
2. Improve onboarding for new customers
> - Focus on first 90 days retention strategy
3. Fix fiber service experience
> - Investigate service quality and pricing concerns
4. Target high-risk, high-value customers
> - Personalised retention campaigns
> - Loyalty rewards and discounts
5. Optimise pricing strategy
> - Review competitors’ pricing and adjust accordingly
6. Improve payment experience
> - Encourage auto-pay and seamless payment options

### Dataset Source
<img width="1915" height="853" alt="Dataset_Sreenshot" src="https://github.com/user-attachments/assets/504b99ff-686e-4440-bad6-3c3978010168" />

[Download Here](https://docs.google.com/spreadsheets/d/1fBSFZN0q1b1pRtULtbgDewJr7dFwiGclPhLsaEKcLWc/edit?usp=sharing)
