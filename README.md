# E-Commerce Sales Dashboard (Power BI)

An interactive multi-page Power BI reporting solution analyzing e-commerce sales performance, discounting patterns, payment preferences, delivery turnaround, and regional/state-level revenue across India.

## Executive Summary

* **Total Customers:** 989
* **Total Orders:** 5K
* **Gross Revenue:** 6.24M
* **Total (Net) Revenue:** 5.11M
* **Total Discount Given:** 1.13M

## Dashboard Structure

* **Main Dashboard:** High-level KPI cards (customers, orders, gross revenue, total revenue, total discount) and core slicers for `Region`, `Product Category`, and `Payment Method`.
* **Page 1 — Regional & Payment Analysis:**
  * Donut chart of discount distribution by region (`West`: 295.18K / 26.12%, `North`: 285.15K / 25.23%, `East`: 279.13K / 24.70%, `South`: 270.79K / 23.96%).
  * Line chart comparing gross revenue vs. total revenue across `Card`, `Cash On Delivery`, and `Wallet`.
  * Clustered column chart comparing revenue metrics (`YTD revenue`, `gross revenue`, `total revenue`) by region.
  * Bar chart of maximum delivery days by region.
* **Page 2 — Category & Daily Revenue Trends:**
  * Bar chart of gross revenue by region (`West`: 1.64M, `North`: 1.57M, `South`: 1.52M, `East`: 1.52M).
  * Pie chart of total discount by category (`Electronics`: 393.41K / 34.81%, `Clothing`: 355.2K / 31.43%, `Home`: 214.13K / 18.95%, `Beauty`: 167.5K / 14.82%).
  * Area/line chart tracking daily `total revenue` across the month (`order_date` day-of-month view, peaking near day 8 and dipping sharply on day 31).
* **Page 3 — Geospatial View:**
  * Map visual (Microsoft Bing Maps) highlighting `First Product Category by State` across Indian markets.

## Key Takeaways

* **West leads revenue and discounting:** Generates the highest gross revenue (1.64M) and accounts for the largest share of discounts (26.12%).
* **Electronics & Clothing drive promotions:** Together they represent 66.24% of total discounts granted.
* **Card dominates checkout:** Highest gross and net revenue comes from card payments, followed by Cash On Delivery and Wallet.
* **Month-end drop-off:** Daily revenue stays relatively steady between ~150K and ~195K through day 30 before dropping near 100K on day 31 (worth checking for incomplete extract dates or cutoff filters).

## Data & Modeling Notes

* Source export includes report layout, theme (`CY26SU07.json`), data model, and DAX query artifacts (`DAXQueries/Query%201.dax`).
* Suggested next improvements:
  * Add a dedicated `DimDate` calendar table to replace auto-generated date hierarchy fields (`order_date.1.2`) and verify day-31 completeness.
  * Standardize currency formatting (`₹` or USD) and add explicit DAX measures for `Discount %` and `Average Order Value (AOV)`.
  * Clean zero-value `0K (0%)` callout labels on the regional donut chart.

## Repository Contents

* `ecommerce.pbix` (or exported report package) — Power BI report and data model
* `ecommerce.pdf` — Static 4-page visual export for quick review
* `README.md` — Project documentation
```[cite: 2, 3, 4, 5]
