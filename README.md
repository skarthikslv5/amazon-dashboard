# Amazon Sales Dashboard

An Excel based sales analytics dashboard for exploring order volume, sales, profit, product and category performance, order outcomes, payment methods, fulfillment channels, and geographic results across Indian states. The workbook combines a 10,000 row order dataset with pivot summaries, charts, and a slicer.

> **Workbook:** `Amazon Sales Dashboard.xlsx`  
> **Currency:** Indian rupees (INR)  
> **Analysis period represented:** January 2024–August 2026 in the monthly summary

## Highlights

- **₹155.79M** total sales across **10,000 orders** and **24,926 units**.
- **₹33.17M** total profit, or approximately **21.3%** of sales.
- **Electronics & Mobiles** contributes **₹123.57M** in sales (about **79.3%** of total) and **₹26.31M** profit.
- **Laptop Backpack** is the highest-sales product in the workbook's product ranking, at **₹26.53M**.
- Order statuses include **8,147 delivered**, **868 shipped**, **500 cancelled**, and **485 returned**. The summary calculates a 4.85% return rate and 5.00% cancellation rate against all 10,000 orders.
- **UPI** has the largest payment-method sales total (**₹78.52M**); **Amazon (FBA)** has the largest fulfillment sales total (**₹107.53M**).
- **Maharashtra** leads the state summary with **1,840 orders** and **₹29.55M** in sales.
- Monthly sales range from about **₹3.89M** (April 2025) to **₹6.44M** (July 2026); see data caveat below.

## Workbook contents

| Sheet | Purpose |
| --- | --- |
| `DATA` | 10,000 order records and 14 source/calculated fields. |
| `PS1` | Order-level sales and profit fields, plus total sales, total profits, and order count calculations. |
| `PS1.2` | Monthly sales and profit pivot summary. |
| `PS2` | Category sales, profit, and units sold. |
| `PS2.1` | Product sales ranking (five products shown). |
| `PS3` | Order counts by status and return/cancellation rate calculations. |
| `PS3.1` | Order status counts by category. |
| `PS3.2` | Product profit summary. |
| `PS4` | Payment, fulfillment, and state summaries. |
| `DASHBOARD` | Embedded dashboard charts, including monthly trends, category comparisons, product sales, and order status. A slicer is also embedded in the workbook. |

## Dataset structure

The `DATA` sheet contains one row per order and these columns:

| Column | Description |
| --- | --- |
| `Order_ID` | Order identifier. |
| `Order_Date` | Order date. |
| `Category` | Product category. |
| `Product` | Product name. |
| `Quantity` | Units in the order. |
| `Unit_Price_INR` | Unit price in INR. |
| `Discount_Pct` | Discount fraction (for example, `0.25` means 25%). |
| `Total_Sales_INR` | Sales value in INR. |
| `Profit_INR` | Profit in INR. |
| `Payment_Method` | Payment method used. |
| `Fulfillment` | Fulfillment channel. |
| `Order_Status` | Current status: delivered, shipped, returned, or cancelled. |
| `Ship_State` | Indian state for shipment. |
| `Month-Year` | Month bucket derived from `Order_Date` for monthly analysis. |

## Tools and technology

- **Microsoft Excel workbook (`.xlsx`)** with worksheet data, formulas, pivot tables, pivot charts, and a slicer.
- No separate application code, package manifest, or external service configuration is present in the workbook. The README therefore describes the spreadsheet itself rather than a software stack.

## How to use

1. Download or clone the repository and locate `Amazon Sales Dashboard.xlsx`.
2. Open the workbook in Microsoft Excel. The workbook uses Excel pivot table, chart, and slicer features; compatibility can vary in other spreadsheet applications.
3. Use the dashboard charts and slicer to explore the summarized views. Review the `DATA` sheet for the underlying order-level records and the `PS*` sheets for the supporting summaries.
4. If you replace or append data, keep the existing column names and data types, then update the pivot table source ranges and refresh the pivot tables/charts in Excel. Check the monthly date field and formulas after changing the source data.

## Notes and data caveats

- The figures above are sums and counts shown by the workbook's pivot summaries and formulas; they are not independently audited business results.
- The monthly pivot/chart cache contains months through **August 2026**. Confirm the underlying date values and refresh the pivots before interpreting the latest-period trend; this workbook may contain illustrative or generated sample data.
- The workbook contains a row for `(blank)` in the monthly pivot summary, so some records may have a blank or ungrouped month value.
- The visible workbook title and data alone do not establish the data source, collection method, or whether records are real or synthetic.
