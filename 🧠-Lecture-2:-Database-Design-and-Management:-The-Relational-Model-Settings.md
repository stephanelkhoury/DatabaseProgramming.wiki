# 🗃️Database Design and Management: The Relational Model Settings
## 🎯 Introduction
- **📚 Topic**: Relational Model
- **🎯 Objectives**:
  - 📖 Learn conceptual foundations of the relational model
  - 🔍 Understand differences between a relation and a regular table
  - 📝 Introduce terminology associated with the relational model
  - 🔑 Familiarize with the concept of keys (different types)
  - ➰ Learn how foreign keys implement relationships between tables
  - 🧹 Discuss normalization in the context of dependencies

## 🔑 Key Concepts

### 1️⃣ 🏛️ Entity
- Represents a single business concept (e.g., 👨💼 Employee, 🏢 Department, 📊 Project)
- About which we track information (attributes)
- Will be explored further in Entity Relationship Model (Topic 4)

### 2️⃣ ↔️ Relation vs. Table
**A relation is a specific type of table with these characteristics**:
1. 📊 Rows contain information about entity instances (e.g., each row = one employee)
2. 🗂️ Columns represent entity attributes (e.g., EmployeeID, Name, Phone)
3. 🧊 Cells (row/column intersections) can only hold a single value
4. 🔢 All values in a column must be same data type
5. 🏷️ Every column has a unique name
6. ❌ No two rows can be identical
7. 🔀 Order of rows/columns doesn't matter

**Example**:

| EmployeeNumber | FirstName | LastName |
|----------------|-----------|----------|
| 100            | John      | Smith    |
| 101            | Mary      | Johnson  |

❌ **Non-Example** (not a relation):
- Contains multi-value cells (e.g., multiple phone numbers in one cell)
- Has duplicate rows

### 3️⃣ 📖 Database Vocabulary Synonyms

| Concept        | Alternatives        |
|----------------|---------------------|
| Table          | Relation, File      |
| Row            | Record, Tuple       |
| Column         | Field, Attribute    |

## 🔑 Keys in Relational Model

### 🗝️ Dan's Typology of Database Keys

```
graph TD
    A[Database Keys] --> B[Unique]
    A --> C[Non-Unique]
    B --> D[Candidate Keys]
    B --> E[Composite Keys]
    B --> F[Primary Keys]
    B --> G[Surrogate Keys]
    C --> H[Foreign Keys]
```

## 🔑 Keys, Relationships, and Normalization

### 1️⃣ 🔗 Composite Key
- Combines 2+ columns to create uniqueness  
- **Example**: Flight database  
  - `FlightNumber` alone isn't unique (same flight daily)  
  - `FlightNumber + Date` together form a unique identifier

### 2️⃣ 🏆 Candidate Key
- Potential primary key (like a presidential candidate)  
- Must uniquely identify rows  
- **Example**: `EmployeeID` or `SSN` in employee table

### 3️⃣ 👑 Primary Key
- Main identifier for a relation  
- Must be unique  
- **Example**: `EmployeeID = 107 → Shir Anavi`  
- Can be single column or composite

### 4️⃣ 🆔 Surrogate Key
- Artificial/numeric key added by designer  
- Used when natural unique identifier doesn’t exist  
- **Example**: Auto-incremented `FlightID` in flight table

## 🤝 Relationships Between Tables

### 1️⃣ 🌉 Foreign Keys
- Primary key from one table placed in another table  
- Creates a link between tables  
- **Example**:  
  - `DepartmentID` (PK in Department table) → appears in Employee table as FK  
  - Lets us find which department an employee belongs to

### 2️⃣ 🔒 Referential Integrity
- Every foreign key value must match an existing primary key  
- Prevents "orphaned" records  
- **Example**: Can’t assign project to `CustomerID = 5` if no customer with ID 5 exists

## ∅ Null Values
- Means **“no data”**  
- ≠ 0, space, empty string  
- **Ambiguity**:
  - Value unknown?
  - Value doesn’t exist?  
- **Good design minimizes nulls** through normalization

## ⚙️ Functional Dependencies
- A relationship where one attribute determines another  
- **Examples**:
  - `CookiePrice + Quantity → BoxPrice`
  - `EmployeeID → EmployeeName, Phone`  
- **Determinants**: Attributes on the left side used to determine others

## 🧹 Normalization Process
**Goal**: Create well-formed relations resistant to:
- 🗑️ Deletion anomalies
- ✏️ Update anomalies
- ➕ Insertion anomalies

## 📜 Normal Forms Hierarchy

### 1️⃣ First Normal Form (1NF)
- ✅ All relations are automatically in 1NF
- No multi-valued attributes
- Every value is atomic

**Before 1NF (invalid)**:

| OrderID | ProductIDs     |
|---------|----------------|
| 1001    | P10, P20, P30  |

**After 1NF**:

| OrderID | ProductID |
|---------|-----------|
| 1001    | P10       |
| 1001    | P20       |
| 1001    | P30       |

### 2️⃣ Second Normal Form (2NF)
- Must be in 1NF  
- No partial dependencies  
- Every non-key attribute depends on the **entire** PK  

**Fix**: Break into smaller tables

### 3️⃣ Third Normal Form (3NF)
- Must be in 2NF  
- No transitive dependencies  
- Non-key attribute cannot determine another non-key attribute

**Example Fix**:
Original:
- `Order → Customer → CustomerAddress`

Fixed:
- `Order → CustomerID`
- `CustomerID → CustomerAddress`

## 💡 Golden Rule of Design
> “Each relation should contain attributes related to **one and only one business concept**.”

## 👋 Conclusion
**Next Topic**: Exploring the **Entity Relationship Model (Topic 4)**