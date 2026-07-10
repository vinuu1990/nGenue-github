# Print monthly GL entries report

A monthly GL entries report provides a consolidated view of general ledger (GL) journal entries generated within **nGenue** for a selected month and legal entity. It summarizes financial postings such as revenue recognition and cash receipt entries created during billing and accounting processes.

The **Print Monthly GL Entries** screen allows accounting and finance teams to review journal entry activity during monthly close, reconciliation, and audit workflows. The report includes journal entry summaries by month, legal entity, and journal type, with an option to display extended transaction-level details. Users can preview or print the report to support month-end close, financial reporting, and audit documentation.

---

## Prerequisites

Before you print monthly GL entries report, ensure that:

- You have permission to add or modify records in the **Print Monthly GL Entries** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print monthly GL entries report

### Step 1: Access the Print Monthly GL Entries report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print monthly GL entries* in the search bar.
4. Select `Print Monthly GL Entries` from the results.

     ![print_monthly_gl_entries](../reports/images/print_monthly_gl_entries.png)

5. The **Print Monthly GL Entries** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Month and Year | Select the accounting month and year used to retrieve GL journal entries for the selected reporting period. |
    | Legal entity | Select the legal entity used to filter GL journal entries included in the report. |
    | Report journal entries for | Select the journal entry type used to generate the report. Available options include **Cash Receipts** and **Revenue Entries**. |
    | Show extended details | Select this option to display detailed transaction-level information such as account numbers, references, and source details. |

     ![print_monthly_gl_entries](../reports/images/print_monthly_gl_entries_2.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the monthly GL entries report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_monthly_gl_entries](../reports/images/print_monthly_gl_entries_1.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed journal entry records match the selected report criteria.
3. Click `Print` to generate the monthly GL entries report.
4. The monthly GL entries report is generated successfully.

---

## Key points

* Monthly GL entries reports support month-end close and reconciliation workflows.
* Legal entity and journal entry filters help isolate accounting activity records.
* Extended detail options provide transaction-level accounting visibility.
* Revenue and cash receipt entries support financial validation workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Monthly GL Entries** screen enables users to generate accounting journal entry reports within **nGenue**.

By reviewing monthly journal entries, legal entity filters, and transaction-level accounting details, users can support financial reconciliation, audit readiness, month-end close, and reporting workflows.

---