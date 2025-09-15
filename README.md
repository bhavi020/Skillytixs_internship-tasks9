# 📄 README – Online Sales SQL Analysis

This project provides a complete SQL workflow to **analyze online sales data** and uncover monthly revenue patterns.  
It explains how to explore data, group sales by different time formats, and highlight high-performing months for business insights.

---

## 📌 Project Overview
The goal is to study **monthly and yearly sales trends** using a PostgreSQL database.  
The dataset contains details of transactions such as date, time, customer demographics, product category, quantity sold, cost, and total sale amount.  
By applying grouping, formatting, and aggregation techniques, the queries reveal **seasonal patterns, top revenue months, and overall performance**.

---

## 🏷️ Table Details
The database table `online_sales` stores all transaction records.  
Key columns include:
- **transactions_id** – Unique ID for each sale.
- **sale_date** – Date of the transaction.
- **sale_time** – Time of the transaction.
- **customer_id, gender, age** – Customer details for demographic analysis.
- **category** – Product category of the sale.
- **quantity & price_per_unit** – Items sold and their unit price.
- **cogs & total_sale** – Cost of goods sold and total revenue per transaction.

---

## 🔑 Key Analysis Performed
1. **Data Preview** – View a sample of rows to validate the structure and contents.
2. **Year–Month Grouping** – Aggregate total revenue and order count by year and month to see trends over time.
3. **Formatted Month-Year** – Present results in an easy-to-read `YYYY-MM` format for clean dashboard integration.
4. **Top Revenue Months** – Identify the three highest revenue months in a given year (e.g., 2023).
5. **All-Time Highs** – Check the top revenue months across all years to detect long-term peaks.
6. **Readable Month Names** – Display results in a friendly format such as *January-2023* while keeping proper chronological order.
7. **Chronological Trends** – Produce a full year-over-year monthly report to analyze growth patterns.

---

## 💡 Business Value
- Detect **seasonal sales peaks** to optimize marketing campaigns.
- Track **yearly growth** and compare month-on-month performance.
- Support decision-making for **inventory planning**, **pricing strategies**, and **sales forecasting**.

---

## 🛠️ How to Use
1. Import or load your sales dataset into a PostgreSQL database.
2. Run the provided SQL queries step by step to generate monthly revenue reports.
3. Use the outputs to create dashboards or visualizations in BI tools like Power BI or Tableau.

---

## 📊 Outcome
This analysis gives a **clear picture of sales performance over time**, helping businesses make **data-driven decisions** on marketing, operations, and future growth strategies.
