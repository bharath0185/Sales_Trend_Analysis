# Sales Trend Analysis

## Overview
This analysis explores **monthly sales revenue and order volume** in an ecommerce dataset using SQL. The goal is to identify trends, peak sales periods, and product-level performance.

---

## Dataset
- **Table:** `orders`  
- **Columns:**  
  - `order_id` – Unique identifier for each order  
  - `product_id` – Identifier for products  
  - `amount` – Order amount in USD  
  - `order_date` – Date of the order  

---

## Tools & Technologies
- **MySQL / PostgreSQL / SQLite** – for SQL queries and data analysis  
- **GitHub** – for organizing queries and results  

---

## Analysis Queries
1. **Monthly Revenue and Order Volume**
   - Calculates total revenue and number of unique orders per month.
2. **Top 3 Months by Revenue**
   - Highlights months generating the highest revenue.
3. **Monthly Trends for a Specific Year**
   - Displays sales trends for a chosen year (e.g., 2023).
4. **Revenue per Product per Month**
   - Breaks down revenue by product and month for detailed insights.

---

## Insights
- Peak months are easily identified using `SUM(amount)` and `COUNT(DISTINCT order_id)`.  
- Year-specific analysis allows comparison of trends across different periods.  
- Product-level analysis shows top-performing products and sales patterns.

---

## Deliverables
1. **SQL Queries File:** `task6_sales_trend.sql`  
2. **Screenshots:** Query outputs saved in the `Screenshots/` folder  
3. **README.md:** This file explaining the analysis  

---

## How to Use
1. Open your SQL platform (MySQL, PostgreSQL, or SQLite).  
2. Run `task6_sales_trend.sql` to create the table, insert sample data, and execute analysis queries.  
3. Compare the results with the screenshots in the `Screenshots/` folder.  

---

## Author
**Bharath K**  
