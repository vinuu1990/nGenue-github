# Print LDC storage report

The LDC storage report provides a detailed view of storage-related gas activity for a selected Local Distribution Company (LDC). It helps users analyze deliveries, usage, and storage balances across selected date ranges, rates, and pools.

The **Print LDC Storage** screen allows users to compare delivered volumes against usage, identify imbalances early, and review storage activity using operational filters. Operations, settlements, and finance teams use this report to validate storage totals, support financial review, and monitor storage performance across pools and rate structures.

---

## Prerequisites

Before you print LDC storage report, ensure that:

- You have permission to add or modify records in the **Print LDC Storage** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print LDC storage report

### Step 1: Access the Print LDC Storage report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print LDC storage* in the search bar.
4. Select `Print LDC Storage` from the results.

     ![print_ldc_storage_nav](../reports/images/ldc_storage_nav.png)

5. The **Print LDC Storage** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Delivery Date Range | Select the start and end dates used to retrieve gas delivered to or withdrawn from storage. |
    | Usage Date Range | Select the start and end dates used to retrieve usage and allocation records. |
    | LDC (Required) | Select the Local Distribution Company (LDC) used to retrieve storage activity records. |
    | Pool | Select the pool used to filter storage and usage activity records. |
    | Rate/Rider | Select the applicable rate or rider used to review storage allocations and activity. |
    | End Users (Active Only) | Select active end users used to retrieve storage activity records during the selected reporting period. |

     ![print_ldc_storage_screen](../reports/images/ldc_storage_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the LDC storage report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/show_mail_header_icon.png) | Distribute Report via Fax or Email | Click the `Distribute Report via Fax or Email` icon to send the report to selected recipients. |
    | ![alt_text](../data_management/images/show_pdf_header_icon.png) | Show Report in PDF Format | Click the `Show Report in PDF Format` icon to display the report in PDF format. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure print settings. |

     ![print_ldc_storage_options](../reports/images/ldc_storage_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed storage records match the selected report criteria.
3. Click `Print` to generate the LDC storage report.

4. The LDC storage report is generated successfully.

---

## Key points

* LDC storage reports provide visibility into storage-related gas activity and balances.
* Delivery and usage date filters help compare delivered and consumed gas volumes.
* LDC, Pool, and Rate/Rider filters help isolate operational storage records.
* PDF and distribution options support operational reporting and recordkeeping workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print LDC Storage** screen enables users to generate storage activity reports within **nGenue**.

By reviewing delivery volumes, usage activity, storage balances, and operational filters, users can support operational monitoring, financial review, reconciliation, audit readiness, and compliance workflows.

---