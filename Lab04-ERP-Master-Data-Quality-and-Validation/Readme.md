# Lab 04 – ERP Master Data Quality and Validation

## 1. Objective

Investigate, identify and resolve duplicate supplier master data records within a simulated ERP database using SQL.

The laboratory focuses on data quality, duplicate detection, transaction dependency analysis, controlled record deletion and referential integrity validation.

## 2. Environment

- Windows 10
- DB Browser for SQLite
- SQLite
- SQL
- Database: `ERP_Training.db`

The existing relational database created during previous laboratories was reused.

## 3. Business Scenario

A Purchasing Manager reports that duplicate supplier records may exist in the ERP system.

Employees may select incorrect supplier records when creating purchase orders, potentially causing:

- Inaccurate purchasing reports.
- Fragmented supplier transaction history.
- Incorrect supplier performance analysis.
- Potential duplicate payments.
- Inconsistent master data.

The ERP Support Analyst is responsible for investigating the issue, identifying affected records and recommending appropriate corrective actions.

## 4. Database Structure

The investigation focused on two existing tables.

| Table | Columns |
|---|---|
| Suppliers | SupplierID, SupplierName, Country |
| PurchaseOrders | OrderID, SupplierID, OrderDate |

The tables are connected through SupplierID.

## 5. Simulation of Duplicate Master Data

Two duplicate supplier records were intentionally introduced into the training database.

```sql
INSERT INTO Suppliers (SupplierName, Country)
VALUES
    ('Siemens', 'Germany'),
    ('ABB', 'Switzerland');
```

The supplier records were then retrieved:

```sql
SELECT * FROM Suppliers;
```

### Output

| SupplierID | SupplierName | Country |
|---:|---|---|
| 1 | Siemens | Germany |
| 2 | ABB | Switzerland |
| 3 | SKF | Sweden |
| 4 | Siemens | Germany |
| 5 | ABB | Switzerland |

The simulation demonstrated that a unique primary key does not necessarily prevent duplicate business entities from being recorded.

<img width="1292" height="787" alt="image" src="https://github.com/user-attachments/assets/c5ca8165-dae4-471f-a29d-8cf18d981d0d" />

## 6. Duplicate Detection

The COUNT and GROUP BY operations were used to group supplier records by name.

```sql
SELECT SupplierName, COUNT(*)
FROM Suppliers
GROUP BY SupplierName;
```

To identify only supplier names appearing more than once, the HAVING clause was introduced.

```sql
SELECT SupplierName, COUNT(*)
FROM Suppliers
GROUP BY SupplierName
HAVING COUNT(*) > 1;
```

### Output

| SupplierName | Record Count |
|---|---:|
| ABB | 2 |
| Siemens | 2 |

Two groups of potential duplicate supplier records were identified.

### WHERE vs HAVING

- WHERE filters individual records before grouping.
- HAVING filters aggregated results after grouping.

In a production ERP environment, matching supplier names alone would not provide sufficient evidence to confirm duplicate business entities. Additional identifiers, including VAT numbers, company registration numbers and addresses, should be verified.

<img width="901" height="786" alt="image" src="https://github.com/user-attachments/assets/674dca7d-573d-42a8-9444-633927cea412" />

## 7. Purchase Order Dependency Investigation

Before removing duplicate records, existing purchasing transactions were investigated.

```sql
SELECT * FROM PurchaseOrders
WHERE SupplierID = 4 OR SupplierID = 5;
```

### Investigation Findings

No purchase orders were reported as associated with SupplierID 4 or SupplierID 5.

The original supplier records were retained because they contained relevant purchasing history.

Deleting a supplier associated with existing transactions could compromise referential integrity or be rejected by the database when foreign key enforcement is active.

## 8. Controlled Duplicate Removal

After identifying the intentionally created duplicate records and checking their purchase order dependencies, the following SQL statement was executed:

```sql
DELETE FROM Suppliers
WHERE SupplierID = 4 OR SupplierID = 5;
```

The WHERE clause restricted the deletion to the two specified records.

### Data Verification

```sql
SELECT * FROM Suppliers;
```

### Output

| SupplierID | SupplierName | Country |
|---:|---|---|
| 1 | Siemens | Germany |
| 2 | ABB | Switzerland |
| 3 | SKF | Sweden |

The original supplier master data records were successfully retained.

<img width="892" height="789" alt="image" src="https://github.com/user-attachments/assets/9113a70f-132a-48f1-9ac6-635b79cf7fe3" />

## 9. SQL Troubleshooting

During the laboratory, an incorrect DELETE statement was investigated.

```sql
DELETE * FROM Suppliers;
```

SQLite returned a syntax error because the DELETE statement does not accept an asterisk in this position.

Unlike SELECT, which retrieves columns, DELETE removes records.

The corrected statement used a WHERE clause to restrict the operation to the intended supplier IDs.

An unrestricted DELETE statement should not be executed unless the removal of all records is specifically intended and authorised.

## 10. Post-Cleanup Duplicate Validation

The duplicate detection query was executed again after the corrective action.

```sql
SELECT SupplierName, COUNT(*)
FROM Suppliers
GROUP BY SupplierName
HAVING COUNT(*) > 1;
```

### Technical Output

- Execution finished without errors.
- Rows returned: 0.
- Duplicate supplier name groups detected: 0.

The validation confirmed that no duplicate supplier names remained in the training dataset.

<img width="873" height="775" alt="image" src="https://github.com/user-attachments/assets/a19dd0a0-f95c-4f7a-b536-e5e3a7a68aba" />

## 11. Referential Integrity Validation

The database was checked for potential foreign key violations.

```sql
PRAGMA foreign_key_check;
```

### Technical Output

- Execution finished without errors.
- Rows returned: 0.
- Foreign key violations detected: 0.

The validation confirmed that existing foreign key references remained consistent following the removal of the duplicate records.

<img width="873" height="782" alt="image" src="https://github.com/user-attachments/assets/874c4ff9-6259-4f07-b304-ed2b41fa38a4" />

## 12. Technical Outcomes

| Validation | Before Cleanup | After Cleanup |
|---|---:|---:|
| Supplier records | 5 | 3 |
| Duplicate supplier name groups | 2 | 0 |
| Additional duplicate records | 2 | 0 |

No foreign key violations were detected during the final database validation.

## 13. SQL Commands and Concepts

| Command | Purpose |
|---|---|
| INSERT INTO | Insert new records |
| SELECT | Retrieve records |
| WHERE | Filter individual records |
| COUNT | Count records |
| GROUP BY | Group records |
| HAVING | Filter aggregated results |
| OR | Match either of multiple conditions |
| DELETE | Remove selected records |
| PRAGMA foreign_key_check | Identify foreign key violations |

## 14. Master Data Governance Recommendations

To reduce master data quality issues in a production ERP environment, organisations should implement:

- Standardised supplier creation procedures.
- Mandatory business identification fields.
- Duplicate detection before record creation.
- Appropriate user permissions.
- Supplier master data approval workflows.
- Periodic data quality reviews.
- Transaction dependency checks before record modification.
- Audit trails and authorised corrective procedures.

Supplier records associated with historical transactions should generally be managed through approved deactivation, consolidation or other controlled master data procedures rather than unrestricted deletion.

## 15. Relevance to ERP Application Support

The laboratory demonstrates practical techniques relevant to:

- ERP Application Support
- Master Data Management
- Supplier Data Validation
- SQL Troubleshooting
- Purchasing Systems Support
- Business Data Analysis
- Database Integrity Validation

The investigation connects operational purchasing experience with technical database knowledge and structured application support procedures.

## 16. Scope and Limitations

This laboratory was conducted using simulated ERP data in a local SQLite database.

Duplicate records were intentionally introduced for training purposes.

Supplier names were used as the duplicate detection criterion because the current database does not contain VAT numbers, registration numbers or additional business identification fields.

No production ERP database or live SAP system was accessed.

## 17. Conclusion

Duplicate supplier records were successfully introduced, identified, investigated and removed from the simulated ERP database.

SQL aggregation, filtering and controlled deletion were used to resolve the data quality issue.

Final duplicate detection and referential integrity checks confirmed that no duplicate supplier names or foreign key violations remained.

The laboratory demonstrates the importance of validating business data and transaction dependencies before performing corrective actions within an ERP environment.

**Completion date: 21 December 2026**









