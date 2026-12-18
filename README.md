# superstore-sales-analysis

An exploratory data analysis project examining **9,800 orders** from **2015 to 2018** using **Google Sheets** (Pivot Tables and Charts) and a cleaned dataset (`store-dataset.csv`).

## Project Overview
This project explores order distribution across shipping modes, yearly order growth, and product categories to summarize key operational and sales patterns in the Superstore dataset.

## Data Preparation & Feature Engineering
- **Dataset:** `store-dataset.csv` (9,800 order records, 2015–2018).
- **Cleaning & Engineered Fields:** Cleaned product/category fields and added time and fulfillment features including `Shipping_Days`, `Order_Year`, `Order_Month`, and `Product_Name_Clean`.

## Visualizations & Key Insights

### 1. Order Distribution by Ship Mode
![Order Distribution by Ship Mode](order-distribution-by-ship-mode.png)
- **Standard Class** accounts for the largest share with **5,859 orders** (59.8%), followed by **Second Class** with **1,902 orders** (19.4%), **First Class** with **1,501 orders** (15.3%), and **Same Day** with **538 orders** (5.5%).

### 2. Order Trend by Year
![Order Trend by Year](order-trend-by-year.png)
- Order volume grows steadily each year: **1,953** (2015), **2,055** (2016), **2,534** (2017), and **3,258** (2018).

### 3. Order Distribution by Category
![Order Distribution by Category](order-distribution-by-category.png)
- **Office Supplies** leads with **5,909 orders** (60.3%), followed by **Furniture** with **2,078 orders** (21.2%) and **Technology** with **1,813 orders** (18.5%).

## Repository Files
- `store-dataset.csv` — Cleaned dataset used for analysis
- `order-distribution-by-ship-mode.png` — Chart showing order distribution by shipping mode
- `order-trend-by-year.png` — Chart showing yearly order volume trend (2015–2018)
- `order-distribution-by-category.png` — Chart showing order distribution by product category
- `README.md` — Project documentation and key findings
