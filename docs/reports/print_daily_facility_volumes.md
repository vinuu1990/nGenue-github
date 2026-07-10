# Print daily facility volumes report

A daily facility volumes report provides a detailed, day-by-day view of gas volumes delivered to or consumed by individual facilities during a selected reporting period. The report captures daily volume activity by facility, end user, Pool, Rate, and LDC, providing granular visibility into operational gas usage.

The **Print Daily Facility Volumes** screen allows users to monitor daily gas flow, validate scheduled versus actual volumes, support billing accuracy, and assist with operational planning and reconciliation. The report includes facility-level daily volume details, optional end user summaries, and graphical representations for operational analysis and reporting workflows.

---

## Prerequisites

Before you print daily facility volumes report, ensure that:

- You have permission to add or modify records in the **Print Daily Facility Volumes** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print daily facility volumes report

### Step 1: Access the Print Daily Facility Volumes report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print daily facility volumes* in the search bar.
4. Select `Print Daily Facility Volumes` from the results.

     ![print_daily_facility_volumes](../reports/images/print_daily_facility_volumes.png)

5. The **Print Daily Facility Volumes** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Monthly report | Select this option to generate a report summarized by month instead of daily records. |
    | Report format | Select the required report format used for report layout and output. |
    | Date range (to) | Select the start and end dates used to retrieve daily facility volume records. |
    | LDC | Select the Local Distribution Company used to filter facilities associated with the selected LDC. |
    | Pool | Select the pool used to filter facilities and volume records included in the report. |
    | Rate | Select the applicable rate used to filter facilities billed under the selected rate structure. |
    | End users (Active only) | Select this option to include active end users only during the reporting period. |
    | Facility (Active only) | Select the facilities used to filter report results or limit the report to active facilities only. |
    | Effective date | Select the effective date used to evaluate agreements and facility relationships. |
    | Filter by master price agreement | Select this option to filter volume data using the selected master price agreement. |
    | Active facilities only | Select this option to include facilities marked as active only. |
    | Send report directly to PDF | Select this option to generate and save the report directly as a PDF file. |
    | Print graph at end of report | Select this option to include a graphical summary of daily volume activity at the end of the report. |
    | Print duplicates for alt. gas contacts | Select this option to print duplicate copies for alternate gas contacts. |
    | Print end user summary for facilities | Select this option to include summarized volume details by end user. |
    | Include letterhead logo | Select this option to include the organization letterhead logo in the report output. |

3. These filters determine the facility volume records included in the report.

     ![print_daily_facility_volumes](../reports/images/print_daily_facility_volumes_1.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the daily facility volumes report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `PrinterSetup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed facility volume records match the selected report criteria.
3. Click `Print` to generate the daily facility volumes report.

4. The daily facility volumes report is generated successfully.

---

## Key points

* Daily facility volumes reports provide day-level visibility into operational gas usage.
* LDC, Pool, Rate, and Facility filters help isolate operational volume records.
* Graphical summaries support operational review and volume analysis workflows.
* PDF export and duplicate print options support distribution and customer communication activities.
* End user summaries help validate customer-level volume activity.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Daily Facility Volumes** screen enables users to generate detailed facility-level gas volume reports within **nGenue**.

By reviewing daily gas volume activity, operational filters, graphical summaries, and end user details, users can support operational monitoring, billing validation, reconciliation, customer communication, and reporting workflows.

---