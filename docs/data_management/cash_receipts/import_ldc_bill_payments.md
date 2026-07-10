# Import cash receipt

A parameter-driven data integration process that imports external payment files into the system to record and reconcile customer payments. This functionality enables automated batch processing of cash receipts, ensuring accurate application to invoices within **nGenue**.

**Cash Receipt Import** defines how payment data from **Local Distribution Companies (LDC)** is uploaded, validated, and applied to outstanding invoices. Proper configuration ensures efficient processing, reduced manual errors, and accurate financial reconciliation.

---

## Prerequisites 

Before you import cash receipt, ensure that:

- You have permission to add or modify records in the **Cash Receipt Import Options** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured.
- [Invoices](../invoice_generation/configure_invoice_generation.md) are generated and available for payment application.
- [Cash Receipt](../cash_receipts/generate_cash_receipt_batch.md) batches are created for processing.
- Required payment files are available for import.

---

## Procedure to configure cash receipt import

### Step 1 : Access the Cash receipt import options screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Import Preliminary LDC Bill Payments` in the header.

      ![cash_receipt_import](../images/import_ldc_bill_nav_icon.png)

4. The Cash receipt import options screen opens.
5. The screen contains two sections:

      - **Select LDC**: This section allows you to select the one or more LDC from given list of LDC to import cash receipts.
      - **Select the Import Routine to Execute**: This section allows you to execute the selected import routine.
      
         ![cash_receipt_import](../images/cash_rec_import_screen.png)

---

### Step 2: Configure import parameters

1. Enter the required field:

      | Field                 | Description                                                   |
      | --------------------- | ------------------------------------------------------------- |
      | Cash Receipt Batch ID | Identifies the batch where imported receipts will be applied. |

2. Select import scope:

      - Enable `Import for all LDC` checkbox to upload cash receipts for every LDC. 
      - Or select specific `LDC` from the list. 

         ![import_cash_receipt](../images/import_cash_receipt.png) 

---

### Step 3: Import cash receipt data

1. Click `Import`.
2. Select the `file to upload`.
3. The system:

      - Reads batch payment data
      - Validates records
      - Applies payments to invoices

---

### Step 4: Review import results

1. Verify that:

      - Cash receipts are successfully uploaded.
      - Payments are applied to correct invoices.
      - No validation errors exist.

2. Review any errors or exceptions and take corrective action if needed.

--- 

### Step 5: Verify the configuration

1. Confirm that:

      - Imported records are accurate.
      - Invoice balances are updated correctly.
      - No discrepancies remain.

2. Cash receipt import is complete and ready for reconciliation.

---

## Key points

- Enables bulk import of payment transactions.
- Supports processing for single or multiple LDCs.
- Reduces manual data entry errors.
- Ensures accurate invoice reconciliation.
- Improves efficiency in high-volume payment processing.

---

## Summary

The **Cash Receipt Import** process enables you to efficiently upload and apply external payment data within **nGenue**.

By configuring import parameters, validating results, and reviewing applied payments, you ensure accurate financial records, streamlined reconciliation, and improved operational efficiency.

---