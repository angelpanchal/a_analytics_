
# Retail Sales Analysis Dashboard

## 1. Project Overview

The **Retail Sales Analysis Dashboard** is a data analytics project developed using Microsoft Power BI. The project focuses on analysing retail sales transactions, customer information, and product details to identify meaningful business insights and understand overall sales performance.

The dashboard uses three CSV datasets: Customers, Orders, and Products. These datasets are connected through common identifiers to create a structured data model for interactive analysis and visualization.

## 2. Project Objectives

The main objectives of this project are:

- Analyse overall retail sales performance.
- Identify top-performing products and product categories.
- Understand customer distribution across different cities and segments.
- Analyse monthly sales trends.
- Evaluate the impact of discounts on sales and profit.
- Understand customer payment preferences.
- Identify business opportunities through data-driven insights.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Data visualization and dashboard development |
| Microsoft Excel | Data inspection and preparation |
| CSV Files | Data storage and input |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and analysis |

## 4. Project Structure

The project contains the following files:

```text
Retail-Sales-Analysis/
│
├── customers.csv
├── orders.csv
├── products.csv
├── q3.pbix
└── README.md
```

## 5. Dataset Description

The project uses three datasets containing customer, order, and product information.

### A. Customers Dataset

**File Name:** `customers.csv`

Contains information about customers.

| Column Name | Description |
|---|---|
| customer_id | Unique customer identification number |
| customer_name | Name of the customer |
| city | Customer's city |
| segment | Customer segment |
| signup_date | Customer registration date |

**Dataset Size:** 60 records and 5 columns.

Customer segments include:
- Consumer
- Corporate
- Home Office

### B. Orders Dataset

**File Name:** `orders.csv`

Contains retail transaction information.

| Column Name | Description |
|---|---|
| order_id | Unique order identification number |
| order_date | Date of the order |
| customer_id | Customer identification number |
| product_id | Product identification number |
| quantity | Number of units purchased |
| discount | Discount applied to the order |
| payment_mode | Payment method used |

**Dataset Size:** 600 records and 7 columns.

Payment methods include:
- Cash
- Credit Card
- Debit Card
- Net Banking
- UPI

### C. Products Dataset

**File Name:** `products.csv`

Contains product information, categories, and pricing details.

| Column Name | Description |
|---|---|
| product_id | Unique product identification number |
| product_name | Name of the product |
| category | Main product category |
| sub_category | Product sub-category |
| unit_price | Selling price per unit |
| unit_cost | Cost price per unit |

**Dataset Size:** 24 records and 6 columns.

Product categories include:
- Electronics
- Accessories
- Furniture
- Stationery

## 6. Dataset Relationships

The three datasets are connected using primary and foreign key relationships.

| Primary Table | Primary Key | Related Table | Foreign Key |
|---|---|---|---|
| Customers | customer_id | Orders | customer_id |
| Products | product_id | Orders | product_id |

**Data Model:**

```text
Customers (1)
     |
     | customer_id
     |
     *
Orders
     *
     |
     | product_id
     |
     |
Products (1)
```

These relationships allow customer and product information to be analysed together with order transactions.

## 7. Data Cleaning and Preparation

The following data quality checks were performed:

- Checked for missing values.
- Checked for duplicate records.
- Verified customer and product identifiers.
- Checked the consistency of dataset columns.
- Reviewed date and numerical data types.
- Verified relationships between the datasets.

**Data Quality Summary:**

| Dataset | Total Records | Missing Values | Duplicate Rows |
|---|---:|---:|---:|
| Customers | 60 | 0 | 0 |
| Orders | 600 | 0 | 0 |
| Products | 24 | 0 | 0 |

All customer IDs and product IDs referenced in the Orders dataset were found in their respective datasets.

## 8. Key Business Calculations

The following calculated fields can be used for retail sales analysis:

**Gross Sales**

```text
Gross Sales = Quantity × Unit Price
```

**Discount Amount**

```text
Discount Amount = Gross Sales × Discount
```

**Net Sales**

```text
Net Sales = Gross Sales - Discount Amount
```

**Total Cost**

```text
Total Cost = Quantity × Unit Cost
```

**Profit**

```text
Profit = Net Sales - Total Cost
```

**Profit Margin**

```text
Profit Margin = (Profit / Net Sales) × 100
```

These calculations help evaluate sales revenue, discounts, costs, and profitability.

## 9. Dashboard Analysis

The Power BI dashboard can be used to analyse the following business areas:

1. **Sales Performance Analysis**
   - Total sales
   - Total orders
   - Total quantity sold
   - Overall profit

2. **Product Analysis**
   - Sales by product
   - Sales by category
   - Top-performing products
   - Category-wise profit

3. **Customer Analysis**
   - Customer distribution by city
   - Customer segment analysis
   - Customer purchasing patterns

4. **Time-Based Analysis**
   - Monthly sales trends
   - Yearly sales performance
   - Order date analysis

5. **Payment Analysis**
   - Payment mode distribution
   - Orders by payment method
   - Customer payment preferences

6. **Discount and Profit Analysis**
   - Discount impact on sales
   - Product-wise profitability
   - Profit margin analysis

## 10. How to Run the Project

Follow these steps to access the project:

1. Download or clone the project repository.
2. Keep all three CSV files in the project folder.
3. Install and open Microsoft Power BI Desktop.
4. Open the `q3.pbix` file.
5. If required, update the CSV file paths in Power Query.
6. Verify the relationships between the three datasets.
7. Refresh the data.
8. Explore the interactive dashboard.

## 11. Project Outcomes

This project demonstrates how raw retail datasets can be transformed into meaningful business information using Power BI.

It helps in:

- Understanding retail sales performance.
- Identifying important products and categories.
- Analysing customer segments and locations.
- Monitoring discounts and profitability.
- Supporting better business decisions through data visualization.

## 12. Conclusion

The Retail Sales Analysis Dashboard provides an interactive approach to understanding retail business performance. By combining customer, order, and product information, the project demonstrates the practical application of data cleaning, data modelling, business calculations, and visualization using Microsoft Power BI.

---

**Project Name:** Retail Sales Analysis Dashboard  
**Primary Tool:** Microsoft Power BI  
**Data Format:** CSV  
**Report File:** `q3.pbix`
