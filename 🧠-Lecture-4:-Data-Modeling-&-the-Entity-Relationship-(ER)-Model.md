# 🧠 Data Modeling & the Entity Relationship (ER) Model

Welcome to the lecture summary on **Entity Relationship Modeling (ER Models)** based on Dr. Soper’s database course. This guide covers ER models' structure, elements, and use in designing database systems.

---

## 🎯 Objectives
- Understand the **importance** of data models
- Learn to **read and create ER diagrams**
- Explore **entity relationships** (unary, binary, ternary)
- Understand **cardinalities**, **strong vs. weak entities**
- Examine **supertype/subtype** and **recursive relationships**

---

## 🧱 Three Stages of Database Development
1. **Requirements Analysis**: Understand data needs
2. **Design**: Create conceptual models (ER diagrams)
3. **Implementation**: Develop the physical database

---

## 📘 Components of the ER Model
- **Entities**: Represent business objects (tables)
- **Attributes**: Properties of entities
- **Relationships**: Connections between entities

### Entity Class vs Instance
- **Class**: Like a recipe/blueprint (structure)
- **Instance**: A row in the table (real-world example)

---

## 🏷️ Attributes
- **Identifiers (Keys)**: Uniquely identify rows
- **Non-Key Attributes**: Other relevant data
- **Composite Keys**: Combine attributes for uniqueness
- **Properties**: Data types, null constraints, etc.

---

## 🔗 Types of Relationships
- **Unary (Recursive)**: Entity related to itself
- **Binary**: Two entities connected (most common)
- **Ternary**: Three entities involved

---

## 📐 Relationship Cardinalities
- **Maximum Cardinality**: 1, many (fixed upper bound)
- **Minimum Cardinality**: 0 (optional) or 1 (mandatory)

### Crow’s Foot Notation
| Symbol | Meaning |
|--------|---------|
| `|` (bar) | Exactly one |
| `0` (circle) | Optional |
| `<>` (crow's foot) | Many |

#### Examples:
- One-to-one: Employee → Locker
- One-to-many: Department → Employees
- Many-to-many: Items ↔ Suppliers (requires join table)

---

## 🧬 Strong vs Weak Entities

| Type          | Description |
|---------------|-------------|
| **Strong**    | Can exist independently |
| **Weak**      | Requires related strong entity |

### Weak Entity Relationships
- **ID-dependent** → PK includes parent’s PK (solid line)
- **Non-ID-dependent** → FK only, not in PK (dashed line)

---

## 👑 Supertype/Subtype Relationships
- **Supertype**: General entity (e.g., Vehicle)
- **Subtype**: Specialized (e.g., Car, Truck)

### Relationship Types
- **Exclusive**: One subtype only (e.g., Grad OR Undergrad)
- **Inclusive**: Can be multiple (e.g., student in Hiking & Sailing clubs)

### Symbols
- Circle with X = Exclusive  
- Plain Circle = Inclusive

---

## 🔁 Recursive Relationships
Entity related to itself:
- Used for **manager-employee**, **referrals**, **hierarchies**

### Example:
```plaintext
Employee Table:
empId | name   | managerId
1     | Alice  | NULL
2     | Bob    | 1
3     | Carol  | 1
4     | Dave   | 2
```

- Alice manages Bob and Carol
- Bob manages Dave

---

## 🎓 Summary
ER Models offer a powerful way to:
- Represent entities, attributes, and relationships
- Define cardinality and participation rules
- Design normalized and scalable database systems

👉 Next step: Learn **Normalization** in database design