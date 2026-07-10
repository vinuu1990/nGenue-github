# Print supply WACOG pool summary report

The supply WACOG pool summary report provides a consolidated view of Weighted Average Cost of Gas (WACOG) values for supply pools within a selected reporting period. This report helps operations, settlements, accounting, and risk management teams review average gas supply costs, validate cost allocations, and reconcile supply-related financial activity.

The **Print Supply WACOG Pool Summary** screen allows users to generate summarized WACOG reports using reporting period and WACOG pool filters. The report includes weighted average pricing, total purchase quantities, supply cost calculations, and summarized pool-level cost data used during settlement, pricing, reconciliation, and financial reporting workflows.

---

## Prerequisites

Before you print supply WACOG pool summary report, ensure that:

- You have permission to add or modify records in the **Print Supply WACOG Pool Summary** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- WACOG pools and related supply cost records are configured in the system.
- Purchase transactions, transportation charges, and adjustment records exist for the selected reporting period.
- WACOG calculations are finalized for the selected month and year.

---

## Procedure to print supply WACOG pool summary report

### Step 1: Access the Print Supply WACOG Pool Summary report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Print supply WACOG pool summary* in the search bar.
4. Select `Print Supply WACOG Pool Summary` from the results.

     ![print_supply_WACOG_summary_nav](../reports/images/supply_wacog_pool_report.png)

5. The **Print Supply WACOG Pool Summary** screen opens.

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report criteria.

2. Complete the required fields available in the **Report Options** section as listed below:

    - Select the required `Month` and `Year` to define the reporting period.
    - Enable `Filter by WACOG pool` to generate the report for a specific WACOG pool.
    - Select the required WACOG pool from the dropdown list.

3. These filters define the WACOG pool records included in the report.

     ![print_supply_WACOG_summary](../reports/images/supply_wacog_pool_rep.png)

     ![print_supply_WACOG_summary](../reports/images/supply_wacog_pool_report_screen.png)

---

### Step 3: Configure print settings

1. Review the available report actions:

    | Icon | Icon name | Description |
    |------|------------|-------------|
    | ![alt_text](../data_management/images/print_header_icon.png) | Print | Click the `Print` icon to generate the supply WACOG pool summary report. |
    | ![alt_text](../data_management/images/print_preview_header_icon.png) | Print Preview | Click the `Print Preview` icon to review the report before printing. |
    | ![alt_text](../data_management/images/printer_setup_header_icon.png) | Printer Setup | Click the `Printer Setup` icon to configure printing settings. |

2. Click `Printer Setup` to configure printer settings such as printer name, paper size, orientation, properties, and network settings.
3. Click `OK` to save the printer configuration.
4. Click `Cancel` to discard unsaved changes.

---

### Step 4: Preview and print the report

1. Click `Print Preview` to review the report output.
2. Verify that the displayed WACOG pool records match the selected report criteria.
3. Click `Print` to generate the supply WACOG pool summary report.

4. The supply WACOG pool summary report is generated successfully.

---

## Key points

* WACOG pool summary reports provide visibility into average gas supply costs.
* WACOG filtering supports cost reconciliation and pricing analysis workflows.
* Pool-level summaries help validate settlement and financial reporting calculations.
* Transportation charges and adjustments affect final WACOG calculations.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Supply WACOG Pool Summary** screen enables users to generate summarized WACOG cost reports within **nGenue**.

By reviewing weighted average gas costs, supply pool allocations, and summarized pricing data, users can support reconciliation, settlement validation, pricing analysis, and financial reporting workflows.

---