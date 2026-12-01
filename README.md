# Ecommerce Data Analysis with SQL & Python

An end-to-end e-commerce data analysis project built with **MySQL** and **Python (Jupyter Notebook)**. Raw multi-table CSV data from a US e-commerce marketplace (2024–2026) is loaded into a relational MySQL database, analyzed through 15 structured SQL queries (Basic, Intermediate, and Advanced), and visualized in Python to uncover customer distribution, category revenue, seasonality, seller performance, and retention metrics.

## Tech Stack

- **Database & Querying**: MySQL, SQL (multi-table JOINs, CTEs, aggregations, window functions such as `DENSE_RANK()`, `LAG()`, rolling `AVG()`, and cumulative `SUM()`)
- **Programming & Analysis**: Python, `pandas`, `numpy`, `mysql-connector-python`
- **Visualization & Reporting**: `matplotlib`, `seaborn`, Jupyter Notebook

## Dataset

- **Source**: Public US Ecommerce Marketplace Dataset (CC0 1.0 Public Domain)  
  https://github.com/ablancogcr/synthetic-dataset-generator/tree/main/data/sample_output/ecommerce_baseline_10000_seed42
- **Scope**: 2024–2026 transaction records (USD) across 6 relational CSV tables:
  - `customers.csv` (20,000 customers across 51 US states/DC and 103 cities)
  - `orders.csv` (10,000 orders)
  - `order_items.csv` (16,784 line items)
  - `products.csv` (8,000 products across 16 categories)
  - `payments.csv` (10,743 payment records)
  - `sellers.csv` (1,200 sellers)

## Repository Structure

- `csv_to_sql.py` — Ingests the 6 CSV files into MySQL tables with automated schema creation and null handling.
- `Queries` — List of the 15 business questions divided into Basic, Intermediate, and Advanced levels.
- `Python+SQL-Ecommerce_Project.ipynb` — Main Jupyter Notebook containing database ingestion, all 15 SQL queries executed via `mysql-connector-python`, result tables, and visualizations.
- `README.md` — Project overview and key findings.

## Key Findings

- **Revenue & Category Concentration**: Total marketplace revenue across 2024–2026 reached **\$1,644,001.62**. The top 3 product categories—**Furniture & Decor (13.21%, \$217.2K)**, **Mobile & Telecom (12.13%, \$199.5K)**, and **Electronics & Accessories (11.89%, \$195.5K)**—generated over 37% of total revenue.
- **Seasonality & Order Volume**: Order volume remained steady year over year (**3,374 orders in 2025**, with YoY revenue changes of **-0.25% in 2025** and **-2.59% in 2026**). Monthly order tracking in 2026 shows a clear Q4 peak in **October (342)**, **November (388)**, and **December (385)** compared to ~230–265 orders/month during Q1–Q3.
- **Payment Behavior**: **30.3%** of payment transactions were made using installment plans (more than 1 installment).
- **Customer Distribution & Basket Size**: Customer counts are heavily concentrated in **CA, TX, FL, and NY**. Average items per order by city peaked in **Richmond (2.20)** and **Seattle (2.06)**.
- **Price vs. Demand**: Across the 16 categories, average product price and purchase volume showed a mild positive correlation (**r = 0.24**).
- **Retention & Top Contributors**: The 6-month repeat-purchase retention rate is **7.41%**. Seller revenue is top-heavy (led by `seller_000864` at over \$70K), and yearly top-3 customer spenders were ranked using `DENSE_RANK()` to highlight high-value accounts.

## Analysis Breakdown (15 Queries)

- **Basic (Q1–Q5)**: Unique customer cities, annual order count (2025), total sales by category, installment payment share, and customer count by state (bar chart).
- **Intermediate (Q6–Q10)**: Monthly orders in 2026 (bar chart), average products per order by city, revenue share by category, price-vs-demand correlation, and seller revenue ranking (top-5 bar chart).
- **Advanced (Q11–Q15)**: Customer order value moving averages, cumulative monthly sales, year-over-year sales growth rate, 6-month customer retention rate, and top 3 customers per year (grouped bar chart).

## How to Run

1. Download the 6 CSV files from the dataset link above into a local folder.
2. Create an `ecommerce` database in MySQL, then update the connection credentials and folder path in `csv_to_sql.py` (or the ingestion cell in the notebook).
3. Run `csv_to_sql.py` and open `Python+SQL-Ecommerce_Project.ipynb` in Jupyter Notebook to reproduce the queries and charts.
