# Almart Stores Sales Performance Analytics

**Ifunanya Odogwu | Business Analyst | Microsoft Excel · Retail Analytics**

An Excel-based business intelligence case study examining regional sales, product profitability, customer satisfaction and monthly performance across a full year of retail transactions.

[Professional portfolio](https://ifunanyaodogwu.vercel.app/)

## Original dashboard

![Almart Stores Excel dashboard](dashboard.webp)

The screenshot is the original report, before deduplication. The tables and findings below are based on the cleaned dataset, not the rounded screenshot totals.

## Business objectives

- Compare revenue and profit across regions and product categories.
- Understand customer satisfaction across markets.
- Identify high-contributing products and monthly sales trends.
- Support evidence-based commercial and retention decisions.

## Verified performance indicators (2025)

| Metric | Cleaned result |
|---|---:|
| Unique orders | 10,000 |
| Units sold | 14,477 |
| Total revenue | 1,720,500,000 |
| Total cost | 1,205,599,000 |
| Total recorded profit | 514,901,000 |
| Profit margin | 29.93% |
| Average customer rating | 3.86 |
| Date coverage | Jan 1–Dec 31, 2025 |

Monetary figures are in the source data's unspecified monetary units. The original dashboard displays dollar symbols, but no currency field establishes that unit or an exchange-rate conversion.

## Key insights

- **Regional performance:** North led revenue at 661,637,000 (38.46% of total) and average satisfaction at 4.70. East recorded the lowest revenue (280,520,000) and rating (3.02); West had a rating of 3.08.
- **Product concentration:** Electronics contributed 333,803,000 in profit (64.83% of total profit). The iPhone was the leading product by recorded profit (125,430,000).
- **Monthly sales:** January had the highest revenue (177,711,000) and February the lowest (121,690,000), a decline of 31.52%. December finished at 175,620,000. One year of observations is not enough to establish recurring seasonality.
- **Profitability:** Total recorded profit was 29.93% of revenue, using the supplied cost and profit fields. Other operating expenses were not provided, so this is not independently verified net profit.

## Approach

1. Compare the Sales Data sheets in the two supplied XLSX files.
2. Check missing values and remove 14 exact duplicate rows.
3. Validate unique order counts and reconcile revenue with quantity × unit price and profit with revenue − cost.
4. Aggregate cleaned results by region, product, category, month and payment method.
5. Use Excel PivotTables, charts and slicers in the existing dashboard to explore business performance.

## Recommendations

- Investigate factors behind lower customer satisfaction in East and West.
- Evaluate the risks of concentrated electronics profit and test complementary product offerings.
- Review the February downturn and collect multi-year data to establish whether patterns recur.
- Monitor product margins and regional performance before making expansion decisions.

These are proposed actions, not measured business outcomes.

## Project files

- [Original dashboard screenshot](dashboard.webp)
- [Regional performance](performance_by_region.csv)
- [Category performance](performance_by_category.csv)
- [Product performance](performance_by_product.csv)
- [Monthly performance](performance_by_month.csv)
- [Payment method performance](performance_by_payment_method.csv)
- [Example Excel calculations](Excel_Calculations.md)

## Data validation and limitations

The two XLSX Sales Data sheets match after removing an empty extra column in the Quadratic version. The original PivotTable counts 10,014 rows and includes 14 exact duplicates; its revenue and profit of 1,724,178,000 and 515,819,000 are therefore slightly higher than the cleaned figures. The original screenshot's profit KPI also appears to omit the million-unit suffix. This repository does not alter the user's existing dashboard. The XLSB version was not independently read because the necessary binary workbook reader was unavailable. No original workbook or customer names, order identifiers or individual transactions are included in this public package. Excel formula examples are documented separately; they are not extracted original formulas.
