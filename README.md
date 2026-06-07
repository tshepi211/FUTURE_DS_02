#  Task 2– Customer Churn & Retention Analysis

## Project Overview

This project analyzes customer subscription data to understand customer churn behavior, identify retention trends, and recommend strategies to improve customer retention.

Customer churn is a critical business metric because losing customers directly impacts revenue, growth, and long-term profitability. The objective of this analysis was to identify which customer groups are most likely to leave, understand factors contributing to churn, and provide actionable recommendations to improve customer retention.

The dataset contains customer demographic information, subscription details, service usage patterns, and churn outcomes from the WA_Fn-UseC_-Telco-Customer-Churn 1 dataset.

---

## Data Cleaning

The following data preparation steps were performed:

* Checked for duplicate customer records.
* Reviewed all columns for missing values.
* Converted TotalCharges to a numeric format.
* Removed 11 records with missing TotalCharges values.
* Verified consistency of categorical variables.
* Added a TenureGroup column for better comparision.
* Structured the dataset for Pivot Table and dashboard analysis.

The dataset was generally clean and required minimal preprocessing.

---

## Churn Overview

### Key Metrics

* Total Customers: 7,032
* Churned Customers: 1,869
* Active Customers: 5,174
* Overall Churn Rate: 26.58%

### Insight

The company experiences a churn rate of approximately 26.58%, meaning more than one in four customers discontinue their service. This represents a significant challenge for long-term customer retention and revenue stability.

---

## Contract Type Analysis

### Objective

Identify whether contract length influences customer retention.

### Findings

Contract type showed one of the strongest relationships with customer churn.

* Month-to-month customers had the highest churn rate.
* One-year contract customers showed substantially lower churn.
* Two-year contract customers demonstrated the strongest retention.

### Insight

Customers with longer contractual commitments are significantly more likely to remain active. Month-to-month customers represent the highest-risk segment.

### Recommendation

Encourage customers to transition from month-to-month contracts to longer-term agreements through discounts, loyalty rewards, and promotional offers.

---

## Internet Service Analysis

### Objective

Determine whether internet service type influences churn behavior.

### Findings

Customer churn varied significantly across internet service categories.

* Fiber optic customers experienced the highest churn rates.
* DSL customers showed lower churn rates.
* Customers without internet services had the lowest churn rates.

### Insight

The high churn rate among fiber optic customers suggests potential concerns regarding issues that can result in slow processes, penalties, and incorrect customer disconnections pricing, as well as service quality, customer expectations, or competitor offerings.

### Recommendation

Conduct further investigation into fiber optic customer satisfaction and develop targeted retention strategies for this segment.

---

## Customer Lifetime Analysis

### Objective

Understand how customer tenure affects churn.

### Findings

Customers who churned generally had much shorter tenures compared to retained customers.

The highest churn rates were observed among customers in their first year of service.

### Insight

The early stages of the customer lifecycle represent the highest-risk period for churn. Customers who remain beyond their initial months are significantly more likely to stay long-term.

### Recommendation

Implement onboarding programs, engagement campaigns, and proactive customer support initiatives during the first year of service.

---

## Customer Segment Analysis

### Senior Citizen Analysis

Customer age group showed a noticeable impact on retention.

### Findings

* Senior citizens exhibited higher churn rates than non-senior customers.

### Insight

Senior customers may face unique challenges related to pricing, technology adoption, service complexity, or support accessibility since they may not be able to use the internet.

### Recommendation

Develop customer support initiatives specifically tailored to senior customers, including simplified communication and personalized assistance.

---

## Retention Drivers

The analysis identified several factors associated with stronger customer retention:

* Longer contract commitments.
* Extended customer tenure.
* Lower-risk service categories.
* Stable customer engagement over time.

These factors indicate that customer loyalty increases as relationships with the company mature.

---

## Key Churn Drivers

The primary factors associated with customer churn include:

1. Month-to-month contract arrangements.
2. Short customer tenure.
3. Fiber optic service subscriptions.
4. Senior citizen customer segments.

These groups represent the highest-priority areas for retention improvement.

---

## Business Recommendations

### 1. Promote Long-Term Contracts

Offer incentives that encourage customers to commit to one-year and two-year plans.

### 2. Improve New Customer Retention

Strengthen onboarding and engagement efforts during the first year of service.

### 3. Investigate Fiber Customer Churn

Identify service, pricing, or satisfaction issues affecting fiber optic subscribers.

### 4. Develop Senior Customer Support Programs

Provide targeted support resources designed for older customer segments.

### 5. Implement Early Churn Detection

Use customer tenure and contract type data to identify at-risk customers before they leave.

---

## Conclusion

The analysis revealed that customer churn is strongly influenced by contract length, customer tenure, internet service type, and demographic characteristics. Customers on longer-term contracts and those with extended tenures demonstrate significantly higher retention levels.

By focusing on early customer engagement, contract conversion strategies, and targeted support for high-risk customer segments, the company can reduce churn, improve customer satisfaction, and increase long-term revenue growth.
