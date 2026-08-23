#  Supply Chain Performance Analytics Dashboard     

An end-to-end **Business Intelligence project** built using **Power BI** and **Power Query** to analyze supply chain operations, delivery performance, product profitability, and regional sales trends using the **DataCo Global Supply Chain Dataset**.

The dashboard enables business stakeholders to monitor KPIs, identify operational bottlenecks, uncover profit opportunities, and make data-driven decisions through interactive visualizations.

---

#  Table of Contents

- Overview
- Tech Stack
- Dataset
- Data Preparation
- Dashboard Pages
- Key Business Insights

---

# Overview

## Business Problem

Supply chain organizations often struggle with:

* Increasing late deliveries affecting customer satisfaction
* Declining profitability despite growing sales
* Limited visibility into product and regional performance
* Difficulty identifying operational inefficiencies

This project addresses these challenges by providing a centralized analytics dashboard for monitoring supply chain performance.

---

##  Project Objectives

* Monitor overall sales and profitability
* Track delivery performance and logistics efficiency
* Analyze product-level revenue and profit contribution
* Compare regional and market performance
* Identify operational improvement opportunities through business insights

---

#  Tech Stack

* **Power BI**
* **Power Query**


---

#  Dataset

**Source:** DataCo Global Supply Chain Dataset

The dataset contains historical supply chain transactions including:

* Orders
* Customers
* Products
* Shipping
* Delivery
* Sales
* Profit
* Geographic information

The final analytical model consists of carefully selected columns after extensive data cleaning in Power Query.

---

#  Data Preparation

Data preprocessing was performed entirely in **Power Query**.

Cleaning steps included:

* Removed irrelevant columns
* Fixed data types
* Standardized categorical values
* Removed duplicates
* Handled missing values
* Created calculated helper columns
* Renamed fields for readability
* Prepared dimension tables for modeling

## Database Design
The project follows a **Star Schema** consisting of:

### Fact Table

* Fact Orders

### Dimension Tables

* Dim Customer
* Dim Product
* Dim Geography

This structure improves performance, scalability, and simplifies DAX calculations.

---

#  Dashboard Pages

## 1️⃣ Executive Summary

Provides a high-level overview of business performance.

### Highlights

* Revenue
* Profit
* Profit Margin
* Total Orders
* Sales Trend
* Revenue by Market
* Revenue by Category
* Shipping Mode Analysis

### Screenshot

![Executive Summary](PowerBI/dashboard_images/01_Executive_Summary_.png)
---

## 2️⃣ Logistics Analysis

Focuses on delivery performance and operational efficiency.

### Highlights

* On-Time vs Late Deliveries
* Delivery Status Distribution
* Average Delivery Delay
* Shipping Mode Performance
* Late Delivery Risk Analysis
* Delivery Performance by Market

### Screenshot

![Logistics Analysis](PowerBI/dashboard_images/02_Logistics_Analysis.png)
---

## 3️⃣ Product Analysis

Evaluates product profitability and sales performance.

### Highlights

* Top Products
* Bottom Products
* Sales vs Profit Analysis
* Category Performance
* Product Revenue Contribution
* High Revenue Low Profit Products

### Screenshot

![Product Analysis](PowerBI/dashboard_images/03_Product_Analysis.png)
---

## 4️⃣ Regional Analysis

Analyzes geographical business performance.

### Highlights

* Revenue by Country
* Profit by Market
* Customer Segment Analysis
* Revenue by City
* Regional Sales Distribution
* Geographic Growth Opportunities


### Screenshot

![Regional Analysis](PowerBI/dashboard_images/04_Regional_Analysis.png)
---

#  Key Business Insights

## Executive Summary

### Key Business Insights
- Generated **$10M+ revenue** with a **~12% profit margin**.
- **Over 50% of deliveries were late**, making logistics the biggest operational challenge.
- **Standard Class** was the primary revenue-generating shipping mode.
- Revenue and profit were concentrated in a few key markets and departments.

### Recommendations
- Improve delivery reliability and customer satisfaction.
- Optimize Standard Class fulfillment operations.
- Investigate the year-end revenue decline.
- Expand growth in underperforming markets.

---

## Logistics Analysis

### Key Business Insights
- Only **~45% of orders** were delivered on time.
- Most delayed shipments were late by **just one day**.
- **Standard Class** generated the highest profit while handling the largest shipment volume.
- Premium shipping modes often failed to meet delivery expectations.

### Recommendations
- Reduce one-day delays through operational improvements.
- Review premium shipping carrier performance.
- Prioritize logistics optimization in high-volume departments.
- Monitor delivery KPIs continuously.

---

## Product Analysis

### Key Business Insights
- Maintained a **~12% profit margin** with an **average order value above $500**.
- Revenue and profit followed the **Pareto Principle**.
- **Fishing** was the highest revenue and profit-generating category.
- Heavy discounts on low-margin products reduced profitability.

### Recommendations
- Prioritize inventory for high-performing products.
- Optimize pricing and discount strategies.
- Replicate successful category strategies.
- Increase promotion of high-margin categories.

---

## Regional Analysis

### Key Business Insights
- Revenue was concentrated in a few major markets.
- **California** generated the highest revenue.
- **Consumer** led revenue across all major markets.
- High-revenue regions were not always the most profitable.

### Recommendations
- Invest further in high-performing markets.
- Improve pricing and cost efficiency in low-margin regions.
- Replicate successful regional strategies.
- Improve logistics in high-delay regions.

---



## ⭐ If you found this project interesting, consider giving the repository a star!
