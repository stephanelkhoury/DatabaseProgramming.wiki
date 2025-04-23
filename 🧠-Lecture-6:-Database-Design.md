
# 🛠️ Database Administration

## 🎯 Overview
This lecture focuses on three major areas of database administration:
- Concurrency Control
- Database Security
- Backup and Recovery

It also introduces distributed database processing, cursors, and object-oriented databases.

---

## 🔄 Concurrency Control

### 🔁 Concept
- Ensures simultaneous access to a database does not affect data quality.
- Requires balancing **data integrity** vs. **user accessibility**.

### 📦 Transactions
- A transaction is a logical unit of work.
- Must be **atomic**: all-or-nothing operations.
- Failure = rollback.

### 💥 Lost Update Problem
- Happens when concurrent updates overwrite each other.
- Example: Two users update the same inventory item without seeing each other’s changes.

### 🧩 Concurrency Issues
| Issue            | Description |
|------------------|-------------|
| **Dirty Read**   | Read uncommitted changes |
| **Inconsistent Read** | Data changed between two reads |
| **Phantom Read** | New row appears in re-read |

### 🔐 Locking
- **Implicit**: Automatic by DBMS
- **Explicit**: Issued by user

#### 🔍 Lock Granularity
- Table
- Row
- Column
- Cell

### ⚠️ Deadlock
- Two transactions wait indefinitely for each other’s locked resources.

### 🔄 Locking Strategies
| Strategy       | Use Case |
|----------------|----------|
| **Optimistic** | Mostly reads, rare updates |
| **Pessimistic** | Frequent updates |

---

## 🔐 Database Security

### 🎯 Goal
- Only **authenticated** users perform **authorized** actions.

### 🧑‍💼 Roles vs Users
- Privileges assigned to both roles and individuals.
- **Deny** overrides **Grant**.
- **Role permissions** override **user permissions**.

### 🔒 Permission Types
- SELECT
- INSERT
- UPDATE
- DELETE
- EXECUTE

### 🧱 Best Practices
- Run DBMS behind a firewall.
- Apply latest patches.
- Limit DBMS functionality to required features.
- Control physical server access.

---

## ♻️ Backup and Recovery

### 🔄 Backup Importance
- Protects against hardware failure, bugs, human error, malicious acts.

### 📂 Recovery Strategies
1. **Reprocessing** – Manual re-entry (only for very small systems)
2. **Rollback** – Use **before-images** to undo changes
3. **Rollforward** – Use **after-images** to replay transactions

### 📑 Transaction Log
- Records operations in sequence
- Contains previous/next pointers for tracing transactions

---

## 🧭 Cursors

### 🔎 Purpose
- Process SQL result sets row-by-row

### 📚 Types
| Type               | Behavior |
|--------------------|----------|
| Forward-only       | Only move forward |
| Scrollable         | Move both directions |

#### 🌀 Scrollable Cursor Variants
- **Static**: Snapshot at open, no change visibility
- **Keyset**: Changes visible except new rows
- **Dynamic**: All changes visible (most resource intensive)

---

## 🗂️ Distributed Databases

### 🌐 Configurations
| Type                    | Description |
|-------------------------|-------------|
| Non-Partitioned         | All data on one server |
| Partitioned             | Tables split across servers |
| Replicated              | Full copies on multiple servers |
| Partitioned + Replicated| Mix of both |

---

## 🧱 Object-Oriented and Object-Relational Databases

### 📌 Features
- **Object Persistence**
- **User-defined types**
- **Inheritance**

### 💾 Options
- Object-Oriented DBMS (less commercial use)
- Object-Relational DBMS (e.g., Oracle, SQL Server)

---

📘 *End of Lecture Summary on Database Administration*
