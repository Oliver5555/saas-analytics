# SaaS Analytics Dashboard (SQL, Power BI)

End-to-end SaaS analytics pipeline built using SQL Server and Power BI.

A data-driven analysis of SaaS growth, churn, and revenue dynamics.

---

## Description

This project simulates a real-world SaaS data environment using a multi-table dataset.  
The goal is to design a data pipeline and build a dashboard tracking key business metrics:

- Monthly Recurring Revenue (MRR)
- Churn rate
- Customer growth

---

## Dashboard Preview

![Dashboard](Images/dashboard.png)

## Key Insights

The dashboard highlights several important trends in the simulated SaaS business:

### 1. Strong MRR Growth Driven by Existing Customers

Monthly Recurring Revenue (MRR) shows significant growth over time.  
However, this growth is not primarily driven by new customer acquisition.

Instead, the increase appears to come from higher revenue per customer, suggesting:

- Upselling or plan upgrades
- Increased usage (e.g. more seats per account)
- Pricing effects

### 2. Customer Growth is Slowing Down

New customer acquisition remains relatively stable over time,  
but **net customer growth is declining and eventually becomes negative**.

This indicates that:

- The number of customers leaving (churn) is increasing
- Growth is becoming less sustainable

### 3. Rising Churn Signals Retention Risk

Churned customers increase significantly over time.

This may indicate:

- Decreasing customer satisfaction
- Product fit or pricing
- Pricing or retention challenges

### 4. Growth vs Retention Imbalance

The combination of:

- Increasing MRR
- Flat new customer growth
- Rising churn

indicates that the business is currently relying on **existing customers for revenue growth**,  
while **retention is weakening**.

If this trend continues, it may negatively impact future growth.

---

## Dataset

**RavenStack SaaS Subscription & Churn Analytics Dataset** (synthetic)  
[View on Kaggle](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset)

Tables:

- accounts
- subscriptions
- feature_usage
- support_tickets
- churn_events

---

## Tech Stack

- SQL Server Express (local database)
- SQL Server Management Studio (SSMS)
- Power BI (dashboard & reporting)

---

## Architecture

CSV Files -> SQL Server -> Power BI

---

## Setup

### 1. Install SQL Server

- [Download SQL Server Express](https://www.microsoft.com/da-dk/sql-server/sql-server-downloads)

### 2. Install SSMS

- [Download SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/install/install)

### 3. Connect to Database

- Server: `localhost\SQLEXPRESS`

---

## Data Loading

The dataset was loaded into SQL Server using a staging layer approach.

### Process

1. Raw CSV files were imported into staging tables (`stg_*`) using `BULK INSERT`
2. Data was cleaned and transformed (data types, null handling, booleans)
3. Cleaned data was inserted into final tables (`dim_*`, `fact_*`)

### Why staging tables?

Staging tables were used to handle:

- Boolean values stored as `True/False`
- Numeric values stored as strings (e.g. `4.0`)
- Missing or inconsistent values
- General data quality issues

This approach ensures controlled transformations and prevents load errors.

## Conclusion

This project demonstrates how combining SQL-based data modeling with Power BI dashboards  
can uncover key business insights.

Even in a simplified dataset, the analysis shows how:

- Revenue growth alone can be misleading
- Multiple KPIs must be analyzed together
- Data-driven insights can highlight potential business risks early

---

## Cloud Extension (Azure)

This project is implemented locally using SQL Server.

However, the same architecture can easily be extended to a cloud setup using Azure:

- Raw data stored in Azure Blob Storage (data lake)
- Data processing and modeling in Azure SQL / Microsoft Fabric
- Visualization in Power BI

This would enable scalability, automation, and real-time data pipelines.

## Future Improvements

- Introduce cohort analysis for deeper retention insights
- Integrate real-time data pipelines (e.g. Azure Data Factory / Fabric)
