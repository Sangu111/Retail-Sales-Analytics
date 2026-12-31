# Retail Sales Analytics & Business Process Automation

An end-to-end data analytics portfolio project using Python, MySQL, Power BI and Microsoft Power Automate Desktop to explore retail sales, profitability, customer behavior, order returns and shipping performance across 2023–2026.

The project transforms a Superstore workbook into validated analytical datasets, applies SQL queries to answer business questions, and presents findings in a three-page interactive Power BI report. Two desktop automation flows turn the cleaned dataset into a reusable Excel KPI summary and a threshold-based business exception report.

## Business objectives

- Monitor sales, profit, orders, customers, quantities and return rates.
- Identify high-performing products, categories, regions and customer segments.
- Examine monthly sales trends and year-over-year growth.
- Evaluate profitability, returned orders and shipping turnaround times.
- Automate recurring-style KPI report generation and flag business exceptions against configurable thresholds.

## Technology stack

| Tool | Purpose |
| --- | --- |
| Python 3.10, pandas | Data cleaning, validation, transformation and analysis |
| Jupyter Notebook, Matplotlib | Reproducible exploratory analysis and visualization |
| MySQL 8.0, MySQL Workbench | Relational data storage and business queries |
| Power BI Desktop, Power Query, DAX | Data modelling, measures and interactive reporting |
| Microsoft Power Automate Desktop (RPA) | Excel report automation, KPI monitoring and business exception detection |
| Excel and CSV | Data source, analytical exports and automation handoff |

## Dataset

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
    C --> G[Desktop flow 1: Sales report]
    G --> H[Excel KPI summary]
    H --> I[Desktop flow 2: Exception alerts]
    I --> J[Text report and notification]
```

Python and SQL are separate analytical layers; the Power BI report is not presented as a verified live MySQL connection. The two desktop flows run manually in sequence using the cleaned Excel export and its generated KPI summary. They do not directly call Power BI or MySQL.

## Key performance indicators

| KPI | Overall result |
| --- | ---: |
| Total sales | 2,326,534.35 |
| Total profit | 292,296.81 |
| Profit margin | 12.56% |
| Total order lines | 10,194 |
| Total orders | 5,111 |
| Total customers | 804 |
| Total quantity sold | 38,654 |
| Average order value | 455.20 |
| Returned orders | 296 |
| Return rate | 5.79% |
| Average discount | 15.54% |
| Loss-making order lines | 1,901 |
| Loss-making order line rate | 18.65% |
| Gross loss amount | 157,038.93 |

Monetary figures use the units in the source workbook. Orders and customers are counted using distinct IDs. Loss-making order lines are rows with negative profit, not distinct orders. Gross loss is the positive magnitude of negative profits; net profit already includes those losses.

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

## Power Automate Desktop implementation

### 1. Retail Sales Report Automation

**27 actions** | [Exported flow actions](PowerAutomate/Retail_Sales_Report_Automation.txt)

- Open the cleaned Excel workbook in read-only mode and read all rows into a data table.
- Initialize totals and iterate through 10,194 order lines using a For Each loop.
- Calculate total sales, net profit and quantity. Use an If condition to count negative-profit lines and accumulate gross loss.
- Create a new Excel workbook, write the six KPI values, autofit columns and save the report.
- Present the summary in a message dialog.

**Output:** `Results/Automated_Retail_Sales_Report.xlsx`

| Metric | Value |
| --- | ---: |
| Total records | 10,194 |
| Total sales | 2,326,534.35 |
| Total profit | 292,296.81 |
| Total quantity | 38,654 |
| Loss-making order lines | 1,901 |
| Total loss amount | 157,038.93 |

The generated workbook retains numeric values. The portfolio screenshot was manually formatted for readability; header styling and number formats in the workbook are not automated.

### 2. Retail Business Exception Alerts

**37 actions** | [Exported flow actions](PowerAutomate/Retail_Business_Exception_Alerts.txt)

Read the six-metric Excel report, extract the values into variables, calculate profit margin and loss-making line rate, and evaluate three independent conditions. Each breached threshold increments the alert count and adds a warning. A zero-alert branch produces an all-clear message.

| Business KPI | Actual | Illustrative threshold | Result |
| --- | ---: | ---: | --- |
| Profit margin | 12.56% | Minimum 15% | Warning |
| Loss-making line rate | 18.65% | Maximum 15% | Warning |
| Gross loss amount | 157,038.93 | Maximum 100,000 | Warning |

**Calculations**

- Profit margin = (Total Profit / Total Sales) × 100
- Loss-making line rate = (Loss-Making Order Lines / Total Records) × 100

**Output:** `Results/Retail_Business_Exception_Report.txt` (UTF-8) and an on-screen report dialog.

### Scenario testing

| Test | Minimum margin | Maximum loss rate | Maximum gross loss | Observed result |
| --- | ---: | ---: | ---: | --- |
| Exception scenario | 15% | 15% | 100,000 | 3 warnings |
| No-alert scenario | 10% | 20% | 200,000 | 0 warnings |

Both scenarios were tested on the same dataset. The original thresholds were restored afterward. These thresholds are demonstration settings, not actual retailer policy.

### Automation screenshots

The following evidence is stored under `Screenshots/PowerAutomate/` in the local project. Filename stems are listed so that the actual PNG or WebP extensions can be retained.

| Screenshot | Evidence |
| --- | --- |
| `01_Sales_Processing_Logic` | For Each and negative-profit conditions |
| `02_Automated_Report_Generation` | Excel report creation and save |
| `03A_Business_Alert_Logic`, `03B_Total_Loss_Alert` | Independent threshold checks |
| `04_Exception_Report_Generation` | Report text construction and output |
| `05_Automated_Excel_Report` | Six-metric Excel report (presentation formatting added manually) |
| `06_Business_Exception_Report` | Three-alert text report |
| `07_No_Alert_Test` | Zero-alert test with relaxed thresholds |
### Automated Retail Sales Report

Excel KPI summary generated using Power Automate Desktop.

![Automated Retail Sales Report](Screenshots/PowerAutomate/05_Automated_Excel_Report.png)

### Business Exception Report – 3 Alerts

Successful detection of three business threshold violations.

![Business Exception Report](Screenshots/PowerAutomate/06_Business_Exception_Report.png)

### Scenario Validation – 0 Alerts

Successful validation using relaxed business thresholds.

![No Alert Test](Screenshots/PowerAutomate/07_No_Alert_Test.png)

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
- KPI reconciliation across Python, SQL, Power BI and the automated Excel summary.
- Desktop RPA: Excel actions, variables, typed data tables, loops, conditional logic, file generation and business exception testing.

## Project organization

Recommended local project layout (publish only files cleared for sharing):

```text
Retail_Sales_Analytics_Project/
├── Dataset/                 # Source and cleaned data (keep private unless cleared)
├── Python/                  # Sanitized portfolio notebook
├── SQL/                     # Retail_Sales_Analysis.sql
├── PowerBI/                 # Local .pbix (review before sharing)
├── PowerAutomate/
│   ├── Retail_Sales_Report_Automation.txt
│   └── Retail_Business_Exception_Alerts.txt
├── Results/                 # Analysis and automation outputs
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Product_Regional_Analysis.png
│   ├── 03_Customer_Returns_Analysis.png
│   └── PowerAutomate/       # Workflow and test screenshots
├── Documentation/
│   └── Retail_Sales_Analytics_and_Business_Process_Automation_Documentation.docx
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

## Reproduce the desktop automation locally

1. Install Microsoft Power Automate Desktop and Microsoft Excel on Windows. Ensure the cleaned Excel dataset contains the `Sales`, `Profit` and `Quantity` headers and numeric values.
2. Create the `Dataset` and `Results` directories. Place `superstore_cleaned.xlsx` in `Dataset`.
3. Use the two exported action-text files in `PowerAutomate/` as implementation references. Create desktop flows in Sequence mode with Power Fx disabled (classic expressions). Copy the action sequence into the designer if compatible with your installed version, or recreate the actions; the first export includes a `FUNCTION Main_copy` wrapper, so use its inner actions in Main if required. These text files are not standalone executables or cloud-flow packages.
4. Adjust Launch Excel, Save Excel and Write text to file paths to match your machine. The original paths use `D:\Retail_Sales_Analytics_Project`. Ensure both flows use the same Excel report path and retain its six-row metric order.
5. Run `Retail_Sales_Report_Automation`, acknowledge the summary popup and verify that the Excel report exists. Run `Retail_Business_Exception_Alerts` afterward.
6. Test the original thresholds (15, 15, 100000) and the relaxed thresholds (10, 20, 200000). Restore the original values and rerun the second flow to restore the three-alert report.

If the text report appears unreadable in Notepad, read it as UTF-8 using PowerShell (adjust the location if needed):

```powershell
Get-Content -LiteralPath "D:\Retail_Sales_Analytics_Project\Results\Retail_Business_Exception_Report.txt" -Encoding UTF8
```

## Documentation

The end-to-end Word documentation covers the analytical workflow, SQL and DAX examples, desktop automation action groups, calculations, scenario testing and troubleshooting. See [project documentation](Documentation/Retail_Sales_Analytics_and_Business_Process_Automation_Documentation.docx).

## Validation and limitations

The portfolio notebook reproduced 15 recorded numerical checkpoints. Python and MySQL totals were reconciled after preserving source precision. The dashboard KPIs were checked against recorded results and slicer selections; the saved PBIX and live MySQL instance were not independently re-executed during documentation preparation.

The dataset is descriptive and does not include delivery dates, return reasons or refunds. The project does not make causal claims or forecast future sales.

The desktop automation outputs were checked against the cleaned workbook. Both warning and no-warning paths were observed. Desktop flows are manually initiated; there is no implemented cloud scheduling, unattended execution, email delivery or direct Power BI integration. The row-by-row sales report took approximately 18 minutes in an observed run, so no quantified time-saving claim is made.

Future improvements include input validation, division-by-zero handling, file error handling, configurable paths and thresholds, and more efficient bulk aggregation. Publish only sanitized code, approved reports and screenshots; keep raw or personal data and database credentials out of public Git history.

## Author

**Sangamesh** — MCA graduate | Microsoft Certified: Power BI Data Analyst Associate

Independent data analytics and business process automation portfolio project.
analytics portfolio project.
