# Customer Retention & Churn Analysis

## 📌 Project Overview

Customer retention is a critical factor in business growth and long-term profitability. Understanding why customers discontinue a service helps businesses identify retention challenges, improve customer experience, and develop effective strategies to reduce churn.

This project focuses on analysing customer churn patterns using the IBM Telco Customer Churn Dataset. The analysis explores customer demographics, subscription details, contract types, payment methods, service usage, monthly charges, and customer tenure to identify factors associated with customer churn and retention.

Python was used for data cleaning, exploratory data analysis (EDA), and insight generation, while Power BI Desktop was used to develop an interactive dashboard for visualizing key performance indicators and customer churn patterns.

The project concludes with data-driven business recommendations to support customer retention strategies and informed decision-making.

## 🎯 Project Objectives

Analyse overall customer churn and retention rates.

Identify customer segments with high churn rates.

Examine the relationship between contract types, payment methods, and churn.

Analyse customer tenure and lifetime trends.

Understand how additional services are associated with customer retention.

Evaluate monthly charges and revenue implications of customer churn.

Develop actionable business recommendations to improve customer retention.

Build an interactive Power BI dashboard to communicate key findings.

## 🛠️ Tools & Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**
- **Microsoft Power BI**

## 📂 Dataset
Dataset: IBM Telco Customer Churn Dataset

Source: Kaggle – Telco Customer Churn

The dataset contains customer information from a telecommunications company, including demographics, subscribed services, contract details, payment methods, tenure, monthly charges, total charges, and churn status.
Dataset Details:

- Total Records: 7,043
- Original Attributes: 21
- Missing Values After Cleaning: 0
- Duplicate Records: 0

## ⚙️ Project Workflow
1. Data Collection: Obtained the IBM Telco Customer Churn dataset from Kaggle, imported it into Python using Pandas, and examined its structure and attributes.
2. Data Cleaning & Preprocessing: Checked missing values and duplicates, converted TotalCharges into numeric format, handled 11 whitespace-only values, created tenure groups, and engineered categorical and binary churn features.
3. Exploratory Data Analysis (EDA): Analyzed overall churn and retention rates, contract types, payment methods, internet services, additional services, customer tenure, and monthly charges.
4. Business Insights & Analysis: Identified high-churn customer segments, examined retention patterns and customer lifetime trends, evaluated financial implications, and developed actionable business recommendations.
5. Dashboard Development: Created an interactive Power BI dashboard with DAX measures, KPI cards, churn analysis charts, and slicers for customer segmentation.

## 📈 Key Business Insights
- Overall Churn Rate: 26.54% of customers discontinued the service, while 73.46% remained customers.
- Highest Churn by Contract: Month-to-month customers, with a churn rate of 42.71%.
- Highest Churn by Tenure: Customers with 0–12 months of tenure, with a churn rate of 47.44%.
- Highest Churn by Internet Service: Fiber optic customers, with a churn rate of 41.89%.
- Highest Churn by Payment Method: Electronic check users, with a churn rate of 45.29%.
- Retention-Associated Services: Customers with Online Security and Tech Support had lower churn rates of 14.61% and 15.17%, respectively.
- Average Customer Tenure: Retained customers had an average tenure of 37.57 months, compared with 17.98 months for churned customers.
- Monthly Charges: Churned customers had higher average monthly charges ($74.44) than retained customers ($61.27).
- Monthly Charges Associated with Churned Customers: Approximately $139,130.85.

## 📊 Power BI Dashboard

An interactive dashboard was developed using Microsoft Power BI Desktop to present customer churn patterns and retention insights.

Key Dashboard Features:

- Total Customer Count
- Customer Churn Rate
- Customer Retention Rate
- Average Churned Customer Tenure
- Customer Churn Distribution
- Churn Rate by Contract Type
- Churn Rate by Tenure Group
- Churn Rate by Payment Method
- Churn Rate by Internet Service
- Churn Rate by Online Security
- Interactive slicers for customer segmentation

## 🏁 Conclusion

The Customer Retention & Churn Analysis identified important patterns in customer behaviour and highlighted key segments associated with higher churn.

The analysis revealed that early-tenure customers, month-to-month subscribers, fiber optic users, and electronic check users represent important areas for retention-focused investigation.

It also identified associations between longer customer tenure, additional service adoption, automatic payment methods, and lower churn rates.

By combining Python-based exploratory data analysis with an interactive Power BI dashboard, this project demonstrates how customer data can be transformed into meaningful business insights and practical retention strategies.

The ultimate goal is to help businesses move beyond identifying churn and make informed decisions that improve customer experience, strengthen loyalty, and support long-term customer retention.

## 👩‍💻 Author

**Usha K**
