
# Configure unapplied cash receipts report

A parameter-driven reporting process that identifies and displays customer payments that have not yet been applied to invoices. This functionality enables users to track unapplied funds, support reconciliation, and resolve payment discrepancies within **nGenue**.

**Unapplied Cash Receipts Report** defines how unallocated payments are filtered, grouped, and presented for analysis. Proper configuration ensures accurate tracking of outstanding credits and improves receivable management.

---

## Prerequisites

Before you configure the unapplied cash receipts report, ensure that:

- You have permission to add or modify records in the **Unapplied Cash** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configuration is completed.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated. 

---

## Procedure to configure unapplied cash receipts report

### Step 1: Access the Unapplied cash receipts screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Print Unapplied Receipts`.

    ![unapplied_receipts_nav](../images/print_unapplied_rec_nav_icon.png)

5. The **Unapplied Cash** screen opens.

---

### Step 2: Configure report filters

1. In the **Unapplied Cash** screen, select the required checkboxes to include the corresponding field information in the report. The selected options filter and generate the unapplied cash report accordingly.
2. In the **Report Options** section, select the required filters.

    | Field | Description |
    |--------|--------|
    | Restrict to a Date Range | Select the date range to report payments within the specified date range. |
    | Single Legal Entity  | Select the associated legal entity to track the outstanding receivables under that chosen legal entity. |
    | End User (Active Only) | Select the end user to specify the invoices that hasn't been applied yet. |
    | Group Filter Level | Select this option to group the report based on the selected filter such as end user or invoice. For example, if end user is selected then all the unapplied receipts under that end user will be included. |

    ![unapplied_receipts_report](../images/unapplied_receipts_report.png)

---

### Step 3: Generate and print report

Use the toolbar options:

| Icon | Action        | Description                     |
|----- | ------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png) | Print Preview | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print   | Print the report.               |
| ![alt_text](../images/show_pdf_header_icon.png) | Export to PDF | Generate report in PDF format.  |

---

## Step 4: Verify the configuration

1. Confirm that:

    - Unapplied payments are accurately displayed.
    - Filters reflect intended data.
    - Grouping and report structure are correct.

2. Unapplied cash receipts report is ready for printing or analysis.

---

## Key points

- Identifies unapplied customer payments.
- Supports reconciliation and error resolution.
- Provides visibility into outstanding credits.
- Enables flexible filtering and grouping.
- Improves financial tracking and accuracy.

---

## Summary

The **Unapplied Cash Receipts** report enables you to track and manage unallocated payments within **nGenue**.

By configuring filters and validating results, you ensure accurate reconciliation, improve receivable visibility, and maintain financial accuracy.

---