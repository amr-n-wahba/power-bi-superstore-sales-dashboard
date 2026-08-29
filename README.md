# Superstore Sales Dashboard | Power BI

An interactive three-page Power BI dashboard that analyzes sales, profitability, customers, products, geographic performance, and loss-making transactions for a United States retail business.

![Superstore Sales Dashboard Overview](images/sales-overview.png)

## Business Problem

Management needs a clear view of overall commercial performance and the ability to identify which products, categories, locations, and periods drive sales or create losses. This dashboard converts 9,994 transaction rows into decision-ready KPIs and interactive analysis.

## Core KPIs

- **Total Sales:** $2.30M
- **Total Profit:** $286.4K
- **Total Orders:** 5,009
- **Total Customers:** 793
- **Average Order Value:** $458.61
- **Profit Margin:** 12.47%
- **Average Quantity per Order:** 7.56
- **Average Discount:** 15.62%

## Key Insights

- Sales reached their highest level in 2017 at approximately $733K.
- Copiers generated the highest sub-category profit at approximately $55.6K.
- The Canon imageCLASS 2200 Advanced Copier was the highest-selling product at approximately $61.6K.
- California and New York generated the highest state-level profit.
- Texas, Ohio, and Pennsylvania recorded the largest state-level losses.
- The dataset contains 1,871 negative-profit transaction lines, highlighting opportunities for pricing and discount review.

## Dashboard Pages

### 1. Executive Overview

Provides headline KPIs, monthly sales and profit trends, profit by sub-category and state, annual sales, and customer-level performance.

### 2. Product Analysis

Explores average order value, profit margin, quantity, discounts, sub-category performance, product profitability, annual trends, and top-selling products.

![Product Analysis](images/product-analysis.png)

### 3. Data Problem and Loss Analysis

Highlights profit and loss patterns at product level. Interactive selectors allow the user to switch the analytical view and isolate underperforming products.

![Data Problem and Loss Analysis](images/data-problem-analysis.png)

## Interactive Features

- Product, category, month, year, and risk filters
- Page navigation buttons
- Sales and profit view selectors
- Dynamic product comparisons
- Profit-status classification
- Geographic analysis
- Time-based trend analysis

## Tools and Skills Demonstrated

- Power BI dashboard development
- Power Query data preparation
- Data modeling
- DAX measures and KPI calculations
- Interactive slicers and bookmarks
- Sales and profitability analysis
- Product and customer segmentation
- Data visualization and business storytelling

## Repository Structure

```text
power-bi-superstore-sales-dashboard/
├── data/
│   └── Superstore_Sales.xlsx
├── images/
│   ├── sales-overview.png
│   ├── product-analysis.png
│   └── data-problem-analysis.png
├── powerbi/
│   └── Superstore_Sales_Dashboard.pbix
└── README.md
```

## How to Explore the Project

1. Download `powerbi/Superstore_Sales_Dashboard.pbix`.
2. Open it with Microsoft Power BI Desktop.
3. Use the filters and page navigation to explore sales and profitability.
4. Review the screenshots above for a quick preview without Power BI Desktop.

## Author

**Amr Nader Wahba**  
Junior Data Analyst | Power BI, SQL, Python, Excel  
[LinkedIn](https://www.linkedin.com/in/3mr-nader/) | [GitHub](https://github.com/amr-n-wahba)

