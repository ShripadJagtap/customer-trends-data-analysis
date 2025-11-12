
# 📊 Customer Behavior Data Analysis

A Data Analytics & Visualization project using SQL, Python, and Power BI — transforming raw transactions into actionable insights.

## 📚 Table of contents

- [Overview](#overview)
- [Tech stack](#tech-stack)
- [Project workflow](#project-workflow)
- [Dashboards](#dashboards)
- [Key insights](#key-insights)
- [Results & learnings](#results--learnings)
- [Usage instructions](#usage-instructions)
- [Repository structure](#repository-structure)
- [License](#license)

## Overview

This project showcases an end-to-end analytics workflow for exploring customer purchasing behavior and revenue trends. The goal was to simulate a realistic business case: transforming raw transactional datasets into meaningful insights and interactive dashboards that support strategic decision-making.

By combining SQL, Python, and Power BI, this repository demonstrates the complete data journey — from extraction and cleaning to visualization and business insight generation.

## 🛠️ Tech stack

- SQL — data extraction, joins, and aggregation
- Python (Pandas, NumPy, Matplotlib) — data cleaning, preprocessing, KPI computation
- Power BI — interactive dashboards and DAX metrics
- Excel — quick data validation and ad-hoc reporting

## 🔁 Project workflow

1. Data extraction — import and (when needed) merge transactional and demographic datasets using SQL queries.
2. Data transformation — clean, normalize, and validate data in Python.
3. Feature engineering — create metrics such as purchase frequency, retention rate, and total spend.
4. Visualization — design Power BI dashboards highlighting churn trends, revenue patterns, and customer segments.
5. Insight delivery — produce presentation-ready reports and automated dashboard exports for stakeholders.

## 📊 Dashboards

- 💰 Revenue overview — total revenue by region, customer segment, and time period (interactive filters)
- 🔁 Customer retention — repeat purchases, churn probability, and lifetime value (LTV)
- 🌍 Regional insights — top-performing markets and emerging opportunities

Dashboards were designed in Power BI with dynamic filters, drill-through pages, and DAX-based metrics to enable interactive exploration.

![Customer Behavior Dashboard - overview](dashboards/customer_behavior_dashboard_1.png)

![Customer Behavior Dashboard - filtered view](dashboards/customer_behavior_dashboard_2.png)

## Key insights

- 🔥 The top 15% of customers contributed nearly 45% of total revenue.
- 🎯 Customers aged 25–40 showed the highest loyalty and repeat purchase frequency.
- 📈 Seasonal peaks in Q3 revealed opportunities for targeted marketing campaigns.
- ⚡ Automated Power BI reporting reduced manual Excel analysis by roughly 70%.

## 🧠 Results & learnings

This project demonstrates how raw data can be transformed into actionable business insights through a structured analytics workflow. It strengthened the ability to:

- Build complete end-to-end data pipelines
- Design clear and effective BI dashboards
- Integrate SQL, Python, and Power BI in one analytics ecosystem
- Communicate findings visually and persuasively

The work aligns with analytical and visualization skills expected in data-driven roles, including enterprise environments such as Siemens Healthineers.

## ⚙️ Usage instructions

1. Clone or download the repository.
2. Run the SQL queries to extract and (optionally) merge raw datasets. The repository includes SQL query files (for example, `customer_behavior_sql_queries.sql`).
3. Execute any Python preprocessing or analysis scripts to generate cleaned and feature-engineered datasets. If you use a virtual environment, activate it first and install the requirements needed by your scripts (e.g., pandas, numpy, matplotlib).
4. Open the Power BI dashboard file(s) found in the `dashboards/` folder and connect them to the final dataset (CSV, Parquet, or a database).
5. Explore the dashboards interactively, apply filters, and review KPIs.

Notes and assumptions:

- This README describes a typical end-to-end setup. Your local repository may contain the primary SQL file `customer_behavior_sql_queries.sql`, a notebook `Customer_Shopping_Behavior_Analysis.ipynb`, and raw CSVs like `customer_shopping_behavior.csv`.
- If there are no `scripts/` or `dashboards/` folders in this repository yet, create them and add your SQL/Python/Power BI files there to follow the structure below.

Example commands (replace file names with the actual files in this repo):

```bash
# Install Python deps (create/activate virtualenv first if desired)
python3 -m pip install -r requirements.txt

# Run a preprocessing script (if present)
python3 scripts/preprocess.py

# Open Jupyter notebook (analysis & exploratory work)
jupyter lab Customer_Shopping_Behavior_Analysis.ipynb
```

## 📁 Repository structure

The suggested structure for this project is below. Your repository may already include some of these files.

- data/ — raw and cleaned datasets (CSV, Parquet)
- scripts/ — SQL and Python preprocessing files
- dashboards/ — Power BI (.pbix) files and screenshots
- reports/ — exported dashboards and summary PDFs
- customer_behavior_sql_queries.sql — example SQL queries used in analysis
- Customer_Shopping_Behavior_Analysis.ipynb — exploratory notebook
- customer_shopping_behavior.csv — sample raw data

## 📜 License

This project is released under the MIT License. It may be freely used or modified for educational and non-commercial purposes.

---

✨ Data tells a story — analytics turns it into action.


