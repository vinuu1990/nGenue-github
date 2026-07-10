# Print supply trader activity report

Tracking trader performance is critical in supply operations because it provides visibility into deal origination, execution timing, and trading activity across selected periods. Monitoring trader activity supports management review, performance evaluation, compliance validation, and reconciliation between trading and back-office operations.

The **Print Supply Trader Activity** screen allows users to generate detailed or summarized reports of supply deals associated with a selected trader. Users can filter reports using deal creation dates and deal effective dates to analyze trading behavior, deal timing, and execution patterns across selected reporting periods.

---

## Prerequisites

Before you print supply trader activity report, ensure that:

- You have permission to add or modify records in the **Print Supply Trader Activity** screen.
- Traders are configured in the system and assigned to supply deals.
- [Supply deals](../deal_management/overview.md) exist within the selected reporting periods.
- Deal status and pricing information are finalized or reviewed for reporting purposes.
- Trading approvals and workflows are completed where applicable.

---

## Procedure to print supply trader activity report

### Step 1: Access the Print Supply Trader Activity screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Supply trader* in the search bar.
4. Select `Print Supply Trader Activity` from the results.

     ![supply_trader_1](./images/supply_trader_1.png)

5. The **Print Supply Trader Activity** screen opens.

---

### Step 2: Configure report options

1. In the **Report Options** section, configure the required trader activity filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Trader | Select the trader used to retrieve supply deal activity records associated with the selected trader. |
    | Deals Created From | Select the deal creation date range used to retrieve deals created during the selected reporting period. |
    | Deals Dated From | Select the operational or transaction date range used to retrieve deal activity records. |
    | Print With Details | Select this option to display detailed deal-level information such as pricing, volumes, and contract terms. |

3. These filters support operational analysis based on deal creation timing and operational transaction timing.

     ![supply_trader_2](./images/supply_trader_2.png)

---

### Step 3: Preview and print the report

1. Review the selected trader and date filters.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![supply_trader_3](./images/supply_trader_3.png)

3. Verify report details before final printing or distribution.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review before printing.

---

## Key points

* Deal creation dates and operational deal dates support different analytical review workflows.
* Detailed report mode provides granular deal-level visibility into trading activity.
* Trader filters support operational monitoring, audit validation, and performance analysis.
* Trading activity reports help support management reporting and compliance review workflows.
* Print preview should be reviewed before distributing finalized reports.

---

## Summary

The **Print Supply Trader Activity** screen enables users to generate trader activity reports within **nGenue**.

By combining trader filters, deal creation dates, operational transaction dates, and detail-level options, users can support operational transparency, trading analysis, compliance review, and management reporting workflows.

---