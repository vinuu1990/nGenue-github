# Configure general ledger (GL) transactions

General ledger (GL) transactions are used to track and review financial postings generated from operational workflows such as settlements, invoicing, cash receipts, and accounting activities. These transactions help organizations monitor debit and credit activity, validate account mappings, and support financial reporting and reconciliation processes.

The **GL Transactions** screen in nGenue is used to review, analyze, and validate financial transactions recorded against configured GL accounts. The screen provides filtering, reporting, and drill-down capabilities that help accounting and operational users trace transaction activity across wholesale and retail workflows.

---

## Business benefits

* Provides centralized visibility into financial transaction activity.  
* Supports reconciliation and audit workflows across accounting processes.  
* Enables validation of debit and credit postings against configured GL accounts.  
* Improves traceability of financial transactions across operational modules.  
* Supports downstream financial reporting and accounting analysis.  

---

## Prerequisites

Before accessing and managing GL transactions, ensure that:

* You have permission to access the **GL Transactions** screen.  
* The [chart of accounts](./configure_chart_of_accounts.md) is configured.  
* The [internal book structure](../getting_started/configure_book_structure.md) is configured with valid [legal entities](../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) and [business units](../getting_started/configure_book_structure.md#step-3-add-a-business-unit).  
* For wholesale operations, [deals](../deal_management/overview.md), valuation configurations, and [counterparty](../getting_started/counterparty/create_counterparty.md) records are configured.  
* For physical and financial deals, both internal and external counterparties are configured.  
* For retail operations, [end user](../getting_started/end_users/create_end_user.md), [facility](../facility_management/overview.md), invoice, and cash receipt configurations are completed.  

---

## Procedure to manage GL transactions

### Step 1: Access the GL Transactions screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *GL Transactions* in the search bar.  
3. Select `GL Transactions` from the results.  

     ![GL_transactions](./images/gl_transactions_1.png)

4. The **GL Transactions** screen opens.  

5. Review the available sections on the screen:

     * **GL Transactions Query**: Used to define filtering criteria and retrieve transaction-level accounting records.  

     * **GL Transactions Results**: Displays transaction data generated from invoice, settlement, and accounting workflows.  

---

### Step 2: Configure GL transaction query filters

1. In the **GL Transactions Query** section, configure the required filtering criteria.  

     ![GL_transactions_query](./images/gl_transactions_2.png)

2. Complete the following fields:

    | Field | Description |
    |------|-------------|
    | Start Month/Year | Specify the starting accounting month and year used to retrieve GL transaction records. The system returns transactions posted on or after the selected accounting period. |
    | End Month/Year | Specify the ending accounting month and year used during transaction retrieval. The system limits the results to transactions within the selected accounting period range. |
    | Legal Entity | Select the legal entity associated with the transactions. The selected value filters transactions linked to configured deals, price agreements, counterparties, invoices, or end users associated with that legal entity. |
    | Business Unit | Select the operational business unit responsible for the transactions. This field helps segregate accounting activity by operational ownership or department. |
    | Transaction# Range | Specify the starting and ending transaction number range used to filter invoice, settlement, or accounting transaction records. |
    | Journal Entry Source | Select the source used to filter transaction records. The selected option determines which operational workflow generated the accounting transaction. Available options include: <br><br> * **Retail Sales (Accounts Payable)** – Retrieves accounting transactions generated from retail invoice workflows. <br> * **Retail Cash Receipts (Accounts Receivable)** – Retrieves accounting entries generated from cash receipt processing workflows. <br> * **Settlements (Wholesale)** – Retrieves accounting transactions generated from wholesale settlement workflows. |

3. Click `Load GL Transactions` to retrieve transaction records based on the selected query criteria.  

---

### Step 3: Review GL transaction results

1. After loading the transactions, review the records displayed in the **GL Transactions Results** section.  

     ![GL_transactions_results](./images/gl_transactions_3.png)

2. The transaction data is populated using:

     * **Chart Of Accounts List** configuration.  
     * **Settlements Review** records for wholesale settlements.  
     * **Review Invoice Item Batch Details** records for retail invoice processing.  

3. Review the available fields in the **GL Transactions Results** section:

    | Field | Description |
    |------|-------------|
    | nGenue Account# | Displays the internal nGenue account identifier associated with the transaction. This value is sourced from the *nGenue Account#* column in the **Chart Of Accounts List** screen. |
    | Mapped Account# | Displays the external GL mapping account number associated with the transaction. This value is sourced from the *GL Acct Mapping* column in the chart of accounts configuration. |
    | Account Type | Displays the financial classification associated with the transaction account, such as income, liability, expense, or asset. |
    | Account Name | Displays the descriptive account label associated with the GL transaction record. |
    | Trx Type | Displays the transaction source type associated with the accounting entry. The value identifies whether the transaction originated from settlement workflows, invoice processing, or other operational accounting activities. |
    | Entity Type | Displays the entity associated with the transaction, such as the end user or operational customer linked to the invoice or settlement activity. |
    | Parent Entity Name | Displays the parent customer or organizational grouping associated with the transaction. This value helps consolidate multiple end users or operational entities under a common parent structure. |
    | Trx Parent # | Displays the parent transaction identifier associated with the accounting entry. For retail workflows, this value typically references the invoice identifier associated with the transaction. |
    | Trx Description | Displays the transaction-level description associated with the accounting entry. This value is typically sourced from invoice item descriptions, settlement descriptions, or operational transaction details. |
    | Trx Amount | Displays the monetary amount associated with the accounting transaction record. |
    | GL Year | Displays the accounting year associated with the GL transaction posting. |
    | GL Month | Displays the accounting month associated with the GL transaction posting. |
    | Dr/Cr | Displays whether the transaction is classified as a debit or credit entry within accounting workflows. |
    | Trx Source | Displays the operational source associated with the accounting transaction, such as invoice processing, settlement activity, billing items, or commission workflows. |
    | Grand Total | Displays the aggregated transaction total across the retrieved GL transaction results. |

---

### Step 4: Review drill-down transaction details

1. Review the detailed transaction section available at the bottom of the **GL Transactions Results** panel.  

     ![GL_transactions_results_sections](./images/gl_transactions_4.png)

2. Use this section to analyze detailed accounting information associated with the selected transaction record.  

The drill-down section helps users:

* Review detailed operational accounting activity.  
* Analyze debit and credit breakdowns associated with transactions.  
* Validate invoice, settlement, or operational accounting references.  
* Perform granular financial analysis and reconciliation activities.  
* Trace downstream accounting impacts associated with operational workflows.  

---

## Key points

* GL transactions consolidate accounting activity generated from invoices, settlements, and operational workflows.  
* Transaction records are linked to configured chart of accounts structures.  
* Legal entity and business unit filtering supports operational and accounting segregation.  
* Journal entry source filtering helps isolate retail, wholesale, and cash receipt accounting activity.  
* The **GL Transactions Results** section provides visibility into debit and credit postings.  
* Drill-down functionality supports reconciliation, audit analysis, and operational traceability.  
* Accurate GL mapping configuration is critical for downstream accounting integration workflows.  

---

## Summary

The **GL Transactions** screen is used to review, analyze, and validate accounting transactions generated throughout operational workflows in nGenue.

By consolidating transaction activity from invoices, settlements, cash receipts, and accounting processes, the screen provides accounting and operational teams with visibility into financial postings, debit and credit activity, and downstream transaction traceability.

---