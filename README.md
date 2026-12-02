# Sales Dashboard (Excel)

An interactive sales dashboard built in Microsoft Excel. It turns 2,000 sales orders from 2026 into KPI cards, five charts, pivot-based summaries, and slicers and a timeline for filtering.

![Dashboard preview](dashboard.png)
<!-- Add a screenshot: open the Dashboard sheet in Excel, press Win+Shift+S, save as dashboard.png in this folder. -->

## Contents

| File | Description |
|---|---|
| `Sales_Dashboard.xlsx` | The workbook (3 sheets, pivot tables, charts, slicers, timeline) |
| `README.md` | This documentation |

## Requirements

- Microsoft Excel 2013 or later (Excel for Windows or Mac). Slicers and the timeline do not work in older versions or most online viewers.
- No macros and no add-ins are required.

## Workbook structure

### 1. `Sales_Data` (raw data)

The source table, named `Sales_Data` (Excel table, A1:L2001). Each row is one order.

| Column | Field | Type | Notes |
|---|---|---|---|
| A | Order ID | Text | Unique per row (e.g., `ORD-1001`) |
| B | Date | Date | Order date, 1 Jan 2026 to 31 Dec 2026 |
| C | Region | Text | North, South, East, West, Central |
| D | Sales Channel | Text | Online, Retail Store, Corporate Sales, Marketplace |
| E | Customer Type | Text | New, Returning |
| F | Product Category | Text | Accessories, Storage, Networking, Computers, Monitors, Office Supplies |
| G | Product | Text | 28 products |
| H | Salesperson | Text | 15 salespeople |
| I | Quantity | Number | Units per order |
| J | Unit Price | Currency | Price per unit |
| K | Discount | Percent | Discount rate, e.g., 0.05 = 5% |
| L | Revenue | Currency | Quantity × Unit Price × (1 − Discount) |

### 2. `Supporting _Pivots` (calculation layer)

Pivot tables that feed the dashboard. Do not delete them; the charts and the top-5 table depend on them.

- **Summary block (B3:J16):** Total Revenue, Total Orders, Total Quantity Sold, Average Order Value.
- **Breakdown tables (B19 onward):** Revenue by Month, by Region, by Product Category, by Sales Channel, and Top 5 Products by Revenue.

### 3. `Dashboard` (presentation)

- **KPI cards:** Total Revenue, Total Orders, Total Quantity Sold, Average Order Value.
- **Charts:**
  - Revenue by Month (line chart)
  - Revenue by Region (bar chart)
  - Revenue by Product Category (bar chart)
  - Revenue by Sales Channel (doughnut chart)
  - Top 5 Products by Revenue (bar chart)
- **Filters:** Slicers for Region, Sales Channel, Customer Type, and Product Category, plus a timeline for Date.
- **Date updated through:** `=MAX(Sales_Data[Date])`, shows the latest order date in the data.

## How to use

1. Open `Sales_Dashboard.xlsx` and go to the **Dashboard** sheet.
2. Click a slicer button (for example, a region) to filter every pivot and chart at once. Hold Ctrl to select several items.
3. Drag the timeline handles to limit the period.
4. Clear filters (the eraser icon at the top right of each slicer) to return to the full-year view.
5. To add new orders, paste them below the last row of `Sales_Data`. The table expands automatically. Then go to **Data > Refresh All** so the pivots and charts update.

## Key figures (full dataset, no filters)

| Metric | Value |
|---|---|
| Orders | 2,000 |
| Total revenue | $2,452,084.30 |
| Units sold | 5,552 |
| Average order value | $1,226.04 |
| Top product | Gaming Laptop ($432,576) |

## Currency

Amounts are displayed in US dollars ($). Only the display format changed. The stored numbers were not converted. If the source data was recorded in another currency, convert the values before using the figures for decisions.

## Known limitations

- **Saved filter state:** The file is saved with the timeline set to 1 Jan to 31 Mar 2026 and slicers applied. The KPI cards therefore show a filtered subset (8 orders). Clear all filters to see full-year totals.
- **Static KPI cards:** The numbers on the four KPI cards are typed text boxes, not formulas. They will not update when data or filters change. Pivot values are live; cards are not.
- **Revenue is a stored value:** The Revenue column holds calculated numbers, not formulas. If you change Quantity, Unit Price, or Discount, Revenue will not update unless you replace the column with the formula `=I2*J2*(1-K2)`.
- **Unit price varies within products:** Each product has several different unit prices across orders. Confirm this is expected (for example, price changes or bundle pricing).
- **Pivots need refreshing after data changes:** Use Data > Refresh All.

## Changelog

- **v1.1:** Changed currency display from South African Rand (R) to US dollars ($), including pivot tables, chart labels, and KPI cards. Fixed the display format for values under 1,000, which previously showed incorrectly (for example, "R 044" for 43.65).
- **v1.0:** Initial dashboard with pivot-based KPIs, five charts, four slicers, and a date timeline.
