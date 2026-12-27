# Retail Sales & Profitability Analysis Dashboard

## Objective

This Power BI case study analyzes US Superstore retail performance across sales, profit, discounting, and regional segments—moving beyond descriptive reporting to pinpoint margin erosion in Furniture and establish concrete commercial pricing rules.

## Tools & Technologies

* **Power BI Desktop** (Executive dashboard design, custom 2-color theme, interactive cross-filtering)
* **DAX & Data Modeling** (Calculated columns, loss-tracking KPIs, dynamic region-aware recommendations)
* **Power Query / Data Preparation** (Superstore transactional dataset)

## Dataset

* **Superstore Retail Dataset** (`Superstore` table embedded in `Dashboard.pbix`)
* Covers order dates, regions, categories, sub-categories, products, sales, profit, and discount levels

## Dashboard Overview

### Page 1: Sales Overview
* **Executive KPI Strip:** Total Orders, Total Sales (`$`), Total Profit (`$`), and Profit Margin (`%`)
* **Sales by Year & Month (`$`):** Clean trend line with non-overlapping peak data labels and currency-formatted axes
* **Category Performance:** Side-by-side **Profit by Category (`$`)** and **Sales by Category (`$`)** comparison highlighting the Furniture revenue-to-profit gap
* **Commercial Pricing Rules Block:** Actionable left-rail decision panel paired with interactive **Region** filtering

### Page 2: Profitability Analysis
* **Profit by Sub-Category (`$`):** Isolates chronic loss-makers (**Tables** and **Bookcases**) from profit leaders
* **Product-Level Profit Breakdown (`$`):** Granular SKU table ranking top contributors and worst loss drivers
* **Impact of Discount on Profitability (`$`):** Scatter analysis with break-even and 30% high-discount reference lines showing where discounting destroys margin

## Analytical Layer & Commercial Pricing Rules

To diagnose why Furniture generates high revenue yet sits near ~$18K in net profit, the analysis incorporates discount-tier segmentation (`0%`, `1–15%`, `16–30%`, `30%+`) and loss-making order metrics (`Loss-Making Orders %`, `Total Lost Profit`, and `Furniture Margin Recovery (20% Cap)`):

1. **Cap Furniture Discounts at 20%:** Eliminates negative-margin orders on Tables and Bookcases, directly recovering lost Furniture profit.
2. **Gate 30%+ Clearance Orders:** Requires regional manager sign-off on any discount above 30%, where orders consistently fall below break-even.
3. **Shift Promo Spend to Technology & Office Supplies:** Reallocates volume incentives to categories that maintain resilient net margins under 1–15% promotions.

## Dashboard Preview

### Sales Overview

![Sales Overview](Sales_Overview.png)

### Profitability Analysis

![Profitability Analysis](Profitability_Analysis.png)

## Repository Contents

* `Dashboard.pbix` — Power BI Desktop dashboard file (executive 2-color Navy & Teal design)
* `Sales_Overview.png` — Page 1 dashboard preview
* `Profitability_Analysis.png` — Page 2 dashboard preview
* `README.md` — Project documentation and commercial recommendations

## Author

Kulraj Singh
