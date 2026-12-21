# Marketplace Performance Analysis

## Project Overview
This project analyzes marketplace performance across Amazon, Flipkart, and Nykaa for the years 2024–2025. The goal is to compare sales performance, revenue, order trends, product categories, and customer purchasing patterns.

The project uses Python, PostgreSQL, and Power BI to perform data exploration, SQL analysis, and interactive dashboard reporting.

## 📂 Dataset

This project uses a simulated dataset containing
50,000 marketplace orders from 2024–2025.

[Download Dataset (CSV)](Dataset/marketplace_performance_simulated_50000_orders_2024_2025.csv)

## Project Objectives
- Compare revenue and sales performance across marketplaces.
- Analyze monthly and yearly revenue trends.
- Identify top-performing product categories.
- Evaluate order status, cancellation, and return rates.
- Analyze regional revenue and payment methods.

## Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib
- **Database:** PostgreSQL
- **Visualization:** Microsoft Power BI
- **Dataset:** Simulated marketplace order data

## Dataset
- 50,000 simulated orders
- Three marketplaces: Amazon, Flipkart, and Nykaa
- Data period: 2024–2025

## Dashboard Pages

### 1. Executive Overview
- Total Revenue
- Total Orders
- Total Units Sold
- Monthly Revenue Trend
- Revenue by Marketplace

### 2. Sales & Category Analysis
- Total Revenue by Category
- Revenue Contribution by Category
- Year-wise Revenue Comparison
- Category Revenue by Marketplace
- Units Sold by Marketplace

### 3. Order & Customer Analysis
- Order Status by Marketplace
- Cancellation Rate by Marketplace
- Return Rate by Marketplace
- Region-wise Revenue
- Orders by Payment Method

## Key Business Insights
- Amazon contributed the highest share of total revenue.
- Flipkart was the second-largest contributor.
- Nykaa had a comparatively smaller revenue contribution.
- Electronics was the leading revenue-generating category.
- Marketplace performance was compared across 2024 and 2025.

## Project Files
- `Dataset/` – Marketplace dataset
- `01_Data_Exploration.ipynb` – Python data exploration
- `01_Create_Table.sql` – SQL table creation
- `Marketplace_Analysis_Queries.sql` – SQL analysis queries
- `MARKETPLACE PERFORMANCE ANALYSIS.pbix` – Power BI dashboard

## Conclusion
This project demonstrates an end-to-end data analytics workflow, from dataset exploration and SQL querying to interactive dashboard development. It provides insights into marketplace performance and supports data-driven business decisions.

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](Executive%20Overview.png)

### 2. Order & Customer Analysis
![Order & Customer Analysis](Order%20%26%20Customer%20Analysis.png)

### 3. Sales & Category Analysis
![Sales & Category Analysis](Sales%20%26%20Category%20Analysis.png)
