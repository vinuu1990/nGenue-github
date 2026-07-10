# Recalculate usage forecast

A parameter-driven forecasting component that enables users to revise projected gas consumption volumes for end users and facilities based on updated assumptions, historical usage patterns, weather conditions, and load profile adjustments. This functionality ensures forecast accuracy and alignment with operational planning within **nGenue**.

The **Usage Forecast Recalculation** screen defines how existing forecast data is revised using configurable calculation methods and date ranges. Proper recalculation ensures accurate volume planning, reliable nominations, optimized storage targeting, and effective imbalance management.

---

## Prerequisites

Before you recalculate usage forecasts, ensure that:

- You have permission to add or modify records in the **Recalculate Usage Forecast** screen.
- The [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate/rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), [end User](../getting_started/end_users/create_end_user.md), and [facility](../facility_management/add_facility.md) configurations are completed and active.
- Historical usage, load profiles, and weather data are available.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.

---

## Procedure to recalculate usage forecast

### Step 1: Access the Recalculate Usage Forecast screen

1. Log in to **nGenue**.
1. Click the `Search` icon.
1. Enter _Recalculate usage forecast_ in the search bar.
1. Select `Recalculate Usage Forecast` from the results.

    ![recalculate_usage_forecast](../volume_management/images/recal_usage_forecast_nav.png)

5. The **Recalculate Usage Forecast** screen opens.

    ![recalculate_usage_forecast](../volume_management/images/recal_usage_forecast_screen.png)

---

### Step 2: Configure forecast recalculation criteria

1. Use the **Recalculate Usage Forecast** section:

    | Field                  | Description                                                                 |
    | ---------------------- | --------------------------------------------------------------------------- |
    | LDC (Required)         | Select the Local Distribution Company associated with the forecast.        |
    | Pool                   | Select the pool under which the end user and facility are grouped.         |
    | Rate/Rider             | Select the applicable rate or rider configuration for the usage forecast.  |
    | End User (Active Only) | Select the active end user for which the system recalculates the forecast. |
    | Facility (Active Only) | Select the active facility associated with the forecast.                   |

---

### Step 3: Select forecast revision method

1. Choose the method used to revise forecast values.

    | Revision Method   | Description   |
    | -------- | ------- |
    | Direct Copy from Load Profile (Adjusted by Week Day Factors)  | Select this option to recalculate the forecast using load profile distribution adjusted by weekday weighting factors. |
    | Revised Weather (Actual Weather Week Day Factors Applied to Load Profile) | Select this option to recalculate the forecast using updated or actual weather data applied to the load profile.   |
    | Simply Copy Usage from a Prior Period   | Select this option to copy usage values from a historical period to the target forecast period.   |



2. Use the **Revise From** option to specify forecast recalculation start date and end date. The selected range defines the portion of forecast data to revise.

3. In the **Weather Adjustment Options** section, select one of the following options:

    - **Adjust to Normalized Weather**: Adjusts copied values using normalized weather assumptions.
    - **Copy Directly - No Weather Adjustment**: Copies values without weather modification.                   
    - **Adjust to Actual Forecasted Weather**: Applies actual forecasted weather conditions to copied usage. 

4. In the **Resulting Volume Destination** section, select one of the following options:

    - **Original Projection Column**: Updates the original forecast projection values.    
    - **Override Usage Column**: Stores recalculated values in override usage fields. 

---

### Step 4: Execute forecast recalculation

1. Review all selected parameters.
2. Click `Accept` to recalculate the usage forecast.

    ![recalculate_usage_forecast](../volume_management/images/recal_usage_forecast.png)

---

### Step 5: Verify the configuration

1. Confirm that:

    - Forecast recalculations are successfully applied.
    - Revised values are accurate.
    - Updated forecasts align with expected planning outcomes.

2. Usage forecasts are ready for downstream operational workflows.

---

## Key points

- Forecast recalculation supports evolving operational conditions.
- Weather and load profile adjustments impact forecast accuracy.
- Revised forecasts affect nominations and storage planning.
- Historical copy methods simplify forecast updates.
- Accurate recalculations improve imbalance management.

---

## Summary

The **Recalculate Usage Forecast** screen enables you to revise and maintain accurate consumption forecasts within **nGenue**.

By applying configurable recalculation methods and updated operational assumptions, you ensure reliable volume planning, improved forecasting accuracy, and consistent downstream operational and financial outcomes.

---