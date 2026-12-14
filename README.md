# ElectroHub Sales Data Analysis (Power BI)

## Project Overview
This Power BI project analyzes retail sales data to uncover product performance, sales trends over time, city-wise revenue distribution, discount patterns, and order-level metrics. The report uses a structured Star Schema data model with custom DAX measures and interactive slicers across five dedicated dashboard pages.

---

## Data Model & Structure
The dataset (`Store_Sales_Data.xlsx`) is organized into fact, dimension, date, and measure tables:
* **Fact Table:** Order-level transactional data including `Date`, `CustomerID`, `PromotionID`, `Product ID`, `Units Sold`, `Price Per Unit`, `Total Sales`, `Discount Percentage`, `Discount Value`, and `Net Sales`.
* **Dimension Tables:** `Dim Customers`, `Dim Product`, and `Dim Promotion`.
* **Date Tables:** Dedicated `Date Table 1` and `Date Table 2` for time-intelligence and period-over-period comparisons.
* **Measures Table:** Custom DAX measures for Sales, Profit, Quantity Sold, and comparative metrics.

---

## Business Questions Addressed
1. **Top & Bottom 5 Products:** Identified the top 5 and bottom 5 products by **Net Sales**, **Profit**, and **Quantity Sold** (`Top/Bottom 5 analysis` page).
2. **Sales Trends Over Time:** Analyzed sales fluctuations across daily, monthly, quarterly, and annual periods (`Overview` page).
3. **Sales vs. Profit Relationship:** Evaluated the correlation between Net Sales and Profit using scatter and comparison visuals (`Overview` page).
4. **Order-Level Metric Comparison:** Built interactive comparisons for Sales, Profit, Discount, and Net Sales filterable by Product, Date, Customer ID, and Promotion categories (`Comparison` & `Table Visual` pages).
5. **Average Discount by Category:** Evaluated discount patterns across promotion and discount categories (`Overview` & `Table Visual` pages).
6. **Total Number of Orders:** Tracked overall order volume (`3,510` total orders) via KPI card (`Overview` page).
7. **Granular Order Filtering:** Created a detailed order table with slicers for Date, Promotion Name, Customer Name, and Product Name (`Table Visual` page).
8. **Sales by City:** Mapped Net Sales performance across major Indian cities including Delhi, Mumbai, Pune, Bengaluru, Chennai, Kolkata, Jaipur, and Patna (`Overview` page).

---

## Dashboard Pages & Previews

### 1. Overview
High-level KPIs (`3,510` Total Orders), Sales Trend by Period, Sales vs. Profit scatter plot, Promotion performance, and Net Sales by City map.
![Overview](screenshots/01_overview.png)

### 2. Top / Bottom 5 Product Analysis
Side-by-side comparison of the top 5 and bottom 5 performing products across Sales, Quantity Sold, and Profit.
![Top and Bottom 5 Analysis](screenshots/02_top_bottom_5_products.png)

### 3. Comparison — Sales, Profit & Quantity
Interactive comparison of core metrics across selected filters.
![Comparison Metrics](screenshots/03_comparison_metrics.png)

### 4. Period Comparison
Dual date-range comparison (`Date Filter 1` vs. `Date Table 2`) for Total Profit, Total Sales, and Total Quantity Sold.
![Period Comparison](screenshots/04_period_comparison.png)

### 5. Order-Level Table Visual
Detailed transactional breakdown with multi-attribute slicers (`Date`, `Promotion Name`, `Customer Name`, `Product Name`).
![Table Visual](screenshots/05_table_visual.png)

---

## Tools & Skills Used
* **Microsoft Power BI Desktop:** Data modeling (Star Schema), Power Query transformations, DAX measures, interactive slicers, drill-through/cross-filtering, and map visualizations.
* **Microsoft Excel:** Source data storage and structuring.

---

## How to Use
1. Download the `.pbix` file and the Excel dataset from this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted to update the data source path, go to **Transform data → Data source settings** and point it to your local copy of the Excel file.
4.
