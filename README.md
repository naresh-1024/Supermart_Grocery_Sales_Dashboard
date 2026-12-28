# Supermart Grocery Sales Dashboard
**Student:** Naresh Kumar N | **Tool used:** Excel

## 1. Project overview
This dashboard helps management understand sales, profit, products, discounts and locations in one place, without going through the full dataset.

## 2. Dataset
9,994 orders and 11 columns, from 2015 to 2018. The brief covers overall sales, product performance, profit and discount, and geographic performance.

## 3. Data preparation
- Checks done: no missing values or duplicate rows.
- Order Date used two formats (with - and /); both were converted as month-day-year.
- Fields created: Date, Year, Month and discount Band.
- The dataset has no order status, so there are no cancelled or returned orders to treat.

## 4. KPI definitions
- Total Sales = sum of Sales
- Total Profit = sum of Profit
- Profit Margin % = Total Profit / Total Sales
- Orders = count of orders

## 5. Dashboard preview
![Dashboard](Screenshot/dashboard.png)

## 6. Key findings
1. Total sales are ₹1.50 Cr and profit ₹37.47 lakhs, a 25.05% margin.
2. Sales grew from ₹29.76 lakhs in 2015 to ₹49.78 lakhs in 2018, about 67%.
3. September, November and December give about 42% of sales.
4. Eggs, Meat & Fish is the top category, Health Drinks the top sub-category and West the top region (about 32% of sales).
5. Discount shows almost no relationship with profit.
6. Kanyakumari has the highest city sales (₹7.07 lakhs) but a slightly below-average margin (24.4%). Masalas also sells well with a lower margin (24.2%).

## 7. Recommendations
1. Plan stock and staff ahead of September and November, when demand is high.
2. Test smaller discounts and track the effect, since higher discounts show no clear link with profit.
3. Review pricing and supplier costs for Masalas and for Kanyakumari.

## 8. How to use the dashboard
Use the Year, Region and Category drop-downs. Choose "All" to reset. In the monthly trend, years that are filtered out show zero.

## 9. Limitations
All orders are from Tamil Nadu and only one is in the North region. There are no product names, so sub-categories are used as products. Filters are drop-downs, not Excel slicers.
