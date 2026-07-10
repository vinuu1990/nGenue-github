# Print supply position report

The supply position report provides a consolidated view of contracted and nominated supply positions for a selected reporting period. This report helps operations, risk, scheduling, and accounting teams review committed volumes, financial exposure, and cost allocations.

The **Print Supply Position** screen allows users to review supply position data using reporting period and WACOG-based filters. The report includes detailed position information, pricing references, cost group allocations, and related contract details used for operational review and settlement analysis workflows.

---

## Prerequisites

Before you print supply position report, ensure that:

- You have permission to add or modify records in the **Print Supply Position** report.
- Required [security configurations](../system_configuration/security_group/security_user_configuration.md), including user permissions and [security groups](../system_configuration/security_group/security_group_configuration.md), are configured.
- Supply deals and supplier contracts exist in the system.
- Delivery, nomination, or settlement data exists for the selected reporting period.
- WACOG configurations are available for supply position filtering.

---

## Procedure to print supply position report

### Step 1: Access the Print Supply Position report

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Supply position* in the search bar.
4. Select `Print Supply Position` from the results.

     ![print_supply_position_1](./images/supply_position_1.png)

5. The **Print Supply Position** screen opens.

     ![print_supply_position_1](./images/supply_position_1.png)

---

### Step 2: Configure report option fields

1. In the **Report Options** section, configure the required report criteria.

2. Complete the required fields available in the **Report Options** section as listed below:

    - Select the required `Date Range` to define the reporting period.
    - Select `Filter by Wacog` to narrow report results using the selected WACOG grouping.

3. These filters determine which supply position records are included in the report.

     ![print_supply_position_2](./images/supply_position_2.png)

---

### Step 3: Configure report detail options

1. In the **Report Options** section, configure the required detail options.

2. Complete the required options available below:

    - Enable `Show Position Details` to display detailed supply position information in the report output.
    - Enable `Show Cost Group Details` to display detailed cost allocation information in the report output.

          ![print_supply_position_3](./images/supply_position_3.png)

---

### Step 4: Preview and print the report

1. Review the selected report filters and detail options.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![print_supply_position_4](./images/supply_position_4.png)

3. Click `Print Setup` to configure printer settings if required.
4. Click `Print Preview` to review the report output.
5. Click `Print` to generate the report.

!!! note
     When `Print` or `Print Preview` is selected, the report opens in a new window for review and printing.

---

## Key points

* Supply position reports provide visibility into contracted and nominated supply positions.
* WACOG filtering supports valuation and inventory costing analysis.
* Position detail options increase report granularity.
* Cost group details support operational and financial analysis workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Supply Position** screen enables users to generate consolidated supply position reports within **nGenue**.

By reviewing supply positions, pricing references, and cost allocations, users can support operational analysis, settlement review, financial reporting, and risk management workflows.

---