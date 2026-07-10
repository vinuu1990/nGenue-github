# Configure cash receipt detail report

A parameter-driven reporting process that generates detailed records of all cash receipts, including payment information, batch data, and associated entities. This functionality enables users to preview, print, and export cash receipt reports within **nGenue**.

**Cash Receipt Detail Report** defines how payment data is filtered, displayed, and formatted for reporting. Proper configuration ensures accurate financial tracking, improved audit visibility, and efficient reporting operations.

<!-- Cash receipt details provides the record of all cash payments received, including check numbers, date, associated entity information, and batch information. **Print cash receipt details (reports)** screen in the nGenue application allows users to setup printer, preview and print the cash receipts in desired format such as pdf.  -->

---

## Prerequisites

Before you configure the cash receipt detail report, ensure that:

- You have permission to add or modify records in the **Print Cash Receipt Details** screen.
- The [LDC](../../ldcs/ldcs_configure.md) and [pools](../../ldcs/pool_management/configure_pool_management.md) are configured.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configuration is completed.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated.

---

## Procedure to configure cash receipt detail report

### Step 1: Access the Print cash receipt details screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Daily Cash Receipts Detail Journal`.

     ![cash_receipt_detail_nav](../images/cash_rec_detail_nav_icon.png)

4. The **Print Cash Receipts Detail** screen opens. In the dialog box, select the required checkboxes to include the corresponding field information in the cash receipt details report. Complete all required fields before printing the cash receipts.

     ![cash_receipt_detail_options](../images/print_cash_rec_detail_opt.png)

---

### Step 2: Configure report filters

In the **Report Options** section, enter required fields:

| Field | Description  |
|--------|--------|
| Report Version | Select the version of the report to be printed.|
| Restrict by Date Range Based On | Select the date range for the report.|
| Single Legal Entity | Choose a specific legal entity associated with cash details. |
| Single Batch | Select a specific batch to include in the report. |
| Single Deposit Amount | Choose a specific deposit amount to filter the report. |
| Single LDC | Select the LDC associated with the cash receipt details. |
| Single Pool | Select a pool, if applicable to group related. |
| Single End User (Active Only) | Select the associated end user for which the cash receipt details apply. |
| Single Facility (Active Only)  | Select the active facility connected to the cash receipt details. |

---

### Step 3: Configure report display options

Select **Report Sections** to include:

| Field | Description  |
|--------|--------|
| Show Extended Batch Import Details | Select this option to display detailed information about batch imports in the report. |
| Show Check Details | Select this option to include check numbers and related details in the cash receipt report, providing verification of received checks, their amounts, and how they were applied. |
| Show Batch Info | Select this option to display batch summary details in the report, providing an overview of batch totals, transaction counts, and identifiers. |
| Show Check Apply To Detail | Select this option to show the accounts to which each check was applied in the report. |
| Show Totals by Day | Select this option to display daily totals of cash receipts in the report. |

---

### Step 4: Select batch types

Define transaction types included in the report:

| Field | Description  |
|--------|--------|
| Adjustments | Select this option to include adjustment entries in the cash receipt detail report, ensuring that all corrections or modifications to previous transactions are captured and visible. |
| Cash Receipts | Select this option to include standard cash receipt entries in the cash receipt detail report, ensuring all regular payments are captured. |
| Bad Debt Write Off | Select this option to include bad debt write-offs in the cash receipt detail report, ensuring that all write-off transactions are captured. |
| Non-AR Entries | Select this option to include non-accounts-receivable entries in the cash receipt detail report, ensuring that all miscellaneous or non-standard transactions are captured. |
| Collection Recovery | Select this option to include collection recovery entries in the cash receipt detail report, ensuring that all recovered amounts from prior transactions are captured. |
| Balance Transfer to LDC | Select this option to include balance transfers to the LDC in the cash receipt detail report, ensuring that all LDC-related fund movements are captured. |

---

### Step 5: Generate and print report

Use the toolbar options:

| Icon | Action        | Description                     |
|--------- | ------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png)| Print Preview | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print         | Print the report.               |
| ![alt_text](../images/show_pdf_header_icon.png) | Export to PDF | Generate report in PDF format.  |

---

### Step 6: Verify the configuration

1. Confirm that:

    - Report filters are correctly applied.
    - Required data is displayed.
    - Output format is accurate.

2. Cash receipt detail report is ready for printing or export.

---

## Key points

- Provides detailed cash receipt reporting.
- Supports flexible filtering and formatting.
- Enables preview before printing.
- Includes multiple transaction types.
- Improves audit and financial transparency.

---

## Summary

The **Cash Receipt Detail Report** process enables you to generate comprehensive payment reports within **nGenue**.

By configuring filters, selecting report options, and validating outputs, you ensure accurate financial reporting, improved visibility, and efficient reconciliation processes.

---