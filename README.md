# Supermarket Sales Analysis & Reusable Python EDA Template

End-to-end exploratory data analysis, automated data cleaning pipeline, and executive dashboard built in Python (`pandas`, `matplotlib`, `seaborn`) analysing Q1 transaction data across three supermarket branches.

![Executive Leadership Dashboard](exports/executive_dashboard_20261215_1807.png)


## Key Business Findings
* **Branch Performance:** **Branch C (Naypyitaw)** leads in total revenue ($110,569) and customer satisfaction (7.07/10), outperforming Yangon ($106,200) and Mandalay ($106,198) through larger average basket sizes.
* **Product Line Drivers:** **Food and beverages** ($56,145) and **Sports and travel** ($55,123) generate the highest revenue, while **Health and beauty** ($49,194) trails despite solid customer ratings—indicating a visibility/promotion opportunity.
* **Peak Hours vs. Satisfaction:** Store traffic peaks around **13:00 (1 PM)** and **19:00 (7 PM)** without any drop in customer satisfaction ratings (~6.8–7.2).
* **Customer Loyalty:** **Member** shoppers generate higher total revenue ($164,223 vs. $158,743) and higher average spend per visit ($327.79 vs. $318.12) than walk-in shoppers.

## Project Workflow (`supermarket_analysis.ipynb`)
1. **Universal Loader (`1LOAD`):** Supports Excel, CSV, Parquet, and `.env`-secured SQL connections.
2. **6-Point Health Check (`2INSPECT`):** Audits shape, RAM usage, data types, missing %, duplicates, hidden Python object types, and numeric outliers.
3. **Standardised Cleaning (`3CLEAN`):** Normalises column names, converts Excel `datetime.time` objects to pandas `datetime64`, strips whitespace, and filters invalid records.
4. **Feature Engineering (`4FEATURES`):** Extracts `hour`, `day_of_week`, `month`, and `is_weekend`.
5. **Automated EDA & Leadership Dashboard (`5EDA` – `8DASHBOARD`):** Generates KPI summaries, correlation heatmaps, and a 300 DPI 4-panel executive dashboard.
6. **Multi-Tab Reporting (`6EXPORT`):** Outputs clean CSVs and multi-sheet Excel workbooks with an automated audit log.
