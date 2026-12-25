Primeor Solutions Level 3 - PowerBi: An E-Commerce Sales Project

Level 3 (Power BI) is the presentation and analytical-modeling layer of the three-level pipeline (Excel → SQL → Power BI). Using a dark-mode report layout, it organizes the dataset into a star-schema semantic model (FactSales + FactSales_Audit alongside dimesion tables: Dim_Date, Dim_Product, Dim_Customer, and Dim_Geography), centralizes calculations in a dedicated Measures table, and delivers three views: Executive Overview, Sales Analysis, and Product & Customer Insights.

Key Performance Indicators 
The KPI figures below:
Total Sales | $6M 
Total Profit | $-302.52K 
Total Orders | 12K
Average Discount | 0.33 
Null Profit Rows | 9.

I know there are under-reconciled discrepancies with the key performance Indicators from Level 1:Excel to Level 3:PowerBi and the average discount needs percentage formatting. But, I don't know what went wrong that made my values to drastically change like this, and it affects my visuals as well. 

Challenges Faced 
KPI & null-row drift: Cards display $6M, $-302.52K, 12K, 0.33, and 9 null-profit rows instead of the Level 1:Excel baseline 
Discount formatting: Average discount renders as a raw decimal (0.33).
Composite entity keys: Multi-region locations and repeated product IDs risk `1:*` errors.
Chronological & audit clarity: Months can sort alphabetically; loss-makers hide in flat tables.

What Questions Does Level 3:PowerBi Answer? 
1. Are revenue, profit, orders, discounting, and null-profit counts aligned—and where do discount levels compress profit on the Discount vs. Profit Check 
2. How do Monthly Sales Trend, Sales by Region, Sales by Market, and Category Performance behave across 2011–2014 slices?
3. Which items lead Top Products by Profit, which accounts lead Top Customers by Sales, which sub-categories lose money in Profit by Sub-Category, and how does Segment Analysis compare across Consumer, Corporate, and Home Office

Answers: 
1. Revenue, profit, orders, discounting, and null-profit counts are not yet aligned with the Excel baseline (showing $6M, $-302.52K, 12K, 0.33, and 9 null-profit rows instead of $12,635,222, $1,467,497.61, 14.3%, and 14), while the discount vs. profit check scatter plot reveals that higher discount tiers compress and push sub-category profitability below zero.

2. Across the 2011–2014 slices, monthly sales trend tracks recurring seasonal spikes chronologically via YearMonthSort, Sales by Region and Sales by Marke pinpoint revenue concentration across geographies, and Category Performance contrasts top-line sales volume against actual profitability across furniture, office supplies, and technology.

3. Copiers, executive seating, phones, and fax/copier hardware lead Top Products by Profit, high-value accounts anchor Top Customers by Sales, several sub-categories fall into negative territory in red on Profit by Sub-Category, and Segment Analysis compares total sales share and profit margins across consumer, corporate, and home office.

Tools & Techniques Used
- Power BI Desktop & Power Query 
- Star Schema & DAX [One-to-many], single-direction relationships, _Measures table, YearMonthSort
- Interactive Visual Design 
