# Sales Analytics Dashboard

An end-to-end sales data analytics project covering data cleaning, SQL analysis, Python visualization, and an interactive Power BI dashboard — built on a 600-row raw sales dataset.

## Project Overview

This project simulates a real-world business analytics workflow: starting from messy raw sales data and ending with a fully interactive dashboard, using four different tools across the pipeline. The goal was to demonstrate the complete analyst toolkit — Excel, SQL, Python, and Power BI — on a single consistent dataset, with every number cross-verified across all four stages.

## Tools Used

- **Excel** — Data cleaning (duplicates, inconsistent text, missing values, date formatting)
- **MySQL (OneCompiler)** — Data storage and analytical queries, including window functions
- **Python (Jupyter Notebook)** — pandas, numpy, matplotlib, seaborn for exploratory analysis and visualization
- **Power BI** — Interactive dashboard with slicers, cards, and cross-filtering visuals

## Workflow

### 1. Data Cleaning (Excel)
- Removed 8 exact duplicate rows (608 → 600 unique records)
- Standardized the Region column (10 inconsistent spellings like "north", "NORTH", "West " → clean East/North/South/West)
- Fixed 3 mixed date formats into a single consistent DD-MM-YYYY format
- Handled missing values with context-appropriate strategies: median imputation for numeric fields (Quantity, Unit Price), zero-fill for Discount %, and "Unknown" for missing categorical fields (Customer Name, Payment Mode)

### 2. SQL Analysis (MySQL)
Loaded the cleaned dataset into a structured table and wrote 8 analytical queries, including:
- Regional sales and profit totals
- Top 5 products by revenue
- Monthly sales trend
- Discount % vs. profit margin by category
- Top-performing sales reps
- Payment mode revenue share
- Average order value by region
- **Best-selling category per region using a `RANK() OVER (PARTITION BY ...)` window function**

See [`sales_analysis.sql`](./sales_analysis.sql) for the full query set.

### 3. Python Analysis (Jupyter Notebook)
Built 5 visualizations to explore the data further:
- Sales by Region (bar chart)
- Top 5 Products by Revenue (horizontal bar chart)
- Monthly Sales Trend (line chart)
- Correlation Heatmap across Quantity, Unit Price, Discount %, Sales Amount, and Profit
- Profit Margin Distribution by Product Category (boxplot)

See [`sales_analytics_python.ipynb`](./sales_analytics_python.ipynb) for the full notebook with markdown insights.

### 4. Power BI Dashboard
An interactive dashboard combining all findings into one view:
- KPI cards: Total Sales, Total Profit, Total Orders
- Sales by Region (bar chart)
- Top 5 Products by Revenue (bar chart)
- Monthly Sales Trend (line chart)
- Payment Mode distribution (donut chart)
- Product Category distribution (donut chart)
- Region × Category performance matrix
- **Interactive Region slicer** — click any region to filter every visual on the dashboard simultaneously

![Dashboard Screenshot](./dashboard_screenshot.png)

## Key Insights

- **North region leads in total sales** (₹2.57 crore), followed closely by West (₹2.44 crore); East has the fewest orders but the highest average order value (₹1.42 lakh), suggesting fewer but higher-value customers.
- **Bookshelf is the top revenue-generating product** (₹53 lakh), outperforming higher-priced electronics.
- **Furniture has the strongest profit margin** (28.94%) with the lowest average discount (5.65%); Stationery has the highest discount (7.05%) and lowest margin (25.62%).
- **Discount percentage shows a -0.30 correlation with profit** — heavier discounting measurably reduces profitability. Sales Amount and Profit show a strong +0.87 correlation.
- **August 2025 was the peak sales month** (₹73.85 lakh).
- **Furniture leads in North and West regions; Electronics leads in East and South** — a clear regional product preference split.
- **Payment methods are fairly evenly distributed** (17–21% share each), with Credit Card slightly leading.

## Dataset

- 600 cleaned records (from 608 raw records)
- 13 columns: Order ID, Order Date, Customer Name, Region, Product Category, Product, Quantity, Unit Price, Discount (%), Sales Amount, Profit, Payment Mode, Sales Rep
- Date range: April 2025 – July 2026

## Repository Structure

```
├── sales_data_raw.csv              # Original raw dataset
├── sales_data_cleaned.xlsx         # Cleaned dataset (Excel)
├── sales_analysis.sql              # SQL table creation + 8 analysis queries
├── sales_analytics_python.ipynb    # Python EDA and visualizations
├── sales_dashboard.pbix            # Power BI dashboard file
├── dashboard_screenshot.png        # Dashboard preview image
└── README.md
```

## Author

Mownika V
[GitHub](https://github.com/Mownika-70) | [LinkedIn](https://linkedin.com/in/mownika-v-50988a275)
