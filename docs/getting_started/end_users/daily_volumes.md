# Manage daily volumes for an end user

Daily meter reads capture the actual energy consumption of end users on a day-to-day basis. These readings play a critical role in billing, forecasting, balancing, settlements, and operational reporting. Accurate daily consumption data helps organizations monitor usage patterns, identify anomalies, improve supply planning, and ensure that invoices reflect actual customer consumption.

The **End User Daily Metered Volume** screen allows users to load, review, create, and maintain daily consumption records for end users and facilities. Users can enter metered volumes, update daily usage information, analyze facility-level consumption, and perform volume-related operational activities from a centralized location.

---

## Business benefits

- Improve billing accuracy by maintaining actual daily consumption records.
- Monitor daily usage trends and consumption patterns.
- Support demand forecasting and supply planning activities.
- Maintain accurate records for settlements and audits.
- Simplify management of facility-level consumption data.
- Improve visibility into customer usage behavior.
- Support operational and regulatory reporting requirements.

---

## Prerequisites

Before working on the **End User Daily Metered Volume** screen, ensure that:

- You have permission to add or modify records in the **End User Daily Metered Volume** screen.
- Required [security user](../../system_configuration/security_group/security_user_configuration.md), [security group](../../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../../system_configuration/security_group/security_group_assign_permissions.md) are completed.
- The required [LDC](../../ldcs/ldcs_configure.md) and [End User](./create_end_user.md) records are configured.
- The **Default Metering Interval** field in the **End User** screen is configured as **Daily**.
- Daily volume records or facility records are available for the selected end user.

---

## Procedure to manage daily volumes

### Step 1: Access the End User Daily Metered Volume screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *end user configuration* in the search bar.
4. Double-click `End User Configuration` from the search results to open the screen.

     ![create_end_user_1](../images/create_end_user_1.png)

2. Select the required end user.

3. Click the `Daily Volumes` icon.

     ![daily_volumes](./images/daily_volumes.png)

4. The **End User Daily Metered Volume** screen contains the following sections:

     - **Volume Selection Criteria**: Allows users to define the volume retrieval options and date range.
     - **Daily Metered Volume Records**: Displays daily consumption records for the selected criteria.

         ![daily_volumes_screen](./images/daily_volumes_screen.png)

5. Select one of the following options:

     - **One End User For Many Days**: Displays daily meter reads for a single end user across a selected date range.
     - **All End Users For One Day**: Displays daily meter reads for multiple end users on a selected date.

6. Click `Load Volumes` to retrieve existing daily volume records.

---

### Step 2: Insert daily volume records

1. Click the `Insert Daily Record For Date Range` icon.

2. Verify that the selected filters and date range are correct.

3. The system displays an informational message indicating that daily facility records will be inserted without replacing existing records.

4. Click `Yes` to continue.

     ![insert_daily_record](./images/insert_daily_record_pop_up.png)

5. The system creates daily volume records for the selected date range.

---

### Step 3: Enter daily metered usage

1. Double-click a specific day within the daily volume grid.

2. Enter the metered volume value.

3. Press `Enter` to save the value.

4. Press the `Down Arrow` key to move to the next day.

5. To apply the same volume value to the remaining days within the selected period:

     1. Right-click the entered volume value.
     2. Select `Copy Column Value To End Of Period`.

          ![copy_column_value_to_end_of_period](./images/copy_column_value_to_end_of_period.png)

6. Verify that the copied values are applied correctly.

---

### Step 4: Access facility-level daily volumes

1. In the **End User Daily Metered Volume** screen, double-click a volume record.

2. The system opens the **Daily Facility Volume Analysis** screen.

3. If multiple facilities are associated with the selected end user, select the required facility.

4. Click `Load Facility Consumption Data`.

5. Review the facility-level usage records.

     ![daily_facility_volume_analysis](./images/facility_volume_analysis.png)

---

### Step 5: Update daily facility volumes

1. In the **Daily Facility Volume Analysis** screen, locate the required usage record.

2. Update the daily meter read values as required.

3. Use the same data entry process described in **Step 3: Enter daily metered usage**.

4. Save the updated facility volume information.

5. Verify that the revised values are reflected in the daily consumption records.

---

## Available icons

The following icons are available in the **End User Daily Metered Volume** screen:

| Icon | Description |
| --- | --- |
| ![create_trade](./images/icons/create_trade.png) | Create an end user trade. |
| ![view_trades](./images/icons/view_trades.png) | View end user trades. |
| ![view_weather](./images/icons/view_weather.png) | View weather details. |
| ![lock_nomination](./images/icons/lock_nomination.png) | Lock or unlock first-of-month nominations. |
| ![recalculate_projections](./images/icons/recalculate_projections.png) | Recalculate usage projections. |
| ![penalty_adjustments](./images/icons/penalty_adjustments.png) | View penalty adjustments. |
| ![convert_volumes](./images/icons/convert_volumes.png) | Convert volumes. |
| ![insert_daily_record](./images/icons/insert_daily_record.png) | Insert daily records for the selected date range. |
| ![fom](./images/icons/fom_noms.png) | Update Tier 1 volumes using **First of Month (FOM)** nominations. |

---

## Key points

- Daily volume records capture actual end user energy consumption.
- Daily consumption data supports billing, forecasting, settlements, and reporting activities.
- Volume records can be created automatically for a selected date range.
- Facility-level consumption data can be maintained independently from end user-level records.
- Volume values can be copied across multiple days to simplify data entry.
- Accurate daily volumes improve operational planning and billing accuracy.

---

## Summary

The **End User Daily Metered Volume** screen provides a centralized location for managing daily consumption records for end users and facilities. By maintaining accurate daily meter reads, organizations can improve billing accuracy, support forecasting and supply planning activities, monitor customer consumption trends, and maintain reliable historical usage records for operational and regulatory purposes.

---