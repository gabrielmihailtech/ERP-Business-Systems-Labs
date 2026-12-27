# Lab 05 – SAP Procure-to-Pay Process Simulation

## 1. Objective

Develop a foundational understanding of SAP S/4HANA purchasing processes, organisational structures, material management, goods receiving and invoice verification through a simulated Procure-to-Pay workflow.

The laboratory connects existing operational ERP experience with SAP terminology and business processes.

## 2. Environment

- Simulated SAP S/4HANA environment
- Simulated SAP Fiori purchasing forms
- Industrial manufacturing business scenario
- Simulated master data and purchasing transactions

No live SAP system was accessed or configured.

## 3. SAP Modules and Terminology

| Module | Description |
|---|---|
| SAP MM | Materials Management |
| SAP SD | Sales and Distribution |
| SAP FI | Financial Accounting |
| SAP PP | Production Planning |
| SAP Fiori | User experience and application interface |

Materials Management and Financial Accounting were the primary functional areas involved in this laboratory.

## 4. Organisational Structure

The simulated company operates two facilities in Ireland.

| Organisational Element | Description |
|---|---|
| Company Code | Independent accounting entity |
| Plant | Operational or logistics facility |
| Storage Location | Material storage area within a plant |
| Purchasing Organisation | Organisational unit responsible for procurement |
| Purchasing Group | Buyer or team responsible for purchasing activities |

### Selected Organisational Units

| Field | Value |
|---|---|
| Company Code | 1000 |
| Company Name | Engineering Ireland Ltd. |
| Plant | 1100 – Limerick |
| Storage Location | 0001 – Components |

## 5. Master Data and Transactional Data

Master Data represents reusable business reference information, while Transactional Data represents records generated through business operations.

| Master Data | Transactional Data |
|---|---|
| Supplier ID | Purchase Order |
| Supplier Name | Goods Receipt |
| Supplier VAT Number | Supplier Invoice |
| Material Number | Ordered Quantity |
| Material Description | Purchase Order Date |
| Customer Address | Sales Order |

### Supplier and Material Master Data

| Field | Value |
|---|---|
| Supplier ID | 100003 |
| Supplier Name | SKF |
| Material Number | MAT-002 |
| Material Description | Bearing |
| Unit Price | €12.50 |

## 6. Procure-to-Pay Process

The Procure-to-Pay process connects purchasing, inventory and financial operations.

```mermaid
flowchart TD
    A[Purchase Requisition] --> B[Purchase Order]
    B --> C[Goods Receipt]
    C --> D[Invoice Verification]
    D --> E[Payment Approval]
    E --> F[Supplier Payment]
```

| Process | Responsible Functional Area |
|---|---|
| Purchase Requisition | Materials Management |
| Purchase Order | Materials Management |
| Goods Receipt | Materials Management |
| Invoice Verification | Materials Management and Financial Accounting |
| Supplier Payment | Financial Accounting |

## 7. Business Scenario

Engineering Ireland Ltd. requires 50 bearings for a manufacturing project at its Limerick facility.

An internal purchase requisition has been approved. The purchasing department must create a purchase order, process deliveries and coordinate with Finance to resolve any invoice discrepancies.

## 8. Purchase Order Creation

The purchase order was created using a simulated SAP Fiori purchasing form.

| Field | Value |
|---|---|
| Company Code | 1000 |
| Plant | 1100 |
| Storage Location | 0001 |
| Supplier ID | 100003 |
| Material Number | MAT-002 |
| Order Quantity | 50 |
| Net Unit Price | €12.50 |

### Simulated System Response

| Field | Result |
|---|---|
| Purchase Order Number | 4500001001 |
| Total Net Order Value | €625.00 |
| Delivery Status | Awaiting Delivery |

The purchase order references existing supplier and material master data.


## 9. Goods Receipt and Movement Types

Movement Types identify material movements within SAP.

| Movement Type | Description |
|---|---|
| 101 | Standard Goods Receipt for a Purchase Order |
| 102 | Reversal of Goods Receipt |

### First Delivery

The supplier delivered 35 of the 50 ordered bearings.

The remaining 15 bearings were scheduled for delivery the following week.

| Field | Value |
|---|---|
| Purchase Order | 4500001001 |
| Material Number | MAT-002 |
| Received Quantity | 35 |
| Plant | 1100 |
| Storage Location | 0001 |
| Movement Type | 101 |
| Delivery Note | DN-2026-089 |

### Simulated System Response

| Field | Result |
|---|---|
| Material Document | 5000002001 |
| Ordered Quantity | 50 |
| Received Quantity | 35 |
| Outstanding Quantity | 15 |
| Delivery Progress | 70% |
| Delivery Status | Partially Delivered |

The goods receipt recorded the actual delivered quantity rather than the total purchase order quantity.


## 10. Invoice Discrepancy Investigation

The supplier submitted an invoice for all 50 bearings before completing the delivery.

Three-Way Matching was used to compare the purchase order, goods receipt and supplier invoice.

| Document | Quantity | Net Value |
|---|---:|---:|
| Purchase Order | 50 | €625.00 |
| Goods Receipt | 35 | €437.50 |
| Supplier Invoice | 50 | €625.00 |
| Discrepancy | 15 | €187.50 |

### Investigation

The following documents were identified for review:

- Purchase Order
- Supplier Delivery Note
- Goods Receipt
- Supplier Invoice

The investigation established that the ERP records accurately represented the physical delivery.

The discrepancy resulted from incomplete supplier delivery rather than a technical ERP error.

### Recommended Action

Under the simulated company's purchasing and payment policy:

- Do not approve the full supplier invoice for payment.
- Confirm the outstanding delivery with the supplier.
- Retain the accurate goods receipt quantity.
- Reconcile the invoice after the remaining goods arrive.

The Goods Receipt quantity must not be artificially increased to match the invoice.


## 11. Final Goods Receipt

The supplier delivered the remaining 15 bearings.

| Field | Value |
|---|---|
| Purchase Order | 4500001001 |
| Material Number | MAT-002 |
| Received Quantity | 15 |
| Plant | 1100 |
| Storage Location | 0001 |
| Movement Type | 101 |
| Delivery Note | DN-2027-001 |

The second delivery note reference was corrected during validation to ensure accurate transaction traceability.

### Simulated System Response

| Field | Result |
|---|---|
| Material Document | 5000002002 |
| First Goods Receipt | 35 |
| Second Goods Receipt | 15 |
| Total Received Quantity | 50 |
| Outstanding Quantity | 0 |
| Delivery Progress | 100% |
| Delivery Status | Fully Delivered |


## 12. Final Invoice Verification

Following the second delivery, the purchasing documents were reconciled.

| Document | Quantity | Net Value |
|---|---:|---:|
| Purchase Order | 50 | €625.00 |
| Goods Receipt 1 | 35 | €437.50 |
| Goods Receipt 2 | 15 | €187.50 |
| Total Goods Received | 50 | €625.00 |
| Supplier Invoice | 50 | €625.00 |

### Final Validation

- Quantity discrepancy: 0 units.
- Net value discrepancy: €0.00.
- Outstanding delivery quantity: 0 units.
- Purchase order delivery status: Fully Delivered.

The supplier invoice was considered eligible for approval, subject to successful pricing, tax, invoice duplication and other required financial checks.

Supplier payment remains the responsibility of the Finance department. Actual payment execution was not performed during this simulation.


## 13. Business User and ERP Support Responsibilities

| Business User | ERP Support Analyst |
|---|---|
| Create purchase orders | Investigate purchasing transaction issues |
| Record goods receipts | Validate transaction consistency |
| Review delivery documentation | Investigate data discrepancies |
| Process operational transactions | Identify potential application or data errors |
| Verify supplier invoices | Recommend authorised corrective actions |
| Approve transactions within assigned authority | Support business process troubleshooting |

The laboratory also demonstrated the importance of distinguishing commercial discrepancies from technical application incidents.

An ERP system may be functioning correctly even when a purchasing or financial discrepancy exists.

## 14. Comparison with Global Shop Solutions

The simulated SAP process demonstrated several transferable concepts from previous operational experience with Global Shop Solutions (GSS):

- Supplier and material master data.
- Purchase order creation.
- Partial goods receiving.
- Outstanding purchase order quantities.
- Purchasing transaction history.
- Inventory updates.
- Coordination between Purchasing, Warehouse and Finance.

Although system interfaces and terminology differ, the underlying purchasing processes share similar business principles.

## 15. Skills Developed

- SAP S/4HANA Fundamentals
- SAP Organisational Structures
- SAP MM Fundamentals
- Procure-to-Pay Process Analysis
- Master Data and Transactional Data
- Purchase Order Processing
- Partial and Final Goods Receiving
- SAP Movement Types
- Three-Way Matching
- Invoice Discrepancy Investigation
- ERP Application Support
- Transaction Traceability

## 16. Scope and Limitations

This laboratory was completed using simulated SAP forms and system responses.

All company information, document numbers and purchasing transactions were created for training purposes.

No live SAP environment, production data, SAP configuration or actual financial transactions were involved.

The laboratory demonstrates foundational SAP business process knowledge rather than professional SAP administration or consulting experience.

## 17. Conclusion

A simulated SAP Procure-to-Pay workflow was completed, covering purchase requisition approval, purchase order creation, partial goods receiving, invoice discrepancy investigation, final goods receiving and invoice reconciliation.

The laboratory reinforced the importance of accurate transaction processing, document traceability, cross-departmental coordination and controlled financial approval.

Existing operational ERP experience was extended through SAP-specific terminology and a structured application support perspective.

**Completion date: 27 December 2026**
