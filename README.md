# 🛍️ ABC Store Sales Dashboard (Excel Project)

An interactive Excel dashboard that tracks ABC Store's 2022 sales (orders, revenue, channels, states and customer groups) on a single screen, filtered by month, category and channel.

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)
![PivotTables](https://img.shields.io/badge/PivotTables-Analysis-orange)

![ABC Store Sales Dashboard](abc-store-dashboard.png)

*Preview: all months, categories and channels.*

## 📌 Table of Contents

- [Project Purpose](#-project-purpose)
- [Dataset Information](#-dataset-information)
- [Tools Used](#-tools-used)
- [Data Cleaning Steps](#-data-cleaning-steps)
- [Analysis](#-analysis)
- [Key Findings](#-key-findings)
- [How to Use](#-how-to-use)
- [Known Limitations](#-known-limitations)

## 🎯 Project Purpose

The store sells through several online channels and needs one view of who is buying, where and through which channel. This dashboard answers:

- How do orders change month by month?
- Do men or women contribute more to sales?
- What share of orders is delivered, returned, cancelled or refunded?
- Which states generate the most sales?
- Which age groups order the most?
- Which channels bring in the most orders?

## 📊 Dataset Information

The raw data and the cleaned data are both stored inside the workbook, so no separate data file is needed.

| Property | Detail |
|---|---|
| File | `abc-store-sales-dashboard.xlsx` |
| Raw data sheet | ` Abc Store raw data` |
| Cleaned data sheet | `filtered power query sheet data` |
| Records | 31,047 order lines (28,471 unique order IDs) |
| Period | 2022 |
| Raw columns | 19 |

| Column | Description |
|---|---|
| `index` | Row number |
| `Order ID`, `Cust ID` | Order and customer identifiers |
| `Gender`, `Age` | Customer details |
| `Date` | Order date |
| `Status` | Delivered, Returned, Cancelled or Refunded |
| `Channel` | Sales channel, such as Amazon or Myntra |
| `SKU`, `Category`, `Size` | Product details |
| `Qty` | Quantity ordered |
| `currency`, `Amount` | Currency (`INR`) and order line value |
| `ship-city`, `ship-state`, `ship-postal-code`, `ship-country` | Delivery location |
| `B2B` | Whether it is a business order |

## 🛠 Tools Used

- **Microsoft Excel**: data storage, dashboard design and reporting
- **Power Query**: data cleaning and added columns
- **PivotTables and PivotCharts**: summaries and visuals
- **Slicers**: month, category and channel filtering

## 🧹 Data Cleaning Steps

All steps are performed in Power Query, reading directly from the raw data table in the same workbook.

1. Standardised `Qty` by replacing the text values `One` and `Two` with `1` and `2`.
2. Standardised `Gender` (`W` → `Women`, `M` → `Men`).
3. Set the data types for amount, age, date, quantity and postal code.
4. Added an `Age Group` column (see table below).
5. Removed the `ship-country` and `currency` columns, which each hold a single value.
6. Added a `Month Name` column from the order date.

| Age Group | Age |
|---|---|
| Young Adult | 25 and below |
| Adult | 26 to 35 |
| Middle Adult | 36 to 45 |
| Mature Adult | 46 to 55 |
| Senior | 56 to 65 |
| Elder | 66 and above |

## 📈 Analysis

| Area | Metric | Visual |
|---|---|---|
| Monthly trend | Order count by month | Column and line chart |
| Gender | Share of sales amount | Pie chart |
| Order status | Share of orders by status | Pie chart |
| States | Top 5 states by sales amount | Bar chart |
| Age and gender | Share of orders by age group | Clustered column chart |
| Channels | Share of orders by channel | Pie chart |

## 💡 Key Findings

Based on all 31,047 order lines.

| Metric | Value |
|---|---|
| Total sales amount | ₹21,176,377 |
| Units sold | 31,237 |
| Average value per order line | ₹682 |
| Delivered | 92.3% |

- **Women drive most sales.** They account for 64% of the sales amount and 69% of order lines.
- **March is the strongest month** (₹1.93M) and November the weakest (₹1.62M).
- **Three channels dominate.** Amazon (35.5%), Myntra (23.4%) and Flipkart (21.6%) bring in about 80% of order lines.
- **Maharashtra leads the states** with ₹2.99M, followed by Karnataka (₹2.65M) and Uttar Pradesh (₹2.10M).
- **Customers aged 26 to 45 are the core group,** with about half of all order lines.
- **Sets earn the most.** The `Set` category brings in 49.6% of sales, followed by `kurta` at 23.4%.

### Suggested Actions

- Focus marketing on women aged 26 to 45.
- Prioritise stock and promotions on Amazon, Myntra and Flipkart.
- Plan inventory around the leading states and the `Set` and `kurta` categories.

## 🚀 How to Use

**Requirements:** Microsoft Excel for Windows with Power Query (Microsoft 365 recommended).

1. Clone or download this repository.
2. Open `abc-store-sales-dashboard.xlsx` and go to the **Dashboard** sheet.
3. Use the **Month**, **Category** and **Channel** slicers to filter the report.

**To refresh the data:** the query reads from the raw data table inside the workbook, so there is no file path to change.

1. Add or edit rows in the raw data sheet.
2. Click **Data → Refresh All**.
3. Click **Refresh All** a second time so the PivotTables pick up the updated query output.

### Repository Structure

```
├── README.md
├── abc-store-dashboard.png
└── abc-store-sales-dashboard.xlsx
```

## ⚠️ Known Limitations

- **Date coverage:** every record is dated the 4th, 5th or 6th of a month, so monthly figures do not represent full months.
- **Orders Vs Sales chart:** both series are counts (`ship-city` and `Order ID`), so the chart does not show sales amount.
- **Age group chart:** although titled "sales in %", it shows the share of orders, not of sales amount.
- **Order Status legend:** the `Returned` entry is cut off in the chart (3.4% of orders).
