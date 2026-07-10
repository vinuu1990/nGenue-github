# Print physical deal confirmation report

Physical deal confirmation reports provide formal documentation of executed supply transactions between counterparties. These confirmations summarize deal details such as transaction dates, deal numbers, suppliers, pricing structures, and delivery terms. Trading, scheduling, accounting, and settlement teams use these reports as operational and contractual references.

The **Print Physical Deal Confirmation** screen allows users to generate confirmation documents for physical supply deals using transaction date ranges, deal number ranges, and counterparty filters. Trading operations, risk management, and back-office teams use this report to validate executed transactions, communicate details to counterparties, and maintain audit-ready documentation.

---

## Prerequisites

Before you print physical deal confirmation report, ensure that:

- You have permission to add or modify records in the **Print Physical Deal Confirmation** screen.
- [Physical deals](../deal_management/types_of_deal/physical_deal.md) are created and saved in the system.
- [Counterparty](../getting_started/counterparty/create_counterparty.md) and supplier records are configured and active.
- Pricing and volume details are finalized for the selected deals.
- Transaction dates fall within the intended reporting period.

---

## Procedure to print physical deal confirmation report

### Step 1: Access the Print Physical Deal Confirmation screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Physical Deal* in the search bar.
4. Select `Print Physical Deal Confirmation` from the results.

     ![physical_deal_confirmation_1](./images/physical_deal_confirmation_1.png)

5. The **Print Physical Deal Confirmation** screen opens.

---

### Step 2: Configure report options

1. In the **Report Options** section, configure the required report filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Transactions Dated Between | Select the transaction date range used to retrieve deals for the confirmation report. |
    | Deal Number Range | Enter the starting and ending deal numbers used to retrieve deals within the selected numeric range. |
    | Supplier/Counterparty | Select the supplier or counterparty used to filter confirmation records for a specific trading partner. |
    | Summarize Daily Volumes by Month | Select this option to aggregate daily delivery volumes into monthly totals within the confirmation output. |

3. These filters help control which transactions are included in the confirmation report.

     ![physical_deal_confirmation_2](./images/physical_deal_confirmation_2.png)

---

### Step 3: Preview and print the report

1. Review the selected report filters and transaction details.
2. Use the available report actions:

     * `Print` - Send the confirmation report directly to the configured printer.
     * `Print Preview` - Open the confirmation report in preview mode before printing.
     * `Print Setup` - Open printer and formatting configuration settings.

     ![physical_deal_confirmation_3](./images/physical_deal_confirmation_3.png)

3. Verify report formatting and deal details before final distribution.

!!! note
    When `Print` or `Print Preview` is selected, the confirmation report opens in a new window for review before printing or saving.

---

## Key points

* Transaction date and deal number filters help control report scope and precision.
* Supplier and counterparty filters help generate confirmations for the correct trading partner.
* Monthly volume summarization supports high-level operational and financial review workflows.
* Physical deal confirmations support settlement validation and counterparty communication activities.
* Print preview should be reviewed before distributing finalized confirmations.

---

## Summary

The **Print Physical Deal Confirmation** screen enables users to generate formal confirmation reports for executed physical deals within **nGenue**.

By applying transaction date, deal number, and counterparty filters, users can validate executed transactions, maintain audit-ready documentation, support settlement workflows, and improve operational transparency.

---