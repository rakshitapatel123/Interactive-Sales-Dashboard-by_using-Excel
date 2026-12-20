# 📊 Interactive Sales Dashboard using Excel

## 📌 Project Overview

The **Interactive Sales Dashboard using Excel** is a business intelligence project designed to analyze sales performance and provide meaningful business insights using Microsoft Excel.

This project uses the Sample Superstore dataset to explore sales, profit, orders, product categories, customer segments, and regional performance.

An interactive dashboard is created using Pivot Tables, Pivot Charts, Excel formulas, and Slicers to help users understand business performance and make data-driven decisions.

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Identify the most profitable regions.
- Understand monthly sales trends.
- Analyze sales across different product categories.
- Identify top-performing products.
- Create an interactive dashboard with dynamic filters.
- Present business insights through visualizations.

## 🗂️ Dataset

**Dataset Name:** Sample Superstore Dataset

**Dataset Source:** Kaggle

The dataset contains information about:
- Order ID
- Order Date
- Ship Date
- Customer Name
- Segment
- Country
- City
- State
- Region
- Product Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

## 🛠️ Tools & Technologies

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Data analysis and dashboard creation |
| Pivot Tables | Data summarization |
| Pivot Charts | Data visualization |
| Excel Formulas | KPI calculations |
| Slicers | Interactive filtering |
| Conditional Formatting | Highlight important values |

## 🔄 Project Workflow

### 1. Data Cleaning
- Removed duplicate records.
- Used TRIM to remove extra spaces.
- Handled missing and incorrect values.
- Used IF and IFERROR for conditional calculations.
- Used XLOOKUP to retrieve information.

### 2. Data Analysis

Used Excel formulas to calculate important business metrics.

**Total Sales**
```excel
=SUM(Sales)
```

**Total Profit**
```excel
=SUM(Profit)
```

**Total Orders**
```excel
=COUNTA(UNIQUE(B2:B9995))
```

**Average Sales**
```excel
=AVERAGE(Sales)
```

### 3. Pivot Table Analysis

Created Pivot Tables to analyze:

1. Sales by Category.
2. Profit by Region.
3. Sales by Month.
4. Top 10 Products.
5. Sales by Customer Segment.

### 4. Dashboard Development

Created an interactive dashboard containing:

**Key Performance Indicators (KPIs)**
- Total Revenue
- Total Profit
- Total Orders

**Visualizations**
- Monthly Sales Trend.
- Category-wise Sales.
- Region-wise Profit.
- Top 10 Products.
- Segment-wise Sales.

**Interactive Filters**
- Region
- Category
- Year

## 📈 Dashboard Features

- Interactive Slicers for dynamic filtering.
- KPI cards for business performance.
- Monthly sales trend analysis.
- Regional profit comparison.
- Category-wise sales distribution.
- Product performance analysis.
- Professional and user-friendly dashboard layout.

## 💡 Key Business Insights

This dashboard helps businesses:

- Monitor overall sales and profitability.
- Identify high-performing product categories.
- Understand regional sales performance.
- Discover the most profitable products.
- Analyze monthly sales patterns.
- Compare customer segment performance.
- Make better business decisions using data.

## 📂 Project Structure

```text
Interactive-Sales-Dashboard-using-Excel/
│
├── Dataset/
│   └── Sample_Superstore.csv
│
├── Dashboard/
│   └── Interactive_Sales_Dashboard.xlsx
│
├── Screenshots/
│   └── Dashboard_Preview.png
│
└── README.md
```

## 🚀 Expected Outcome

A professional and interactive Excel Sales Dashboard that converts raw sales data into meaningful business insights using Excel data-cleaning techniques, formulas, Pivot Tables, charts, and interactive slicers.

## 👩‍💻 Author

**Rakshita Patel**

Aspiring Data Analyst | Excel | SQL | Python | Power BI

**GitHub:** [rakshitapatel123](https://github.com/rakshitapatel123)

---

⭐ If you find this project useful, consider giving it a star!
<img width="1862" height="787" alt="image" src="https://github.com/user-attachments/assets/b61c365c-210b-4ee8-9cd7-9f6e6acfceb2" />

