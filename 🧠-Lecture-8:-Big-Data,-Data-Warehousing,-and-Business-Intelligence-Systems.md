# 📦 Big Data, Data Warehousing, and Business Intelligence Systems

## 🧠 1. Human Intuition vs. Data-Driven Decisions

**Example: Bubba vs. Daisy Fuel Efficiency**
- Bubba: 10 → 12 MPG → saves **166.67 gallons**
- Daisy: 30 → 50 MPG → saves **133.33 gallons**
- **Result**: Bubba saves more despite smaller MPG gain.
- **Lesson**: Don't trust intuition. Use **data**.

---

## 📊 2. Business Intelligence (BI) Systems

### 🎯 Purpose:
- Help managers analyze and decide.
- NOT for real-time operations (handled by **TPS**).

### 📂 Types:
| Type               | Characteristics |
|--------------------|-----------------|
| **Reporting**      | Real-time, filters, sort, group, basic calculations |
| **Data Mining**    | Historical data, advanced algorithms, statistical models |

---

## 🏪 3. Data Warehouse & ETL

### 🛠️ ETL Process:
- **Extract**: Gather data from various sources.
- **Transform**: Clean and structure.
- **Load**: Store into the warehouse.

### ⚠️ Common Issues:
- Dirty data (`age = 213`)
- Missing/inconsistent values
- Format issues
- Too many variables (violates **parsimony**)

---

## 🧺 4. Data Marts

- Subset of data warehouse
- Built for specific department/project/team
- Example: Sales, Marketing, HR, R&D

---

## 📐 5. Dimensional & Multidimensional Databases

### 🔁 Characteristics:
- Based on relational DBs but **denormalized**
- Optimized for **read speed**, not write speed
- Contains **pre-aggregated** data by **granularity**

### 📆 Example:
- Sales → Daily → Weekly → Monthly → Yearly Totals

---

## ⭐ 6. Star Schema

- **Fact Table** in center
- Surrounded by **Dimension Tables**:
  - Time, Customer, Product
- Fact = intersection (e.g., Product A bought by Customer C in December)

---

## 📦 7. OLAP vs. Data Mining

| Feature      | OLAP                     | Data Mining                      |
|--------------|--------------------------|----------------------------------|
| Usage        | Real-time reporting       | Predictive analysis              |
| Techniques   | Sorting, grouping, SUM    | Regression, Clustering, Trees    |
| Data Source  | Operational data          | Historical archived data         |
| Complexity   | Low                      | High                             |

---

## 📈 8. OLAP Cubes

- Result of SELECT with GROUP BY
- Slices data by dimensions
- Uses:
  - **Drill-down**
  - **Roll-up**
  - **Pivoting**

---

## 🧠 9. Data Mining Techniques

- **Clustering**: Grouping similar entities
- **Decision Trees**: Rule-based decision paths
- **Regression**: Prediction models
- **Neural Networks**: AI pattern learning
- **Market Basket Analysis**: Find purchase correlations

---

## 🌐 10. Big Data

### 📊 Characteristics:
- Huge, fast-growing
- From social media, sensors, logs
- Doubling every ~40 months

### ⚠️ Challenges:
- Capture, storage, curation
- Processing, analysis
- Visualization
- **Transfer time**: 1 Exabyte ≈ 1M TB ≈ 1M days on 100Mbps

---

## 🚫 11. NoSQL & Structured Storage

### 🔀 Types:
- **Key-Value Store**
- **Wide Column Store**
- **Document Store**
- **Graph Store**

### 💡 Features:
- Flexible schema
- No strict ACID compliance
- Use **eventual consistency**
- Distributed and replicated

---

## 🗄️ 12. Apache Cassandra

### 📘 Architecture:
| RDB Term     | Cassandra Equivalent  |
|--------------|------------------------|
| Database     | Keyspace               |
| Table        | Column Family          |
| Row          | Row with Row Key       |

### 🔍 Features:
- Written in Java
- Massively scalable, decentralized
- Fault-tolerant with automatic replication
- **No joins** or foreign keys
- Supports **MapReduce**

---

## 🧮 13. MapReduce

### 🔁 Two Steps:
1. **Map**: Master splits task → workers
2. **Reduce**: Workers return → master aggregates

### 📲 Example:
Wireless provider wants **avg. texts/month by age**
- Each node handles local data
- Master aggregates for all users

---

## ✅ Conclusion

- Trust **data**, not instinct
- Use **BI tools** for better management
- Learn **data warehousing** to centralize analysis
- Apply **NoSQL & MapReduce** for big data handling
- Understand **OLAP + Data Mining** for insight generation

---

