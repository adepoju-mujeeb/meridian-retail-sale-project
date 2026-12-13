# Meridian Retails Sale Project

Analyzing Meridian Retail's sales data using Excel to identify trends, evaluate business performance, and support management decision-making.

## The problem

Management wants to understand sales performance across products, locations, customer segments, and sales channels.


- How did sales perform over the different months?
- Which product or product category generated the highest and lowest revenue?
- Which customer segment contributed the most to the business's revenue
- Which sales channel generated the highest revenue?

## The data

- Fictional course training dataset
- Number of rows: 398
- Columns used: 20 (Order_ID, Order_Date, Customer_ID, Customer_Segment, State, Product_Category, Product_Name, Quantity, Unit_Price_NGN, Unit_Cost_NGN, Discount_Rate, Payment_Method, Sales_Channel, Gross Sales, Month, Discount Amount, Net Revenue, Total Cost, Estimated Gross, Profit	Profit Margin (%))
- Time period: January-October 2026

## What I did

1. Cleaned the data and Validated it
2. Built KPI cards (Total Net Revenue, Estimated Gross Profit and Total Number of Orders)
3. Made PivotTables and charts (Net Revenue by Months, Net Revenue by Customer Segment, Net Revenue by Product Category)
4. Added slicers (Sales Channel, Payment Method, Product Category, Customer Segment )

## Dashboard

![Dashboard](dashboard.png)

## Key findings

- **Finding 1:** Electronics generated the highest (₦3,979,000.00) while Personal Care generated the lowest (₦927,650.00) revuenue for the Product Category. Power Bank generated the highest (₦2,469,375.00) while  Soap Pack generated the lowest (₦208,600.00) revuenue for thr Product
- **Finding 2:** Corporate customers contributed the most to the business's revenue (₦3,262,820.00)
- **Finding 3:** Sales performance fluctuated throughout the months, increased in the second month, then alternating between increases and decreases, before picking up again towards the end of the period covered in the dataset. October has the highest (₦1,097,230.00) while March has the lowest (₦564,240.00) sales

## Recommendations

1. Because Power bank has the highest Order (52) I recommend stocking more of it so that it can always be available. 
2. Because Abuja has lowest revenue (₦697,895.00) with electronics recording the highest sales (17) compare to other product in the state(3,7, 3)  I recommend that more electronics store should be located in the state at discounted price so that the net revenue to increase

## Limits

- The analysis covers only January–October 2026
- The dataset only contains 397 Orders records

## Files

- [Excel workbook](project.xlsx)
- [Dashboard PDF](dashboard.pdf)
