# Data Cleaning (Power Query)

## Overview

The raw DataCo Supply Chain dataset was cleaned and transformed using **Power Query** before loading into the Power BI data model. The objective was to remove unnecessary information, standardize the data, improve readability, and prepare an analysis-ready dataset.

---

## Cleaning Steps

### 1. Removed Irrelevant Columns

Columns that were not required for analysis, contained duplicate information, or stored sensitive customer details were removed to reduce the dataset size and simplify the data model.

Examples include:

- Customer personal information (Email, Password, etc.)
- Product image and description
- Latitude & Longitude

---

### 2. Renamed Columns

Several columns were renamed to improve readability and maintain consistent business terminology.

| Original Name | Renamed To |
|--------------|------------|
| Days for shipping (real) | Actual Delivery Days |
| Days for shipment (scheduled) | Scheduled Delivery Days |
| Benefit per order | Profit |
| Sales per customer | Effective Sales |
| Order Item Total | Total Order Amount |

---

### 3. Corrected Data Types

Appropriate data types were assigned to every column.

| Data Type | Examples |
|-----------|----------|
| Whole Number | Quantity, Delivery Days |
| Decimal Number | Sales, Profit, Discount |
| Date | Order Date, Delivery Date |
| Text | Product, Category, Region, Market |

---

### 4. Standardized Text Values

Applied Power Query text transformations to improve consistency.

- Trim
- Clean
- Capitalize Each Word

This removed unnecessary spaces and formatting inconsistencies across categorical fields.

---

### 5. Created Helper Columns

Additional columns were created from **Order Date** to support time-based analysis.

- Order Year
- Order Quarter
- Order Month Number
- Order Month Name


---

## Final Dataset Structure

**Total Columns:** 42

### Order & Delivery

- Order Id
- Order Date
- Delivery Date
- Delivery Mode
- Order Status
- Actual Delivery Days
- Scheduled Delivery Days
- Total Delay
- Delivery Status
- Late Delivery Risk


### Financial

- Transaction Type
- Effective Sales
- Total Order Amount
- Profit
- Order Item Discount
- Order Item Discount Rate
- Order Item Profit Ratio

### Product

- Product Name
- Product Price
- Product Card Id
- Product Category Id
- Category Id
- Category Name
- Department Id
- Department Name
- Order Item Cardprod Id
- Order Item Id
- Order Item Quantity

### Customer

- Customer Id
- Order Customer Id
- Customer Segment

### Geography

- Customer City
- Customer State
- Order City
- Order State
- Order Country
- Order Region
- Market

### Time

- Order Year
- Order Quarter
- Order Month Number
- Order Month Name

---

## Result

After completing the cleaning process, the dataset became:

- Free of unnecessary columns
- Easier to understand through meaningful column names
- Optimized for reporting and visualization
- Consistent in formatting and data types
- Ready for star schema modeling and DAX calculations in Power BI