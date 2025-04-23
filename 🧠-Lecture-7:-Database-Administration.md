
# 🗄️ Database Administration

## 🎯 Lecture Focus

This lecture covers the sixth topic in the database series: **Database Administration**. Key areas include:

- ⚙️ Concurrent access
- 🔐 Database security
- 💾 Backup and recovery
- ⚙️ Administrative tasks
- 🌍 Distributed database processing
- 🧱 Object-oriented and object-relational databases

---

## 🔄 Concurrency Control

Concurrency refers to multiple users (human or applications) accessing the same database simultaneously. Key concerns include:

### 🔁 Interdependency
Changes by one user may affect others. The goal is to **preserve data quality and reliability**.

### 📏 Control Spectrum
- **Strict Control**: One user locks out all others.
- **No Control**: Everyone accesses data freely.
- **Balanced Control**: Optimizes for performance and integrity.

### 🧾 Transactions
A **transaction** is a logical unit of work made up of multiple operations (e.g., SQL commands). Properties:
- **Atomic**: All-or-nothing.
- **Failure**: Triggers rollback to preserve consistency.

### 🔁 Transaction Example
Inserting a customer order:
1. Insert into `Customer`
2. Update `Salesperson`
3. Insert into `Orders` ➡️ Error (e.g., table full)
➡️ Requires rollback of all changes.

---

## 👥 Concurrent Processing

### 🧠 DBMS Must Handle:
- Requests in sequence, even if received simultaneously.
- Without this, risks **Lost Update Problems** (overwriting changes).

### ⚠️ Concurrency Issues
- **Dirty Read**: Reading uncommitted changes.
- **Inconsistent Read**: Data changes mid-transaction.
- **Phantom Read**: New records appear mid-transaction.

---

## 🔒 Locking Strategies

### 🔐 Resource Locking
Locks data to ensure transactional integrity.

#### 🔄 Lock Types:
- **Implicit**: Auto-managed by DBMS
- **Explicit**: Manually issued by users

#### 🔍 Granular Locks:
- Table, Row, Column, Cell

### ⚔️ Deadlock
Two transactions wait indefinitely for each other’s locked resources. Must be detected or avoided.

---

## 🔍 Locking Approaches

### 🟢 Optimistic Locking
- Assume conflicts are rare.
- Check for conflicts before committing.
- Used for **read-heavy** environments.

### 🔴 Pessimistic Locking
- Assume conflict likely.
- Lock resources before changes.
- Used in **update-heavy** environments.

---

## ✅ ACID Transactions

| Property  | Description |
|-----------|-------------|
| **Atomicity**  | All steps succeed or all fail |
| **Consistency** | Transaction brings DB from one valid state to another |
| **Isolation**  | Transactions operate independently |
| **Durability** | Changes persist after commit |

### 📶 Isolation Levels (ANSI SQL)

| Level            | Dirty Read | Inconsistent Read | Phantom Read |
|------------------|------------|-------------------|---------------|
| Read Uncommitted | ✅          | ✅                 | ✅             |
| Read Committed   | ❌          | ✅                 | ✅             |
| Repeatable Read  | ❌          | ❌                 | ✅             |
| Serializable     | ❌          | ❌                 | ❌             |

---

## 🧭 Cursors in SQL

Cursors enable row-by-row processing of result sets.

### 🛣️ Cursor Types

- **Forward-Only (Non-Scrollable)**: One direction only.
- **Scrollable**:
  - **Static**: Snapshot; no visibility of data changes.
  - **Keyset**: Updates and deletes visible; inserts not.
  - **Dynamic**: All changes visible; resource-intensive.

---

## 🛡️ Database Security

### 🎯 Goal
Allow **authenticated** users to perform **authorized** actions only.

### 👤 Users and Roles
- Permissions can be granted to users directly or via roles.
- **Deny** always overrides **grant**.
- **Role** permissions override **user-specific** permissions.

### 🔐 Object Permissions
Permissions are **object-based** (e.g., table-level). 

### 🏛️ SQL Server Roles
| Role                  | Permission |
|-----------------------|------------|
| DB Owner              | Full control |
| DB Data Writer        | Insert, Update, Delete |
| DB Data Reader        | Read-only |
| DB Deny Data Writer   | Cannot write |
| DB Deny Data Reader   | Cannot read |

---

## 💾 Backup and Recovery

### ⚠️ Causes of Failure
Hardware issues, software bugs, human errors, hacking, etc.

### ♻️ Backup Frequency
Balance between recency and performance.

### 🛠️ Recovery Strategies

#### 🔁 Reprocessing
- Manual re-entry
- Best for small systems

#### 🧩 Rollback & Rollforward
- **Log File** required
- Log file contains:
  - **Before Image**: For rollback
  - **After Image**: For rollforward

#### 🔄 Rollback
Undo changes using **before images** in reverse order.

#### ⏩ Rollforward
Redo changes using **after images** in original order.

---

## ⚙️ DBA Responsibilities

- **Error tracking**
- **Configuration management**
- **Security model design**
- **Documentation** (structure, strategy, apps)

---

## 🌐 Distributed Database Processing

### 🧩 Configurations

1. **Single Server**: One DB on one server
2. **Partitioned**: Different tables on different servers
3. **Replicated**: Full DB copy on multiple servers
4. **Partitioned + Replicated**: Hybrid (some tables on both)

---

## 🧱 Object-Oriented and Object-Relational Databases

### 🎯 Object-Oriented DBMS
- Store objects directly
- Includes **methods** (behavior)
- Limited adoption due to migration cost

### 🧬 Object-Relational DBMS
- Modern relational DBMS with object features
- Support **User-Defined Types (UDTs)**, **Inheritance**
- Examples: Oracle, SQL Server, DB2

---

**End of Lecture Summary – Database Administration**
