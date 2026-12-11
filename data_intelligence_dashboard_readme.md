# Data Intelligence Dashboard (Excel Project)

An end-to-end retail sales analysis and interactive business intelligence workbook built in Microsoft Excel. The project transforms 250 raw sales transactions across 50 customers and 10 products into dynamic summaries, customer tier segmentation, scenario modeling, linear regression forecasting, and an interactive executive dashboard.

## Project Overview

- **Dataset Size:** 250 transactions (`Raw Data` sheet)
- **Date Range:** April 11, 2024 to April 11, 2025 (12 months)
- **Active Customers:** 50 unique customers across 5 regions (`Central`, `East`, `North`, `South`, `West`)
- **Product Catalog:** 10 products spanning 3 categories (`Electronics`, `Furniture`, `Appliances`)
- **File:** `PR_Final_Project_Data_Intelligence_Dashboard_v2.xlsx`

## Workbook Structure

| Sheet Name | Purpose & Functionality |
| :--- | :--- |
| **Raw Data** | Source dataset containing 250 order records with 14 fields (`Transaction_ID`, `Date`, `Customer_ID`, `Customer_Name`, `Product_ID`, `Product_Name`, `Category`, `Quantity`, `Unit_Price`, `Payment_Method`, `Region`, `Customer_Segment`, `Customer_Since`, `Total_Amount`). |
| **Analysis** | Core KPI calculations and breakdowns by product, category, region, and monthly trend using `SUM`, `COUNTA`, `COUNTIF`, `MIN`, and `MAX`. |
| **Customers** | Customer-level aggregation (`SUMIF`, `COUNTIF`, `MAXIFS`), tie-broken ranking (`RANK` + `COUNTIF`), string formatting (`LEFT`, `MID`, `FIND`, `UPPER`), and dynamic tier classification (`High-Value`, `Mid-Value`, `Low-Value`). |
| **List Compare** | Compares the Top 15 customers by total spend against the Top 15 customers by order frequency using `INDEX`/`MATCH` and `COUNTIF`, alongside repeat customer rate metrics. |
| **Dates and Filter** | Demonstrates date/time functions (`TODAY`, `NOW`, `DATEDIF`, `EOMONTH`), customer tenure calculations, iterative calculation timestamps, and a dynamic `FILTER` lookup for viewing all orders of a selected customer. |
| **What If** | Revenue and profit sensitivity model configured for Excel Scenario Manager and Goal Seek (calculating required volume growth to achieve a 20% revenue uplift). |
| **Regression** | Simple linear regression of monthly revenue against month number across 11 complete months (May 2024 – March 2025) replicating the Data Analysis ToolPak output (`RSQ`, `STEYX`, ANOVA, and coefficients). |
| **Visualizations** | Dedicated chart sheet displaying Revenue by Product, Monthly Revenue, Revenue Share by Category, and Revenue by Region. |
| **Dashboard** | Interactive executive dashboard with dynamic filters for `Region`, `Category`, and date range (`From` / `To`) powered by `SUMIFS` and `COUNTIFS`, paired with KPI cards and summary charts. |
| **Final Report** | Formatted executive summary covering headline metrics, top customers, top products, regional performance, key analytical takeaways, and business recommendations. |

## Key Analytical Findings

- **Overall Performance:** Total revenue reached 229,192.47 across 250 orders (753 total units sold), yielding an average order value (AOV) of 916.77.
- **Category & Product Leaders:** `Electronics` generates 74.9% of total revenue (171,756.05), led by `Laptop` (67,499.25) and `Smartphone` (67,199.04). `Bookshelf` is the most frequently ordered item (35 orders, 102 units sold).
- **Regional Performance:** `East` leads all regions with 61,388.36 in revenue (26.8% share) and the highest AOV (1,252.82), while `South` trails at 36,398.75 (15.9% share).
- **Customer Retention & Concentration:** 94% of customers (47 out of 50) are repeat buyers. The 10 `High-Value` customers account for 41.0% of total revenue (93,867.66), led by Mark Carter (15,659.65 across 12 orders). Additionally, 10 of the top 15 spenders also rank among the top 15 most frequent buyers.
- **Trend & Regression:** Monthly revenue peaks in January 2025 (25,799.15) and December 2024 (23,039.30). Linear regression across complete months shows a slight upward slope of +338.35/month with an R-Square of 0.076, indicating seasonal variation rather than a linear trend.

## Excel Functions & Features Used

- **Lookup & Dynamic Arrays:** `INDEX`, `MATCH`, `FILTER`
- **Conditional Aggregation & Ranking:** `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`, `MAXIFS`, `RANK`
- **Date & Text Manipulation:** `TODAY`, `NOW`, `DATEDIF`, `EOMONTH`, `TEXT`, `LEFT`, `MID`, `RIGHT`, `FIND`, `UPPER`
- **Statistical & Financial Modeling:** `RSQ`, `STEYX`, `SQRT`, Scenario Manager, Goal Seek
- **Dashboarding:** Named ranges (`Amount`, `TxnID`, `TxnDate`, `CustID`, `Qty`, `Region`, `Category`), dynamic KPI cards, and embedded Excel charts

## How to Use

1. Download `PR_Final_Project_Data_Intelligence_Dashboard_v2.xlsx` and open it in Microsoft Excel (Excel 2021 or Microsoft 365 recommended for `FILTER` and `MAXIFS` support).
2. Navigate to the **Dashboard** sheet and modify the filter inputs (`Region`, `Category`, `From`, `To`) to dynamically update KPIs and charts.
3. Use the **Dates and Filter** sheet to select any customer name and view their complete transaction history.
4. Explore the **What If** sheet via `Data > What-If Analysis > Scenario Manager` or `Goal Seek` to test revenue and margin scenarios.