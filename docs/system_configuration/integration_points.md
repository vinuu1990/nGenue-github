# Integration of third-party applications with nGenue

**nGenue** acts as the **central hub** that connects various business **third-party systems**. Each system has its own role, similar to how different departments operate in a company. When combined, they ensure that deals, customers, supply costs, and financial flow seamlessly from start to finish. 

The following table explains each system, its role, how it connects with **nGenue**, and its business value:

| System | Role | Integration with nGenue | Example ID | Business value |
|---|---|---|---|---|
| **Sales portal** | Captures new deals and contract terms.| nGenue imports deal details and converts them into active contracts for billing. | SP-9902 | Eliminates duplicate entry, ensures consistent starting point for contracts. |
| **Customer Relationship Management (CRM)** | Maintains customer records, contacts, and enrollments. | nGenue uses CRM to match deals from Sales Portal with the correct customer account.| CRM-2023| Ensures contracts are tied to the right customer identity without duplication.|
| **Energy Trading and Risk Management (ETRM)** | Records trading and procurement transactions.| nGenue uses ETRM data to determine actual supply costs for contracts and portfolios.| ETRM-4589| Provides accurate cost basis, enabling margin calculation and risk management.|
| **GL/ERP (Finance system)** | Manages invoices, payments, and financial reporting. | nGenue sends invoices and payment details to Finance System for accounting and tracking. | GL-7781 | Ensures all revenues and receivables are reflected in financial statements.|

**nGenue** acts as a hub connecting sales, customer, supply, and financial system. It maps and stores IDs from all systems into a single contract record.

## How integration works (with end-to-end example)

Imagine **ABC Gas Co.** has a new customer, **John Smith**, who signs a deal to supply gas for his factory. Here’s how the integration works step by step:

1. **Deal creation in the sales portal**
    * A sales rep enters John Smith’s deal in the sales portal.  
    * The system generates ID: **SP-9902**.  
    * nGenue later imports this deal for contract creation.  

2. **Customer verification in CRM**  
    * John Smith already has a record in CRM with ID: **CRM-2023**.  
    * When the deal flows into nGenue, the CRM record ensures it is linked to the right customer.  

3. **Supply cost from ETRM**  
    * The trading team purchases gas, recorded in ETRM as ID: **ETRM-4589**.  
    * nGenue associates this cost record with John Smith’s contract for accurate margin tracking.  

4. **Invoice posting in finance system (GL/ERP)**  
    * Once billing is complete, nGenue generates an invoice and posts it to the finance system as ID: **GL-7781**.  
    * Finance can then manage receivables, payments, and reporting.  

5. **Contract mapping in nGenue**  
    * nGenue acts as the hub by storing all these IDs together under a single master contract record.  
    * It ties the deal **(SP-9902)**, customer **(CRM-2023)**, supply cost **(ETRM-4589)**, and invoice reference **(GL-7781)**.  

## End-to-end flow summary

<!-- **Sales Portal (Deal SP-9902) → CRM (Customer CRM-2023) → ETRM (Supply Cost ETRM-4589) → nGenue (Contract Hub) → GL/ERP (Finance ID GL-7781)**   -->

![third_party_application](./images/third-party%20applications%20with%20nGenue.svg)

This integration flow ensures that every contract in nGenue is:

* Which deal originated in the Sales portal.  
* Which customer in CRM is tied to the deal.  
* Which supply cost from ETRM applies.  
* Which invoice and GL entry was created in the finance system.

The result is a **seamless integration framework** that keeps operations, risk, and financial consistent across the organization.

---


<!-- # How Integration points work in nGenue

The **Integration points** are automatically populated when third-party tools are integrated with nGenue.

**End-to-end flow:**  
Sales portal → CRM → Energy Trading, and Risk Management (ETRM) → nGenue → GL/ERP  

## Process steps

### Step 1: Deal creation (Sales portal → nGenue)

A sales rep creates a new deal in the **Sales portal** and shares the details such as customer reference, service location, product (gas), contract terms, start/end dates, and pricing.

- nGenue pulls the deal, validates the given details, and stages it for customer matching.  
- If any discrepancies exist such as missing or invalid data, the deal is flagged and held for correction.  

### Step 2: Customer match (nGenue ↔ CRM)

nGenue queries CRM to locate the correct customer for the staged deal by checking details such as legal name, billing information, enrollment status, and tax details.

- nGenue confirms the customer exists and is eligible, then associates the deal with the customer record.  
- If there are multiple or no matches, or the customer is inactive or on credit hold, the deal is flagged for manual review.  

### Step 3: Supply cost link (nGenue ↔ ETRM)

The trading team books gas purchases in ETRM, and nGenue retrieves the related cost information including commodity price, transport, basis, fees, and applicable periods.

- nGenue maps the cost components to the deal and calculates the supply cost per billing period.  
- If pricing curves, cost periods, or units are missing or inconsistent, the process is stopped until corrections are made.  

### Step 4: Contract assembly (inside nGenue)

nGenue combines the deal terms from Sales Portal, the customer details from CRM, and the supply costs from ETRM into one complete contract record.

- The contract includes quantities, pricing methods, effective dates, billing cycles, taxes, and surcharges.  
- nGenue runs pre-billing checks to validate overlaps, volumes, and compliance rules.  
- If checks fail (overlaps, missing taxes, missing approvals), the contract remains pending until fixed.  

### Step 5: Billing (inside nGenue)

At each billing cycle, nGenue prepares invoices based on contract details and consumption data.  

- nGenue calculates usage charges, applies supply costs and taxes, and generates invoices with ledger-ready entries.  
- Adjustments, credits, and rebills can also be processed.  
- If meter data is missing, volumes look unusual, or tax rules conflict, the invoice is placed on hold until resolved.  

### Step 6: Financial posting (nGenue → GL/ERP)

Once invoices are generated, nGenue sends billing details to the GL/ERP system, including customer account information, invoice totals, taxes, and accounting allocations.

- GL/ERP records accounts receivable entries, revenue recognition, and tax postings.  
- If errors occur such as invalid account codes, closed periods, or tax mismatches, postings fail and must be corrected before retry.  

### Step 7: Cash & reconciliation (GL/ERP ↔ nGenue)

Payments are recorded in GL/ERP and shared back with nGenue to update invoice status.

- nGenue marks invoices as paid, partially paid, or overdue, and applies late fees where configured.  
- If short payments or disputes occur, adjustments or credit notes are created in nGenue and synchronized with GL/ERP.  

### Step 8: Visibility & audit (all systems via nGenue)

nGenue provides a complete view of the process by linking data from Sales, CRM, ETRM, and GL/ERP.

- Users can track deals, customers, supply costs, billing results, and financial postings in one place.  
- Every action is logged with an audit history (who, what, when) to ensure transparency and compliance.  

!!!notes "Note"

    - **Frequency:** Deal and customer sync can be near real-time; cost curves daily; billing monthly or as configured; GL postings on schedule.  
    - **Ownership:** Sales owns deals, CRM owns customers, Trading owns costs, nGenue owns billing, Finance owns GL.  
    - **Controls:** Duplicate prevention, effective-date validation, account coding, and tax rule enforcement.  
    - **Security:** Least-privilege access, masking of sensitive data, and audit logging.   -->
