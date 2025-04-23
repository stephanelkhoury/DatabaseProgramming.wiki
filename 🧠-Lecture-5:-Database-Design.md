# 🧱 Database Design

## 🎯 Objectives
- Transition from conceptual data models to real-world database implementations
- Review **normalization** and understand **denormalization**
- Learn strategies for implementing 1:1, 1:N, and N:M relationships
- Understand and implement **recursive relationships** in SQL

---

## 📐 Transitioning from Data Model to Database
1. **Start with conceptual relations** (e.g., `Item(itemId, name, ...)`)
2. Translate to **entities** with ER diagrams
3. Final step: Convert to real-world **database tables**:
   - Define **primary keys**
   - Set data types (`INT`, `VARCHAR`, `DATE`, etc.)
   - Define **null status**, **default values**, and **constraints** (range, valid sets)
4. Normalize or denormalize based on use case

---

## 🧹 Normalization Review

### 🔄 Modification Anomalies
- **Insertion anomaly**
- **Update anomaly**
- **Deletion anomaly**

### ✂️ Solution
- Break large tables with multiple themes into smaller related tables

### 🔗 Functional Concepts
- **Functional dependency**: Attribute A → Attribute B
- **Determinant**: A value that determines others
- **Candidate Key**: Unique identifiers (simple or composite)

### ✅ Normal Forms
| Normal Form         | Definition                                                                 |
|---------------------|------------------------------------------------------------------------------|
| 1NF                 | Table is a relation                                                          |
| 2NF                 | No partial dependencies                                                      |
| 3NF                 | No transitive dependencies                                                   |
| Boyce-Codd (3.5NF)  | Every determinant is a candidate key                                         |
| 4NF and higher      | Specialized use cases, less common                                           |

---

## 🧪 Normalization Example

Initial design:
- `Customer(customerId, name, address, city, state, zip, accountantId, accountantName, accountantPhone)`

### Normalized to:
- `Customer(customerId, name, address, zip, accountantId)`
- `Zip(zip, city, state)`
- `Accountant(accountantId, name, phone)`

---

## 🔁 Denormalization

### 🟢 When to Denormalize
- **Performance**: Reduces joins, faster queries
- **Simplicity**: Fewer tables

### 🔴 Risks
- Repetitive data
- Greater chance of inconsistency (e.g., "CA" vs "California")
- Increased maintenance complexity

---

## 🔗 Representing Relationships

### 1:1 Relationships
- Place foreign key in the **optional** side
- If both optional, choose based on business logic

### 1:N Relationships
- Foreign key goes in the **many-side table**
- E.g., `Player(teamId)` if one team has many players

### N:M Relationships
- Use **intersection table** (e.g., `Student_Class(studentId, classId)`)
- Composite PK = both FKs
- Can include extra data: becomes **associative entity** (e.g., `grade`)

---

## 🧾 Surrogate Keys in Associative Entities

| Key Type        | Effect                                                           |
|------------------|------------------------------------------------------------------|
| Composite PK     | Each pair (A,B) appears once                                     |
| Surrogate PK     | Allows same pair (A,B) multiple times (e.g., multiple ratings)   |

---

## 🔁 Recursive Relationships

| Type        | Example                      | SQL Strategy        |
|-------------|------------------------------|---------------------|
| 1:1         | Sponsorship                  | FK in same table    |
| 1:N         | Referral                     | FK in same table    |
| N:M         | Doctor treating doctors      | Intersection table  |

- Use table **aliases** in joins (e.g., `FROM A JOIN A B ON A.id = B.referrerId`)

---

## ✅ Summary

- Normalize to avoid anomalies; denormalize for speed/simplicity
- Use proper PK-FK placement based on cardinality
- Recursive and associative relationships need special handling

---

📘 *End of Lecture 5 Summary — Database Design*
