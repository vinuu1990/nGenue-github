# Print event history report

An event history report provides a chronological record of system-generated and user-initiated events that occur within the **nGenue** application. These events can include configuration changes, data updates, transactional actions, and other operational activities associated with LDCs, pools, rates, and end users.

The **Print Event History** screen allows users to track what happened, when it happened, where it occurred, and who performed the action. The report supports auditing, troubleshooting, compliance, and operational review workflows by providing visibility into historical system activity. Users can preview or print the report for recordkeeping, audit support, and operational analysis.

---

## Prerequisites

Before you print event history report, ensure that:

- You have permission to add or modify records in the **Print Event History** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print event history report

### Step 1: Access the Print Event History report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print event history* in the search bar.
4. Select `Print Event History` from the results.

     ![print_event_history_nav](../reports/images/print_event_history.png)

5. The **Print Event History** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to filter event records associated with the selected LDC. |
    | Pool | Select the pool used to filter events associated with the selected pool. |
    | Rate/Rider | Select the applicable rate or rider used to filter events associated with the selected pricing structure. |
    | Month | Select the month used to retrieve event history records. |
    | Year | Select the year associated with the selected reporting month. |
    | Print Daily Details | Select this option to display event records in a detailed day-by-day format. |
    | Calculate Imbalances Based on Actual Delivery or Nomination| Select the imbalance evaluation method using either actual delivered volumes or nominated volumes where applicable. |

     ![print_event_history](../reports/images/print_event_history_2.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the event history report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed event history records match the selected report criteria.
3. Click `Print` to generate the event history report.

4. The event history report is generated successfully.

---

## Key points

* Event history reports provide a detailed audit trail of system and user activities.
* LDC, Pool, and Rate/Rider filters help isolate operational event records.
* Daily detail options support operational analysis and troubleshooting workflows.
* Historical event tracking supports compliance and audit review activities.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Event History** screen enables users to generate detailed event history reports within **nGenue**.

By reviewing historical system events, operational filters, and activity details, users can support audit readiness, issue resolution, compliance tracking, and operational transparency workflows.

---