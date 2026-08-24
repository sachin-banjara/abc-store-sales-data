# ABC Store — Annual Sales Report

password: **12345**

Dashboard preview showing ABC Store's orders vs sales trend by month, channel-wise order share pie chart, men vs women sales split, order status breakdown, top 5 states by sales, and age-group-wise sales by gender

![dashboard-image](ddashboard-image.png)

## Project Purpose

ABC Store wants to grow sales in the coming year. Before planning that, they needed a clear picture of how last year went — which channels and products work, who the customers are, and how many orders are being lost to cancellations and returns. This project turns raw 2022 order data into one interactive Excel dashboard that answers those questions and supports next year's sales strategy.

## Dataset Information

- 31,047 order-line records, January to December 2022
- Key fields: Order ID, Customer ID, Gender, Age, Date, Status, Channel, SKU, Category, Size, Qty, Amount, Ship City/State, B2B flag
- All orders in INR, shipped within India

## Tools Used

- Microsoft Excel
- Power Query — data cleaning
- PivotTables — 6 tables powering the analysis
- Slicers — Month, Category, Channel
- Charts — combo line + bar, pie, doughnut, bar

## Data Cleaning Steps

1. Loaded raw data into Power Query
2. Removed `currency` and `ship-country` — constant across all rows, no analytical value
3. Added `Month Name`, extracted from Date
4. Added `Age Group`, bucketing Age into 6 groups (Young Adult, Adult, Mature Adult, Middle Adult, Senior, Elder)
5. Loaded the cleaned table into the sheet all pivot tables connect to

No manual formulas used — cleaning is all Power Query steps, and every dashboard number comes from PivotTable aggregation.

## Analysis

Questions the dashboard is built to answer:

- Which month, channel and category bring in the most sales?
- Do Men or Women place more orders, and who spends more?
- What share of orders is delivered vs. cancelled, returned or refunded?
- Which states are the biggest markets?
- Which age group buys the most, and does that differ by gender?

## Important Findings

- Total sales: ₹2.12 Cr across 28,471 orders (avg order value ₹682)
- Amazon leads channels (35.5%), then Myntra (23.4%) and Flipkart (21.6%)
- "Set" is the top category (₹1.05 Cr) — over 2x the next, kurta (₹49.6 lakh)
- Women drive 64% of orders and ₹1.36 Cr in sales, nearly double Men's ₹76 lakh
- 92.3% of orders are delivered fine; ~7.7% are lost to cancellations, returns and refunds combined
- Maharashtra and Karnataka are the top 2 states by sales
- Adult and Middle Adult age groups are the core buyers, across both genders
- Sales peak in March and decline steadily toward year-end
- B2B is just 0.6% of orders — this is almost entirely a B2C business

## How to Use the Project

1. Open the **Dashboard** sheet — the main view
2. Filter everything live using the Month, Category and Channel slicers
3. Check the **Pivot Table** sheet for the exact numbers behind any chart
4. Raw data and cleaned data sit in their own separate sheets, kept untouched for reference
5. If a sheet is locked for editing, password: **12345**
