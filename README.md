# Customer Shopping Behavior Analysis

End-to-end data analytics project using Python, MySQL and Power BI to understand what drives revenue, discount usage and customer loyalty in a retail business.

## Overview
This project covers the full analytics workflow: loading and exploring the data in Python, cleaning it, storing it in a MySQL database, answering business questions with SQL, and presenting the results in an interactive Power BI dashboard, a written report and a presentation.

## Business Questions
- Which customer groups (gender, age group, subscription status) generate the most revenue?
- Do discounts and promo codes influence how much customers spend?
- Which products rely most on discounts?
- How do new, returning and loyal customers compare?
- Does the shipping type (Standard vs Express) affect purchase value?
- What are the best-selling items in each category?

## Dataset
Customer shopping behavior dataset with about 4,000 customers. Main columns used:

| Column | Description |
|---|---|
| customer_id | Unique customer identifier |
| gender, age_group | Customer demographics |
| category, item_purchased | What was bought |
| purchase_amount | Value of the purchase |
| discount_applied, promo_code_used | Discount behavior |
| subscription_status | Subscriber or not |
| shipping_type | Standard, Express, etc. |
| previous_purchases | Number of earlier purchases |
| review_rating | Customer rating of the purchase |

Overall averages: purchase amount of 59.76 and review rating of 3.75.

## Tools
- **Python** (pandas, SQLAlchemy, PyMySQL): data loading, exploratory data analysis (EDA), cleaning and loading into MySQL
- **MySQL**: analysis with SQL (aggregations, subqueries, CASE WHEN, CTEs, window functions)
- **Power BI**: interactive dashboard
- **Gamma**: project presentation

## Steps
1. Loaded the dataset in Python and ran EDA with `head()`, `info()`, `describe()` and column comparisons (for example, `discount_applied` vs `promo_code_used`).
2. Cleaned the data and prepared it for analysis.
3. Connected Python to MySQL with SQLAlchemy and loaded the table into the `shopping_behavior` database.
4. Answered the business questions with SQL queries (see `/sql`).
5. Connected Power BI to the MySQL database and built the dashboard (see `/dashboard`).
6. Wrote a summary report (see `/report`).
7. Created a presentation with Gamma (see `/presentation`).

## SQL Analysis
The queries cover:
- **Revenue by group:** total revenue by gender, age group and subscription status.
- **Subscriber comparison:** customers, average spend and total revenue for subscribers vs non-subscribers.
- **Discount analysis:** customers who used a discount and spent above the overall average, and the top 5 products by discount rate (using `CASE WHEN`).
- **Shipping:** average purchase amount for Standard vs Express shipping.
- **Customer segmentation (CTE):** customers grouped as New (1 previous purchase), Returning (2 to 10) and Loyal (more than 10).
- **Top items per category:** ranked with `ROW_NUMBER() OVER (PARTITION BY ...)`.
- **Repeat buyers:** customers with more than 5 previous purchases, by subscription status.

## Dashboard
Interactive Power BI dashboard connected to the MySQL database. It includes KPI cards for the number of customers (about 4K), the average purchase amount (59.76) and the average review rating (3.75), plus visuals that break revenue and customer behavior down by demographics, subscription status, discounts, shipping type and product category.

## Results
The analysis delivers answers to each business question above, including:
- Revenue contribution by gender, age group and subscription status
- A comparison of spending between subscribers and non-subscribers
- The products most dependent on discounts
- The size of the New, Returning and Loyal customer segments
- The effect of shipping type on average purchase value
- The most popular items in each category

Full figures and visuals are in the dashboard, the report and the presentation.

## Recommendations
- Focus retention and loyalty campaigns on the customer groups that generate the most revenue.
- Review discount strategy for products with a high discount rate to protect margins.
- Encourage new customers to become returning and loyal customers, since repeat buyers are the most valuable segment.
- Promote subscriptions if subscribers show higher spending, and use top-selling items per category to guide stock and promotions.

## Report
A written report with the business problem, the data cleaning summary, key findings and recommendations (see `/report`).

## Presentation
A project presentation created with Gamma, designed for a non-technical audience (see `/presentation`).

## Report
The business problem and project objectives are described in [`Business Problem.pdf`](Business%20Problem.pdf).

## Presentation
A project presentation summarizing the analysis, key insights and recommendations: [`Report.pptx`](Report.pptx).

## Repository Contents
```
├── Business Problem.pdf                 # business problem and objectives
├── Customer_Behavior.ipynb              # Python notebook: loading, EDA, cleaning, MySQL load
├── customer_shopping_behavior.csv       # dataset
├── [SQL file]                           # SQL queries
├── [Power BI file]                      # Power BI dashboard
├── Report.pptx                          # project presentation
├── LICENSE
└── README.md
```

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/neillcamburra/shopping_behavior_analysis.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas sqlalchemy pymysql cryptography
   ```
3. Open the notebook in `notebook/` and run all cells to load, explore and clean the data.
4. Create a MySQL database named `shopping_behavior`, then set your own credentials in the connection string (use a placeholder like `YOUR_PASSWORD`).
5. Run the queries in `sql/` with MySQL Workbench.
6. Open the `.pbix` file in `dashboard/` with Power BI Desktop. If prompted, install MySQL Connector/NET and reconnect to your local database.
