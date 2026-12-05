# Olist E-commerce Data Analytics

## Project Overview
An end-to-end data analytics project based on the Brazilian Olist e-commerce dataset. The project explores sales performance, product categories, customer behavior, delivery efficiency, and customer satisfaction.
The goal is to identify business patterns and translate analytical findings into actionable insights.

Business Questions
* How do sales and order volumes change over time?
* Which product categories generate the largest share of revenue?
* How active are customers, and how frequently do they make repeat purchases?
* How does delivery performance affect customer satisfaction?
* Which business areas may benefit from improvement?

Tools & Technologies
* Python: Pandas, NumPy, Matplotlib
* SQL: SQLite, aggregations, JOINs, CTEs, window functions
* Power BI: Interactive dashboard (in progress)
* Jupyter Notebook: Exploratory and business analysis
  
## Project Structure

```text
olist-ecommerce-data-analytics/
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_product_analysis.ipynb
│   ├── 03_customer_analysis.ipynb
│   ├── 04_delivery_reviews_analysis.ipynb
│   └── 05_sql_analysis.ipynb
│
├── power_bi/
│   └── Dashboard in progress
│
├── README.md
└── .gitignore


Key Findings
Sales & Product Analysis
* The top 10 product categories account for 62.43% of total category revenue.
* Health & Beauty is the leading category by revenue.
* Computers & Accessories demonstrates a relatively high average product price.

Customer Analysis
* 97% of customers made only one purchase.
* Repeat customers account for approximately 5.60% of total customer spending.
* Repeat customers demonstrate higher average spending than one-time customers.

Delivery & Customer Satisfaction
* Approximately 8.11% of delivered orders were delivered later than the estimated date.
* Average review score for on-time or early deliveries: 4.29.
* Average review score for late deliveries: 2.57.
* Late delivery is strongly associated with lower customer satisfaction.

Analytical Approach
1. Data loading and quality assessment
2. Exploratory data analysis
3. Sales and product category analysis
4. Customer segmentation and RFM analysis
5. Delivery performance and review analysis
6. SQL-based analytical queries
7. Power BI dashboard development
8. Business recommendations

Project Status
☑ Python analysis
☑ Product analysis
☑ Customer analysis and RFM
☑ Delivery and review analysis
☑ SQL analysis
☐ Power BI dashboard
☐ Final business recommendations
The project is being developed iteratively. The Power BI dashboard and final recommendations will be added in subsequent updates.
Dataset
Brazilian E-Commerce Public Dataset by Olist.
Source: Kaggle — Brazilian E-Commerce Public Dataset by Olist
The dataset contains anonymized e-commerce transactions and related information about customers, orders, products, payments, sellers, and reviews.
