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

## 🔍 Key Insights

> _Fill these in from your own dashboard so they match your actual numbers._

- Total revenue: `___` across `___` orders (AOV: `___`)
- Top category by revenue: `___`
- Top city by revenue: `___`
- Repeat customer rate: `___%`
- Cancellation rate: `___%`
- Most used payment method: `___`

## 🖼️ Dashboard Screenshots

### 1. Basic Analysis
![Basic Analysis](Basic%20Analysis.png)

### 2. Sales Dashboard
![Sales Dashboard](Sales%20Dashboard.png)

### 3. Customer Analysis Dashboard
![Customer Analysis Dashboard](Customer%20Analysis%20Dashboard.png)

### 4. Product & Category Dashboard
![Product & Category Dashboard](Product%20%26%20Category%20Dashboard.png)

### 5. Orders & Payment Dashboard
![Orders & Payment Dashboard](Orders%20%26%20Payment%20Dashboard.png)

### 6. Revenue by Customer Segment
![Revenue by Customer Segment](Revenue%20by%20Customer%20Segment.png)

### 7. Executive Summary Dashboard
![Executive Summary Dashboard](Executive%20Summary%20Dashboard.png)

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
