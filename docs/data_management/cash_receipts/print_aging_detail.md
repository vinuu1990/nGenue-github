

# Configure aging detail report

A parameter-driven reporting process that provides a detailed view of outstanding receivables, including invoice-level data, aging categories, and payment activity. This functionality enables users to analyze receivable status and monitor overdue invoices within **nGenue**.

**Aging Detail Report** defines how individual invoices are grouped, aged, and displayed along with payment details. Proper configuration ensures accurate tracking of receivables and supports effective collection management.

---

## Prerequisites

Before you configure the aging detail report, ensure that:

- You have permission to add or modify records in the **Aging Detail Report** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configuration is completed.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated. 

---

## Procedure to configure aging detail report

### Step 1: Access the Aging detail report screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Print Aging Detail`.

    ![aging_detail_nav](../images/print_aging_detail_nav_icon.png)

4. The **Aging Detail Report** screen opens.

---

### Step 2: Configure report filters

1. In the **Aging Detail Report** dialog box, select the required checkboxes to include the corresponding field information in the report. The selected options filter and generate the related aging summary report accordingly.

2. In the **Report Options** section, select the required filters.

    | Field | Description  |
    |--------|--------|
    | Restrict to Single LDC | Select the associated LDC to filter the report, ensuring that only transactions related to the chosen LDC are included. |
    | Restrict to Single Legal Entity | Select the related legal entity to filter the report, ensuring that only transactions associated with the chosen entity are included. |
    | Filter by Pool | Select the pool associated with aging to limit the report to a specific group of accounts or facilities, ensuring only relevant transactions are included. |
    | Filter by Rate/Rider | Select the rate or rider type to include only transactions associated with the chosen rate or rider in the aging report. |
    | Restrict to Single Parent Customer | Select the parent customer to include only transactions associated with that specific parent customer in the aging report. |
    | Restrict to Single End User (Active Only) | Select the active end user to include only currently active accounts in the aging report. |
    | Restrict to Single Sales Rep | Select the related sales representative to include only transactions associated with that representative in the aging report. |
    | LDC Agency Level  | Select the agency level for the LDC to include only transactions corresponding to that agency tier in the aging report. |
    | Aging Groups | Specify the age ranges to group receivables in the report, ensuring that outstanding balances are categorized by the length of time they have been overdue. |
    | Aging Date | Choose the date used to calculate the age of receivables, ensuring that all outstanding balances are measured relative to this date. |
    | Aging as of  | Specify the reference date for aging calculations. |
    | Minimum Age to Print | Specify minimum age to include only invoices exceeding a certain age. |
    | Print Invoice Detail | Select this option to include detailed invoice information in the aging report, providing a breakdown of individual transactions for each account.|
    | Show Collection Contact Info | Select this option to include contact details for collection purposes in the aging report, providing relevant information for follow-up on overdue receivables. |
    | Print Payment Details  | Select this option to include details of payments applied to invoices in the aging report, providing a clear view of outstanding balances and applied amounts.  |
    | Show End Users with Zero Balance | Enable this option to display end users in the aging report even if their balance is zero, ensuring a complete view of all accounts. |
    | Force Credit Transactions to Current | Select this option to apply credit transactions to the current period in the aging report, ensuring that outstanding balances reflect all relevant adjustments. |

    ![aging_detail_report](../images/aging_detail_report.png)

---

### Step 3: Generate and print report

Use the toolbar options:

| Icon | Action        | Description                     |
|------ | ------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png) | Print Preview | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print         | Print the report.               |

---

### Step 4: Verify the configuration

1. Confirm that:

    - Invoice-level data is accurate.
    - Aging categories are correctly applied.
    - Payment details are properly reflected.

2. Aging detail report is ready for printing or analysis.

---

## Key points

- Provides invoice-level visibility of receivables.
- Tracks payment activity and outstanding balances.
- Supports detailed aging analysis.
- Enables targeted collection efforts.
- Improves financial reporting accuracy.

---

## Summary

The **Aging Detail Report** enables you to analyze receivables at a granular level within **nGenue**.

By configuring filters and reviewing detailed outputs, you ensure accurate tracking of invoices, improve collection strategies, and maintain financial transparency.
 
---