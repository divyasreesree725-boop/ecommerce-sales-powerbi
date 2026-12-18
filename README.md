# 🛒 E-Commerce Sales Analysis Dashboard (Power BI)

An end-to-end Power BI project that analyzes e-commerce sales, customers, products, orders and payments across 7 interactive report pages, built on a star-schema data model with 20 DAX measures.

---

## 📌 Project Overview

The goal of this project is to turn raw e-commerce data (customers, orders, order items, products) into actionable business insights. The report helps answer questions such as:

- How much revenue are we generating, and how is it growing month over month?
- Which product categories and products drive the most sales?
- Who are our customers, and how many of them come back (repeat rate)?
- How many orders are delivered vs. cancelled, and which payment methods are used most?
- Which cities contribute the most revenue?

## 🧰 Tools & Skills Used

| Area | Details |
|------|---------|
| Tool | Microsoft Power BI Desktop |
| Data prep | Power Query (CSV import, type changes, cleaning) |
| Modeling | Star schema, relationships, date table, inactive relationship + `USERELATIONSHIP` |
| DAX | 20 measures (KPIs, ratios, time intelligence, ranking) |
| Visuals | Cards, bar/column, line, donut, scatter, decomposition tree, tables, slicers |

## 🗂️ Dataset

Four CSV files are loaded into Power BI:

| File | Table | Key columns |
|------|-------|-------------|
| `customers.csv` | Customers | customer_id, customer_name, city, country, signup_date |
| `orders.csv` | orders | order_id, customer_id, order_date, status, payment_method |
| `order_items.csv` | order_items | order_item, order_id, product_id, quantity, unit_price |
| `products.csv` | products | product_id, product_name, category, price, stock |

Additional calculated fields: `Order Value` (order_items), `Customer Type` and `Customer Tenure (Months)` (Customers), `Product Stock Status` (products), and a `DateTable` (Year, Month, Quarter, YearMonth).

## 🧩 Data Model

```
Customers (1) ───< orders (1) ───< order_items >─── (1) products
                       │
                   DateTable   (orders[order_date] → DateTable[Date]  — active)
                       │        (Customers[signup_date] → DateTable[Date] — inactive,
                       │         used by the "New Customers" measure via USERELATIONSHIP)
```

- `orders[customer_id]` → `Customers[customer_id]` (many-to-one)
- `order_items[order_id]` → `orders[order_id]` (many-to-one)
- `order_items[product_id]` → `products[product_id]` (many-to-one)
- `orders[order_date]` → `DateTable[Date]` (many-to-one, active)

## 📊 Report Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Basic Analysis** | 18 KPI cards: revenue, orders, AOV, quantity, customers, repeat rate, delivery/cancellation rates, revenue growth |
| 2 | **Sales Dashboard** | Revenue and orders trend by month, revenue by category/product, filters for city, category, status and date |
| 3 | **Customer Analysis Dashboard** | New vs repeat customers, order count per customer, revenue by city, customer table |
| 4 | **Product & Category Dashboard** | Revenue and quantity by category/product, price vs sales scatter, stock status |
| 5 | **Orders & Payment Dashboard** | Order status split, cancellation rate, payment methods, monthly order trend |
| 6 | **Revenue by Customer Segment** | Revenue and repeat behavior by customer type and city |
| 7 | **Executive Summary Dashboard** | Headline KPIs and decomposition trees (revenue by category, city, product) |

## 📐 Key DAX Measures

```DAX
Total Revenue        = SUM(order_items[Order Value])
Average Order Value  = DIVIDE([Total Revenue], [Total Orders])
Cancellation Rate %  = DIVIDE([Cancelled Orders], [Total Orders])
Revenue Growth %     = DIVIDE([Total Revenue] - [Revenue Previous Period], [Revenue Previous Period])
Customer Repeat Rate % = DIVIDE([Repeat Customers], [Total Customers])
```

The report contains 20 DAX measures in total, covering KPIs, ratios, time intelligence and ranking.

## 🔍 Key Insights (Summary)

- **Total revenue:** ₹11.62 crore across **500 orders** (AOV about ₹2.32 lakh), from 100 customers and 4,549 units sold
- **Top category:** Electronics (₹3.85 crore, 33% of revenue), followed by Sports (₹3.32 crore)
- **Top city:** Mumbai (₹1.88 crore), followed closely by Bengaluru and Chennai
- **Repeat customer rate:** 95%, with an average of 5 orders per customer
- **Cancellation rate:** 10.6% of orders; 69.8% of orders were delivered
- **Most used payment method:** Net Banking (23.6% of orders)
- **Period covered:** May 2025 to May 2026

## 🖼️ Dashboard Screenshots & Insights

### 1. Basic Analysis
![Basic Analysis](Basic%20Analysis.png)

- 18 KPI cards give a one-page view of the business: ₹11.62 crore revenue, 500 orders, 4,549 units, 100 customers and 50 products sold
- Delivery rate is 69.8% and cancellation rate is 10.6%
- Average product price is about ₹25.5K, and stock status is 21 Healthy, 21 Medium and 8 Low Stock products

### 2. Sales Dashboard
![Sales Dashboard](Sales%20Dashboard.png)

- Revenue peaks in April 2026 (₹1.34 crore) and August 2025 (₹1.32 crore), with a third high in October 2025 (₹1.28 crore)
- Electronics and Sports together bring in about 62% of total revenue
- The top product by revenue is Eco Similique (₹52.2 lakh)
- May 2026 looks like a sharp drop because the data only runs to 12 May 2026 (partial month)

### 3. Customer Analysis Dashboard
![Customer Analysis Dashboard](Customer%20Analysis%20Dashboard.png)

- Mumbai (18) and Bengaluru (17) have the most customers; Ahmedabad has the fewest (7)
- Customers place 5 orders on average, and only 4 of 100 are one-time buyers
- The top customer, Balveer Bumb, spent ₹31.2 lakh

### 4. Product & Category Dashboard
![Product & Category Dashboard](Product%20%26%20Category%20Dashboard.png)

- Electronics sells the most units (1,466); Sports has the highest average price (about ₹34K) and the second-highest revenue
- Classic Eius sells the most units (123) but earns far less revenue than the top products because of its lower price
- 8 products are on Low Stock and none are out of stock

### 5. Orders & Payment Dashboard
![Orders & Payment Dashboard](Orders%20%26%20Payment%20Dashboard.png)

- Order status split: Delivered 69.8%, Pending 14.2%, Cancelled 10.6%, Returned 5.4%
- Payment mix: Net Banking 23.6%, Debit Card 21.8%, Cash on Delivery 20.6%, Credit Card 18%, UPI 16%
- Cash on Delivery has the highest cancellation rate (14.6%) and UPI the lowest (6.2%)
- Orders peaked in August 2025 with 62 orders

### 6. Revenue by Customer Segment
![Revenue by Customer Segment](Revenue%20by%20Customer%20Segment.png)

- 29 High-Value customers (repeat buyers spending ₹15 lakh or more) bring in 48% of revenue
- 66 Repeat customers bring in 51%, so repeat buyers drive almost all sales
- One-time customers (4) add only 0.5% of revenue

### 7. Executive Summary Dashboard
![Executive Summary Dashboard](Executive%20Summary%20Dashboard.png)

- Headline KPIs: ₹11.62 crore revenue, 500 orders, 95% repeat rate, 10.6% cancellation rate
- Electronics is the top category by revenue
- The top 3 cities (Mumbai, Bengaluru, Chennai) make up about 47% of revenue

## ▶️ How to Open the Project

1. Download or clone this repo: `git clone https://github.com/divyasreesree725-boop/ecommerce-sales-powerbi.git`
2. Open `project -01.pbix` in **Power BI Desktop**.
3. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings → Change Source** and point each query to the matching CSV (`customers.csv`, `orders.csv`, `order_items.csv`, `products.csv`) saved on your computer.
4. Click **Refresh**.

## 📁 Repository Structure

```
ecommerce-sales-powerbi/
├── README.md
├── project -01.pbix                  # Power BI report file
├── customers.csv                     # dataset
├── orders.csv                        # dataset
├── order_items.csv                   # dataset
├── products.csv                      # dataset
└── *.png                             # 7 dashboard screenshots
```

## 👩‍💻 Author

**Kale Divya Sree** — Aspiring Data Analyst (Python, SQL, Excel, Power BI)

- LinkedIn: [divya-sree-kale](https://www.linkedin.com/in/divya-sree-kale-692673331)
- GitHub: [divyasreesree725-boop](https://github.com/divyasreesree725-boop)
