# Configure sample cashout calculations

A parameter-driven settlement analysis component that calculates, previews, and validates cashout charges for retail end users based on daily usage, nominations, and contract quantities. This functionality enables users to review cashout logic and verify settlement calculations before billing within **nGenue**.

The **Sample Cashout Calculations** screen define how usage imbalances are evaluated against contract and nomination quantities to derive cashout volumes and charges. Proper configuration ensures settlement accuracy, billing transparency, and dispute prevention.

---

## Prerequisites

Before you configure sample cashout calculations, ensure that:

- You have permission to calculate and review cashout data in the **Sample Cashout Calculations** screen.
- The [LDC](../ldcs/ldcs_overview.md) is configured and active.
- [End users](../getting_started/end_users/create_end_user.md), [facilities](../facility_management/add_facility.md), and contracts are configured.
- Usage, nominations, and contract quantities exist for the selected billing cycle.
- Applicable cashout rules, tiers, and pricing configurations are available.

---

## Procedure to configure sample cashout calculations

### Step 1: Access the Sample Cashout Calculations screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Sample cashout_  in the search bar.
4. Select `Sample Cashout Calculations` from the results.

    ![sample_cashout_calculation_1](./images/sample_cashout_calculation_1.png)

5. The **Sample Cashout Calculations** screen opens.
6. The screen contains two sections:

    - **Facility Query**: Use this section to define cashout calculation criteria.
    - **Daily Usage, Noms and Contract Qty**: This section displays calculated cashout results.

         ![sample_cashout_calculation_2](./images/sample_cashout_calculation_2.png)

---

### Step 2: Configure facility query criteria

1. Use the **Facility Query** section to define the scope of calculation:

    | Field  | Description     |
    | ------| --------- |
    | LDC (Required)  | Select the Local Distribution Company for which cashouts are calculated. |
    | Pool            | Select the pool to filter cashout calculations. |
    | Facility        | Select a specific facility to filter the cashout results. |
    | End User        | Select the end user for which cashout calculations are required. |
    | Price Agreement | Select the applicable price agreement used for cashout calculations.  |
    | Price Master    | Select the price master used to calculate cashouts.   |
    | Cashout Type    | Select the cashout type to filter the calculation results. Available options include:<br> - Usage Less Contract Quantity (OFO)<br> - Burner Tip Less Contract Quantity<br> - Daily Purchases<br> - Daily Sales |
    | Cycle Month     | Select the billing cycle month for the cashout calculation. |
    | Year            | Select the corresponding billing year. |
    | Billing Detail  | Select whether cashouts are calculated at a summary level or a detailed level.  |


2. The right-side panel displays:

    - **Cashout Type** associated with the selected end user.
    - Cashout rules that will be applied.

        ![sample_cashout_calculation_3](./images/sample_cashout_calculation_5.png)

---

### Step 3: Calculate or preview cashouts

1. Click `Calculate Cashouts` to calculate cashout volumes and charges.
2. Click `Preview Cashouts` to review the calculated results without committing them for billing.
3. Click `Bill Cashouts` to make the calculated cashouts available for billing.

    ![sample_cashout_calculation_3](./images/sample_cashout_calculation_3.png)

### Step 4: Review daily usage, nominations, and contract quantities

1. The **Daily Usage, Noms and Contract Qty** section provides a detailed, row-level breakdown of cashout calculations.

2. Users can switch between the following views:

    - **Preview**: Displays calculated cashouts for review.
    - **Cashouts**: Displays finalized cashout records.

    | Field                | Description                                                                            |
    | -------------------- | -------------------------------------------------------------------------------------- |
    | LDC                  | LDC associated with the cashout record.                                                |
    | End User Name        | Name of the end user subject to the cashout.                                           |
    | End User Account     | Account number of the end user.                                                        |
    | Facility Name        | Facility associated with the cashout calculation.                                      |
    | Facility Account     | Facility account identifier.                                                           |
    | Cashout              | Cashout code applied to the record (for example, ULC-OFO).                             |
    | Cashout Name         | Description of the cashout rule applied (for example, *Usage Less Contract Quantity*). |
    | Total Cashout Volume | Total volume subject to cashout for the day.                                           |
    | Tier                 | Cashout tier applied based on configured thresholds.                                   |
    | Tier Volume          | Volume applicable to the selected tier.                                                |
    | Cashout Price        | Price applied to the cashout volume.                                                   |
    | Cashout Amount       | Calculated cashout charge amount.                                                      |
    | Cashout Date         | Gas day for which the cashout is calculated.                                           |
    | Usage                | Actual usage volume for the day.                                                       |
    | Contract Qty         | Contracted quantity for the day.                                                       |
    | Nomination           | Nominated quantity for the day.                                                        |
    | CQ to Bill           | Contract quantity considered for billing.                                              |
    | Out of Balance       | Difference between usage and contract or nominated quantities.                         |

    ![sample_cashout_calculation_4](./images/sample_cashout_calculation_4.png)

---

### Step 5: Verify the configuration

1. Confirm that:

    - Cashouts are calculated correctly.
    - Preview and billed values align.
    - Daily balances are accurate.

2. Cashout calculations are ready for downstream billing and settlement.

---

## Key points

- Cashouts are calculated at a daily level using usage, nominations, and contract quantities.
- Sample and preview cashout calculations support validation before billing commitment.
- Previewing cashouts helps identify discrepancies prior to final settlement and billing.
- Cashout pricing and tier calculations are driven by configured business rules.
- This screen plays a critical role in settlement accuracy, reconciliation, and dispute prevention.

---

## Summary

The **Sample Cashout Calculations** screen enables you to calculate and validate cashout charges within **nGenue**.

By reviewing usage imbalances, contract quantities, and pricing logic before billing, you ensure accurate settlement calculations, improve billing transparency, and reduce operational disputes.

---