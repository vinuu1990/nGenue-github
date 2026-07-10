# Print end user daily report

An end user daily report provides a day-by-day view of gas delivery, usage, and related activity for individual end users within a selected month and year. The report displays daily volumes by LDC, Pool, and Rate/Rider, and can optionally include imbalance calculations based on nominations or actual deliveries.

The **Print End User Daily** screen allows users to monitor daily consumption patterns, validate delivered versus nominated volumes, calculate imbalances, and support accurate billing and settlement workflows. The report includes daily volume details for each end user, optional detailed breakdowns, and imbalance calculations used during operational review, billing validation, reconciliation, and audit workflows.

---

## Prerequisites

Before you print end user daily report, ensure that:

- You have permission to add or modify records in the **Print End User Daily** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print end user daily report

### Step 1: Access the Print End User Daily report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print end user daily* in the search bar.
4. Select `Print End User Daily` from the results.

     ![print_end_user_daily](../reports/images/print_end_user_daily.png)

5. The **Print End User Daily** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to retrieve end user daily volume records. |
    | Pool | Select the pool used to filter end users and daily volume records included in the report. |
    | Rate/Rider | Select the applicable rate or rider used to filter end users billed under the selected pricing structure. |
    | Month | Select the delivery month used to retrieve end user daily activity. |
    | Year | Select the delivery year associated with the selected reporting month. |
    | Print daily details | Select this option to include detailed day-by-day volume breakdowns for each end user. |
    | Calculate imbalances based on actual delivery or nomination | Select the imbalance calculation method using either actual delivered volumes or nominated volumes. |

3. These filters determine the end user daily activity records included in the report.

     ![print_end_user_daily](../reports/images/print_end_user_daily_2.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the end user daily report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed end user daily records match the selected report criteria.
3. Click `Print` to generate the end user daily report.

4. The end user daily report is generated successfully.

---

## Key points

* End user daily reports provide day-level visibility into gas delivery and usage activity.
* LDC, Pool, and Rate/Rider filters help isolate operational volume records.
* Daily detail options support operational monitoring and billing validation workflows.
* Imbalance calculations help compare nominated and actual delivered volumes.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print End User Daily** screen enables users to generate detailed end user daily gas volume reports within **nGenue**.

By reviewing daily usage activity, operational filters, and imbalance calculations, users can support operational oversight, billing validation, discrepancy resolution, and audit reporting workflows.

---