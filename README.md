# Retail-Sales-Excel-PowerBi-Snowflake
Turning four years of Superstore sales into an interactive dashboard that shows where discounts turn profit into loss.
RETAIL SALES ANALYSIS: EXCEL, SNOWFLAKE AND POWER BI

Turning four years of Superstore sales (2014 to 2017) into an interactive dashboard that shows where discounts turn profit into loss.

THE PROBLEM
A retail chain has about 10,000 sales lines that management cannot read in a spreadsheet. They need to know which regions and categories drive profit, which products lose money because of discounting, and how sales trend over time.

WHAT WE BUILT

Excel: cleaned and prepared the data (9,993 order lines, correct data types, duplicate removed).
Snowflake: hosts the prepared data in the cloud.
Power BI: a data model (Superstore, DateTable, Customers), DAX measures and a 3-page interactive dashboard.

DASHBOARD PAGES
Executive Overview: KPI cards, monthly trend, profit by region, category and sub-category.
Discounts and Profitability: profit by discount band, sub-category profit and loss-making products.
Geographic Analysis: map and ranked chart of profit by state.
KEY FINDINGS

$2.30M in sales and $286.4K in profit (12.5% margin).
Sales discounted above 20% brought in $362K and lost $135K. Sales at 20% or less earned $421.8K.
Furniture has only a 2.5% margin. Tables lose $17.7K.
299 products lose money. Ten of 49 states lose money, led by Texas, Ohio, Pennsylvania and Illinois.
The Central region has the highest average discount (24%) and the lowest margin (7.9%).

RECOMMENDATIONS
Cap discounts at 20% with approval needed above that. Review Tables, Bookcases and the worst-performing products. Audit discounting in Central, Texas, Ohio, Pennsylvania and Illinois.

REPOSITORY CONTENTS

superstore-Cleaned Data.xlsx: cleaned dataset
SUPERSTORE ANALYSIS Team 3.pbix: Power BI dashboard
Write-up and Snowflake setup note

TEAM
Zoha Zanjbeel (Power BI), Tayyaba Attique (Snowflake), Unaiza Farooq (Excel cleaning), Filzah (Excel preparation and analysis)
