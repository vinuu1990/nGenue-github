# Print missing cycle reads report

Use the **Print Missing Cycle Reads** report to identify missing, inconsistent, or overlapping meter reads. This report helps users reduce billing risk, maintain continuous billing cycles, and resolve meter read issues before generating invoices.

The **Print Missing Cycle Reads** screen allows users to review cycle-based meter reads and identify gaps between read periods, overlapping reads, and accounts with no reads since a selected date. To support accurate cycle-based validation, the report excludes facilities billed directly by the LDC and non-cycle interval meters.

---

## Prerequisites

Before you print missing cycle reads report, ensure that:

- You have permission to add or modify records in the **Print Missing Cycle Reads** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print missing cycle reads report

### Step 1: Access the Print Missing Cycle Reads report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print missing cycle reads* in the search bar.
4. Select `Print Missing Cycle Reads` from the results.

     ![print_missing_cycle_reads_nav](../reports/images/print_missing_cycle_reads_nav.png)

5. The **Print Missing Cycle Reads** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |  
    |--------|-------------|
    | LDC | Select the LDC to review cycle reads associated with the specific LDC. | 
    | Pool | Filter results by pool to identify missing or overlapping reads. |
    | End Users (Active Only) | Select active end user to evaluate current accounts to prevent billing interruptions. |
    | Base Reports on  | This includes two options: <ol><li>**Gaps or Overlaps Found Between Dates:** Select this option to enable the _Find gaps or overlaps for meter reads starting between_ section below. Then enter the **From Date** _and ending_ **To Date** to define the date range for the search. </li><li>**No Reads Sent Since a Date:** Select this option to enable the _No Reads provided since_ field in the section below. Then enter the date to find accounts with no meter reads provided since that date.</li></ol>  |  
    | Exclude Facilities Calculated and Billed by LDC | Select this option to exclude facilities that the LDC calculates and bills. Since the LDC manages billing for these facilities, you don’t need to run internal cycle validation. |
    | Exclude Non-cyle Meter Intervals | Select this option to exclude meters that do not use cycle-based billing. These meters follow a different read structure, so they don’t require internal cycle validation. |

     ![print_missing_cycle_reads_screen](../reports/images/print_missing_cycle_reads_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the missing cycle reads report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure print settings. |

     ![print_missing_cycle_reads_options](../reports/images/print_missing_cycle_reads_options.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed meter read records match the selected report criteria.
3. Click `Print` to generate the missing cycle reads report.

4. The missing cycle reads report is generated successfully.

---

## Key points

* Missing cycle reads reports help identify gaps, overlaps, and missing meter read activity.
* LDC and Pool filters help isolate operational meter read records.
* Gap and overlap validation options support billing accuracy workflows.
* Exclusion options help remove facilities and meters that do not require cycle validation.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Missing Cycle Reads** screen enables users to generate meter read validation reports within **nGenue**.

By reviewing missing reads, overlapping read periods, and cycle validation filters, users can support billing accuracy, operational validation, reconciliation, and audit readiness workflows.

---

