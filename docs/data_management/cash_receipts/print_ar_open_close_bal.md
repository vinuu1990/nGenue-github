# Configure A/R open and closing balances report

A parameter-driven reporting process that displays beginning and ending accounts receivable balances for a specified period. This functionality enables users to track changes in receivables, support reconciliation, and monitor financial positions within **nGenue**.

**A/R Open and Closing Balances Report** defines how receivable balances are calculated and presented over a selected time period. Proper configuration ensures accurate financial tracking and supports audit and reconciliation processes.

---

## Prerequisites

Before you configure the A/R open and closing balances report, ensure that:

- You have permission to access the **Opening and Closing Cash** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured.
- [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configuration is completed.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated. 

---

## Procedure to configure A/R open and closing balances report

### Step 1: Access the Opening and closing balances screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Print A/R open and Closing Balances`.

    ![ar_open_close_bal_nav](../images/print_ar_open_close_bal_nav_icon.png)

4. The **Opening and Closing Cash** screen opens.

---

### Step 2: Configure report filters

1. In the **Opening and Closing Cash** screen, select the required checkboxes to include the corresponding field information in the report. The selected options filter and generate the opening and closing cash report accordingly.
2. In the **Report Options** section, select required filters:

    | Field | Description |
    |--------|--------|
    | For Period | Specify the period for which opening and closing balances are reported. |
    | Filter by LDC | Select the LDC. |
    | Legal Entity | Select the specific legal entity. |
    | Show Summary by Calendar Usage Month | Specify the calendar usage month to display summary accordingly. |
    | Show Summary by Delivery Month  | Specify the delivery month to display summary as per that. |

    ![ar_open_close_bal_report](../images/ar_open_close_bal_report.png)

---

### Step 3: Generate and print report

Use the toolbar options:

| Icon | Action        | Description                     |
|----- | ------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png) | Print Preview | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print         | Print the report.               |

---

### Step 4: Verify the configuration

1. Confirm that:

    - Opening and closing balances are accurate.
    - Filters reflect intended reporting period.
    - Summary views align with financial data.

2. A/R open and closing balances report is ready for printing or analysis.

---

## Key points

- Tracks beginning and ending receivable balances.
- Supports financial reconciliation.
- Provides period-based financial visibility.
- Enables flexible summary views.
- Improves audit and reporting accuracy.


---

## Summary

The **A/R Open and Closing Balances Report** enables you to monitor changes in receivables over time within **nGenue**.

By configuring filters and validating results, you ensure accurate financial tracking, support reconciliation processes, and maintain reliable reporting.
 
---