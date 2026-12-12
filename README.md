Retail Sales Analysis Dashboard
Project Overview
This project contains retail sales data for customers, orders, and
products. The data can be used to analyse sales performance, product
categories, customer segments, payment methods, discounts, and
profitability. The folder also includes a Power BI report file
(`q3.pbix`).
Project Files
---
File                  Description                                Records
---
`customers.csv`       Customer details,                               60
city, segment, and  
signup date
`orders.csv`          Order dates, customer                          600
and product  
references,  
quantities,  
discounts, and  
payment modes
`products.csv`        Product names,                                  24
categories,  
sub-categories,  
selling prices, and  
costs
`q3.pbix`             Power BI                                       ---
report/dashboard file
Dataset Details
1. `customers.csv`
Contains one record for each customer.
Column            Description
---
`customer\_id`     Unique customer identifier
`customer\_name`   Customer name
`city`            Customer's city
`segment`         Customer segment (Consumer, Home Office, or Corporate)
`signup\_date`     Date the customer signed up
The customer signup dates range from 3 January 2023 to 14 December
2024. The data includes customers from Ahmedabad, Bengaluru, Delhi,
Mumbai, Pune, and Surat.
2. `orders.csv`
Contains the order transaction records.
Column           Description
---
`order\_id`       Order identifier
`order\_date`     Date of the order
`customer\_id`    Customer reference; links to `customers.csv`
`product\_id`     Product reference; links to `products.csv`
`quantity`       Number of units ordered
`discount`       Discount rate recorded as a decimal
`payment\_mode`   Payment method used
Order dates range from 2 January 2025 to 31 December 2025. Quantity
values range from 1 to 12, and discounts range from 0% to 20%.
3. `products.csv`
Contains the product catalogue and pricing information.
Column           Description
---
`product\_id`     Unique product identifier
`product\_name`   Product name
`category`       Main product category
`sub\_category`   Product sub-category
`unit\_price`     Selling price per unit
`unit\_cost`      Cost per unit
There are 24 products across four categories: Electronics, Accessories,
Stationery, and Furniture.
Table Relationships
Use the following relationships when combining the CSV files in Power BI
or another analysis tool:
`customers\[customer\_id]` → `orders\[customer\_id]`
`products\[product\_id]` → `orders\[product\_id]`
The customer and product tables act as lookup/dimension tables, while
the orders table contains the transaction records.
Useful Calculated Fields
The following calculations can be created for sales analysis:
Gross Sales = `quantity × unit\_price`
Discount Amount = `Gross Sales × discount`
Net Sales = `Gross Sales − Discount Amount`
Total Cost = `quantity × unit\_cost`
Profit = `Net Sales − Total Cost`
Profit Margin = `Profit ÷ Net Sales × 100`
To calculate these fields, first combine `orders.csv` with
`products.csv` using `product\_id`. Handle a zero Net Sales value when
calculating profit margin.
Possible Analysis
This dataset can be used to build visuals and reports for:
Total orders, units sold, net sales, and profit
Sales and profit by product and category
Sales by customer city and customer segment
Monthly sales trends
Payment mode distribution
Discount impact on sales and profit
Top-selling products and high-value customers
Data Quality Notes
A basic check of the supplied CSV files found:
No blank values in the three CSV files.
No fully duplicated rows in the three CSV files.
All 600 `order\_id` values are distinct in `orders.csv`.
Every `customer\_id` used in the orders table is present in
`customers.csv`.
Every `product\_id` used in the orders table is present in
`products.csv`.
These checks describe the supplied files at the time this README was
prepared. Recheck the data after making changes.
How to Use
Keep the four project files in the same project folder.
Import `customers.csv`, `orders.csv`, and `products.csv` into Power
BI.
Check that the ID columns have matching data types.
Create the two relationships listed above.
Create the required calculated columns or measures.
Open `q3.pbix` in Power BI Desktop to view or continue working on
the report.
Tools
Microsoft Power BI Desktop
CSV files
Microsoft Excel or another spreadsheet application (optional)
---
Note: Currency values use the units recorded in the source data. No
currency symbol or currency code was specified in the CSV file
