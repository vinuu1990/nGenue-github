# Print nomination to fixed price compare report

The **Print Nomination to Fixed Price Compare** report compares nominated gas volumes with fixed-price contract volumes for a selected LDC and pool. Users can filter the report by LDC and pool to focus on specific customer or supply groups and define storage alert thresholds to monitor storage utilization levels.

The **Print Nomination to Fixed Price Compare** screen allows operations, supply, and risk teams to identify mismatches between scheduled supply and fixed-price commitments, monitor storage capacity thresholds, and validate alignment between physical nominations and financial positions.

---

## Prerequisites

Before you print nomination to fixed price compare report, ensure that:

- You have permission to add or modify records in the **Print Nomination to Fixed Price Compare** screen.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.

---

## Procedure to print nomination to fixed price compare report

### Step 1: Access the Print Nomination to Fixed Price Compare report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print nomination to fixed price compare* in the search bar.
4. Select `Print Nomination to Fixed Price Compare` from the results.

     ![print_nomination_to_fixed_price_compare_nav](../reports/images/print_nomination_to_fixed_price_compare_nav.png)

5. The **Print Nomination to Fixed Price Compare** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | LDC | Select the Local Distribution Company used to retrieve nomination and fixed-price deal records. |
    | Filter by Pool | Select the pool used to display records for a specific customer or supply group. |
    | Alert when Storage is Within this % of Maximum or Zero | Set a percentage threshold to trigger a storage capacity alert. <ol><li> Enter **0** to disable the alert.</li><li>Enter a positive or negative percentage to define the alert range.</li><li> Use **+** to trigger an alert when storage approaches maximum capacity from below.</li><li>Use **–** to trigger an alert when storage exceeds or falls outside the defined tolerance.</li></ol> |

     ![print_nomination_to_fixed_price_compare_screen](../reports/images/print_nomination_to_fixed_price_compare_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |---------|---------|----------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the nomination to fixed price compare report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure print settings. |

     ![print_nomination_to_fixed_price_compare_options](../reports/images/print_nomination_to_fixed_price_compare_options.jpg)

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network options.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed nomination and fixed-price records match the selected report criteria.
3. Click `Print` to generate the nomination to fixed price compare report.

4. The nomination to fixed price compare report is generated successfully.

---

## Key points

* Nomination to fixed price compare reports help validate alignment between physical nominations and fixed-price contract commitments.
* LDC and Pool filters help isolate operational and supply-related records.
* Storage alert thresholds help monitor storage utilization and capacity risk.
* Report output supports supply validation and operational risk analysis workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Nomination to Fixed Price Compare** screen enables users to generate nomination and fixed-price comparison reports within **nGenue**.

By reviewing nominated volumes, fixed-price commitments, storage thresholds, and operational filters, users can support supply validation, storage monitoring, risk analysis, and operational oversight workflows.

---

