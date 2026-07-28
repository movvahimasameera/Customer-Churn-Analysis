# 📊 Power BI Project: Customer Churn Analysis

## Overview
This project is an end-to-end **Power BI dashboard** built on a telecom customer dataset to analyze and visualize **customer churn behavior**. It explores customer demographics, service subscriptions, contract & billing patterns, and the key drivers behind churn — turning raw data into actionable business insights through interactive reports.

This project was completed as part of the **Innomatics Research Labs** Power BI learning track.

## 📁 Repository Contents
| File | Description |
|---|---|
| `customer_analysis.pbix` | Power BI report file containing the full data model, DAX measures, and 4 interactive report pages |
| `customer_churn_analysis_pdf.pdf` | Project brief with data dictionary and guiding analysis questions |

## 🗂️ Dataset
The dataset contains one row per customer with the following fields:

| Column | Description |
|---|---|
| `customerID` | Unique identifier for each customer |
| `gender` | Male or Female |
| `SeniorCitizen` | 1 = Yes, 0 = No |
| `Partner` | Whether the customer has a partner |
| `Dependents` | Whether the customer has dependents |
| `tenure` | Number of months the customer has stayed with the company |
| `PhoneService` | Whether the customer has phone service |
| `MultipleLines` | Whether the customer has multiple phone lines |
| `InternetService` | DSL, Fiber optic, or No |
| `OnlineSecurity` | Online security subscription |
| `OnlineBackup` | Online backup subscription |
| `DeviceProtection` | Device protection service |
| `TechSupport` | Technical support service |
| `StreamingTV` | TV streaming service |
| `StreamingMovies` | Movie streaming service |
| `Contract` | Month-to-month, One year, or Two year |
| `PaperlessBilling` | Yes or No |
| `PaymentMethod` | Method used for payment |
| `MonthlyCharges` | Monthly fee charged |
| `TotalCharges` | Total charges to date |
| `Churn` | Whether the customer has churned (Yes/No) |

## 📑 Report Pages

### 1. Customer Demographics Analysis
Explores who the customers are and how demographics relate to churn.
- Gender split (donut chart), senior citizen churn comparison, tenure segmentation
- Churn rate by tenure segment, monthly charges vs. tenure by gender (scatter chart)
- KPI cards for total customers, churned customers, churn rate, avg. monthly charges, avg. tenure
- Interactive slicers for gender and contract type

**Visuals used:** cards, donut chart, clustered column chart, scatter chart, line/stacked column combo chart, slicers

### 2. Service Subscription Analysis
Examines how subscribed services relate to customer churn.
- Phone service adoption, churn rate by internet service type (DSL / Fiber / None)
- Most common add-on services among churned customers
- Service usage vs. churn behavior, with filters for gender, senior citizen status, internet service type, and contract type

**Visuals used:** cards, pie chart, pivot table, clustered column chart, clustered bar chart, slicers

### 3. Contract & Billing Insights
Analyzes how contract type and billing method influence churn.
- Churn rate by contract type and payment method
- Average total/monthly charges by contract and payment method
- Paperless billing vs. churn relationship, tenure distribution by contract type
- KPI cards for avg. monthly/total charges, churn rate, and total churned customers

**Visuals used:** cards, ribbon chart, 100% stacked bar chart, funnel chart, clustered bar chart, bar chart, slicers

### 4. Churn Prediction & Key Drivers
Surfaces the strongest predictors of churn and quantifies its business impact.
- Overall churn rate, AI-powered key drivers of churn, revenue impact (retained vs. lost customers)
- Churn risk score distribution (gauge), decomposition tree to drill into high-churn segments
- Waterfall chart showing revenue/customer movement

**Visuals used:** key drivers visual, decomposition tree, gauge, waterfall chart, clustered column chart

## 🎯 Key Business Questions Answered
- What is the overall churn rate, and which customer segments are most at risk?
- How do tenure, contract type, and payment method influence churn?
- Which services and service combinations are associated with higher/lower churn?
- What is the revenue impact of churned vs. retained customers?
- Which factors most strongly predict customer churn?

## 🛠️ Tools & Techniques Used
- **Power BI Desktop** – data modeling, DAX measures, report design
- **Interactive visuals** – cards, bar/column/line charts, scatter plots, donut/pie charts, funnel chart, ribbon chart, 100% stacked bar chart, waterfall chart, pivot table, gauge
- **AI visuals** – Key Influencers and Decomposition Tree for churn driver analysis
- **Slicers** – gender, senior citizen status, contract type, payment method, internet service type
- **Page navigation** – custom in-report navigation across all four analysis pages

## ▶️ How to Use
1. Download `customer_analysis.pbix`.
2. Open it in **Power BI Desktop** (free download from Microsoft).
3. Use the slicers and navigation buttons on each page to filter and explore the data interactively.
4. Hover over visuals for tooltips, and use the Key Influencers / Decomposition Tree visuals on the "Churn Prediction & Key Drivers" page to drill into specific churn segments.

## 📌 Notes
- This is a project-based learning exercise built for practicing Power BI data storytelling and dashboard design.
- Insights and visuals go beyond the base questions provided in the project brief, with additional cards, slicers, and AI-driven visuals added for deeper exploration.
