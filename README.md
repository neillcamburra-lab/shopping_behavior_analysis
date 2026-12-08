# shopping_behavior_analysis
Data analitics project  showing shopping_behavior analysis  using python,SQL,Power B.I
# Customer Shopping Behavior Analysis

End-to-end analysis of customer shopping behavior for a retail business, using Python, MySQL and Power BI, to uncover what drives revenue, discount usage and customer loyalty.

## Overview
This project covers the full analytics workflow: loading and exploring the data in Python, cleaning it, loading it into MySQL, answering business questions with SQL, building an interactive Power BI dashboard, and presenting the results in a written report and a presentation.

## Business Questions
- Which customer groups (gender, age group, subscription status) generate the most revenue?
- Do discounts and promo codes influence how much customers spend?
- Which products rely most on discounts?
- How do new, returning and loyal customers compare?
- Does the shipping type (Standard vs Express) affect purchase value?
- What are the top-selling items in each category?

## Dataset
- Source: kaggle 
- ~4,000 customers, 2000 columns, including purchase amount, category, item purchased, discount applied, subscription status, shipping type, review rating and previous purchases.

## Tools
- **Python** (pandas, SQLAlchemy, PyMySQL): data loading, EDA and cleaning .
- **MySQL**: analysis with SQL (aggregations, CASE WHEN, CTEs, window functions such as ROW_NUMBER)
- **Power BI**: interactive dashboard
- **Gamma**: project presentation

## Steps
1. Loaded the dataset in Python and performed exploratory data analysis (EDA) with `df.head()`, `df.info()` and `df.describe()`
2. Cleaned the data: [your cleaning steps]
3. Loaded the clean table into MySQL
4. Answered the business questions with SQL queries (see `/sql`)
5. Built a Power BI dashboard with KPIs and visuals (see `/dashboard`)
6. Wrote a summary report (see `/report`)
7. Created a presentation with Gamma (see `/presentation`)

## Dashboard
Interactive Power BI dashboard built on top of the MySQL `shopping_behavior` database.

- KPIs: Number of customers, Average purchase amount, Average review rating
- Visuals: [e.g. revenue by gender, revenue by age group, subscribers vs non-subscribers, discount rate by product]
- Filters/slicers: [e.g. category, shipping type, subscription status]



## Results

### Key Findings
- [Finding 1: e.g. which gender/age group brings the most revenue, with numbers]
- [Finding 2: subscribers vs non-subscribers]
- [Finding 3: discount dependence by product]
- [Finding 4: loyal vs new customers]

### Recommendations
- [One or two actions the business could take, based on your findings]

## Report
A short written report summarizing the analysis, key insights and recommendations for the business.

- File: [`report/Customer_Shopping_Behavior_Report.pdf`](report/Customer_Shopping_Behavior_Report.pdf)
- Contents: business problem, data cleaning summary, key findings, recommendations

## Presentation
A presentation of the project created with Gamma, designed for a non-technical audience.

## Repository Structure
```
├── data/            # dataset
├── notebook/        # Jupyter notebook
├── sql/             # SQL queries
├── dashboard/       # Power BI file + screenshots
├── report/          # written report
├── presentation/    # Gamma presentation
└── README.md
```

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/[your-username]/[your-repo].git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas sqlalchemy pymysql cryptography
   ```
3. Open the notebook in `notebook/` and run all cells to load, explore and clean the data.
4. Create a MySQL database named `shopping_behavior`, then update the connection string in the notebook with your own credentials (use a placeholder like `YOUR_PASSWORD`, never your real one).
5. Run the queries in `sql/` using MySQL Workbench.
6. Open the `.pbix` file in `dashboard/` with Power BI Desktop. If prompted, install the MySQL Connector/NET driver and reconnect to your local database.
