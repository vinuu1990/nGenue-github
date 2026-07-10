
# Print missing LDC invoice report

The **Print Missing LDC Invoice** report is an operational monitoring tool used to detect end users who do not have an LDC invoice recorded in the system for a selected period.

An LDC is the regulated utility responsible for delivering natural gas to end users and issuing distribution invoices. The **Print Missing LDC Invoice** screen allows users to identify missing invoice records that can disrupt billing cycles, revenue recognition, reconciliation activities, and operational workflows. Billing, operations, and accounting teams use this report to review missing invoice activity and resolve billing gaps quickly.

---

## Prerequisites

Before you print missing LDC invoice report, ensure that:

- You have permission to add or modify records in the **Print Missing LDC Invoice** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print missing LDC invoice report

### Step 1: Access the Print Missing LDC Invoice report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print missing LDC invoice* in the search bar.
4. Select `Print Missing LDC Invoice` from the results.

     ![print_missing_ldc_invoice_nav](../reports/images/missing_ldc_invoice_nav.png)

5. The **Print Missing LDC Invoice** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | List End Users with no LDC Invoices since | Select the date used to identify end users without LDC invoices from the selected date onward. |
    | LDC | Select the Local Distribution Company used to filter invoice records associated with the selected LDC. |
    | Pool | Select the pool used to filter end users included in the report. |
    | Filter by Tariff | Select the tariff category used to filter invoice records. Available options include: <ol><li>**Commercial/Industrial**: Filters the report to show end users billed under commercial or industrial tariff codes. These codes typically apply to business, manufacturing, or large-volume nonresidential accounts.</li><li>**Residential**: Filters the report to show end users billed under residential tariff codes. These codes typically apply to individual households and small-volume residential accounts.</li></ol> |
    | Show only end users for whom we pay LDC bills | Select this option to display only end users for whom the supplier is responsible for paying LDC invoices. |
    | Rep | Select the sales representative assigned to the end user account. |
    | Service Rep | Select the service representative assigned to the end user account. |
    | Exclude Inactive End Users | Select this option to exclude inactive or terminated end user accounts from the report results. |

     ![print_missing_ldc_invoice_screen](../reports/images/missing_ldc_invoice_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the missing LDC invoice report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure print settings. |

     ![print_missing_ldc_invoice_options](../reports/images/missing_ldc_invoice_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed end user and invoice records match the selected report criteria.
3. Click `Print` to generate the missing LDC invoice report.

4. The missing LDC invoice report is generated successfully.

---

## Key points

* Missing LDC invoice reports help identify end users without recorded LDC invoices.
* LDC, Pool, and Tariff filters help isolate operational billing records.
* Representative filters support account-level operational review workflows.
* Excluding inactive end users helps focus the report on active billing activity.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Missing LDC Invoice** screen enables users to generate missing invoice monitoring reports within **nGenue**.

By reviewing missing invoice records, tariff filters, representative assignments, and billing activity, users can support billing validation, reconciliation, operational monitoring, and invoice management workflows.

---

## Reference pages

- [Print Invoices](../data_management/print_invoice/understand_print_invoice.md)

---
