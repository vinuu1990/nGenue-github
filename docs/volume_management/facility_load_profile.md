# View facility load profile

A parameter-driven forecasting and volume distribution component that provides visibility into how forecasted or historical gas volumes are allocated across facilities over defined periods. This functionality enables users to review daily and monthly load distributions, validate forecasting assumptions, and perform controlled recalculations or adjustments within **nGenue**.

The **Facility Load Profiles** screen defines how usage volumes are distributed over time based on historical trends, contractual parameters, and forecasting methods. Proper review ensures accurate volume planning, reliable forecasting, and improved imbalance management.

---

## Prerequisites

Before you review facility load profiles, ensure that:

- You have permission to add or modify records in the **Facility Load Profile** screen.
- [End users](../getting_started/end_users/create_end_user.md) and [facilities](../facility_management/add_facility.md) are properly configured.
- Daily and monthly usage data exists for the selected facility or end user.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.

---

## Procedure to view facility load profile

### Step 1: Access the Facility Load Profile screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Facility load profile_ in the search bar.
4. Select `Facility Load Profile` from the results.

    ![facility_load_profile](../volume_management/images/facility_load_profile_nav.png)

5. The **Facility Load Profile** screen opens.
6. The screen contains two sections:
   
    - **Load Profile Query**: Use this section to define the end users, facilities, and time period used to evaluate load profile data.
    - **Load Profile Records**: This section displays calculated load profile values at daily or monthly levels based on the selected criteria.

        ![facility_load_profile](../volume_management/images/facility_load_profile_screen.png)

---

### Step 2: Configure load profile query criteria

1. Complete the required fields in the **Load Profile Query** section to define the evaluation criteria and retrieve the associated records.

    | Field  | Description |
    |------------|------------|
    | End Users (Active only) | Select the active end user for which load profile volumes are evaluated. |
    | Facility (Active only) | Select the active facility associated with the end user. |
    | End User Annual | Select the annual end user contract used for load profile calculation. |
    | Facility Annual | Select the annual facility contract to include facility-level volume data. |
    | Profile/Projection Calculation Method | Select the calculation method used to derive daily or monthly load profile values.  |
    | View End User Aggregate Profile | Select this checkbox to enable viewing of aggregated load profile values across the selected end user.  |
    
2. Click `Sum & Load` to retrieve load profile data.

### Step 3: Review load profile records

1. The **Load Profile Records** section provides access to daily and monthly load distribution data.
 
    | Icon | Icon name | Description |
    | ------ | ----------- | ------------ |
    | ![monthly data](../volume_management/images/monthly_grid.png) | View Monthly Data in Grid Format | Opens a new record form to create a employee entry. |
    | ![daily data](../volume_management/images/daily_grid.png) | View Daily Data in Grid Format | Opens the selected record for editing. |
    | ![recalculate load profile](../volume_management/images/recal_load_profile_icon.png) | Recalculate Load Profile | Saves the modifications made to the current record. |
    | ![adjust load profile incrementally](../volume_management/images/adjust_load_profile_icon.png) | Adjust Load Profile Incrementally | Discards unsaved changes made to the record. |

---

### Step 4: View monthly load profile data

After executing the query, the system displays forecast data based on the specified criteria in the **Load Profile Records** section with the following fields.

1. Click the `View Monthly Data in Grid Format` icon to display the monthly records in a grid format for review.

    | Field              | Description                                                        |
    | ------------------ | ------------------------------------------------------------------ |
    | Month              | Review the calendar month associated with the load profile record. |
    | Amount             | Review the total load profile volume for the selected month.       |
    | No of Days         | Review the total number of days in the selected month.             |
    | No of Days Present | Review the number of days for which load data is available.        |
    | No of Days Missing | Review the number of days for which load data is missing.          |

2. Click `View Daily Data in Grid Format` to review daily records.

    | Field       | Description                                                   |
    | ----------- | ------------------------------------------------------------- |
    | Account #   | Review the end user account associated with the load profile. |
    | Day of Year | Review the sequential day number within the calendar year.    |
    | Date        | Review the calculated daily load profile date.                |
    | Normal Use  | Review the calculated daily usage value.                      |
    | Normal Cap  | Review the calculated daily usage cap value.                  |

    ![facility_load_profile](../volume_management/images/facility_load_profile.png)

---

### Step 5: Recalculate load profile

1. Click the `Recalculate Load Profile Based on Historical Data` icon.

2. The system performs the following actions:

    - Uses historical usage patterns to evaluate load distribution.
    - Recalculates load profile distribution values.
    - Updates the corresponding **Load Profile Records**.

3. Follow the steps described in the **Calculate Load Profile** article to complete the recalculation process.

    ![facility_load_profile](../volume_management/images/recal_load_profile.png)

---

### Step 6: Adjust load profile incrementally

1. Open the `Adjust load profile incrementally` section.
2. Enter required details:

    | Field | Description |
    |------------|------------|
    | End user | Select the end user for which the load profile adjustment is applied.  |
    | Facility | Select the facility associated with the load profile adjustment. |
    | Method | Select the adjustment method to be applied. |
    | By | Specify the adjustment value or percentage. |
    | From and To | Specify the date range for which the adjustment is applied.  |
    | Day of Year | Specify the specific day of the year. |

3. Click `Accept` to apply changes.

    ![facility_load_profile](../volume_management/images/adjust_load_profile.png)

---

### Step 7: Verify the configuration

1. Confirm that:

    - Daily and monthly load distributions are accurate.
    - Historical recalculations align with expected trends.
    - Incremental adjustments are correctly applied.

2. Facility load profiles are validated for downstream forecasting and settlement processes.

---

## Key points

- Supports daily and monthly load profile analysis.
- Historical recalculation improves forecasting accuracy.
- Incremental adjustments provide controlled modifications.
- Load profiles impact nominations and imbalance calculations.
- Accurate profiles improve downstream settlement reliability.

---

## Summary

The **Facility Load Profile** screen enables you to review, validate, and manage load distribution data within **nGenue**.

By combining detailed daily and monthly analysis with recalculation and adjustment capabilities, you ensure accurate forecasting, reliable volume planning, and consistency across downstream operational workflows.

---