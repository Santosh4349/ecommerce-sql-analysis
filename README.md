# 🛒 E-Commerce Sales Analysis — SQL Project

A end-to-end SQL analysis project on a simulated e-commerce database, covering data cleaning, exploratory analysis, and advanced business intelligence queries using MySQL.

---

## 📁 Project Structure

```
ecommerce-sql-analysis/
│
├── E_Commerce_company.sql   # Main analysis file (cleaning + all queries)
└── README.md
```

---

## 🗄️ Database Overview

The database `e_commerce_company` contains the following tables:

| Table | Description |
|---|---|
| `customers` | Customer details — name, location |
| `products` | Product catalog — name, category, price |
| `orders` | Order header — customer, date, total amount |
| `order_details` | Line items — order, product, quantity, price per unit |
| `order_details_clean` | Deduplicated version of order_details (created in script) |

---

## 🧹 Data Cleaning

Before analysis, duplicate records in `order_details` were identified and resolved:
- Duplicate `(order_id, product_id)` pairs were detected using `GROUP BY` + `HAVING COUNT(*) > 1`
- A cleaned table `order_details_clean` was created by aggregating quantities and taking the max price per unit

---

## 📊 Analysis Queries

### Basic Analysis
| # | Question |
|---|---|
| 1 | List all products by category and price |
| 2 | Total number of orders placed |
| 3 | Unique cities customers are from |
| 4 | Orders where total amount exceeds ₹1,00,000 |
| 5 | Top 5 most expensive products |

### Intermediate Analysis
| # | Question |
|---|---|
| 6 | Total revenue per product category |
| 7 | Customer with most orders (by count & by revenue) |
| 8 | Average order value by city |
| 9 | Products that have never been ordered |
| 10 | Monthly total sales revenue for 2023 |

### Advanced Analysis (Window Functions & CTEs)
| # | Question |
|---|---|
| 11 | Rank customers by total spend |
| 12 | Orders above the average order value |
| 13 | Top 3 best-selling products by quantity |
| 14 | Each customer's % contribution to total revenue |
| 15 | Running total of monthly revenue for 2023 |
| 16 | Customer segmentation: High / Medium / Low value tiers |
| 17 | Month-over-month revenue growth % for 2023 |
| 18 | Each product's revenue contribution % within its category |

---

## 🛠️ SQL Concepts Used

- `JOIN` (INNER JOIN across multiple tables)
- Aggregate functions: `SUM`, `COUNT`, `AVG`, `MAX`
- Subqueries and correlated subqueries
- Common Table Expressions (`WITH cte AS (...)`)
- Window functions: `RANK()`, `LAG()`, `SUM() OVER()`
- `CASE WHEN` for conditional segmentation
- `DISTINCT`, `GROUP BY`, `HAVING`, `ORDER BY`
- Date functions: `MONTH()`, `YEAR()`

---

## 💡 Key Business Insights Uncovered

- Identified the highest-revenue customer and their city
- Segmented the customer base into High / Medium / Low spending tiers
- Tracked month-over-month revenue growth throughout 2023
- Found products with zero sales (inventory dead weight)
- Measured each product's share of revenue within its own category

---


## 🧰 Tools & Environment

- **Database:** MySQL 8.x
- **Client:** MySQL Workbench
- **Language:** SQL (standard + MySQL-specific functions)

---

## 👤 Author

**D Santosh Achary**  
Aspiring Data Analyst | • Advance Excel • SQL • Python • Data Visualization (Power BI) 

---


This project is for educational and portfolio purposes.

