# 🍕 Pizza Hut Sales Analysis & Business Intelligence Using SQL

## 📌 Project Overview

This project focuses on analyzing Pizza Hut's sales data using MySQL to extract meaningful business insights and understand sales performance.

The project uses relational datasets containing orders, order details, pizza information, and pizza categories. SQL queries are used to explore sales trends, customer ordering patterns, revenue distribution, and product performance to support data-driven business decisions.

## 🎯 Project Objectives

- Analyze overall pizza sales performance.
- Identify the best-selling and least-selling pizzas.
- Calculate total revenue and order statistics.
- Analyze daily and monthly ordering trends.
- Identify popular pizza categories and sizes.
- Understand customer ordering patterns.
- Generate actionable business insights from sales data.

## 🛠️ Tech Stack

- **Database:** MySQL
- **Query Language:** SQL
- **IDE:** Visual Studio Code
- **Version Control:** Git & GitHub

## 📂 Project Structure

```text
Pizza-Hut-Sales-Analysis/
│
├── orders.csv
├── order_details.csv
├── pizza_types.csv
├── pizzas.csv
├── pizzahut.sql
└── README.md
```

## 📊 Dataset Description

The project contains four CSV datasets:

| Dataset | Description |
|---|---|
| orders.csv | Contains order IDs, order dates, and order times. |
| order_details.csv | Contains order details, pizza IDs, and quantities. |
| pizzas.csv | Contains pizza IDs, sizes, and prices. |
| pizza_types.csv | Contains pizza names, categories, and ingredients. |

## 🗄️ Database Design

The project uses a relational database named `pizzahut`.

Main tables:

1. **Orders:** Stores order IDs, dates, and times.
2. **Order Details:** Stores individual order information, pizza IDs, and quantities.
3. **Pizzas:** Stores pizza information, sizes, and prices.
4. **Pizza Types:** Stores pizza names, categories, and ingredients.

## 💡 Key SQL Concepts Used

- SELECT and WHERE statements
- Aggregate Functions (SUM, COUNT, AVG)
- GROUP BY and ORDER BY
- INNER JOIN and LEFT JOIN
- Subqueries
- Common Table Expressions (CTEs)
- CASE Statements
- Window Functions
- Date and Time Functions

## 📈 Business Insights

The analysis aims to answer important business questions:

- What is the total revenue generated?
- Which pizzas generate the highest revenue?
- Which pizza category is the most popular?
- What are the peak ordering hours?
- Which days have the highest number of orders?
- What is the contribution of different pizza sizes to total sales?
- Which pizzas have the lowest sales performance?

## ⚙️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/jit809959-dev/Pizza-Hut-Sales-Analysis-Business-Intelligence-Using-SQL.git
```

### Step 2: Open the Project

Open the downloaded project folder in VS Code.

### Step 3: Create the Database

Execute the following SQL commands in MySQL:

```sql
CREATE DATABASE pizzahut;

USE pizzahut;
```

### Step 4: Import the CSV Files

Import the four CSV datasets into their respective MySQL tables:

- orders
- order_details
- pizzas
- pizza_types

### Step 5: Execute SQL Queries

Open `pizzahut.sql` in MySQL Workbench or VS Code with a MySQL extension and execute the queries to perform sales analysis.

## 👨‍💻 Author

**Sujal Roy**

B.Tech – Metallurgical and Materials Engineering  
National Institute of Technology Durgapur

GitHub: https://github.com/jit809959-dev

---

⭐ If you find this project interesting, feel free to explore the repository!
