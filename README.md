[English](README.md) | [Українська](README.uk.md)

# E-commerce Sales Analysis

SQL • Google BigQuery • Python • Pandas • NumPy • SciPy • Matplotlib • Seaborn • Tableau Public • Google Colab • Data Cleaning • EDA • Statistical Analysis • Data Visualization

### Dashboard Preview

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/E-commerceSalesAnalysis_17955444965860/E-commerceSalesAnalysisOverview#1)

![General Overview](screenshots/dashboard_overview.png)

![Customer & Traffic Insights](screenshots/customer_traffic_insights.png)

## 📌 About the Project

This project focuses on analyzing e-commerce data to explore user behavior, session characteristics, orders, and product sales.

The goal is to identify patterns in the data, evaluate key business metrics, and draw conclusions that can support product and business decision-making.

## 📌 Google Colab

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1y-Fn-b38Kwk5P0Um9_o6Gt7tDhoKv2tH?usp=sharing)

## 📌 Data Source

The data was obtained from an e-commerce database in Google BigQuery.

Six tables were used to build the analytical dataset: `session`, `session_params`, `order`, `product`, `account_session`, and `account`.

## 📌 Project Workflow

### 1. Data Extraction and Integration

- Connecting Python to Google BigQuery.
- Exploring the structure of the six source tables and identifying the keys required for joining them.
- Joining tables using SQL and `LEFT JOIN`.
- Building the final dataset based on the session table while preserving all sessions, including those without orders.
- Loading the result into a Pandas DataFrame (349,545 rows, 20 columns).

### 2. Data Quality Checks and Preparation

- Analyzing missing values and identifying the reasons behind them.
- Checking for complete duplicate rows.
- Checking and correcting data types.
- Validating text values and logical consistency across the data.
- Preserving expected missing values without unjustified deletion or imputation.

### 3. Exploratory Data Analysis and Session & Sales Analysis

- Exploring trends in website traffic, the number of sales, and revenue.
- Analyzing weekly patterns and the relationship between the number of sessions and sales using Spearman's rank correlation.
- Comparing metrics across acquisition channels and device types.
- Using descriptive statistics and the IQR method to identify potential outliers.
- Creating line charts, bar charts, and scatter plots.

### 4. Product, Category, and Geographic Sales Analysis

- Identifying the most popular products and categories by sales volume and revenue.
- Exploring the contribution of product categories to total revenue and the relationship between average price and revenue.
- Comparing sales and conversion rates across countries and continents.
- Analyzing relationships between daily sales across product categories and continents using Spearman's rank correlation and the Holm correction for multiple comparisons, with prior distribution normality checks using the Shapiro–Wilk test.
- Creating heatmaps to compare sales and revenue across product categories and countries.

### 5. Traffic Sources, Accounts, and Newsletter Analysis

- Evaluating the contribution of different acquisition channels and traffic types to purchases and revenue.
- Exploring sales metrics based on whether a session was linked to an account and the newsletter subscription status.
- Comparing user groups using statistical tests: the two-proportion Z-test, the Friedman test, and the Wilcoxon test.
- Testing the statistical significance of results and applying the Holm correction for multiple comparisons.
- Creating heatmaps and line charts to compare metrics across groups.

## 📌 Results

- **Traffic and Sales:** Weekly demand patterns were identified, along with a very strong positive relationship between daily session volume and sales (ρ = 0.9495).
- **Products and Categories:** Three categories — Sofas & armchairs, Chairs, and Beds — account for 60.86% of total revenue. However, the best-selling categories by quantity are not necessarily the leaders in revenue.
- **Geographic Sales Distribution:** The United States accounts for approximately 43.6% of total revenue. Among countries with a sufficient number of sessions, Finland and Pakistan had the highest conversion rates.
- **Acquisition Channels:** Organic Search generates the largest share of sales and revenue, while a significant share of revenue comes from traffic with an undefined source.
- **Devices:** Desktop and Mobile devices together account for 97.85% of all purchases.
- **Accounts and Newsletter:** No statistically significant differences in conversion rates were found between newsletter subscribers and non-subscribers, or between sessions linked to accounts and those without linked accounts.
- **Business Recommendations:** Based on the analysis, practical recommendations were developed to improve e-commerce business performance. They cover developing effective acquisition channels and improving traffic source tracking, planning marketing activities according to demand patterns, and managing the product assortment based on product popularity and revenue contribution. The recommendations also address geographic differences among customers, the convenience of the checkout process across devices, the option to purchase without mandatory registration, and the evaluation of email marketing effectiveness.

## 📌 Dashboard

An interactive dashboard was created in Tableau Public to visualize the analysis results. It consists of two pages:

**1. E-commerce Sales Analysis | Overview**

A general overview of the e-commerce store's performance:

- Key metrics: number of sessions, revenue, products sold, and conversion rate.
- Trends in sessions and revenue over time.
- Revenue distribution by product category and country.

**2. E-commerce Sales Analysis | Customer & Traffic Insights**

A more detailed analysis of customers and traffic sources:

- Revenue and conversion rates by traffic channel and device type.
- Account distribution by email verification status and newsletter subscription.
- Geographic analysis by continent.
- Revenue comparison across product categories and countries.

The dashboard includes interactive filters that allow users to explore the data across different dimensions.

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/E-commerceSalesAnalysis_17955444965860/E-commerceSalesAnalysisOverview#1)
