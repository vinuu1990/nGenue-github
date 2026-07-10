# Configure load profile calculation

A parameter-driven volume management process that generates or recalculates daily load profile volumes based on estimated annual or seasonal gas usage. This functionality ensures accurate distribution of consumption across billing periods and supports forecasting, storage planning, and settlement within **nGenue**.

The **Load Profile Calculation** screen defines how daily usage values are derived, adjusted, and applied to facilities and end users. Proper configuration ensures accurate billing inputs, reliable forecasting, and consistent volume allocation.

---

## Prerequisites

Before you configure load profile calculation, ensure that:

- You have permission to add or modify records in the **Calculate Load Profile** screen.
- The [LDC](../ldcs/ldcs_overview.md) is configured and active.
- [Facilities](../facility_management/add_facility.md) and [end users](../getting_started/end_users/create_end_user.md) are mapped correctly to the LDC.
- Facility-level load profile methods are configured.
- Annual estimates or historical usage data are available.
- Billing cycles and peak/off-peak definitions are configured.

---

## Procedure to configure load profile calculation

### Step 1: Access the Calculate Load Profile screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Calculate load profile_ in the search bar.
4. Select `Calculate Load Profile` from the results.

     ![calculate_load_profile_1](./images/calculate_load_profile_1.png)

5. The **Calculate Load Profile** screen opens.
6. The screen contains multiple sections:

    - **Facilities to Update**: Use this section to select the LDC and optionally limit the calculation to specific pools, facilities, or end users. 
    - **Calculation Options**: Use these options to recalculate daily load profiles, base loads, and annual estimates, and to override existing calculated values when required
    - **Historical Period for Degree Day Load Profile Method**: This section defines the historical date range the system uses as a weather reference for seasonal usage distribution.
    - **Additional Information and Actions**: Use this section to specify a log file, start or stop calculations, and review processing results. 

         ![calculate_load_profile_2](./images/calculate_load_profile_2.png)

---

### Step 2: Select facilities to update

1. The **Facilities to Update** section determines which facilities and end users the system includes in the load profile calculation process.

    | Field | Description |
    | --- | --- |
    | LDC (Required)| Select the Local Distribution Company for which load profiles should be calculated. This field is mandatory and controls all downstream selections. |
    | Filter by Pool| Select a pool to limit load profile calculations to facilities and end users associated with the selected pool. Leave blank to include all pools under the LDC. |
    | Filter by End Users (Active Only) | Select one or more active end users to limit load profile calculations to specific customers. Inactive end users are excluded.|
    | Filter by Facility (Active Only)| Select one or more active facilities to limit calculations to specific service locations. This is commonly used for targeted recalculation or troubleshooting.|

    ![calculate_load_profile_3](./images/calculate_load_profile_3.png)

---

### Step 3: Configure calculation options

1. The **Calculation Options** section controls how the system generates, recalculates, and applies load profiles.

    | Field     | Description     |
    | ------------- | ----------- |
    | Recalculate Load Profile   | Select this option to regenerate daily load profile volumes for the selected facilities based on the configured calculation methods.   |
    | Recalculate Base Load  | Select this option to recalculate the facility base load component used in daily profile distribution. The base load represents non-weather-sensitive usage. |
    | Override Existing Daily Load Profile Volumes  | Select this option to overwrite previously calculated daily load profile volumes. Use this option carefully because the system replaces existing values.  |
    | Update Annual Estimate in Facility Definition | Select this option to update the facility annual estimated usage based on the newly calculated load profile results.   |
    | Create / Update Cycle Storage Targets  | Select this option to create or update cycle storage targets for end users with cycle storage enabled.     |
    | Override Existing Storage Levels  | Select this option to overwrite existing storage target values with newly calculated values.   |
    | Force Storage Close Out at End of Peak Period | Select this option to force storage balances to close out at the end of the configured peak period regardless of existing balances.   |
    | Force Full Capacity Regardless of Start Date  | Select this option to apply the full configured capacity even when service starts during the middle of a period.   |
    | Pricing Method    | Displays the pricing method applied during the calculation process based on contract or facility configuration.    |
    | Use Default Index when Creating Markup   | Select this option to apply the default pricing index when the system creates markup values during calculation.  |
    | Markup %    | Specifies the markup percentage applied when generating pricing-related estimates.  |

    ![calculate_load_profile_4](./images/calculate_load_profile_4.png)

---

### Step 4: Define historical period for degree day load profile method

This section applies only to facilities that use the **Degree Day Load Profile Calculation Method**.

- **Hist Period for Degree Day Load Profile Method**: Select the start and end months and years the system uses as the historical reference period for degree day calculations. The system uses this historical data for weather normalization and seasonal usage distribution. 

- **Period End Value**: Select the method the system uses to derive values when historical data for the period end is incomplete. 
    
    - **Average**: The average of the available historical values. 
    - **High**: The highest available historical value. 
    - **Low**: The lowest available historical value.


---

### Step 5: Step 5: Generate load profiles

1. Review all selections and options.
2. Click `Generate` to start the calculation.
3. The system:

    - Processes facilities individually.
    - Applies configured calculation methods.
    - Updates load profile data.

---

### Step 6: Monitor and review results

Use the following actions to monitor and review the recalculation process:

- Click `Generate` to execute the usage forecast recalculation using the selected filters and configuration options.
- Click `View Log` to open the calculation log file and review processing messages, warnings, and errors.
- Click `Stop Calculations` to stop the recalculation process if it is currently running.
- Click `Cancel` to close the screen without running recalculations or saving changes.

    ![calculate_load_profile_5](./images/calculate_load_profile_5.png)

---

### Step 7: Verify the configuration

1. Confirm that:

    - Load profiles are calculated correctly.
    - Annual estimates and storage targets are updated.
    - No errors exist in logs.

2. Load profiles are ready for billing and forecasting.

---

## Key points

- Load profiles determine daily estimated usage for billing, forecasting, and settlement processes.
- Accurate facility-level configuration is essential for reliable load profile calculations.
- Override options directly affect downstream billing and storage calculations.
- Degree day calculation methods depend heavily on the selected historical reference period.
- This process is critical to maintaining cycle billing accuracy.

---

## Summary

The **Calculate Load Profile** screen enables you to generate accurate daily usage distributions within **nGenue**.

By configuring calculation parameters and validating results, you ensure reliable billing inputs, improved forecasting accuracy, and efficient volume management across operations.

---