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
