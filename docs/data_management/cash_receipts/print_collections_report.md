
# Configure collections report

A parameter-driven reporting process that generates a summary of outstanding receivables, overdue balances, and aging details. This functionality enables users to track collections, monitor unpaid invoices, and support financial reconciliation within **nGenue**.

**Collections Report** defines how receivable data is filtered, analyzed, and presented for collection activities. Proper configuration ensures accurate tracking of overdue accounts, improved follow-up efficiency, and enhanced financial visibility.

---

## Prerequisites

Before you configure the collections report, ensure that:

- You have permission to add or modify records in the **Print Collections Report** screen.
- The [LDC](../../ldcs/ldcs_configure.md), [pools](../../ldcs/pool_management/configure_pool_management.md), and tariffs are configured.
- Sales representatives are configured in the system.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated.

---

## Procedure to configure collections report

### Step 1: Access the Print collections report screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Collections Worksheet`.

    ![collection_report](../images/ar_cleanup_nav_icon.png)

4. The **Print Collections Report** screen opens.

---

### Step 2: Configure report filters

1. In the **Print collections report** screen, select the required checkboxes to include the corresponding field information in the report. The selected options filter and customize the collections report accordingly.

2. In the **Report Options** section, select required filters:

    | Field | Description  |
    |--------|--------|
    | LDC | Select the associated LDC. |
    | Filter by Pool | Select the pool. |
    | Filter by Tariff | Choose the tariff type. It is configured in the LDC rate configuration screen. |
    | Filter by Sales Rep | Choose the sales representative. It is configured in the Employee screen. |
    | Print for Aging Greater than or equal to (in days) | Specify the number of days that includes overdue accounts. |
    | Ignore Balances Less Than (in dollars) | Specify the amount to exclude accounts with balances below the provided amount. |
    | Print Active Facilities Only | Select this option to include only active facilities in the report. |
    | Print Only End Users in Collection | Select this option to include only end users currently in collection. |
    | Show Facility Details | Select this option to include detailed information about the facility. |
    | Show Billing Contact Details | Select this option to include contact information for billing purposes. |

---

### Step 3: Generate and print report

Use the toolbar options:

| Icon  | Action          | Description                     |
| ----- | --------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup   | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png) | Print Preview   | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print           | Print the report.               |
| ![alt_text](../images/print_excel_header_icon.png) | Export to Excel | Export report in Excel format.  |

---

### Step 4: Verify the configuration

1. Confirm that:

    - Filters are correctly applied
    - Relevant receivable data is displayed
    - Aging and balances are accurate

2. Collections report is ready for printing or export.

---

## Key points

- Provides visibility into outstanding receivables.
- Supports aging-based analysis of overdue accounts.
- Enables targeted collection follow-ups.
- Offers flexible filtering and reporting options.
- Improves financial tracking and reconciliation.

---

## Summary

The **Collections Report** process enables you to generate detailed insights into receivables and overdue accounts within **nGenue**.

By configuring filters and validating report outputs, you ensure effective tracking of outstanding balances, improve collection efficiency, and maintain accurate financial oversight.
 

---
