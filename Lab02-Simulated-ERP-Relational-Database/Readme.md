# Lab 02 – Simulated ERP Relational Database

## 1. Objective

Create and validate a relational database simulating the purchasing operations of an ERP system.

The laboratory focuses on database structure, master data, transactional data, primary keys, foreign keys, table relationships and fundamental SQL operations.

## 2. Environment Setup

**Tools and technologies:**

- Windows 10
- DB Browser for SQLite v3.13.1
- SQLite
- SQL
- GitHub

**Database name:** `ERP_Training.db`

DB Browser for SQLite was installed and configured as a local database environment without requiring a dedicated database server or virtual machine.

<img width="1239" height="760" alt="image" src="https://github.com/user-attachments/assets/546415fa-1dff-41be-b7aa-e25103ba4aa1" />

## 3. Database Architecture

The simulated ERP database consists of four interconnected tables.

| Table | Data Category | Purpose |
|---|---|---|
| Suppliers | Master Data | Stores supplier information |
| Products | Master Data | Stores product information and unit prices |
| PurchaseOrders | Transactional Data | Stores purchase order headers |
| PurchaseOrderLines | Transactional Data | Stores ordered products and quantities |

The database structure separates reusable master data from business transactions, reducing unnecessary data duplication.

## 4. Suppliers Table

The Suppliers table was created to store supplier master data.

### Table Structure

| Field | Data Type | Constraints |
|---|---|---|
| SupplierID | INTEGER | Primary Key, Not Null, Auto Increment |
| SupplierName | TEXT | Not Null |
| Country | TEXT | Not Null |

<img width="1027" height="691" alt="image" src="https://github.com/user-attachments/assets/1207061d-9800-4c9a-97e8-51b2a7cb8fe5" />

### Insert Supplier Records

```sql
INSERT INTO Suppliers (SupplierName, Country)
VALUES
    ('Siemens', 'Germany'),
    ('ABB', 'Switzerland'),
    ('SKF', 'Sweden');
```

The SupplierID field was automatically populated using the AUTOINCREMENT property.

<img width="1034" height="658" alt="image" src="https://github.com/user-attachments/assets/0ad85c0f-8a7f-4bb8-8c12-432c533e10e6" />

### Data Verification

```sql
SELECT * FROM Suppliers;
```

| SupplierID | SupplierName | Country |
|---:|---|---|
| 1 | Siemens | Germany |
| 2 | ABB | Switzerland |
| 3 | SKF | Sweden |

All three supplier records were successfully retrieved.

<img width="1036" height="662" alt="image" src="https://github.com/user-attachments/assets/e164ef56-7860-42da-b9df-c0c5da850b43" />

## 5. Products Table

The Products table was created to store product master data.

### Table Structure

| Field | Data Type | Constraints |
|---|---|---|
| ProductID | INTEGER | Primary Key, Not Null, Auto Increment |
| ProductName | TEXT | Not Null |
| UnitPrice | REAL | Not Null |

The REAL data type was selected to support numerical values containing decimal places in this training environment.

<img width="1027" height="655" alt="image" src="https://github.com/user-attachments/assets/29254942-e860-4b2f-bf79-9509f4933ba2" />

### Insert Product Records

```sql
INSERT INTO Products (ProductName, UnitPrice)
VALUES
    ('Electric Motor', 150.00),
    ('Bearing', 12.50),
    ('Pressure Sensor', 85.75),
    ('Control Panel', 450.00);
```

### Data Verification

```sql
SELECT * FROM Products;
```

| ProductID | ProductName | UnitPrice (€) |
|---:|---|---:|
| 1 | Electric Motor | 150.00 |
| 2 | Bearing | 12.50 |
| 3 | Pressure Sensor | 85.75 |
| 4 | Control Panel | 450.00 |

All four product records were successfully retrieved.

<img width="1031" height="657" alt="image" src="https://github.com/user-attachments/assets/919622b2-a39b-4b9b-9ef9-4dbef16dc5ae" />

## 6. PurchaseOrders Table

The PurchaseOrders table was created to store purchasing transactions and establish a relationship with supplier master data.

### Table Structure

| Field | Data Type | Constraints |
|---|---|---|
| OrderID | INTEGER | Primary Key, Not Null, Auto Increment |
| SupplierID | INTEGER | Foreign Key, Not Null |
| OrderDate | TEXT | Not Null |

### Foreign Key Configuration

A foreign key relationship was established between the PurchaseOrders and Suppliers tables.

```sql
FOREIGN KEY ("SupplierID")
REFERENCES "Suppliers" ("SupplierID")
```

This represents a One-to-Many relationship, where one supplier can be associated with multiple purchase orders.

Using SupplierID instead of SupplierName avoids repeating supplier information and provides a consistent reference between tables.

<img width="1211" height="617" alt="image" src="https://github.com/user-attachments/assets/b6fdbe4a-ce69-47f9-ae32-6247069890fd" />

### Insert Purchase Order Records

```sql
INSERT INTO PurchaseOrders (SupplierID, OrderDate)
VALUES
    (1, '2026-12-01'),
    (2, '2026-12-03'),
    (1, '2026-12-05');
```

### Data Verification

```sql
SELECT * FROM PurchaseOrders;
```

| OrderID | SupplierID | OrderDate |
|---:|---:|---|
| 1 | 1 | 2026-12-01 |
| 2 | 2 | 2026-12-03 |
| 3 | 1 | 2026-12-05 |

### Business Data Analysis

| Supplier | Number of Purchase Orders |
|---|---:|
| Siemens | 2 |
| ABB | 1 |
| SKF | 0 |

The database structure allows multiple purchasing transactions to reference the same supplier without duplicating supplier master data.

<img width="1030" height="653" alt="image" src="https://github.com/user-attachments/assets/ecf2b044-c9b7-412e-bac3-a0ae0f5ad549" />

## 7. PurchaseOrderLines Table

The PurchaseOrderLines table was created to store individual products and quantities associated with purchase orders.

### Table Structure

| Field | Data Type | Constraints |
|---|---|---|
| LineID | INTEGER | Primary Key, Not Null, Auto Increment |
| OrderID | INTEGER | Foreign Key, Not Null |
| ProductID | INTEGER | Foreign Key, Not Null |
| Quantity | INTEGER | Not Null |

### Foreign Key Configuration

Two foreign key relationships were established.

```sql
FOREIGN KEY ("OrderID")
REFERENCES "PurchaseOrders" ("OrderID")
```

```sql
FOREIGN KEY ("ProductID")
REFERENCES "Products" ("ProductID")
```

These relationships allow:

- Multiple products to be associated with one purchase order.
- The same product to appear in multiple purchase orders.
- Product master data to remain separate from purchasing transactions.
- Referential integrity to be enforced when foreign key enforcement is enabled.

<img width="1288" height="634" alt="image" src="https://github.com/user-attachments/assets/7bccde48-eb59-40d3-84b8-8ef9d796e0c8" />

### Insert Purchase Order Lines

```sql
INSERT INTO PurchaseOrderLines (OrderID, ProductID, Quantity)
VALUES
    (1, 1, 20),
    (1, 2, 100),
    (2, 3, 10),
    (3, 4, 5),
    (3, 2, 50);
```

### Data Verification

```sql
SELECT * FROM PurchaseOrderLines;
```

| LineID | OrderID | ProductID | Quantity |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 20 |
| 2 | 1 | 2 | 100 |
| 3 | 2 | 3 | 10 |
| 4 | 3 | 4 | 5 |
| 5 | 3 | 2 | 50 |

### Business Data Analysis

Purchase Order 1 contains two different products:

- Electric Motor: 20 units.
- Bearing: 100 units.

ProductID 2 (Bearing) appears in two separate purchase orders.

| Purchase Order | Quantity |
|---|---:|
| Order 1 | 100 |
| Order 3 | 50 |
| **Total** | **150** |

<img width="1030" height="659" alt="image" src="https://github.com/user-attachments/assets/d18c398a-0ff0-42ef-9c02-673a7f858b5d" />

## 8. Database Relationships

The following One-to-Many relationships were established:

| Parent Table | Child Table | Relationship |
|---|---|---|
| Suppliers | PurchaseOrders | 1:N |
| PurchaseOrders | PurchaseOrderLines | 1:N |
| Products | PurchaseOrderLines | 1:N |

```mermaid
erDiagram
    SUPPLIERS ||--o{ PURCHASE_ORDERS : receives
    PURCHASE_ORDERS ||--o{ PURCHASE_ORDER_LINES : contains
    PRODUCTS ||--o{ PURCHASE_ORDER_LINES : references

    SUPPLIERS {
        INTEGER SupplierID PK
        TEXT SupplierName
        TEXT Country
    }

    PRODUCTS {
        INTEGER ProductID PK
        TEXT ProductName
        REAL UnitPrice
    }

    PURCHASE_ORDERS {
        INTEGER OrderID PK
        INTEGER SupplierID FK
        TEXT OrderDate
    }

    PURCHASE_ORDER_LINES {
        INTEGER LineID PK
        INTEGER OrderID FK
        INTEGER ProductID FK
        INTEGER Quantity
    }
```

## 9. Database Integrity Validation

The following SQLite command was executed to identify potential foreign key violations.

```sql
PRAGMA foreign_key_check;
```

**Technical output:**

- Execution finished without errors.
- Rows returned: 0.
- Foreign key violations detected: 0.

The validation confirmed that all existing foreign key references were consistent at the time of testing.

<img width="1029" height="656" alt="image" src="https://github.com/user-attachments/assets/31d5f031-2cc6-49ac-aa1c-b7ef3810f8d0" />

### Database Summary

| Table | Records |
|---|---:|
| Suppliers | 3 |
| Products | 4 |
| PurchaseOrders | 3 |
| PurchaseOrderLines | 5 |
| **Total** | **15** |

## 10. SQL Commands and Database Concepts

| Command or Concept | Purpose |
|---|---|
| CREATE TABLE | Defines a database table |
| INSERT INTO | Inserts new records |
| SELECT | Retrieves data |
| PRIMARY KEY | Uniquely identifies a record |
| FOREIGN KEY | Establishes a reference between tables |
| AUTOINCREMENT | Supports automatic generation of sequential identifiers |
| NOT NULL | Prevents NULL values in mandatory fields |
| INTEGER | Stores integer values |
| TEXT | Stores textual information |
| REAL | Stores floating-point numerical values |
| PRAGMA foreign_key_check | Identifies foreign key violations |

## 11. Relevance to ERP Application Support

Relational database knowledge supports several ERP application support activities:

- Investigating purchasing transaction discrepancies.
- Identifying incorrect supplier or product references.
- Understanding relationships between master data and transactional data.
- Validating data consistency.
- Investigating missing or incorrect records.
- Supporting business reporting.
- Understanding the underlying data structure of ERP applications.

The laboratory connects relational database concepts with operational purchasing processes previously encountered through professional experience with Global Shop Solutions (GSS).

## 12. Scope and Limitations

This database represents a simplified ERP purchasing model designed for practical SQL training.

Additional functionality would be required for a production ERP environment, including:

- Duplicate master data prevention.
- Purchase order approval workflows.
- Goods receiving and inventory transactions.
- Invoice verification.
- Historical purchase order prices.
- Exact financial data representation.
- User access control and transaction auditing.

Foreign key definitions and existing data consistency were verified. Continuous foreign key enforcement was not separately tested during this laboratory.

The database contains simulated business transactions and does not use confidential company information.

No live SAP system or production ERP database was accessed.

## 13. Conclusion

A functional local relational database was created using SQLite and DB Browser for SQLite.

The database successfully integrates supplier master data, product master data, purchase orders and individual purchase order lines through primary and foreign key relationships.

SQL commands were used to populate tables, retrieve business records and validate referential integrity.

The completed database provides a foundation for further practical exercises involving SQL filtering, table joins, aggregate functions, purchasing reports and ERP application support investigations.

**Lab status: Completed**

**Completion date: 8 December 2026**


































