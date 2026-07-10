# Review end user forecasts

A parameter-driven forecasting component that provides projected natural gas consumption values for end users based on historical usage, contractual terms, weather sensitivity, and forecast models. This functionality enables users to review, validate, and analyze forecasted demand within **nGenue**.

The **End User Forecasts** screen define how projected usage volumes are generated and analyzed for active and terminated end users. Proper review ensures accurate demand planning, reliable nominations, optimized storage decisions, and reduced imbalance exposure.

---

## Prerequisites

Before you review end user forecasts, ensure that:

- You have permission to add or modify records in the **End User Forecasts** screen.
- The [LDC](../ldcs/ldcs_configure.md), [Pool](../ldcs/pool_management/configure_pool_management.md), [End User](../getting_started/end_users/create_end_user.md), and [Sales Representative](../getting_started/end_users/create_end_user.md) configurations are completed.
- Forecast data exists for the selected date ranges.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.

---

## Procedure to review end user forecasts

### Step 1: Access the End User Forecasts screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _End user forecasts_ in the search bar.
4. Select `End User Forecasts` from the results.

    ![end_user_forecast](../volume_management/images/end_user_forecast_nav.png)

5. The **End User Forecasts** screen opens.
6. The screen contains two sections:
   
    - **End User Sales Query**: Use this section to define the pipelines, contracts, and time period used to retrieve forecast data.
    - **End User Sales Records**: This section displays forecast data and calculated imbalances across transport, storage, pooling, and delivery points.

        ![end_user_forecast](../volume_management/images/end_user_forecast_screen.png)

---

### Step 2: Configure forecast query criteria

1. Complete the required fields in the **End User Sales Query** section to define the forecast retrieval criteria.

    | Field | Description |
    |------------|------------|
    | LDC | Select the LDC associated with the end users.  |
    | Pool | Select the pool under which the end users are grouped. |
    | Start Date Range | Specify the forecast start date range for retrieval. |
    | Entry Date Range | Specify the date range during which the forecast records were created or updated. |
    | Sales Rep | Select the sales representative associated with the end users.|
    
2. Click `Load End User Sales Forecast Data` to retrieve records.

     ![end_user_forecast](../volume_management/images/end_user_forecast_screen_1.png)

---

### Step 3: Review end user forecasts

The **End User Sales Records** section displays forecast information across multiple tabs.

#### New Starts tab

The **New Starts** tab displays forecast data for active or newly added end users.

| Field               | Description                                                         |
| ------------------- | ------------------------------------------------------------------- |
| Sales Rep           | Select or review the sales representative assigned to the end user. |
| End User            | Select or review the end user name.                                 |
| Account #           | Enter or review the end user account number.                        |
| LDC                 | Select or review the associated Local Distribution Company.         |
| Pool                | Select or review the pool to which the end user is assigned.        |
| Rate Rider          | Select or review the applicable rate rider configuration.           |
| Storage             | Review the storage associated with the forecast.                    |
| Start Date          | Enter or review the forecast start date.                            |
| Usage               | Enter or review the forecasted usage volume.                        |
| Margin              | Review the calculated margin for the forecast.                      |
| Term                | Review the contract term associated with the forecast.              |
| 12 Mo GP            | Review the projected 12-month gross profit.                         |
| Term GP             | Review the projected gross profit over the contract term.           |
| LDC ID              | Review the unique identifier for the Local Distribution Company.    |
| Date Created        | Review the date on which the forecast record was created.           |
| EU_ID               | Review the unique identifier for the end user.                      |
| EU_SalesForecast_ID | Review the unique identifier for the forecast record.               |


![end_user_forecast](../volume_management/images/end_user_forecast_records.png)

#### Terminations tab

This tab displays the forecast data related to the terminated end users with recent forecast data.

| Field           | Description                                                      |
| --------------- | ---------------------------------------------------------------- |
| Sales Rep       | Select the sales representative associated with the end user.    |
| End User        | Select the end user name.                                        |
| EU Account      | Enter or review the end user account number.                     |
| LDC             | Select the associated Local Distribution Company.                |
| Pool            | Select the pool to which the end user is assigned.               |
| Storage         | Review the storage associated with the forecast.                 |
| Rate            | Select the applicable rate or rider configuration.               |
| Facility        | Select the associated facility.                                  |
| Fac Account     | Enter or review the facility account number.                     |
| Annual Volume   | Enter or review the annual forecasted volume.                    |
| Term Date       | Enter or review the contract termination date.                   |
| Final Bill Date | Enter or review the final billing date.                          |
| LDC ID          | Review the unique identifier for the Local Distribution Company. |


![end_user_forecast](../volume_management/images/end_user_forecast_records_1.png)


---

### Step 5: Verify the configuration

1. Confirm that:

    - Forecast records are accurate.
    - Filters are correctly applied.
    - Forecast values align with operational expectations.

2. Forecast review is complete and ready for downstream planning processes.

---

## Key points

- Forecasts drive nominations and storage decisions.
- Forecast accuracy impacts imbalance exposure.
- New starts and terminations affect demand planning.
- Gross profit projections support commercial analysis.
- Forecasts are critical for operational and financial planning.

---

## Summary

The **End User Forecasts** screen enables you to review and validate projected natural gas demand within **nGenue**.

By analyzing forecast volumes, commercial metrics, and contract activity, you ensure accurate demand planning, improved balancing strategies, and effective operational decision-making across the volume management lifecycle.

---