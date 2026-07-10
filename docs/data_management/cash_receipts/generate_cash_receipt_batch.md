# Generate cash receipts

A parameter-driven financial process that records and applies customer payments against outstanding invoices. This functionality enables users to create, manage, and reconcile cash receipt batches within **nGenue**.

**Cash Receipt Batches** define how incoming payments are grouped, recorded, and applied to invoices. Proper configuration ensures accurate payment tracking, financial reconciliation, and accounting compliance.

---

## Prerequisites 

Before you configure cash receipt batches, ensure that:

- You have permission to add or modify records in the **Cash Receipt Home Page** screen.
- [Local Distribution Company (LDC)](../../ldcs/ldcs_configure.md) is properly configured, to support invoice processing and cash receipt generation.
- Configure the [Legal Entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) in the [Internal book structure](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) screen to support accounting and cash receipt creation.
- Configure the [End user](../../getting_started/end_users/create_end_user.md) and associated [Facility](../../facility_management/add_facility.md) before generating an invoice or creating a cash receipt.
- Generate [Invoices](../invoice_generation/configure_invoice_generation.md) for the selected end user before creating a cash receipt.

---
 
## Procedure to generate cash receipt batch

### Step 1 : Access the Cash receipts screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Cash receipt_ in the search bar.
4. Select `Cash Receipt Home Page` from the results.

    ![cash_receipt_nav](../images/cash_receipt_nav.png)

5. The **Cash Receipt Home Page** screen opens.
6. The screen contains two sections:

    - **Batch Query**
    - **Batch Records**

---

### Step 2: Create a cash receipt batch

1. Click `Add a New Batch` in the **Batch Records** section.

    ![cash_receipt_add_batch](../images/add_batch_cash_rec.png)

2. The **Batch Summary** window opens.
3. Click `Edit Selected Batch` to update details.

    ![batch summary_detail](../images/batch_summary_gen_info.png)

4. Enter required fields in the **General Deposit Information** tab:

    | Field  | Description  |
    |------------- |------------- |
    | Batch | Specifies the identifier that is automatically assigned for batch upon creation. |
    | Input By | Name or user ID of the person who entered the transaction data. |
    | Input Date| Specify the date when the transaction details were originally entered into the system. |
    | Deposit/Trx Date| Enter the actual date the deposit occurred.  |
    | Deposit/Trx Total | Specify the total monetary amount of the deposit. |
    | Applied Total | Specify the total amount from the transaction that has been successfully applied or allocated.  |
    | Legal Entity | Select the legal entity associated with transaction. |
    | Deposit/Transaction Type | Choose the category or type of the deposit or payment (for example, cash, wire, ACH, credit).  |
    | Debit Account | Select the financial account that is debited for the transaction. |
    | Credit Account |  Select the financial account that is credited for the transaction. |
    | Transferred to Accounting Checkbox | Select the checkbox to indicate whether the transaction batch has been posted or transferred to Accounting. |
    | Data Entry Comments | Provide any additional context or clarification needed to be mentioned. |

5. Click `Save` to store batch details.

---

### Step 3: Add batch items and apply payments

1. In the **Batch Item Records** section, open the `Edit Receipts` screen using one of the following methods:

    - Click `Add New Batch Item` or
    - Enter the invoice number and click `Quick Entry`.

2. In the **Retail Batch Detail** section, enter the payment information.

    ![batch_item_record](../images/batch_item.png)

2. In the **Edit receipts** screen, fill in the following fields under the **Retail Batch Detail** section:

    | Field | Description |
    |--------|--------|
    | End User | Select the end user associated with the specific invoice for which the cash receipt is being generated. |
    | Facility | Choose the facility tied to specific end user associated with the with the specific invoice for which the cash receipt is being generated. |
    | Name On Check | Enter the name written on the check. |
    | Check # | Input the check number provided with the payment. |
    | Receipt Date | Specify the date of the payment received. |
    | Amount | Enter the payment amount. |
    | Payment Method | Select the mode of payment (for example, check, cash, electronic). |
    | Prepayment or Budget Bill Payment   | Select this checkbox to indicate if the payment is a prepayment or a budget bill installment. |
    | Cash Receipt Method | Specify the method for recording the cash receipt. This is actually configured in the end user screen under **Accounts Receivable (A/R)** tab which will be reflected in the **Edit receipt** screen. |
    | Invoices Print at | Specify at what level the invoices should be printed (For example, end user level, facility level etc). |

     ![edit_receipt_batch_detail](../images/edit_receipt.png)

3. Click `Save` to generate the cash receipt.

---

### Step 4: Apply cash to invoices

1. Review the payment details in the **Cash Application** section.

    The section tracks how payments are applied to invoices (single invoice or multiple invoices).

    | Field | Description |
    |--------|--------|
    | Check Amount | Specifies the total payment amount received as per the check. |
    | Applied Amount | Specifies the portion of the payment that has been allocated to invoices. |
    | Remaining Open Credit | Specifies the balance left from the payment that has not yet been applied and can be carried as open credit. |

2. Click `Create Open Credit` to store any remaining unapplied balance as open credit for future use.
3. Click `Close` to finalize the transaction.

     ![edit_receipt_cash_application](../images/cash_application_sec.png)

---

### Step 5: Verify the configuration

Verify the following after configuration:

- The cash receipt batch is created successfully.
- Payments are applied to the correct invoices.
- Remaining balances are handled as open credit when applicable.
- Cash receipts are available for accounting processing.

---

## Key points

- Records customer payments against invoices.
- Supports batch-based payment processing.
- Allows partial and full invoice settlements.
- Tracks unapplied balances as open credit.
- Supports financial reconciliation and accounting accuracy.

---

## Summary

The **Cash Receipt** process enables you to record and manage customer payments efficiently within **nGenue**.

By configuring batches, applying payments, and managing credits, you ensure accurate financial tracking, streamlined reconciliation, and improved accounting operations.

<!-- Generating a cash receipt records the payment for a specific invoice of a selected end user, links it to the chosen invoice and automatically records the receipts in the **Batch records** section of the **Cash receipt home page** screen and in the **Cash receipt** tab of the **End user configuration** screen. The payment can be applied to one or multiple invoices, and any imbalances can be resolved by creating an open credit. -->

---