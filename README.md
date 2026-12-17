# 📊 OTT Customer Churn Analysis

## 📌 Project Overview

This project focuses on analyzing customer churn for an OTT streaming platform to understand subscriber behavior, identify churn patterns, and discover factors associated with customer attrition.

Using Python, Pandas, SQL (SQLite), Matplotlib, and Seaborn, I performed data cleaning, feature engineering, exploratory data analysis, and data visualization to generate meaningful business insights.

The main objective is to understand why customers discontinue their subscriptions and identify opportunities to improve customer retention.

## 🎯 Project Objectives

- Calculate overall customer churn and retention rates.
- Analyze churn across different subscription plans.
- Understand customer subscription and cancellation patterns.
- Calculate Average Revenue Per User (ARPU).
- Estimate revenue at risk from churned subscribers.
- Analyze customer complaints and support escalations.
- Categorize subscribers into low, medium, and high churn-risk groups.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- SQL (SQLite)
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Import
- Imported customer, subscription, and customer support datasets.
- Connected and retrieved data using SQLite.

### 2. Data Cleaning
- Renamed and removed unnecessary columns.
- Handled missing values.
- Standardized categorical values.
- Converted date columns into appropriate datetime formats.

### 3. Feature Engineering
- Created a churn flag based on cancellation dates.
- Calculated customer complaint counts.
- Combined customer, subscription, and support datasets using JOIN operations.
- Created churn-risk categories using churn scores.

### 4. Exploratory Data Analysis
Analyzed:
- Overall churn and retention rates.
- Churn by subscription plan.
- Average revenue per user.
- Average customer tenure.
- Revenue at risk.
- Customer support escalations.
- Relationship between escalations and churn.

### 5. Data Visualization
Created visualizations using Matplotlib and Seaborn:
- Monthly churn trend.
- Churn rate by subscription plan.
- Churn rate by state.
- Correlation heatmap.
- Pair plots.
- Categorical comparison plots.

## 📈 Key Findings

| Metric | Result |
|---|---:|
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| ARPU | 18.85 |
| Average Tenure | 1,606 days |
| Escalation Rate | 19.05% |
| Average Complaints per User | 0.43 |
| Escalation vs Churn Correlation | 0.77 |

### Churn by Subscription Plan

| Subscription Plan | Churn Rate |
|---|---:|
| Basic | 60.00% |
| Premium | 14.29% |
| Standard | 22.22% |

*Note: These results are based on the dataset used in this project.*

## 💡 Business Insights

- The Basic subscription plan shows the highest churn rate among the analyzed plans.
- Customer support escalations show a positive correlation with churn.
- Identifying high-risk subscribers can help prioritize customer retention efforts.
- Targeted offers and improved customer support may help reduce subscriber attrition.

## 🚀 Project Outcome

This project demonstrates practical skills in Python-based data analysis, SQL database handling, data cleaning, feature engineering, exploratory data analysis, and visualization.

It highlights how customer data can be transformed into actionable insights to understand subscriber attrition and support better business decisions.
