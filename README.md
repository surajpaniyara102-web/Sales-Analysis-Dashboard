# Sales-Analysis-Dashboard
# Global Electronics Sales & Profit Dashboard (Power BI)

![Dashboard Preview](dashboard_preview.png)

## Project Overview
An interactive Power BI dark-mode dashboard analyzing global sales performance, pricing discounts, and profitability across 10 electronics product lines and 10 international markets.

## Dataset Summary
- **Total Records:** 2,200+ transactions
- **Products Covered:** Laptop, Camera, Smartphone, Tablet, Monitor, Printer, Smartwatch, Headphones, Keyboard, Mouse
- **Countries Covered:** USA, UK, Germany, France, Canada, Australia, Japan, India, UAE, Brazil
- **Key Fields:** `OrderID`, `Product`, `Country`, `Price`, `Units Sold`, `Discount`, `Revenue`, `Profit`

## Key Features & Business Insights
- **Profitability Tracking:** Identifies high-margin products (such as Laptops and Cameras) alongside loss-making transactions where high discounts erode profit margins.
- **Regional Performance:** Compares revenue and net profit across global markets while handling missing country records cleanly.
- **Discount Impact Analysis:** Evaluates how discount tiers (`0%` to `25%`) affect unit volume versus bottom-line profit.
- **Interactive Slicers:** Allows dynamic filtering by **Country**, **Product**, and **Discount** levels.

## Tools & Techniques Used
- **Power BI Desktop:** Interactive dark-theme UI design, KPI cards, and cross-filtering visuals.
- **Power Query:** Data cleaning, missing-value handling, and data type standardization.
- **DAX:** Custom calculated measures for Total Revenue, Net Profit, Profit Margin %, Total Units Sold, and Average Discount %.

## How to Use This Project
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Use the dashboard slicers to explore revenue and profit breakdowns by country and product.
