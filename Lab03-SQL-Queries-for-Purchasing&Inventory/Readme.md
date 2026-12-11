# Lab 03 – SQL Queries for Purchasing and Inventory

## 1. Objective

Develop practical SQL skills for ERP application support, purchasing data analysis and business reporting using an existing simulated relational database.

The laboratory focuses on retrieving, filtering, sorting, aggregating and combining business data from multiple relational tables.

## 2. Environment

**Tools and technologies:**

- Windows 10
- DB Browser for SQLite
- SQLite
- SQL
- GitHub

**Database:** `ERP_Training.db`

The database created during Lab 02 – Simulated ERP Relational Database was reused throughout this laboratory.

## 3. Database Structure

| Table | Columns |
|---|---|
| Suppliers | SupplierID, SupplierName, Country |
| Products | ProductID, ProductName, UnitPrice |
| PurchaseOrders | OrderID, SupplierID, OrderDate |
| PurchaseOrderLines | LineID, OrderID, ProductID, Quantity |

### Table Relationships

| Primary Table | Related Table | Relationship Column |
|---|---|---|
| Suppliers | PurchaseOrders | SupplierID |
| Products | PurchaseOrderLines | ProductID |
| PurchaseOrders | PurchaseOrderLines | OrderID |

The database represents a simplified ERP purchasing environment containing supplier master data, product master data and purchasing transactions.

## 4. Data Retrieval – SELECT and FROM

The SELECT statement retrieves information from a database, while FROM specifies the source table.

### Retrieve All Product Records

```sql
SELECT * FROM Products;
```

The asterisk retrieves all columns from the selected table.

### Retrieve Specific Supplier Information

```sql
SELECT SupplierName, Country
FROM Suppliers;
```

**Output:**

| SupplierName | Country |
|---|---|
| Siemens | Germany |
| ABB | Switzerland |
| SKF | Sweden |

<img width="1037" height="652" alt="image" src="https://github.com/user-attachments/assets/6ee437c4-d63c-49a2-8ce1-d6ecf43a33fa" />

## 5. Data Filtering – WHERE

The WHERE clause filters records according to specified conditions.

### Identify Products Below €100

```sql
SELECT * FROM Products
WHERE UnitPrice < 100;
```

**Output:**

| ProductID | ProductName | UnitPrice (€) |
|---:|---|---:|
| 2 | Bearing | 12.50 |
| 3 | Pressure Sensor | 85.75 |

This query demonstrates how purchasing personnel can identify products within a specified price range.

<img width="1039" height="662" alt="image" src="https://github.com/user-attachments/assets/36a4f24f-2ea2-4bb4-9276-d6250718b972" />

### Retrieve Purchase Orders for a Specific Supplier

```sql
SELECT * FROM PurchaseOrders
WHERE SupplierID = 1;
```

**Output:**

| OrderID | SupplierID | OrderDate |
|---:|---:|---|
| 1 | 1 | 2026-12-01 |
| 3 | 1 | 2026-12-05 |

The query identifies purchasing transactions associated with Siemens.

<img width="1301" height="835" alt="image" src="https://github.com/user-attachments/assets/7771e06e-fbc5-44cd-9400-c16a8c2bdb93" />

## 6. Data Sorting – ORDER BY

The ORDER BY clause sorts query results using ascending or descending order.

### Sort Products by Highest Unit Price

```sql
SELECT * FROM Products
ORDER BY UnitPrice DESC;
```

**Output:**

| ProductName | UnitPrice (€) |
|---|---:|
| Control Panel | 450.00 |
| Electric Motor | 150.00 |
| Pressure Sensor | 85.75 |
| Bearing | 12.50 |

<img width="1038" height="660" alt="image" src="https://github.com/user-attachments/assets/858ba0bc-593b-4f34-8b20-54afc746adf6" />

### Sort Suppliers Alphabetically

```sql
SELECT * FROM Suppliers
ORDER BY SupplierName ASC;
```

**Output:**

| SupplierName | Country |
|---|---|
| ABB | Switzerland |
| SKF | Sweden |
| Siemens | Germany |

<img width="1035" height="660" alt="image" src="https://github.com/user-attachments/assets/73b116f0-30c0-4524-8d64-4ac9947434e2" />

### Combine Filtering and Sorting

```sql
SELECT * FROM Products
WHERE UnitPrice > 50
ORDER BY UnitPrice DESC;
```

**Output:**

| ProductName | UnitPrice (€) |
|---|---:|
| Control Panel | 450.00 |
| Electric Motor | 150.00 |
| Pressure Sensor | 85.75 |

This query combines conditional filtering with descending price sorting.

<img width="1035" height="664" alt="image" src="https://github.com/user-attachments/assets/9b597477-7a1d-4505-9472-884f4d4ba3bf" />

## 7. Aggregate Functions – COUNT

The COUNT function calculates the number of records matching a query.

### Count All Suppliers

```sql
SELECT COUNT(*)
FROM Suppliers;
```

**Output:** 3 suppliers.

<img width="1036" height="658" alt="image" src="https://github.com/user-attachments/assets/b282ed54-8500-44d7-ae39-12e76cfce2ae" />

### Count Purchase Orders for a Specific Supplier

```sql
SELECT COUNT(*)
FROM PurchaseOrders
WHERE SupplierID = 1;
```

**Output:** 2 purchase orders.

<img width="1037" height="664" alt="image" src="https://github.com/user-attachments/assets/f227073b-2c77-42f5-b197-ef985caf22e9" />

Additional COUNT exercises included identifying:

- The total number of purchase orders.
- The number of products above a specified price.
- The number of individual lines associated with a purchase order.

These operations can support purchasing activity reports and operational data validation.

## 8. Aggregate Functions – SUM

The SUM function calculates the total of numerical values within a selected column.

### Calculate Total Ordered Quantity for a Specific Product

```sql
SELECT SUM(Quantity)
FROM PurchaseOrderLines
WHERE ProductID = 2;
```

**Output:** 150 units.

ProductID 2 represents bearings, which appear in two separate purchase orders.

| OrderID | Quantity |
|---:|---:|
| 1 | 100 |
| 3 | 50 |
| **Total** | **150** |

<img width="1035" height="662" alt="image" src="https://github.com/user-attachments/assets/610ec027-7571-429b-9707-e902ed6d4922" />

### Calculate Total Ordered Quantity

```sql
SELECT SUM(Quantity)
FROM PurchaseOrderLines;
```

**Output:** 185 units across all purchase order lines.

### Calculate Total Quantity for Purchase Order 3

```sql
SELECT SUM(Quantity)
FROM PurchaseOrderLines
WHERE OrderID = 3;
```

**Output:** 55 units.

The SUM function supports quantity analysis and purchasing reports.

Ordered quantities must not be interpreted as physical stock or received quantities because goods receipt and inventory movement transactions are not included in the current database.

## 9. Data Grouping – GROUP BY

The GROUP BY clause groups records according to a selected column and allows aggregate calculations for each group.

### Calculate Total Ordered Quantity by Product

```sql
SELECT ProductID, SUM(Quantity)
FROM PurchaseOrderLines
GROUP BY ProductID;
```

**Output:**

| ProductID | Total Ordered Quantity |
|---:|---:|
| 1 | 20 |
| 2 | 150 |
| 3 | 10 |
| 4 | 5 |

### Calculate Total Quantity by Purchase Order

```sql
SELECT OrderID, SUM(Quantity)
FROM PurchaseOrderLines
GROUP BY OrderID;
```

**Output:**

| OrderID | Total Quantity |
|---:|---:|
| 1 | 120 |
| 2 | 10 |
| 3 | 55 |

### Count Purchase Orders by Supplier

```sql
SELECT SupplierID, COUNT(*)
FROM PurchaseOrders
GROUP BY SupplierID;
```

**Expected output:**

| SupplierID | Purchase Orders |
|---:|---:|
| 1 | 2 |
| 2 | 1 |

SupplierID 3 does not appear because there are no associated purchase orders in the source table.

### Count Purchase Order Lines by Product

```sql
SELECT ProductID, COUNT(*)
FROM PurchaseOrderLines
GROUP BY ProductID;
```

**Expected output:**

| ProductID | Purchase Order Lines |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 1 |
| 4 | 1 |

Grouping operations provide functionality comparable to Excel Pivot Tables and support structured business reporting.

## 10. Relational Data Retrieval – JOIN

JOIN combines information from multiple database tables using a specified relationship.

The ON clause defines the condition used to match records between tables.

### Retrieve Purchase Orders with Supplier Names

```sql
SELECT PurchaseOrders.OrderID,
       Suppliers.SupplierName
FROM PurchaseOrders
JOIN Suppliers
ON PurchaseOrders.SupplierID = Suppliers.SupplierID;
```

**Expected output:**

| OrderID | SupplierName |
|---:|---|
| 1 | Siemens |
| 2 | ABB |
| 3 | Siemens |

### Retrieve Purchase Orders with Supplier Countries

```sql
SELECT PurchaseOrders.OrderID,
       Suppliers.Country
FROM PurchaseOrders
JOIN Suppliers
ON PurchaseOrders.SupplierID = Suppliers.SupplierID;
```

**Output:**

| OrderID | Country |
|---:|---|
| 1 | Germany |
| 2 | Switzerland |
| 3 | Germany |

<img width="600" height="658" alt="image" src="https://github.com/user-attachments/assets/dc67ccd4-692f-4fcb-93b6-3fdfce134bb5" />

### Retrieve Product Names and Ordered Quantities

```sql
SELECT PurchaseOrderLines.Quantity,
       Products.ProductName
FROM PurchaseOrderLines
JOIN Products
ON PurchaseOrderLines.ProductID = Products.ProductID;
```

**Output:**

| Quantity | ProductName |
|---:|---|
| 20 | Electric Motor |
| 100 | Bearing |
| 10 | Pressure Sensor |
| 5 | Control Panel |
| 50 | Bearing |

<img width="592" height="656" alt="image" src="https://github.com/user-attachments/assets/edc755bd-1c60-4394-892e-b9489143b84f" />

### Retrieve Product Names, Unit Prices and Quantities

```sql
SELECT PurchaseOrderLines.Quantity,
       Products.ProductName,
       Products.UnitPrice
FROM PurchaseOrderLines
JOIN Products
ON PurchaseOrderLines.ProductID = Products.ProductID;
```

**Output:**

| Quantity | ProductName | UnitPrice (€) |
|---:|---|---:|
| 20 | Electric Motor | 150.00 |
| 100 | Bearing | 12.50 |
| 10 | Pressure Sensor | 85.75 |
| 5 | Control Panel | 450.00 |
| 50 | Bearing | 12.50 |

This query combines product master data with purchasing transaction data.

The UnitPrice represents the price currently stored in the Products table, rather than a historical purchase order price.

<img width="853" height="659" alt="image" src="https://github.com/user-attachments/assets/1ed3feb7-3836-4139-90d9-dd176519d048" />

## 11. JOIN Principles and Relationship Analysis

The following principles were explored during the laboratory:

- Related columns do not necessarily require identical column names.
- Columns should contain logically related and compatible values.
- The ON clause determines how records are matched.
- The SELECT clause determines which columns are displayed.
- Only tables required for retrieving and connecting the requested information should be included.
- Primary and foreign keys provide common relationships between ERP tables.

For an equality-based INNER JOIN, only records satisfying the specified matching condition are included in the result.

### Query Planning Method

1. Identify the required business information.
2. Locate the relevant columns.
3. Identify the tables containing those columns.
4. Determine the appropriate relationships between tables.
5. Construct and validate the SQL query.

## 12. SQL Troubleshooting

Several common SQL issues were investigated during the laboratory.

| Issue | Cause | Resolution |
|---|---|---|
| No such column | Referencing a column that does not exist in the selected table | Inspect the database structure |
| Incorrect table name | Table name spelling mismatch | Verify the exact table name |
| Incorrect sorting | Incorrect ASC or DESC selection | Select the appropriate sorting direction |
| Incorrect grouped output | Displayed column does not represent the grouping | Align selected and grouped columns |
| Unexpected duplicate rows | Additional JOIN without an appropriate matching condition | Remove unnecessary tables or define the correct relationship |
| Incorrect product association | Joining unrelated identifiers | Match ProductID with ProductID |

### JOIN Troubleshooting Case

A query combining purchase order lines with product information returned 15 rows instead of the expected five.

The investigation identified two causes:

- An unnecessary PurchaseOrders table was included without a matching condition.
- OrderID was incorrectly matched with ProductID.

The corrected query uses only PurchaseOrderLines and Products, connected through ProductID.

The expected result contains five purchase order lines with their corresponding product information.

This case demonstrates that successful SQL execution does not necessarily guarantee correct business results.

Query validation should include checking record counts, table relationships and the accuracy of returned information.

## 13. SQL Reference

| SQL Command | Purpose |
|---|---|
| SELECT | Retrieve specified columns |
| SELECT * | Retrieve all columns |
| FROM | Specify the source table |
| WHERE | Filter records |
| ORDER BY | Sort query results |
| ASC | Ascending order |
| DESC | Descending order |
| COUNT | Count records |
| SUM | Calculate numerical totals |
| GROUP BY | Group records for aggregate calculations |
| JOIN | Combine related tables |
| ON | Define the matching condition |
| Table.Column | Identify a column within a specific table |

## 14. Relevance to ERP and Business Systems Support

The SQL techniques explored in this laboratory are relevant to several business and application support activities:

- Retrieving supplier and product information.
- Investigating purchasing transactions.
- Analysing ordered quantities.
- Identifying purchase orders associated with specific suppliers.
- Combining master data and transactional data.
- Supporting business reporting.
- Investigating unexpected query results.
- Validating relationships between ERP records.

These exercises connect operational ERP knowledge gained through professional experience with Global Shop Solutions (GSS) with foundational relational database and SQL skills.

## 15. Scope and Limitations

The laboratory was conducted using a local SQLite database containing simulated ERP data.

All SQL operations in this laboratory were read-only queries. No existing business records were modified or deleted.

The current database does not include goods receipts, inventory movements, historical transaction prices or supplier invoices.

Corrected query examples are included where appropriate. Expected outputs are distinguished from directly verified execution results.

No live SAP environment or production ERP database was accessed.

## 16. Conclusion

This laboratory developed foundational SQL skills using realistic purchasing and ERP business scenarios.

Data retrieval, filtering, sorting, aggregate functions, grouping and relational joins were explored using an interconnected purchasing database.

Particular attention was given to database structure, correct table and column selection, logical relationships and query troubleshooting.

The laboratory provides a foundation for further SQL reporting, master data validation and ERP application support investigations.

**Date: 11 December 2026**



























