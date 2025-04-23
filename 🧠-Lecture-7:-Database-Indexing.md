# 🧠 Database Indexing — Lecture Summary by Dr. Soper

## 🎯 Introduction
Indexes are **crucial** for enhancing the performance of database queries. They act like a textbook index — allowing fast access to the needed data by avoiding full table scans.

## 🧱 What is an Index?
- A **data structure** that holds an organized copy of selected data from a table.
- Designed to **speed up** query performance by reducing the number of rows inspected.

### 🔍 Textbook Analogy
- Without an index: Flip every page to find "beryllium".
- With an index: Jump to the exact page number.

---

## 🔢 Search Strategies

### 🔁 Linear Search
- No specific order in data.
- **Average Search Time**: (n + 1) / 2
- **Max Search Time**: n

### 🔀 Binary Search (on sorted data)
- Uses "Divide and Conquer"
- **Average Search Time**: log₂(n) - 1
- **Max Search Time**: log₂(n)

🔸 **Much faster** than linear search when data is sorted.

---

## 📚 How Indexes Work
- Created on one or more columns.
- Commonly indexed: **Primary keys**
- Stored in sorted order with **pointers** to actual data rows.

### ❌ Columns that can't be indexed:
- Data types: `text`, `ntext`, `image`, `varchar(max)`, `nvarchar(max)`, `varbinary(max)`.

---

## 💰 Tradeoffs
- **Benefits**: Improved query speed.
- **Costs**:
  - Extra storage space (duplicate data).
  - Maintenance overhead during `INSERT`, `UPDATE`, and `DELETE`.

📌 **Storage Space Formula**:
Estimated Size = Number of Rows × (Avg. Bytes per Indexed Column)


---

## 🌳 Types of Index Structures

### 1️⃣ B-Tree Index (Balanced Tree)
- Most common.
- Layers: `Root Node → Intermediate Nodes → Leaf Nodes`.
- Used in **binary search** strategy.
- **Clustered Index**:
  - Leaf nodes = actual data rows.
  - Only **one per table**.
  - Best on **Primary Key**.

- **Nonclustered Index**:
  - Leaf nodes = index values + **pointers**.
  - **Multiple** allowed per table.
  - Can include **non-indexed** column values.

### 2️⃣ Bitmap Index
- Good for **low-cardinality** columns (few unique values).
- Uses bits (`1` or `0`) to map relationships.
- Very **space-efficient** and **fast** with bitwise operations.

### 3️⃣ Hashed Index
- Uses **hashing functions** to determine index location.
- Suitable for:
  - **Distributed systems**
  - **Large object indexing** (e.g., images)

---

## 🧩 Design Considerations

- Index **columns frequently used** in `WHERE`, `ORDER BY`, `GROUP BY`.
- Avoid on **frequently updated** tables — causes frequent index rebuilds.
- Use **few indexes** on such tables.

### ✅ Best Practices
- **Heavily updated table**: Index few columns.
- **Rarely updated table**: Use multiple indexes as needed.
- Clustered Index → on `NOT NULL`, `UNIQUE` columns (like `Primary Key`).
- High-cardinality (unique values) columns = ✅ Better performance.

---

## 📌 Summary
- Indexing is the **most powerful** optimization tool.
- Use wisely to balance **performance gain** with **storage and maintenance cost**.
- Understand the data and **query patterns** before designing indexes.

---

> "Well my friends, thus ends our overview of database indexing. I hope that you learned something interesting. And until next time, have a great day." — Dr. Soper

