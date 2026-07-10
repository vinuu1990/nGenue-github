# Print facility volumes - wide version report

The **Facility Volumes - Wide Version** report displays gas volumes for each facility or end user across multiple days in a matrix layout. It shows each day as a column instead of a row, allowing users to compare daily activity quickly across a selected date range.

The **Print Facility Volumes - Wide Version** screen allows users to analyze trends, identify volume fluctuations, and compare net usage, original nominations, current nominations, and actual usage over time. Operations, scheduling, and analytics teams use this report to support operational analysis, reconciliations, and reporting workflows.

---

## Prerequisites

Before you print facility volumes - wide version report, ensure that:

- You have permission to add or modify records in the **Print Facility Volumes - Wide Version** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print facility volumes - wide version report

### Step 1: Access the Print Facility Volumes - Wide Version report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print facility volumes - wide version* in the search bar.
4. Select `Print Facility Volumes - Wide Version` from the results.

     ![print_facility_volumes_wide_version_nav](../reports/images/print_facility_volumes_wide_version_nav.png)

5. The **Print Facility Volumes - Wide Version** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Date range | Select the start and end dates used to retrieve facility volume records. |
    | LDC (Required) | Select the Local Distribution Company used to retrieve facilities associated with the selected LDC. |
    | Pool | Select the pool used to filter facilities and volume data included in the report. |
    | Rate/Rider | Select the applicable rate or rider used to filter facilities billed under the selected pricing structure. |
    | End Users (Active Only) | Select this option to include active end users only during the selected reporting period. |
    | Field to Print | Select the volume field displayed in the report. Available options include **Net Usage**, **Original Nomination**, and **Current Nomination**. |
    | Consolidation Level | Select how report data should be grouped. Available options include **End User** and **Facility**. |

     ![print_facility_volumes_wide_version](../reports/images/print_facility_volumes_wide_version_reportfields.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the facility volumes report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

     ![print_facility_volumes_wide_version](../reports/images/print_facility_volumes_wide_version_prints.png)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed facility volume records match the selected report criteria.
3. Click `Print` to generate the facility volumes - wide version report.

4. The facility volumes - wide version report is generated successfully.

---

## Key points

* Facility volumes - wide version reports display daily gas volume activity in a matrix-style layout.
* LDC, Pool, and Rate/Rider filters help isolate operational volume records.
* Volume field options help compare usage, original nominations, and current nominations.
* Consolidation options support both facility-level and end user-level reporting workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Facility Volumes - Wide Version** screen enables users to generate matrix-style gas volume reports within **nGenue**.

By reviewing daily gas volume activity, operational filters, and consolidation options, users can support operational analysis, trend monitoring, reconciliation, and reporting workflows.

---
 