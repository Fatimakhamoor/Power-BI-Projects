# Bazaar Mart — Sales & Profitability Dashboard

An interactive **Power BI** dashboard built to analyze retail sales, profitability, profit margins, order activity, and store performance across **Bazaar Mart** branches.

## Project Overview

This project takes retail sales data across `Sales`, `Products`, and `Stores` and turns it into a clean **Star Schema** model and a single-page dashboard with a cohesive teal-green and warm gold visual theme.

## How I Built It

* **Data Cleaning in Power Query:** Removed extra header rows, blank rows, and duplicate records, set proper data types, and standardized city names so the data was clean and consistent.
* **Data Modeling & Calendar Setup:** Created a custom DAX Calendar table sorted chronologically from January to December and linked the tables into a Star Schema.
* **DAX Measures:** Built measures to track overall sales, cost, profit, profit margin percentage, and order counts dynamically.

## Key Insights

* **Seasonal Trend:** Sales and orders rise noticeably in **March** and slow down toward the end of the year, especially in **December**.
* **Sales vs. Profit Margin:** **Beverages** leads in overall sales, while **Personal Care** and **Snacks** stand out for stronger profit margins—showing that high sales do not always mean the highest margin.
* **City & Store Performance:** **Karachi** and **Lahore** drive most of the sales, with branches like **Clifton**, **Gulshan**, **Gulberg**, and **DHA Phase 5** leading store performance.
* **Top Products:** Everyday items like **Cheese Slices**, **Rose Syrup**, and **Black Tea** rank among the top-selling products.

## Tools Used

* **Power BI Desktop** (Data Modeling, DAX, Visuals)
* **Power Query** (Data Cleaning & Standardization)
* **Microsoft Excel** (Source Dataset)

