# Configure aging summary report

A parameter-driven reporting process that categorizes receivables based on aging periods to track outstanding balances. This functionality enables users to analyze overdue invoices, prioritize collections, and support financial reporting within **nGenue**.

**Aging Summary Report** defines how receivables are grouped by age categories (e.g., 30, 60, 90 days) and displayed for analysis. Proper configuration ensures accurate visibility into outstanding balances and improves collection efficiency.

---

## Prerequisites

Before you configure the aging summary report, ensure that:

- You have permission to add or modify records in the **Print Aging Grouped by Age Category** screen.
- The [LDC](../../ldcs/ldcs_configure.md) is configured.
- [End users](../../getting_started/end_users/create_end_user.md) and [facilities](../../facility_management/add_facility.md) are properly set up.
- [Legal entity](../../getting_started/configure_book_structure.md#step-2-create-a-legal-entity) configuration is completed.
- [Invoices](../invoice_generation/configure_invoice_generation.md) and corresponding [cash receipts](../cash_receipts/generate_cash_receipt_batch.md) are generated. 

---

## Procedure to configure aging summary report

### Step 1: Access the aging summary report screen

1. Log in to **nGenue**.
2. Navigate to the **[Cash Receipt Home Page](../../data_management/cash_receipts/generate_cash_receipt_batch.md)** screen.
3. Click `Print Aging Summary`.

    ![aging_summary](../images/print_aging_summary_nav_icon.png)

4. The **Print Aging Grouped by Age Category** screen opens.

---

### Step 2: Configure report filters

1. In the **Report Options** section, select the required checkboxes to include the corresponding field information in the report. The selected options filter and generate the related aging summary report accordingly.

2. Select required filters:

    | Field | Description  |
    |--------|--------|
    | Restrict to Single Legal Entity | Select the associated legal entity to limit the report to transaction under that chosen entity, ensuring aging data reflects onlIn the **Print aging grouped by age category (reports)** pop-up screen, first enable the checkbox to include corresponding field's information. The selected options will filter to produce related aging summary report accordingly.y that entity's account. |
    | Restrict to Single LDC | Select the associated LDC to show balances related to one LDC only. |
    | Filter by Pool | Select the related pool.|
    | Filter by Rate/Rider | Choose the rate or rider type to include aging data for accounts tied that specific rate plan or rider. |
    | Restrict to Single Parent Customer | Select the parent customer. |
    | End User (Active Only)| Select the active end user. |
    | Restrict to Single Sales Rep | Choose the sales representative.|
    | LDC Agency Level | Choose the agency level within the selected LDC.|
    | Age Based On | Select the date basis for aging calculation, either invoice date or due date.  |
    | Aging Groups  | Specify the age ranges used to group receivables. |
    | Show Total Balances (Uncheck for speed) | Select this option to include total balances. Unchecking it can speed up report generation. |
    | Show Collection Contact Info | Select this option to include contact information for collections purposes. |

     ![aging_summary_report](../images/aging_summary_report.png)

---

### Step 3: Generate and print report

Use the toolbar options:

| Icon | Action        | Description                     |
|--------- | ------------- | ------------------------------- |
| ![alt_text](../images/printer_setup_header_icon.png) | Printer Setup | Configure printing settings.    |
| ![alt_text](../images/print_preview_header_icon.png) | Print Preview | Preview report before printing. |
| ![alt_text](../images/print_header_icon.png) | Print         | Print the report.               |

---

### Step 4: Verify the configuration

1. Confirm that:

    - Aging categories are correctly applied
    - Receivable balances are accurate
    - Filters reflect intended data

2. Aging summary report is ready for printing or analysis.

--- 

## Key points

- Categorizes receivables by aging periods.
- Helps prioritize overdue collections.
- Supports financial analysis and reporting.
- Provides flexible filtering options.
- Improves visibility into outstanding balances.

---

## Summary

The **Aging Summary Report** enables you to analyze receivables based on their age within **nGenue**.

By configuring filters and validating outputs, you ensure accurate tracking of overdue balances, improve collection strategies, and enhance financial reporting.

---