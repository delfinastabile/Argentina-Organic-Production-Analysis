# Analysis of Organic Production & Gender Employment in Argentina

## Project Overview
This project investigates the potential correlation between **organic production activity** and the **proportion of women employed** in productive establishments across different provinces in Argentina.

Developed as "Trabajo Práctico 1" for the *Laboratorio de Datos* course at **Universidad de Buenos Aires (UBA)**.

## Objectives
* **Data Integration:** Combine multiple disparate data sources (Organic Operators Registry, Geographic Distribution of Establishments, Federal Settlement Base).
* **Data Quality:** Assess and improve data quality using the **GQM (Goal Question Metric)** paradigm.
* **Analysis:** Determine if regions with higher organic production have a higher rate of female employment.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Query Language:** SQL (integrated via `inline_sql`)
* **Visualization:** Seaborn, Matplotlib
* **Key Techniques:**
    * ETL (Extract, Transform, Load) processes.
    * Relational Database Modeling (DER design).
    * Linear Regression for correlation analysis.

## Repository Contents
* `etl_organic_production.py`: Python script containing the full ETL process, SQL queries, and visualization logic.
* `Organic_Production_Analysis_Report.pdf`: Comprehensive report detailing the methodology, data cleaning decisions, and final conclusions.

## Key Findings
The analysis involved linear regressions to test the hypothesis. Detailed conclusions regarding the correlation between organic certification and gender diversity can be found in the attached PDF report.

---
*Project by Delfina Stabile - Data Science Student at UBA*
