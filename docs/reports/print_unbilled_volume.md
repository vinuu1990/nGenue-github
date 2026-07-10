# Print unbilled volumes report

In natural gas operations and billing workflows, identifying unbilled volumes is critical to revenue assurance, accrual accuracy, and operational reconciliation. Unbilled volumes may result from missing price agreements, overlapping contracts, incomplete cycle processing, or pending billing runs. Without proper visibility, these volumes can lead to revenue leakage, settlement discrepancies, or delayed invoicing.

The **Print Unbilled Volumes** screen provides a structured way to review volumes that have not yet been billed for a selected cycle month and year. Billing, finance, and operations teams use this report to filter unbilled activity by LDC, pool, rate, legal entity, and end users while using warning indicators to identify pricing or contract-related gaps before finalizing billing cycles.

---

## Prerequisites

Before you print unbilled volumes report, ensure that:

- You have permission to add or modify records in the **Print Unbilled Volumes** screen.
- Cycle processing is completed for the selected billing month.
- Volume data exists for the selected [LDC](../ldcs/ldcs_overview.md) and [LDC pool](../ldcs/pool_management/understand_pool_management.md).
- [Pricing agreements](../getting_started/end_users/add_price_agreement.md) and [rate configurations](../getting_started/configure_rates_tariffs.md) are reviewed.

---

## Procedure to print unbilled volumes report

### Step 1: Access the Print Unbilled Volumes screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Unbilled volume* in the search bar.
4. Select `Print Unbilled Volumes` from the results.

     ![unbilled_report_4](./images/unbilled_report_4.png)

5. The **Print Unbilled Volumes** screen opens.

---

### Step 2: Configure reporting period and scope

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Cycle Month and Year | Select the billing cycle month and year used to retrieve unbilled volume records for the selected cycle. |
    | Pool | Select the pool used to restrict the report to a specific pool within the selected LDC. |
    | Single Rate | Select the rate class used to filter unbilled volume records. |
    | LDC | Select the Local Distribution Company used to retrieve unbilled volume activity records. |
    | Legal Entity | Select the legal entity used to filter unbilled volumes for the selected reporting period. |
    | End Users (Active Only) | Select this option to include active end users only. |

3. These filters help support targeted billing review before billing closure.

     ![unbilled_report_1](./images/unbilled_report_1.png)

---

### Step 3: Configure warning indicators

1. In the **Report Options** section, configure the required warning indicators.

2. Complete the required warning options available in the table below:

    | Field | Description |
    |--------|-------------|
    | Unbilled | Select this option to flag volumes that are not yet billed. |
    | No Price Agreement | Select this option to highlight volumes associated with missing or inactive pricing agreements. |
    | Missing | Select this option to identify records with incomplete or missing configuration elements. |
    | Overlapping | Select this option to flag volumes associated with overlapping contracts or pricing periods. |
    | Hide All Headers (For raw export to Excel) | Select this option to remove report headers and formatting for Excel export processing. |

3. Warning indicators help improve visibility into potential billing risks before invoice generation.

     ![unbilled_report_2](./images/unbilled_report_2.png)

---

### Step 4: Preview and print the report

1. Review the selected billing cycle, LDC, and report filters.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![unbilled_report_3](./images/unbilled_report_3.png)

3. Confirm the report results before sharing or exporting the report.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review before printing or saving.

---

## Key points

* Cycle month and year filters define the billing review period.
* LDC, Pool, and Rate filters help narrow the report scope.
* Warning indicators help identify pricing and configuration gaps before invoice generation.
* Overlapping contract warnings should be reviewed carefully before billing completion.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Unbilled Volumes** screen enables users to generate operational reports for unbilled volume activity within **nGenue**.

By combining cycle-based filtering with configurable warning indicators, users can support revenue assurance, billing validation, operational reconciliation, and contract compliance workflows before finalizing monthly billing activities.

---