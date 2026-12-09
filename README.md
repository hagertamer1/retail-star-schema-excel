# Retail Sales & Profit Dashboard (Star Schema in Excel)

An Excel data modeling project: a star schema built from retail transactions, cleaned with Power Query, and analyzed through Pivot Tables and an interactive dashboard.

![Dashboard](images/dashboard3.png)

## Data Model
One fact table (`Fact_Sales`, 20,000 invoices) connected to 7 dimensions: Customers, Products, Employees, Branches, Payment, Promotion, Calendar.

![Data Model](images/data_model.png)

## What I Did
- **Normalization:** split the region data out of the customers table into a separate `dregion` table (City & Governorate).
- **Keys:** linked primary and foreign keys using XLOOKUP.
- **Data cleaning (Power Query):** removed duplicates, standardized key formats, and trimmed extra spaces from `Dim_Branches` keys (e.g. `" BR-01 "`) that were breaking the relationships.
- **Data modeling:** built the star schema in the Excel Data Model with one-to-many relationships.
- **DAX measures:** Total Sales, Total Profit, Profit Margin %, Orders, AOV.
- **Analysis:** Pivot Tables, Pivot Charts, and Slicers.

## Modeling Note
Customer location (`dregion`) and branch location (`Dim_Branches`) are different concepts: customers do not always buy from a branch in their own city. They are kept separate and named clearly (`Customer City` vs `Branch`) to avoid misleading breakdowns.

## Key Metrics
- Sales: 10.4M
- Profit: 3.1M (30% margin)
- Invoices: 20,000

## Key Insights
- Beverages generate 21% of sales but only about 2% of profit (3.5% margin), while Home Care delivers 30% of sales and 45% of profit.
- 32 of 100 products are priced below cost.
- Margin drops from 36% with no discount to 24% at a 15% discount.
- Sales are flat year over year (-1.3%).

## Tools & Skills
Excel: Power Query, Power Pivot, Data Model, DAX, XLOOKUP, Pivot Tables, Pivot Charts, Slicers

## Files
- `Retail_Dashboard.xlsx`: final workbook
- `raw_data/`: original dataset
- `images/`: dashboard and data model previews
