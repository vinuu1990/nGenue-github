# Review LDC pool balancing statement

This guide explains how to review usage, deliveries, trades, cashouts, and adjustments to determine the net pool balance using the **LDC Pool Balancing Statement** screen in **nGenue**.

The **LDC Pool Balancing Statement** screen provides a consolidated financial and volumetric reconciliation view for a selected **LDC pool** over a defined usage and delivery period. It enables settlement and billing teams to validate balances, analyze discrepancies, and support accurate invoice generation.

---

## Prerequisites

Before reviewing the LDC pool balancing statement, ensure that:

- You have permission to add or modify records in the **LDC Pool Balancing Statement** screen.
- The [LDC](../ldcs_configure.md) is configured and active.
- One or more LDC pools are defined for the selected [LDC](../ldcs_configure.md).
- [Meter reads](../ldc_meter_types.md), gate deliveries, and burner tip deliveries exist for the selected period.
- Pool trades, cashouts, and adjustments are recorded (if applicable).
- Required master data (pools, accounts, facilities, and transactions) is available.

---

## Procedure to review ldc pool balancing statement

### Step 1: Access the LDC Pool Balancing Statement screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *LDC Pool Balancing Statement* in the search bar.
4. Select `LDC Pool Balancing Statement` from the results.

     ![ldc_pool_balancing_statement_1](./images/ldc_pool_balancing_statement_1.png)

5. The **LDC Pool Balancing Statement** screen opens.
6. The screen contains two main sections:

    - **Pool Invoice Selection**: Defines which pool and period are loaded.
    - **Pool Invoice Detail**: Displays usage, delivery, and balance calculations.
        
        ![ldc_pool_balancing_statement_2](./images/ldc_pool_balancing_statement_2.png)

         The balancing statement screen is loaded and ready for selection.

---

### Step 2: Select LDC and pool

In the **Pool Invoice Selection** section, select the required values.

| Field | Description |
| --- | --- |
| LDC | Select the Local Distribution Company whose pool balances are being reviewed. Only pools associated with the selected LDC are available.|
| Pool| Select the specific pool for which balancing and settlement data is displayed. Each pool represents a logical grouping of customers and volumes.|
| Start / End | Display available usage and delivery periods for which pool balancing data exists. These periods typically align with billing or settlement cycles. |

 ![ldc_pool_balancing_statement_3](./images/ldc_pool_balancing_statement_3.png)

---

### Step 3: Create or update pool invoice record

The **Pool Invoice Detail** section provides a comprehensive summary of usage, delivery, and balance calculations for the selected pool and period.

To add a new LDC pol invoice record;

1. Click `Add a new LDC Pool Record` to create a new pool invoice record. 
2. Enter or update values in the **Pool Invoice Detail** section.

3. Fill in the fields as shown in the table below:

    | Field | Description |
    | --- | --- |
    | Usage Period | Enter the start and end dates over which customer usage should be calculated. Usage is typically derived from meter reads and allocation logic. |
    | Delivery Period| Enter the start and end dates over which pipeline deliveries and operational activity should be applied. Delivery periods may differ from usage periods due to billing cutoffs.|
    | Net Usage| Enter or review the total aggregated customer usage for the pool during the usage period. This represents the sum of all customer consumption assigned to the pool.|
    | Gate Delivery| Enter the total volume delivered into the pool through pipeline receipt points or city gates. This is the primary supply source for the pool. |
    | Burner Tip Delivery| Enter the total volume consumed for burner tip or operational usage. These volumes reduce gas available for pool consumption. |
    | Cash Outs| Enter the net volume impact of pool cashouts due to imbalances. Cashouts represent financial settlement rather than physical balancing.|
    | Adjustments| Enter any manual or system-generated volume adjustments applied to the pool balance. Adjustments are typically used to correct timing issues, data corrections, or regulatory exceptions. |
    | Trades | Enter the net impact of pool-level gas trades. |
    | Beginning Balance| Enter the pool balance carried forward from the previous settlement period. |
    | Ending Balance | Review the calculated ending balance after all usage, deliveries, trades, and adjustments are applied. This value represents the **final reconciled pool position** and is used for settlement and invoicing. |
    | Adjustment Description | Enter a clear explanation for any adjustments applied to the pool balance. |

    ![ldc_pool_balancing_statement_add](./images/ldc_pool_balancing_statement_create_pool_invoice.png)

---



<!--

(Verify this section (Step 4) with team since this section doesn't appear in UI screen )

 ### Step 4: Review facility and account-level details

1. In the lower grid, review detailed records **facility and account-level details** contributing to the pool balance.

    | Field | Description |
    | --- | --- |
    | Pool | Identifies the pool to which the facility or account belongs. |
    | Facility | Facility contributing usage or delivery volumes to the pool.|
    | Account| Customer or account associated with the facility. |
    | Therms per Pool| Allocation factor used to distribute usage or deliveries across the pool. |
    | Therms per Meter Reads | Usage volume derived directly from meter readings before allocation.|
    | Gate Delivery| Facility-level contribution to gate delivery volumes. |
    | Burner Tip Delivery| Facility-level operational consumption. |
    | Delivery Start Date| Start date used for delivery calculations.|
    | Delivery End Date| End date used for delivery calculations.|
    | Usage Start Date | Start date used for usage calculations. |
    | Usage End Date | End date used for usage calculations. |

2. Use this section to trace:

    - How totals are derived  
    - Contribution of each facility or account 

3. Click `Save` to record your changes.

--- -->

### Step 5: Verify the configuration

After the balancing statement is processed:

- Pool usage and delivery values are reconciled.
- Beginning and ending balances ensure continuity across periods.
- Trades, cashouts, and adjustments are incorporated into the final balance.
- Facility-level contributions provide full audit transparency.
- Final values support invoice generation and financial settlement.


---

## Screen actions and icons

The **LDC Pool Balancing Statement** screen includes the following key action icons:

| Icons | Icons name | Description|
| --- | --- |--- |
| ![](../../assets/images/icons/pool_balancing.png) | Pool Balancing | Navigates to the **Daily Pool Management** screen for the selected LDC and pool, allowing detailed daily operational review. |
| ![](../../assets/images/icons/validate_pool_invoice.png) | Validate Pool Invoice | Validates the current pool invoice, confirming that balances, deliveries, and usage are aligned and ready for settlement.|
| ![](../../assets/images/icons/build_facility_details_for_pool_invoices.png) | Build Facility Detail for current Pool Invoice | Builds or refreshes facility- and account-level details for the selected pool invoice based on current data. |
| ![](../../assets/images/icons/edit_record_icon.png) | Edit changes to LDC Pool Invoice Record| Edit the pool invoice record. |
| ![](../../assets/images/icons/save_icon.png) | Save changes to LDC Pool Invoice Record| Saves the pool invoice record and any updates made to balancing fields.|
| ![](../../assets/images/icons/edit_current_icon.png) | Cancel changes to LDC Pool Invoice Record | Cancel the changes made to the selected pool invoice record.|
| ![](../../assets/images/icons/delete_icon.png) | Delete| Deletes the selected pool invoice record (if required). |

 ![ldc_pool_balancing_statement_4](./images/ldc_pool_balancing_statement_4.png)

---

## Key points

- Pool balancing reconciles **usage vs delivery at the pool level**.
- Beginning and ending balances ensure continuity across billing periods.
- Trades, cashouts, and adjustments significantly impact final balances.
- Facility-level details provide traceability and audit readiness.
- Validation ensures accuracy before settlement and invoicing.

----

## Summary

The **LDC Pool Balancing Statement** screen provides a comprehensive reconciliation view of gas usage, deliveries, and financial adjustments at the pool level.

By consolidating operational and financial data into a single interface, it enables accurate settlement, supports invoice generation, and ensures transparency and control across LDC pool management workflows in **nGenue**.

---