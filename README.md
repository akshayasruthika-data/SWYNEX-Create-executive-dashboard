# SWYNEX Task 3: Create Executive Dashboard

Simulated management reporting project (Power BI Internship). **All data is synthetic.**

## Tool
Power BI Desktop (Power Query Editor, Model view, DAX, report view)

## Starting point
The work continues from Task 2. The star schema (`fact_sales`, `dim_product`, `dim_date`), the relationships and the five DAX measures were reused. The Task 1 cleaning queries still feed `fact_sales`.

## Folders
| Folder | Contents |
|---|---|
| `input` | `practice-data.csv` (160 rows, 7 fields) and `data-dictionary.csv` |
| `tests` | `synthetic-test-missing.csv`, `synthetic-test-violation.csv` and the validation template |
| `output` | `executive_dashboard.pbix` and `validation-results.csv` |
| `evidence` | Dashboard and test screenshots (T01 to T04) |

## Workflow
`practice-data.csv` > `sales_audit` (checks each row) > `fact_sales` > relationships to `dim_product` and `dim_date` > measures > dashboard visuals

## Dashboard (page "Executive Dashboard")
| Visual | Fields | Purpose |
|---|---|---|
| Four KPI cards | Total Sales, Total Profit, Profit Margin %, Total Units | Headline numbers |
| Line chart "Monthly Sales Trend" | `dim_date[Year-Month]`, Total Sales | Sales trend by month |
| Bar chart "Sales by Region" | `fact_sales[region]`, Total Sales | Regional comparison, sorted high to low |
| Date range slicer "Select Date Range" | `dim_date[Date]` | Filters every visual |

The page "Checks" holds the Task 2 verification tables.

## Measures (from Task 2)
Total Units, Total Sales (units x price), Total Cost (units x cost), Total Profit and Profit Margin %. Formulas are in the Task 2 repository.

## Assumptions
- `price` and `cost` are per unit.
- Currency is not specified in the data dictionary, so no currency symbol is shown.
- Rows with problems are rejected by the cleaning query and never reach the dashboard. Missing values are not filled in.
- The slicer is saved on the full date range.

## Validation
Expected values were calculated separately from the CSV files, outside Power BI, and compared with the dashboard.

| Test | Input | Result |
|---|---|---|
| T01 | Normal practice data, full date range | Pass |
| T02 | Blank price and blank region | Pass |
| T03 | Duplicate sale_id and negative units | Pass |
| T04 | Date slicer 1 Feb to 31 Mar 2026 | Pass |

Details and evidence are in `output/validation-results.csv`.

## How to reproduce
1. Place the folder at `D:\SWYNEX-Task3`, or edit the file paths in `sales_raw` and `sales_audit`.
2. Open `output/executive_dashboard.pbix`.
3. To run a data test, change the path in `sales_audit` to a file in `tests`, then Close & Apply.
4. Restore the practice data path afterwards.
5. To check the slicer, set the Date slicer to 01-02-2026 to 31-03-2026, then reset it to the full range.

## Limitations
- File paths are fixed and must be edited on another computer.
- Only five months of data exist, so the trend has five points.
- The profit margin is high (about 90%) because the synthetic cost values are small compared with prices.
- Currency is unknown, so values are shown without a currency symbol.
- Chart data labels in some screenshots are rounded (for example 146K), while the cards show exact values.
- The tests check the dashboard visually against separately calculated values, not through automated tests.
