# 📊 Retail Sales Analytics

An end-to-end **Retail Sales Analytics project** using **Excel, SQL, Python, and Power BI** to analyze sales, customers, products, stores, staff, and inventory.

## 🛠️ Tools & Technologies

- **Excel:** Data Cleaning, XLOOKUP, Pivot Tables, Derived Metrics
- **MySQL:** Relational Schema, Multi-Table Joins, Aggregations, Customer Segmentation
- **Python:** Pandas, NumPy, Matplotlib, Seaborn, K-Means Clustering
- **Power BI:** Star Schema Data Modeling, DAX Measures, Interactive Dashboards

## 🔍 Key Analysis

- **Sales & Revenue Analysis:** $7.69M net revenue across 2K orders and 1K active customers
- **Customer Segmentation (RFM & K-Means):** Classified customers into `At-Risk`, `Loyal`, and `Regular Customer` segments
- **Product & Category Performance:** Mountain Bikes led category revenue at ~$2.7M
- **Store & Staff Performance:** Baldwin Bikes led store revenue at $5.22M; Marcelene Boyer led staff sales at $2.94M
- **Inventory & Low Stock Alerts:** Flagged 1,262 units below the stock threshold across 3 stores

## 📈 Power BI Dashboard Preview

### Home Overview
![Bike Store Dashboard Home](06_Presentation_Images/HomePage.png)

### Sales Overview
![Sales Overview Dashboard](06_Presentation_Images/Sales_Overview.png)

### Store & Inventory Analysis
![Store Analysis Dashboard](06_Presentation_Images/Store_Overview.png)

### Customer Segmentation Analysis
![Customer Analysis Dashboard](06_Presentation_Images/Customer_Overview.png)

## 📁 Repository Structure
- `01_Raw_Dataset/` – Source relational CSV files (`customers`, `orders`, `order_items`, `products`, `categories`, `brands`, `stores`, `staffs`, `stocks`)
- `02_Excel_Cleaning/` – Cleaned Excel workbooks and preprocessing sheets
- `03_SQL_Queries/` – MySQL schema creation, analytical queries (`Retail_Sales_Queries.sql`), and ER diagram
- `04_Python_EDA_RFM/` – Exploratory data analysis and K-Means RFM clustering notebook (`Retail_Sales_EDA_and_RFM.ipynb`)
- `05_PowerBI_Dashboard/` – Interactive 4-page Power BI report (`Retail_Sales_Dashboard.pbix`)
- `06_Presentation_Images/` – Executive summary presentation (`.pptx`) and dashboard screenshots




- `06_Presentation_Images/` – Executive summary presentation (`.pptx`) and dashboard screenshots
