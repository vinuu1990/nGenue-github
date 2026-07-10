# Populate fuel loss rates

In gas volume and billing operations, conversion factors such as BTU, pressure, temperature, and fuel loss percentages are used to convert raw meter reads into accurate, billable volumes.

The **Populate Fuel Loss Rates** screen allows you to retroactively apply or correct these factors on daily meter reads. This is typically used when factors were missing or incorrectly configured during initial processing. This process updates only daily meter reads and does not impact cycle-level records.

---

## Prerequisites

Before working with the populate fuel loss rates screen, ensure that:

- You have permission to add or modify records in the **Populate Fuel Loss Rates** screen.  
- The [LDC](../ldcs/ldcs_overview.md) and associated [LDC pools](../ldcs/pool_management/configure_pool_management.md) are configured and active.  
- [End users](../getting_started/end_users/create_end_user.md) and [facilities](../facility_management/add_facility.md) exist and are active.  
- [Daily meter read](../ldcs/ldc_meter_types.md) data exists for the selected period.  
- Billing or settlement impacts have been reviewed. 

---

## Procedure to populate fuel loss rates

### Step 1: Access the Populate Fuel Loss Rates screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Populate Fuel Loss Rates* in the search bar.
4. Select `Populate Fuel Loss Rates` from the results.

     ![populate_fuel_loss_rates_1](./images/populate_fuel_loss_rates_1.png)

5. The **Populate Fuel Loss Rates** screen opens.

     ![populate_fuel_loss_rates_2](./images/populate_fuel_loss_rates_2.png)

6. The **Populate Fuel Loss Rates** screen is opened and ready for configuration.

    !!!note
        At the top of the screen, review the informational note that highlights the scope of this process:<br>
            1. These changes affect only [Daily Meter Reads](../ldcs/ldc_meter_types.md). They do not affect **cycle meter read** records.<br>
            2. Use this process to retroactively correct factors when a BTU or Fuel Loss rate is not defined at the LDC or Pool level.<br>
         This reminder is critical for understanding the limited but precise impact of the update.

### Step 2: Define scope and filters

1. Use the filters to define the records to update:

    | Field | Description |
    | --- | --- |
    | LDC                               | Selects the Local Distribution Company whose daily meter reads will be updated. This controls all downstream scope.     |
    | Pool                              | Limits the update to daily meter reads associated with a specific pool.                                                 |
    | Filter by End Users (Active Only) | Narrows the update to daily reads for a specific active end user, reducing unintended impact.                           |
    | Filter by Facility (Active Only)  | Optionally restricts the update to a specific active facility under the selected end user.                              |
    | Effective                         | Defines the start and end dates for which daily meter reads will be updated. Only reads within this range are affected. |
    | Most current                      | When selected, applies the update to the most current applicable daily records rather than a fixed date range.          |

2. Ensure the selected filters match the intended scope so that the system recalculates only the intended daily meter reads.


### Step 3: Select factors to change

1. In the **Factors to Change** section, select the required factors:

     ![populate_fuel_loss_rates_3](./images/populate_fuel_loss_rates_3.png)

    | Field | Description |
    | --- | --- |
    | BTU           | Applies a BTU conversion factor to daily meter reads. This impacts energy-based volume calculations.                |
    | Pressure      | Applies a pressure factor used in converting raw meter volumes to standardized conditions.                          |
    | Temp          | Applies a temperature factor used in volume normalization calculations.                                             |
    | Other         | Optional field used for additional conversion factors, if configured.                                               |
    | Fuel Loss (%) | Applies a fuel loss percentage to daily meter reads, accounting for gas lost during transportation or distribution. |

2. Select only the factors that need correction to apply targeted updates without overwriting unrelated values.

---

### Step 4: Apply changes

1. Review the selected LDC, pool, end user, facility, effective dates, and factors.
2. Confirm that billing and settlement implications have been evaluated.
3. Click `Accept` to apply the changes.
4. Click `Cancel` to exit without making changes.

After you accept, the system recalculates the affected [Daily Meter Reads](../ldcs/ldc_meter_types.md) using the specified factors.

---

### Step 5: Verify the update

Confirm that:

- Daily meter reads reflect updated factors.  
- Only intended records are modified.  
- No unintended billing impact is introduced. 

---

## Key points

- This process impacts **daily meter reads only**, not cycle meter reads.
- It is primarily used for retroactive correction of missing or incorrect factors.
- Effective dates strictly control which records are recalculated.
- Fuel loss and conversion factors directly impact usage, imbalances, and billing.
- Changes should be coordinated carefully with billing and settlement timelines.

---

## Summary

TThe **Populate Fuel Loss Rates** screen provides a controlled way to correct conversion factors and fuel loss percentages on daily meter reads.

By applying targeted, effective-dated updates, you ensure accurate volume calculations while preserving the integrity of cycle-level data in **nGenue**.

---