# Understand cash receipts

The **Cash Receipts** functionality is used to record and manage incoming payments such as customer invoice payments, deposits, and imported payment files. Each transaction is posted to **Accounts Receivable (A/R)** and the **General Ledger (GL)**.

Receipts can be applied to invoices or recorded as unapplied cash for later use. Once a receipt is posted, it is reflected in A/R reports, cash receipt journals, and GL balances.

---

## Purpose of Cash Receipts

The **Cash Receipts** functionality is used to:

- Record incoming payments from customers.  
- Apply payments to invoices.  
- Track unapplied cash for future allocation.  
- Maintain accounting records in A/R and GL.  

---

## Navigation

1. Log in to **nGenue**.  
2. Click the `Search` icon.  
3. Enter *Cash Receipts* in the search bar.  
4. Select **Cash Receipts** from the results.  

The **Cash Receipts Home Page (Accounting)** screen opens.

![Cash_receipt_screen](../images/cash_receipt_screen.png)

---

## Available Actions

The following options are available on the screen:

| Icon | Icon Name | Description |
|------|----------|-------------|
| ![a/r_cleanup_facility](../images/ar_cleanup_utility_icon.png) | [A/R Cleanup Facility](./ar_cleanup_utility.md) | Identifies and clears outstanding or incorrect accounts receivable items |
| ![import_preliminary_LDC_bill_payments](../images/import_ldc_bill_payments_icon.png) | [Import Preliminary LDC Bill Payments](./import_ldc_bill_payments.md) | Imports LDC payment files for processing |
| ![reconcile_LDC_bill_payments_invoices](../images/reconcile_ldc_bill_payments_icon.png) | [Reconcile LDC Bill Payments with Invoices](./reconcile_ldc_bill_payments.md) | Matches imported payments with invoices |
| ![daily_cash_receipts_detail_journal](../images/daily_cash_rec_daily_journal_icon.png) | [Daily Cash Receipts Detail Journal](./cash_receipt_detail.md) | Generates a report of cash receipts for a selected period |
| ![collections_worksheet](../images/collections_worksheet_icon.png) | [Collections Worksheet](./print_collections_report.md) | Displays customer collection details |
| ![print_aging_summary](../images/print_aging_summary_icon.png) | [Print Aging Summary](./print_aging_summary.md) | Generates a summary of receivables by aging |
| ![print_aging_detail](../images/print_aging_detail_icon.png) | [Print Aging Detail](./print_aging_detail.md) | Displays detailed receivable aging information |
| ![print_unapplied_receipt](../images/print_unapplied_receipts_icon.png) | [Print Unapplied Receipts](./print_unapplied_receipts.md) | Lists receipts not applied to invoices |
| ![print_a/r_open_closing_balances](../images/print_ar_opening_closing_bal_icon.png) | [Print A/R Open and Closing Balances](./print_ar_open_close_bal.md) | Displays opening and closing A/R balances |

---

## Batch Query

The **Batch Query** section is used to filter and retrieve batch records.

| Field | Description |
|------|-------------|
| Person Created | Name of the user who created the batch |
| Search by End User Name | End user associated with the batch |
| Entry Date | Date when the batch was entered |
| Deposit Date | Date when the payment was received |
| Check Number | Reference number of the payment instrument |
| Specific Batch # | Unique identifier of the batch |
| Select the Data Source | Source of the payment data |

---

## Batch Records

The **Batch Records** section is used to create, update, or delete batches. Each batch contains transaction and accounting details.

| Field | Description |
|------|-------------|
| Deposit Date | Date when the deposit occurred |
| Entry Date | Date when the transaction was entered |
| Applied Total | Amount applied to invoices |
| Deposit Total | Total amount of the batch |
| Cash Receipt Type | Type of payment such as cash, wire, or ACH |
| Credit Account | GL account credited |
| Debit Account | GL account debited |
| Input By | User who entered the transaction |
| Legal Entity | Entity associated with the transaction |
| Dollars Imported | Amount imported from external source |
| Dollars Per File | Amount per imported file |
| Dollars Ignored | Amount excluded during import |
| Import Reconciled | Indicates if the batch is reconciled |
| Import Date | Date of data import |
| Comments | Additional notes |
| Import Comments | Notes related to import |
| Imported Log File Name | Name of the import log file |
| Import Rec By | User who reconciled the import |
| Import Rec Notes | Notes during reconciliation |
| Dollar Rec | Amount reconciled |
| GI ID | System-generated identifier |
| Employee ID | Employee associated with the transaction |
| GL Account ID | GL account identifier |
| Transferred to GL | Indicates if posted to GL |
| Batch Type | Type of batch such as manual or imported |
| Accounting Group ID | Accounting group identifier |
| CRGL Account ID | Cash receipt GL account identifier |
| Batch # | Unique batch number |

---

## Key points

- Transactions are recorded in A/R and GL after posting.  
- Applied amounts reduce outstanding invoice balances.  
- Unapplied amounts remain available for future allocation.  
- Imported data must be reconciled before posting.  

---

## Summary

The **Cash Receipts** functionality is used to record, apply, and manage incoming payments. It ensures that payment data is tracked and reflected in A/R and GL records.

---