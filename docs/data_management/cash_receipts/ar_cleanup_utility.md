# Configure A/R cleanup utility

A parameter-driven reconciliation process that identifies and resolves small outstanding balances and misapplied payments within accounts receivable. This functionality enables automated write-offs and cleanup operations to maintain accurate financial records in **nGenue**.

**A/R Cleanup Utility** defines how immaterial balances are identified, matched, and written off. Proper configuration ensures clean receivable records, reduces manual adjustments, and improves reporting accuracy.
By automatically processing accounts, the utility streamlines operations and simplifies aging reports, making them easier to manage and review.

---

## Prerequisites 

Before you configure the Accounts/Receivable cleanup utility, ensure that:

- You have permission to add or modify records in the **Accounts Receivable Cleanup Utility** screen.
- [Invoices](../invoice_generation/configure_invoice_generation.md) are generated and available in the system.
- [Cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are recorded and applied to invoices.
- Relevant [cash receipt](../cash_receipts/generate_cash_receipt_batch.md) batches are available for cleanup processing.


---

## Procedure to configure A/R cleanup utility

### Step 1: Access the A/R cleanup utility screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `A/R clean up facility`.

       ![ar_cleanup_utility_nav](../images/ar_cleanup_nav_icon.png)

4. The **Accounts Receivable Cleanup Utility** screen opens.
5. The screen contains two sections:

      - **Accounts Receivable Utility Configuration**: Defines the criteria for loading relevant cleanup records. The following fields help filter and load the required records.
      - **Accounts Receivable Cleanup Records**: Displays cleanup records based on the selected criteria and allows users to write off small balance amounts.
            
            ![ar_cleanup_utility_screen](../images/ar_cleanup_screen.png)

---

### Step 2: Configure cleanup criteria

In the Accounts receivable utility configuration section, enter required fields:

| Field | Description |
|------------|------------|
| Write Off Small Amounts | Select this checkbox to write off immaterial balances for the selected record.  |
| Match Mis-Applied Amounts | Select this checkbox to match misapplied amounts. |
| Write Off Invoices With Balances Less Than | Enter the threshold amount below which invoice balances are written off for the selected record. |
| Cash Receipts Batch | Select the cash receipt batch for which small balances must be written off.  |
| Use Exact Match Only | Select this checkbox to display only records that exactly match the specified criteria. |

---

### Step 3: Search for cleanup records

1. Click `Search for Cleanup Candidates`.
2. The system retrieves records matching the criteria.

      ![ar_cleanup_search](../images/ar_search_cleanup_rec.png)

---

### Step 4: Write off small balances

1. Select the records to adjust.
2. Click `Write Off Small Balances` icon to discard immaterial balances for the selected record.

      ![ar_cleanup_write_off](../images/write_off_ar.png)

3. Confirm the write-off in the dialog, then:

      - Approve to post the adjustment
      - Update balances
      - Generate a summary report

---

### Step 5: Verify the configuration

1. Confirm that:

      - Small balances are written off correctly.
      - Misapplied payments are resolved.
      - Receivable balances are accurate.

2. Cleanup process is complete and ready for reporting.

---

## Key points

- Automates write-off of immaterial balances.
- Resolves misapplied payments.
- Improves receivable accuracy.
- Reduces manual reconciliation effort.
- Enhances financial reporting clarity.

---

## Summary

The **Accounts Receivable Cleanup Utility** enables you to maintain accurate receivable balances within **nGenue**.

By configuring cleanup criteria and processing adjustments, you ensure streamlined reconciliation, improved data accuracy, and efficient financial management.

---