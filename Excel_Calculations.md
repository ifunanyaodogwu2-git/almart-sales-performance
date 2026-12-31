# Example Excel calculations and PivotTable setup

These are reproducible examples for authorized use on the supplied data, not an extraction of the original workbook formulas.

## Data preparation

Convert the Sales Data range into an Excel Table named Sales. Remove exact duplicate rows using all columns before calculating totals. Check that Order ID is unique after cleanup.

## KPI formulas

```excel
=COUNTA(Sales[Order ID])
=SUM(Sales[Quantity Sold])
=SUM(Sales[Revenue])
=SUM(Sales[Cost])
=SUM(Sales[Profit])
=IFERROR(SUM(Sales[Profit])/SUM(Sales[Revenue]),0)
=AVERAGE(Sales[Customer Satisfaction Rating])
```

In order, these calculate unique orders after deduplication, units sold, revenue, cost, recorded profit, profit margin and average rating. Format the margin as a percentage with two decimals.

## PivotTable examples

| Rows | Values |
|---|---|
| Region | Sum of Revenue, Sum of Profit, Average of Customer Satisfaction Rating |
| Category | Sum of Revenue, Sum of Profit |
| Product Name | Sum of Profit, Sum of Revenue |
| Order Date (group by month and year) | Sum of Revenue, Sum of Profit |
| Payment Method | Sum of Revenue, Count of Order ID |

Use slicers for region and category. Use a common full-year date range for comparisons. Calculate margin as total profit divided by total revenue, rather than averaging transaction-level margins. The public aggregate CSVs can also be opened in Excel to explore the verified summaries.

Expected cleaned results: 10,000 orders, 14,477 units, 1,720,500,000 revenue, 514,901,000 recorded profit, 29.93% margin and 3.86 average rating.
