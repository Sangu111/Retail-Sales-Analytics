# E-Commerce Sales & Business Performance Analytics

An end-to-end data analytics portfolio project using Python, MySQL and Power BI to explore retail sales, profitability, customer behavior, order returns and shipping performance across 2023–2026.

The project transforms a Superstore workbook into validated analytical datasets, applies SQL queries to answer business questions, and presents findings in a three-page interactive Power BI report.

## Business objectives

- Monitor sales, profit, orders, customers, quantities and return rates.
- Identify high-performing products, categories, regions and customer segments.
- Examine monthly sales trends and year-over-year growth.
- Evaluate profitability, returned orders and shipping turnaround times.

## Technology stack

| Tool | Purpose |
| --- | --- |
| Python 3.10, pandas | Data cleaning, validation, transformation and analysis |
| Jupyter Notebook, Matplotlib | Reproducible exploratory analysis and visualization |
| MySQL 8.0, MySQL Workbench | Relational data storage and business queries |
| Power BI Desktop, Power Query, DAX | Data modelling, measures and interactive reporting |
| Excel and CSV | Data source and analytical exports |

## Dataset
**Data Source:** [Tableau Public – Sample Superstore Dataset](https://public.tableau.com/app/learn/sample-data)

This project uses Tableau's fictional retail dataset for educational and portfolio purposes.

The Superstore workbook contains three related worksheets: Orders (10,194 order lines), Returns (296 returned order IDs) and People (four regional managers). Order ID is repeated across product lines; Row ID uniquely identifies each line.

Data preparation retained all 10,194 order lines and expanded the Orders dataset from 21 to 23 columns by adding `Shipping Days` and `Year_Month`. Negative profit values were retained because they represent legitimate business losses.

## Project workflow

```mermaid
flowchart LR
    A[Superstore workbook] --> B[Python data preparation]
    B --> C[Cleaned data and analysis exports]
    C --> D[MySQL relational analysis]
    A --> E[Power BI report]
    B --> F[KPI reconciliation]
    D --> F
    E --> F
```

Python and SQL are separate analytical layers; the report is not presented as a verified live MySQL connection.

## Key performance indicators

| KPI | Overall result |
| --- | ---: |
| Total sales | 2,326,534.35 |
| Total profit | 292,296.81 |
| Profit margin | 12.56% |
| Total orders | 5,111 |
| Total customers | 804 |
| Total quantity sold | 38,654 |
| Average order value | 455.20 |
| Returned orders | 296 |
| Return rate | 5.79% |
| Average discount | 15.54% |

Monetary figures use the units in the source workbook. Orders and customers are counted using distinct IDs.

## Power BI dashboard

### 1. Executive Overview

Nine KPI cards, monthly sales trends and category sales comparisons, with Year, Region and Segment slicers.

![Executive Overview](Screenshots/01_Executive_Overview.png)

### 2. Product & Regional Analysis

Previous-year sales and YoY growth, category sales and profits, regional profit, top ten products, regional manager performance and sub-category profitability. Conditional colors distinguish positive and negative profit.

![Product and Regional Analysis](Screenshots/02_Product_Regional_Analysis.png)

### 3. Customer & Returns Analysis

Customer and returns KPIs, sales by customer segment, top ten customers, category return rates and average shipping days by ship mode.

![Customer and Returns Analysis](Screenshots/03_Customer_Returns_Analysis.png)

## Business findings

- **Sales growth:** 2026 sales reached 745,567.53, up 21.44% compared with 2025.
- **Category performance:** Technology leads sales at 839,893.35. Furniture generated 754,747.91 in sales but only a 2.61% profit margin, making it a priority for profitability analysis.
- **Regional performance:** West leads regional profit (110,798.64); Central has the lowest regional profit margin (7.92%).
- **Customer segments:** Consumer accounts for 50.32% of sales; Home Office has the highest segment profit margin (14.02%).
- **Returns:** Technology has the highest category return rate (7.88%). Category return counts overlap where an order spans multiple categories.
- **Fulfillment:** Standard Class handles the most orders (3,068) and averages 5.00 calendar days from order to shipment. Shipping duration here is time to ship, not delivery time.

These findings suggest investigating discount and product mix, regional profitability and the reasons behind returns. The available data does not establish causal explanations.

## Analytical skills demonstrated

- Data type conversion, duplicate and null checks, feature engineering and export using pandas.
- Exploratory analysis, grouped metrics, time-series analysis and visualization.
- SQL aggregation, joins, CASE expressions, subqueries, common table expressions and ranking functions.
- Power BI data modelling, DAX measures, date-based comparisons, slicers and conditional formatting.
- KPI reconciliation across Python, SQL and Power BI.

## Project organization

Recommended local project layout (publish only files cleared for sharing):

```text
Retail_Sales_Analytics/
├── Dataset/                 # Source and cleaned data (keep private unless cleared)
├── Python/                   # Sanitized portfolio notebook
├── SQL/                      # Retail_Sales_Analysis.sql
├── Power BI/                 # Retail_Sales_Analytics.pbix (review before sharing)
├── Results/                  # Analysis exports (review before sharing)
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Product_Regional_Analysis.png
│   └── 03_Customer_Returns_Analysis.png
├── Documentation/            # Retail_Sales_Analytics_Project_Documentation.docx
└── README.md
```

## Reproduce the analysis locally

1. Obtain an authorized copy of the Superstore workbook containing the Orders, Returns and People worksheets. Keep it in `Dataset/` or set the notebook's input path accordingly.
2. Install Python 3.10 and the required packages:

   ```bash
   python -m pip install pandas matplotlib openpyxl xlrd mysql-connector-python ipykernel notebook
   ```

3. Launch Jupyter Notebook (`jupyter notebook`), select the Python 3.10 kernel and run the sanitized `Retail_Sales_Analytics_Portfolio.ipynb`. The notebook contains an optional export workflow.
4. To reproduce the SQL analysis, configure MySQL 8.0 locally, create the `ecommerce_analytics` schema, load the three tables, and execute the relevant queries in `Retail_Sales_Analysis.sql`. Keep database credentials out of tracked files. Avoid inserting duplicate data into an already populated schema.
5. Open the local `.pbix` file in Power BI Desktop. Update the source paths in Power Query if needed, refresh the data and explore the report filters. If the report is not cleared for public distribution, use the screenshots and documentation as the portfolio preview.

## Validation and limitations

The portfolio notebook reproduced 15 recorded numerical checkpoints. Python and MySQL totals were reconciled after preserving source precision. The dashboard KPIs were checked against recorded results and slicer selections; the saved PBIX and live MySQL instance were not independently re-executed during documentation preparation.

The dataset is descriptive and does not include delivery dates, return reasons or refunds. The project does not make causal claims or forecast future sales.

## Author

**Sangamesh** — MCA graduate | Microsoft Certified: Power BI Data Analyst Associate

Independent data analytics portfolio project.
