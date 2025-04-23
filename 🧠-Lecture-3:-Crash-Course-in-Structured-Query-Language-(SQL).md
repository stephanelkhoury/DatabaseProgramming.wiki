# 📘 Crash Course in Structured Query Language (SQL)

Welcome to a comprehensive crash course in SQL, based on Dr. Soper's lecture. This guide introduces the core concepts, syntax, and practical usage of SQL in relational databases.

---

## 🎯 Overview

Structured Query Language (SQL) is a **standard language** used for:
- Creating databases and database objects
- Inserting, reading, updating, and deleting data
- Managing access and security

---

## 🧩 SQL Components

### 1️⃣ Data Definition Language (DDL)
- `CREATE`: Create new tables or objects
- `ALTER`: Modify existing tables
- `DROP`: Delete tables or objects

### 2️⃣ Data Manipulation Language (DML)
- `INSERT INTO`: Add new records
- `SELECT`: Read data
- `UPDATE`: Modify data
- `DELETE FROM`: Remove records

### 3️⃣ Data Control Language (DCL)
- `GRANT`, `REVOKE`: Manage permissions

---

## 🏗️ Creating Tables

```sql
CREATE TABLE Employee (
    empId INTEGER NOT NULL,
    empName TEXT,
    CONSTRAINT empPk PRIMARY KEY (empId)
);
```

## 🔧 Modifying Tables

```sql
ALTER TABLE Employee
ADD CONSTRAINT empPk PRIMARY KEY (empId);
```

## ❌ Dropping Tables

```sql
DROP TABLE Employee;
```

---

## 🔑 Keys and Constraints

- **Primary Key**: Uniquely identifies rows
- **Foreign Key**: References PK in another table
- **Composite Key**: Multiple columns forming a key
- **CHECK**: Restricts column values
- **NOT NULL**: Prevents null entries
- **ON DELETE CASCADE**: Automatically deletes child rows

---

## ✍️ CRUD Operations

### Create

```sql
INSERT INTO Employee (empId, salaryCode, lastName)
VALUES (62, 11, 'Halpert');
```

### Read

```sql
SELECT empName FROM Employee WHERE empId = 33;
SELECT * FROM Employee;
```

### Update

```sql
UPDATE Employee SET phone = '657-278-1234' WHERE empId = 29;
```

### Delete

```sql
DELETE FROM Employee WHERE empId = 29;
```

---

## 🔎 SELECT Queries

- `DISTINCT`: Remove duplicates
- `WHERE`: Filter rows
- `AND`, `OR`, `NOT`: Compound filters
- `IN`, `BETWEEN`: Range and set filtering
- `LIKE`: Pattern matching (wildcards: `%`, `_`)
- `ORDER BY`: Sort results (ASC, DESC)

---

## 📊 Aggregate Functions

```sql
SELECT COUNT(*) FROM Employee;
SELECT MIN(hours), MAX(hours), AVG(hours) FROM Project WHERE projId > 7;
```

---

## 📦 GROUP BY & HAVING

```sql
SELECT deptId, COUNT(*) AS numOfEmployees
FROM Employee
GROUP BY deptId;

SELECT salespersonId, SUM(saleAmount) AS totalSales
FROM Sales
GROUP BY salespersonId
HAVING SUM(saleAmount) >= 10000;
```

---

## 🔁 Subqueries

### Non-Correlated

```sql
SELECT empName FROM Employee
WHERE deptId IN (
    SELECT deptId FROM Department WHERE deptName LIKE 'Account%'
);
```

### Correlated

```sql
SELECT e.empName FROM Employee e
WHERE salary > (
    SELECT AVG(salary) FROM Employee WHERE deptId = e.deptId
);
```

---

## 🔗 Joins

### INNER JOIN

```sql
SELECT e.empName, d.deptName
FROM Employee e
INNER JOIN Department d ON e.deptId = d.deptId;
```

### LEFT OUTER JOIN

```sql
SELECT e.empName, d.deptName
FROM Employee e
LEFT OUTER JOIN Department d ON e.deptId = d.deptId;
```

### RIGHT OUTER JOIN

```sql
SELECT e.empName, d.deptName
FROM Employee e
RIGHT OUTER JOIN Department d ON e.deptId = d.deptId;
```

### FULL OUTER JOIN

```sql
SELECT e.empName, d.deptName
FROM Employee e
FULL OUTER JOIN Department d ON e.deptId = d.deptId;
```

---

## 👁️ Views

```sql
CREATE VIEW SalesDepartment AS
SELECT * FROM Employee WHERE deptName = 'Sales';

SELECT empName FROM SalesDepartment;
```

---

## ✅ Summary

SQL is a versatile, ANSI-standard language for managing relational databases. Mastery of its basic commands opens the door to working with nearly any database platform efficiently.