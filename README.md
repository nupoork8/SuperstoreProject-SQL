# SuperstoreProject-SQL
# 📊 Superstore Sales Analysis - SQL Project

![SQL](https://img.shields.io/badge/SQL-Server-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🎯 Project Overview

This project demonstrates fundamental SQL skills through a comprehensive analysis of retail sales data from a fictional superstore. The analysis focuses on understanding business performance through revenue analysis, product performance evaluation, regional sales patterns, and profitability metrics.

**Key Objectives:**
- Create and manage a relational database using SQL DDL commands
- Perform data manipulation operations using SQL DML commands
- Analyze sales performance across multiple dimensions
- Derive actionable business insights from data

**Project Duration:** January 2025  
**Status:** ✅ Completed

---

## 📂 Repository Structure

```
SuperstoreProject-SQL/
│
├── README.md                 # Project documentation (this file)
├── create_sales.sql          # Database and table creation (DDL)
├── insert_sales.sql          # Sample data insertion (DML)
├── verify_sales.sql          # Data verification queries
├── analysis.sql              # Main analysis queries
├── adding_column.sql         # Table structure modification (DDL)
├── update_column.sql         # Data update operations (DML)
```

### File Descriptions

| File | Purpose | SQL Commands |
|------|---------|--------------|
| `create_sales.sql` | Creates database and Sales table | CREATE DATABASE, CREATE TABLE |
| `insert_sales.sql` | Populates table with 20 sample records | INSERT INTO |
| `verify_sales.sql` | Verifies data loaded correctly | SELECT, COUNT |
| `analysis.sql` | Main business analysis queries | SELECT, GROUP BY, ORDER BY, Aggregations |
| `adding_column.sql` | Adds ProfitMargin column | ALTER TABLE |
| `update_column.sql` | Calculates profit margins | UPDATE, SET |

---

## 🛠️ Technologies Used

- **Database Management System:** Microsoft SQL Server
- **IDE:** SQL Server Management Studio (SSMS)
- **Query Language:** SQL (Structured Query Language)
- **Version Control:** Git & GitHub

---

## 🗄️ Database Schema

### Database Name
`SuperstoreProject`

### Table: Sales

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| OrderID | VARCHAR(50) | Unique identifier for each order |
| CustomerID | VARCHAR(50) | Unique identifier for each customer |
| State | VARCHAR(50) | US state where order was placed |
| Region | VARCHAR(50) | Geographic region (West, East, Central, South) |
| Category | VARCHAR(50) | Product category (Technology, Furniture, Office Supplies) |
| ProductName | VARCHAR(200) | Name of the product sold |
| Sales | DECIMAL(10,2) | Revenue generated from the order |
| Quantity | INT | Number of units sold |
| Profit | DECIMAL(10,2) | Profit earned from the order |
| ProfitMargin | DECIMAL(5,2) | Calculated profit margin percentage |

**Sample Data:** 20 sales transactions across multiple categories, regions, and customers.

---

## 🚀 Installation & Setup

### Prerequisites
- Microsoft SQL Server (Express or higher)
- SQL Server Management Studio (SSMS)

### Step-by-Step Instructions

#### 1. Clone the Repository
```bash
git clone https://github.com/nupoork8/SuperstoreProject-SQL.git
cd SuperstoreProject-SQL
```

#### 2. Create Database & Table
Open SSMS and execute:
```sql
-- Run create_sales.sql
-- This will create the SuperstoreProject database and Sales table
```

#### 3. Insert Sample Data
```sql
-- Run insert_sales.sql
-- This will populate the table with 20 sample records
```

#### 4. Verify Data Loaded
```sql
-- Run verify_sales.sql
-- Should return 20 records
```

#### 5. Add Calculated Column
```sql
-- Run adding_column.sql
-- Adds ProfitMargin column to the table
```

#### 6. Calculate Profit Margins
```sql
-- Run update_column.sql
-- Populates ProfitMargin for all records
```

#### 7. Run Analysis Queries
```sql
-- Run analysis.sql
-- Executes all business analysis queries
```

---

## 💻 SQL Concepts Demonstrated

### 1. Data Definition Language (DDL)
- ✅ `CREATE DATABASE` - Database creation
- ✅ `CREATE TABLE` - Table structure definition
- ✅ `ALTER TABLE` - Adding new columns to existing tables
- ✅ `DROP TABLE` - Table removal (if needed)

### 2. Data Manipulation Language (DML)
- ✅ `INSERT INTO` - Adding records to tables
- ✅ `SELECT` - Retrieving and querying data
- ✅ `UPDATE` - Modifying existing records
- ✅ `DELETE` - Removing records (demonstrated in dml_update.sql)

### 3. Query Techniques
- ✅ `WHERE` clause - Filtering data based on conditions
- ✅ `GROUP BY` - Aggregating data by categories
- ✅ `ORDER BY` - Sorting results
- ✅ `TOP` - Limiting result sets
- ✅ Aggregate Functions: `SUM()`, `COUNT()`, `AVG()`, `MAX()`, `MIN()`
- ✅ Calculated Fields - Creating derived metrics

---

## 📊 Key Findings

### Business Performance Metrics
- **Total Revenue:** $5,613.00
- **Total Profit:** $968.00
- **Total Orders:** 20 transactions
- **Average Order Value:** $280.65
- **Overall Profit Margin:** 17.24%

