# Calculate cash outs

A parameter-driven billing process that calculates and applies cash out charges based on the variance between contractual volumes and actual consumption. This functionality aggregates usage differences and applies pricing rules to determine long or short positions within **nGenue**.

**Cash Outs Calculation** defines how volume imbalances are identified, priced, and recorded for billing. Proper configuration ensures accurate settlement, financial transparency, and efficient reconciliation across pools and LDCs.

---

## Prerequisites

Before you configure cash out calculations, ensure that:

- You have permission to access the **Calculate Cash Outs** screen.
- Each [**End User**](../../getting_started/end_users/create_end_user.md) or [**Facility**](../../facility_management/add_facility.md) have valid contracts with defined contractual volumes.
- Actual usage (meter readings) is available for the processing period.
- Cash out rates (fixed or indexed) are configured in price agreements tab for each pool or LDC.
* Optional markups and swing thresholds should be set if applicable to the contract.
* All [**meter readings**](../../ldcs/ldc_meter_types.md) and [**billing items**](../billing_generation/understand_billing_generation.md) are verified before cash out calculation.

---

## Procedure to configure cash outs calculation

### Step 1: Access the Calculate Cash Outs screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Cash outs_ in the search bar.
4. Select `Calculate Cash Outs` from the results.

5. The **Calculate Cash Outs** screen opens.

    ![cashout_1](../images/cashout_1.png)

### Step 2: Configure cash out parameters

The **Calculate Cash Outs** screen includes several fields and options that define how the system calculates cash outs. The following sections describe each field in detail.

| Field | Description |
|---|---|
| [LDC](../../ldcs/ldcs_overview.md) | Select the local distribution company for which the system calculates cash outs. The selected LDC determines the data source for contractual and usage volumes.| dropdown| Y | billing configuration| calculate cash outs |
| [Pool](../../ldcs/pool_management/understand_pool_management.md) | Select the pool associated with the LDC to limit cash out calculations to a specific group of end users. | dropdown| Y | contract management| calculate cash outs |
| Month to Process | Select the month for which the system processes cash out data. The system retrieves all usage and contract data for the selected month.| dropdown| Y | monthly billing setup| calculate cash outs |
| Post to| Select the posting date for the calculated cash out transactions. In most cases, this date is the last day of the processing month.| date picker | Y | billing period configuration | calculate cash outs |
| Error Log File | Enter a local or shared directory path where the system stores error logs generated during cash out processing. Use these logs to review failed records or calculation discrepancies. | text field| N | local directory path | calculate cash outs |

![cashout_2](../images/cashout_2.png)

<!-- | Calculate Statistics | Executes a background calculation to generate cash out statistics such as total volumes, long/short variances, and charges due. Click **Calculate Statistics** to generate a summary of cash outs due.| button| Y | -| calculate cash outs |
| Cash Outs Due| Displays the total number of cash outs pending processing for the selected month and pool. This value updates after clicking *Calculate statistics*. | numeric field | N | system-calculated| calculate cash outs |
| Cash Outs Processed| Shows the total number of cash outs successfully processed and recorded into the system. | numeric field | N | system-calculated| calculate cash outs |
| Cash Out Charge To Be Used | Displays the charge type (fixed or index-based) applied to calculate the cash out rate. The charge is determined from the pricing configuration associated with the selected LDC and pool. | text field| N | price agreement| calculate cash outs | -->


### Step 3: Calculate cash out statistics

1. Click Calculate Statistics.
2. The system calculates:

    - Total volume variances
    - Long/short positions
    - Estimated charges

3. Review system-generated fields:

    | Field               | Description                         |
    | ------------------- | ----------------------------------- |
    | Cash Outs Due       | Displays the total number of cash outs pending processing for the selected month and pool. |
    | Cash Outs Processed | Displays the total number of cash outs that the system processed and recorded successfully.   |
    | Cash Out Charge To Be Used | Displays the charge type, such as fixed or index-based, used to calculate the cash out rate. The system determines the charge from the pricing configuration associated with the selected LDC and pool. |

### Step 4: Process cash outs

1. Review calculated values.
2. Click `Accept` to finalize processing.
3. The system:

    - Applies configured pricing rules.
    - Calculates cash out charges.
    - Records transactions in billing.

        ![cashout_2](../images/cashout_2.png)

---

### Step 5: Verify the configuration

1. Confirm that:

    - Cash out records are processed successfully.
    - Volumes and charges are calculated correctly.
    - No errors exist in the log file.

2. Cash out calculations are ready for billing and invoicing.

---

## Key points

- Cash outs calculate differences between contract and actual usage.
- Supports both fixed and index-based pricing.
- Ensures accurate financial settlement.
- Requires validated meter and contract data.
- Error logs help identify processing issues.

---

!!!example "Example Scenario"
    A billing analyst at **ABC Energy** wants to calculate and post cash outs for **October 2025** for the pool **ABC GAS - RETAIL EAST** under the **ABC GAS** LDC. The analyst performs the following steps:

    1. Opens the **Calculate Cash Outs (Billing)** screen.
    2. Selects **ABC GAS** as the LDC and **ABC GAS - RETAIL EAST** as the pool.
    3. Sets **Month To Process = OCT 2025** and **Post to = 10/31/2025**.
    4. Provides a file path for the error log (e.g., `C:\cash outLogs\Oct2025`).
    5. Clicks **Calculate Statistics**. The system displays *Cash Outs Due = 8* and *Cash Outs Processed = 0*.
    6. Reviews the details and clicks **Accept** to finalize processing.
    7. Once the process completes, *Cash Outs Processed = 8* confirms that all eligible records were successfully processed.

    The system automatically applies pricing from the configured cash out rate schedule, calculates the **Weighted Average Cost of Gas (WACOG)**, and records the resulting charges or credits in the billing ledger for inclusion in the next invoice cycle.

---

## Summary

The **Calculate Cash Outs** process enables you to manage volume imbalances and apply corresponding charges within **nGenue**.

By configuring calculation parameters and validating results, you ensure accurate settlement, improved billing accuracy, and efficient financial reconciliation.

---