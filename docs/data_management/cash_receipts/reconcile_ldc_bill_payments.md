# Configure LDC bill payment reconciliation

A parameter-driven reconciliation process that matches LDC billing confirmations with system-generated invoices to ensure accuracy and consistency. This functionality enables users to validate payments, identify discrepancies, and perform adjustments within **nGenue**.

**LDC Bill Payment Reconciliation** defines how uploaded billing confirmations are compared against invoices and payments. Proper configuration ensures accurate financial alignment, minimizes discrepancies, and supports audit and compliance requirements.

<!-- **Reconciling LDC bill payments with invoices** means verifying that each payment matches the correct invoice and ensuring all charges are accurately accounted for. **LDC bill upload confirmation** screen in nGenue is used to validate and reconcile bills received from Local Distribution Company (LDC) with invoices logged in the system. It ensures charges uploaded from LDC files match customer invoices and payments, minimizing billing discrepancies. It supports cash receipt reconciliation and is used after importing billing data, during invoice matching, when investigating disputes, or when confirming if rebills or adjustments are needed. -->

---

## Prerequisites 

Before you configure LDC bill payment reconciliation, ensure that:

- You have permission to add or modify records in the **LDC Bill Upload Confirmation** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured and active.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated. The relevant cash receipt batch records must be selected to perform A/R utility clean up process.
- Relevant cash receipt batches are available for reconciliation.


- **User permissions**: Configure the user permissions including **User type**, **Security user**, **Security group**, **Security assign user**, and **Security assign permissions** in their respective screens to enable access to the **Cash receipts home page** screen.
- **LDC set up**: Ensure the [**LDC**](../../ldcs/ldcs_configure.md) is properly configured, to support reconciliation of payments.
- **End user and Facility set up**: Ensure the [**End user**](../../getting_started/end_users/create_end_user.md) is fully configured and their [**Facility**](../../facility_management/add_facility.md) is properly set up and configured.
- **Invoice and cash receipt generation**: Ensure that [**Invoices**](../invoice_generation/configure_invoice_generation.md) and corresponding [**Cash receipts**](../cash_receipts/generate_cash_receipt_batch.md) are generated for the selected end user. The relevant cash receipt batch records must be selected to perform A/R utility clean up process.

---

## Procedure to configure LDC bill payment reconciliation

###  Step 1: Access the LDC bill upload confirmation screen

1. Log in to **nGenue**.
2. Navigate to the **Cash Receipt Home Page**.
3. Click `Reconcile LDC bill payments`.

    ![reconcile_LDC_bill_payments_nav](../images/reconcile_ldc_bill_nav_icon.png)

4. The LDC bill upload confirmation screen opens.
5. The screen contains two sections:
 
    - **Invoice Query**: This section provides filters that applies to load invoice records.
    - **LDC Billing Confirmations Query**: This section provides filterable fields to load confirmations records.

---

### Step 2: Load invoice records

1. Enable filters in the **Invoice Query** section.
2. Enter required fields:

    | Field | Description |
    |---------|---------|
    | LDC (Required)| Select the LDC associated with invoice. Only invoices linked to the selected LDC are loaded. |
    | End Users (Active Only) | Select the associated end user under the chosen LDC.  |
    | Facility (Active Only)  | Select the associated facility. |
    | Invoice Date | Specify the date the invoice was issued. |
    | Invoice # | Specify the invoice number for the selected invoice. |
    | Account Number | Specify the account number associated with a specific invoice. |
    | Hide Non-EST Customers  | Select this to hide non-estimated customers.|
    | Hide Confirmed Invoice  | Select this option to show only invoices that have not yet been confirmed, filtering out those already finalized. |

3. Click `Load Invoices` to retrieve records.

     ![reconcile_LDC_bill_payments_nav](../images/reconcile_ldc_bill_payments.png)

---

### Step 3: Load billing confirmation records

1. Enable filters in the **LDC Billing Confirmations Query** section.
2. Enter required fields:

    | Field | Description |
    |----------|----------|
    | End users (Active Only)| Select the active end users associated with the LDC billing confirmations. |
    | Facility (Active Only)| Select the facility linked to the end user for which billing confirmations are to be loaded. Only active facilities will appear, enabling accurate filtering and reconciliation of billing confirmations. |
    | Read Date | Specify the date the meter was recorded.|
    | Date Imported | Specify the date the data was imported into the system.|
    | Account Number | Provide the account number associated with billing. |
    | Conf # | Provide the unique identifier assigned for the billing confirmation. |
    | Final Bill Date | Specify the date of the final bill for the account.|
    | Optional ID 2 | Provide an additional identifier related to the confirmation record. |
    | Hide Matched Confirmations | Select this option to exclude confirmations that have already been matched with invoices. |
    | Hide Missing Facility Match | Select this option to exclude confirmations that do not have an associated facility match. |
    | Hide Ignored Confirmations  | Select this option to hide confirmations marked as ignored. These ignored confirmations are excluded from reconciliation and do not require further action. |
    | Reload Invoices Automatically | Select this option to automatically reload related invoices whenever the confirmation query is refreshed, ensuring the latest data is always displayed. |
    | Hide Non-Estimate Customers | Select this option to exclude customers without estimates from the results. |

3. Click `Load Confirmations` to retrieve LDC billing records based on selected criteria.

    ![reconcile_LDC_bill_payments](../images/load_confirmations.png)

---

### Step 4: Reconcile and confirm payments

1. After the system loads invoices and LDC billing confirmations, select the required invoice and the corresponding LDC billing confirmation.
2. From the following table, select the appropriate action to perform reconciliation and confirmation.

    | Action   | Description     |
    | --------- | -------------- |
    | View Uploaded History  | Click `View Uploaded History` to review the upload history for the selected invoice or confirmation. |
    | Project Collections     | Click `Project Collections` to project collections associated with the selected invoice.             |
    | Confirm Without Rebill  | Click `Confirm Without Rebill` to confirm the invoice and payment match without generating a rebill. |
    | Confirm - Create Rebill | Click `Confirm - Create Rebill` to confirm the invoice and generate a rebill when required.          |
    | Clear Selections        | Click `Clear Selections` to remove the current invoice and confirmation selections.                  |
    | Ignore Confirmations    | Click `Ignore Confirmations` to exclude selected confirmations from the reconciliation process.      |

3. Review the results to ensure the system correctly matches invoices and payments and applies the selected changes accurately.

---

### Step 5: Verify the configuration

1. Confirm that:

    - Invoices and confirmations are correctly matched.
    - Discrepancies are resolved.
    - Rebill actions are applied where necessary.

2. Reconciliation is complete and ready for financial reporting.

---

## Key points

- Matches LDC billing confirmations with invoices.
- Identifies discrepancies and supports corrections.
- Enables rebill creation when needed.
- Improves financial accuracy and audit readiness.
- Supports efficient reconciliation workflows.

---

## Summary

The **LDC bill payment reconciliation** process enables you to validate and align external billing data with internal invoice records within **nGenue**.

By loading records, performing reconciliation, and confirming matches, you ensure accurate financial tracking, minimize discrepancies, and maintain compliance with billing and accounting standards.

---