# 📊 Retail Store Manager & City Performance Dashboard (Power BI)

An end-to-end Business Intelligence dashboard built in Power BI to analyze **$1.92M in sales**, **1,952 orders**, and **$224K in profit** across store managers, cities, product categories, and customers for 2015.

## 🎯 Business Problem
Store leadership and regional managers lacked a single consolidated view to monitor store-level and city-level performance. Existing reporting made it difficult to:
- Compare manager performance in units sold and revenue generated
- Identify top-performing cities and underperforming markets
- Track monthly order volume, sales, and profit trends
- Understand which product categories and sub-categories drive profit vs. revenue
- Identify high-value customers and top-selling product containers

## 💡 Solution
Built a **2-page interactive Power BI report** (Manager Dashboard & City Dashboard) with dynamic slicers for **Manager** and **City**, enabling drill-down into sales, profit, order quantity, product mix, customer rankings, and manager leaderboards.

## 📈 Key KPIs (2015 Overall)
| Metric | Value |
|---|---|
| Total Ordered | 1,952 |
| Total Sales | $19,24,338 (~$1.92M) |
| Total Profit | $2,24,078 (~$224K) |
| Reporting Period | Jan 2015 – Jun 2015 |
| Top City | Los Angeles ($154,806) |
| Top Manager | Erin ($592,171) |
| Top Customer | Kristine Connolly ($50,475) |

## 📄 Dashboard Pages

### Page 2: Manager Dashboard
- **KPI Cards**: Ordered (1,952), Sales ($1.92M), Profit ($224K)
- **Ordered by Month** bar chart: Jan 370 → Jun 306 (declining order volume)
- **Sales by Month** bar chart: Apr $0.39M → Mar $0.27M
- **Profit by Month** bar chart: peaks in May & June at $67K
- **Sales by Product** donut chart: Office Supplies $167K, Furniture $152K, Technology $138K
- **Profit by Product** donut chart: Office Supplies $16K, Technology $12K, Furniture $7K
- **City Performance Table**: Units + Sales by city (Los Angeles, NYC, Washington, Boston, Seattle, Detroit, Philadelphia, Chicago, Madison, Miami)
- **Product Sub-Category & Container Table**: Sales by sub-category and container type

### Page 4: City Dashboard
- **KPI Cards**: Ordered (1,952), Sales ($1.92M), Profit ($224K)
- **Monthly Trend Line Chart**: Orders, Profit, Sales (Jan–Jun 2015)
- **Order Quantity by Month**: peaks at ~5.8K in May 2015
- **Profit by Product** bar chart: Office Supplies (~$16K) > Technology (~$12K) > Furniture (~$7K)
- **Product Sub-Category Table** with container type
- **Top Customers Table**: Kristine Connolly ($50,475), Nina Horne Kelly ($48,295), Toni Swanson ($32,194)
- **Manager Leaderboard Table**: Erin (7,031 units, $592,171), William (6,617 units, $526,777), Chris (6,575 units, $448,285), Sam (5,045 units, $357,105)

## 🔍 Key Business Insights
1. **Manager concentration**: Top manager Erin drives ~31% of total sales ($592K), followed by William ($527K) — top 2 managers contribute over 58% of revenue.
2. **City concentration**: Los Angeles ($154.8K) and New York City ($145K) account for ~15.5% of sales; Madison has the highest sales-per-unit efficiency ($20,974 on just 51 units).
3. **Order volume declining**: Monthly orders dropped from 370 (Jan) to 306 (Jun) — a ~17% decline requiring demand-side investigation.
4. **Profit peaks late**: Profit surged from near-zero in Jan/Mar to $67K in May & Jun, suggesting margin improvement or seasonal cost structure.
5. **Office Supplies win on profit margin**: Despite Furniture ($152K) and Technology ($138K) having comparable sales, Office Supplies delivers the highest profit ($16K vs $7K Furniture) — best margin category.
6. **Top sub-categories**: Chairs & Chairmats ($219K), Office Machines – Jumbo Drum ($197K), Binders ($186K) are the revenue anchors.
7. **High-value customer dependency**: Top 3 customers contribute ~$131K (~6.8% of total sales) — moderate concentration risk.

## 🛠️ Tech Stack & Skills Demonstrated
- **Power BI Desktop**: DAX measures, data modeling, slicers, multi-page navigation
- **Power Query**: Data cleaning, transformation, date/category standardization
- **Data Visualization**: KPI cards, bar/line/donut charts, tables, conditional formatting
- **Business Analysis**: Manager scorecards, city benchmarking, product profitability, customer ranking

## 📁 Repository Structure
