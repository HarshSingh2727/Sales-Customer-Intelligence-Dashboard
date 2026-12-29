# Sales & Customer Intelligence Dashboard

A one-page Power BI dashboard analysing sales performance from January to December 2025: revenue, profit, products, regions and monthly trend.

[View the dashboard (PDF)](Sales_Customer_Intelligence%20%282%29.pdf)

## Business questions
- How much revenue and profit did the business make?
- Which products and categories drive sales?
- How do the regions compare?
- How did revenue change month to month?

## Key metrics

| Metric | Value |
|---|---|
| Total revenue | $175.07M |
| Total profit | $30.65M |
| Profit margin | 17.51% |
| Orders | 5,000 |
| Customers | 500 |
| Average order value | $35.01K |

## Dashboard contents
- KPI cards for the six metrics above
- Revenue by region (donut chart)
- Monthly revenue trend (line chart)
- Top 5 products by revenue (bar chart)
- Revenue and profit by category (column chart)
- Region filter (slicer)

## Insights
- **Products:** Laptops bring in 39% of revenue but have the lowest product margin, 11.1%. Mouse has the highest, 46.9%.
- **Categories:** Electronics earns $151.17M (17.7% margin) and Furniture $23.89M (16.6% margin).
- **Regions:** West leads with 26.6%, followed by South (26.3%), East (24.8%) and North (22.2%). North has the fewest orders (1,096).
- **Trend:** March was the strongest month ($16.19M) and September the weakest ($12.28M).
- **Customers:** The top 10 customers account for only 4.6% of revenue.

## Recommendations
- Review Laptop pricing and unit cost to improve margin.
- Investigate how to win more customers and orders in North.
- Look into the causes of the September dip.

## Data

| File | Rows | Columns |
|---|---|---|
| Customers.csv | 500 | CustomerID, CustomerName, Segment, Region |
| Orders.csv | 5,000 | OrderID, OrderDate, CustomerID, ProductID, Quantity, DiscountPct |
| Products.csv | 12 | ProductID, Product, Category, UnitPrice, UnitCost |

`Orders` links to `Customers` on `CustomerID` and to `Products` on `ProductID`.

## Calculations
- Revenue = Quantity × UnitPrice × (1 − DiscountPct)
- Profit = Revenue − Quantity × UnitCost
- Profit margin = Profit ÷ Revenue
- Average order value = Revenue ÷ number of orders

## Tools
Power BI Desktop for the dashboard.

## Note
The PDF was edited after export to format the donut total and label the trend chart.
