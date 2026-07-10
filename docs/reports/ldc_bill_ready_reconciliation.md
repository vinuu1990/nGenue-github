# Print LDC bill ready reconciliation report

In natural gas operations, reconciliation between internal billing records and Local Distribution Company (LDC) calculated bills is a critical control step. Differences in usage, pricing, adjustments, or billing timing can create discrepancies that impact revenue recognition, settlements, and customer communication. A structured reconciliation process helps ensure that invoices are accurate before they are finalized or distributed.

The **LDC Bill Ready Reconciliation** screen allows users to compare invoice data against LDC-calculated bill amounts for a selected billing period. Billing and accounting teams use this report to validate charges, review billing variances, and confirm that invoice amounts align with LDC-provided billing data before posting or customer distribution.

---

## Prerequisites

Before you generate LDC bill ready reconciliation report, ensure that:

- You have permission to add or modify records in the **LDC Bill Ready Reconciliation** screen.
- [Invoice generation](../data_management/invoice_generation/configure_invoice_generation.md) is completed for the selected billing period.
- LDC-calculated bill data is imported or processed in the system.
- [End users](../getting_started/end_users/overview.md) and [pricing agreements](../getting_started/end_users/add_price_agreement.md) are active for the selected reporting period.
- Billing cycles for the selected invoice dates are closed or reviewed.

---

## Procedure to generate LDC bill ready reconciliation report

### Step 1: Access the LDC Bill Ready Reconciliation screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Bill* in the search bar.
4. Select `LDC Bill Ready Reconciliation` from the results.

     ![ldc_bill_ready_reconciliation_1](./images/ldc_bill_ready_reconciliation_1.png)

5. The **LDC Bill Ready Reconciliation** screen opens.

---

### Step 2: Configure report filters

1. In the **Report Options** section, configure the required reconciliation filters.

2. Complete the required fields available in the **Report Options** section as listed in the table below:

    | Field | Description |
    |--------|-------------|
    | Invoices Dated Between | Select the invoice date range used to retrieve invoices for reconciliation. |
    | LDC | Select the Local Distribution Company used to retrieve invoices and LDC-calculated billing records. |
    | End Users (Active Only) | Select this option to include active end users only. You can also select a specific end user to narrow the reconciliation scope. |
    | Include LDC Calculated Bills | Select this option to include LDC-calculated bill amounts for comparison against internally generated invoices. |

3. These filters help billing teams perform targeted reconciliation for selected utilities, customers, and billing periods.

     ![ldc_bill_ready_reconciliation_2](./images/ldc_bill_ready_reconciliation_2.png)

---

### Step 3: Preview and print the report

1. Review the selected invoice date range and LDC filters.
2. Use the available report actions:

     * `Print` - Send the report directly to the configured printer.
     * `Print Preview` - Open the report in preview mode before printing.
     * `Print Setup` - Open printer configuration settings.

          ![ldc_bill_ready_reconciliation_3](./images/ldc_bill_ready_reconciliation_3.png)

3. Verify reconciliation details before final distribution or accounting review.

!!! note
    When `Print` or `Print Preview` is selected, the report opens in a new window for review before printing.

---

## Key points

* The report helps validate internally generated invoices against LDC-calculated bills.
* Invoice date filters help align reconciliation with specific billing cycles.
* Active-only filtering reduces unnecessary review of inactive accounts.
* LDC-calculated bill comparisons help identify billing variances quickly.
* Print preview should be reviewed before distributing finalized reconciliation reports.

---

## Summary

The **LDC Bill Ready Reconciliation** screen enables users to validate internally generated invoices against LDC-calculated billing data within **nGenue**.

By applying invoice date, LDC, and end user filters, users can support billing validation, financial integrity, operational transparency, and reconciliation workflows before invoice posting or customer distribution.

---