# Swiggy Sales Analysis Dashboard

An interactive Excel dashboard for analyzing Swiggy sales data from January to August 2025. The dashboard provides one consolidated view of sales performance, orders, average order value, ratings, product demand, and regional performance.

![Swiggy Sales Dashboard](assets/swiggy-sales-dashboard.png)

## Project Overview

This project converts 197,430 Swiggy order records into an easy-to-use executive sales dashboard. It replaces manual, sheet-by-sheet reporting and helps business teams review performance by time, location, restaurant, food type, category, and dish.

## Dashboard Highlights

- **Total Sales:** INR 53.01M
- **Total Orders:** 197,430
- **Average Order Value:** INR 268.51
- **Average Rating:** 4.34
- **Rating Count:** 5.59M
- **Coverage:** 28 states, 28 cities, 993 restaurants, 59,064 dishes

The dashboard includes KPI cards, regional sales maps, monthly and daily sales trends, Veg versus Non-Veg sales, top restaurants, top cities, and quarterly performance.

## Key Insights

- Bengaluru is the leading city, generating approximately INR 5.46M in sales.
- Saturday has the highest weekday sales at approximately INR 7.78M, while Tuesday has the lowest at approximately INR 7.36M.
- Veg items contribute 63.8% of sales and 71.2% of orders.
- KFC, McDonald's, Pizza Hut, Burger King, and Domino's collectively account for 25.4% of total sales.
- Average rating remains consistently high at 4.34 across quarters.
- Pizza Hut and Srinagar are notable outliers for service-quality review among large restaurants and lower-rated cities.

## Data and Scope

The source data contains 197,430 item-level order rows and 14 columns for the period 1 January to 31 August 2025.

### Fields

- State, city, location
- Order date, month, day, quarter
- Restaurant name
- Category and dish name
- Food type
- Price in INR
- Rating and rating count

### Scope

- Clean and validate order-level data.
- Add month, day, and quarter fields.
- Display headline KPIs and interactive trend and ranking charts.
- Filter every view using month, quarter, state, city, food type, and restaurant selectors.

Live refresh, forecasting, machine-learning models, delivery time, discounts, delivery fees, customer details, and payment data are outside the project scope.

## Data Quality Notes

- No missing values were found in the source data.
- The source contains 27 duplicate rows that require review before final reporting.
- Q3 contains only July and August, so it should not be directly compared with full-quarter periods.
- Bengaluru has a substantially larger order volume than the other cities.
- Sales represents item price only; taxes, fees, and discounts are excluded.

## Files

- `Swiggy Sales Data.xlsx` - Source data and Excel dashboard
- `Swiggy sales analysis BRD.pdf` - Business requirements and analysis document
- `assets/swiggy-sales-dashboard.png` - Exported dashboard image used in this README

## How to Use

1. Download or clone this repository.
2. Open `Swiggy Sales Data.xlsx` in Microsoft Excel.
3. Use the slicers to filter the dashboard by month, quarter, state, city, food type, and restaurant.
4. Review the KPI cards and charts to compare sales performance and customer demand.
