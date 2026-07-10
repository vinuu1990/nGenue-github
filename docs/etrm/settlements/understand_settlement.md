# Understand settlements

Settlements are the financial process that finalizes wholesale gas transactions between counterparties in the nGenue system.

Each settlement converts operational activity, such as delivered volumes, agreed pricing, and contract terms, into validated financial transactions. It determines payable or receivable amounts, prepares invoice data, and posts entries to the General Ledger (GL).

Settlements connect operational activity with financial processing, ensuring that all completed deals are accurately reflected in financial records.

After reading this article, you should be able to:

- Define settlements in system terms  
- Identify the screens used in the settlement process  
- Understand the end-to-end settlement workflow  
- Explain how settlements support billing, accounting, and reconciliation

Accurate settlement processing is critical for:

- Billing integrity  
- Financial transparency  
- Regulatory compliance  
- Audit readiness  
- Revenue and margin validation  

---

## Screens used in the settlement process

The following screens support settlement processing in nGenue:

### Wholesale settlements

Used to initialize, manage, review, and approve settlement records. This screen is the primary workspace for processing financial closures.

### Settlement item type

Used to configure and categorize settlement components, such as standard charges, adjustments, fees, or corrections.

### Settlement status definition

Used to define and manage workflow statuses (for example, In review, Pending approval, Approved). These statuses control the lifecycle of each settlement record.

### Settlement review

Provides detailed validation of settlement quantities, pricing, charges, and payment details prior to final approval and invoice generation.

---

## Wholesale settlement workflow

The wholesale settlement process follows a structured sequence to ensure accuracy, approval control, and financial traceability.

### 1. Pre-configuration setup

Before settlement processing begins, foundational configurations must be in place:

- Settlement terms (payment timelines, calculation methods, currency).
- Counterparty financial setup.
- Invoice templates with required formatting and legal language.
- GL mapping and accounting rules.

This configuration ensures consistent financial output.

### 2. Deal setup and execution

Gas purchase and sale transactions are created in the Deal Management screen.

Each deal is linked to:

- Settlement terms  
- Counterparty configuration  
- Invoice setup  

This linkage ensures all operational and commercial data flows correctly into settlement processing.

### 3. Settlement initialization

When a deal reaches its settlement period:

1. Navigate to the Wholesale settlements screen.
2. Apply filters (such as date range or counterparty).
3. Select eligible transactions.
4. Initiate settlement creation.

The system compiles transaction data and generates settlement records.

### 4. Settlement record management

Once created, settlement records are assigned workflow statuses such as:

- In review  
- Pending approval  
- Approved  

Authorized users validate:

- Quantities  
- Pricing  
- Adjustments  
- GL month  
- Payment due dates  

Corrections can be made before final approval.

### 5. Invoice generation

After approval, invoices are generated using predefined templates.

The system pulls validated settlement data, including:

- Counterparty details  
- Settlement period  
- Charges and totals  
- Payment terms  

Generated invoices serve as official billing documents.

### 6. Invoice distribution and archiving

Invoices can be:

- Sent electronically  
- Printed for physical distribution  

Each invoice is logged with:

- Generation date  
- Reference number  
- Delivery status  

This supports audit tracking and reporting.

### 7. Payment and reconciliation

When payment is received:

- Payments are matched against invoices.
- Discrepancies are investigated.
- Adjustments or regenerated settlements are processed if required.

This final step ensures full financial reconciliation and reporting accuracy.

---

## Summary

**Settlements** convert operational gas transactions into validated financial records.

They ensure that:

- Delivered volumes match commercial terms.  
- Financial obligations are calculated correctly.  
- Invoices are generated accurately.  
- Accounting entries are properly recorded.  

This enables consistent financial control, compliance, and reporting across the system.


---