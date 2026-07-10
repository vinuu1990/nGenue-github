# Configure override storage target

A parameter-driven storage management component that enables authorized users to manually override system-calculated storage target percentages for end users and facilities. This functionality ensures that storage planning reflects operational, contractual, or business-specific exceptions within **nGenue**.

The **Override Storage Targets** screen define month-specific adjustments to planned storage injection or withdrawal percentages. Proper configuration ensures flexible storage planning, accurate operational forecasting, and controlled exception management without modifying underlying contract configurations.

---

## Prerequisites

Before you configure override storage targets, ensure that:

- You have permission to add or modify records in the **Override Storage Target** screen.
- The [LDC](../ldcs/ldcs_configure.md), [pool](../ldcs/pool_management/configure_pool_management.md), [rate/rider](../ldcs/ldcs_rider/configure_ldcs_riders.md), [end User](../getting_started/end_users/create_end_user.md), and [facility](../facility_management/add_facility.md) configurations are completed and active.
- Storage target configurations already exist for the selected records.
- Ensure the required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), [security assign user](../system_configuration/security_group/security_group_assign_users.md) [security assign permissions](../system_configuration/security_group/security_group_assign_permissions.md), and [user type](../system_configuration/security_group/user_types.md) configurations are completed.

---

## Procedure to configure override storage target

### Step 1: Access the Override Storage Target screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter _Override storage_ in the search bar.
4. Select `Override Storage Target` from the results.

    ![override_storage_target](../volume_management/images/override_storage_target_search.png)

5. The **Override Storage Target** screen opens.
6. The screen contains two sections:

    - **Storage Target Override Query**: Use this section to define the criteria for retrieving existing storage target override records.
    - **Primary Title**: This section displays storage target override records based on the selected query criteria.

        ![override_storage_target](../volume_management/images/override_storage_target_screen.png)

---

### Step 2: Configure storage target override query criteria

Use the **Storage Target Override Query** section:

1. Complete the required fields in the **Storage Target Override Query** section to define the retrieval criteria for storage target override records.

    | Field                  | Description                                                                      |
    | ---------------------- | -------------------------------------------------------------------------------- |
    | LDC                    | Select the Local Distribution Company associated with the storage target.        |
    | Pool                   | Select the pool under which the end user and facility are grouped.               |
    | Rate                   | Select the applicable rate or rider configuration for storage target evaluation. |
    | End User (Active Only) | Select the active end user for which the storage target override applies.        |
    | Override Category      | Select the storage category or facility associated with the override target.     |
    | Month-Year             | Select the month and year for which the storage target override applies.         |


2. Click `Load Target Override Data` to retrieve override records.
3. Retrieved records are displayed in the **Primary Title** section.

    ![override_storage_target](../volume_management/images/override_storage_target_query.png)

---

### Step 3: Add storage target override

1. Click the `Add Override` icon.
2. In the **Add Target Override** screen:

    - Select `End Users (Active Only)`
    - Select `Month-Year`

3. Specify the **Target %**. 
4. Click `Accept` to save the overridden storage target.

    ![override_storage_target](../volume_management/images/override_storage_target_add.png)

---

### Step 4: Update override target values

1. Select an existing override record.
2. Click the `Edit Override` icon.
3. Modify the **Target %** value.
4. Click `Save Changes` to apply updates.

    ![override_storage_target](../volume_management/images/override_storage_target_save.png)

---

### Step 4: Verify the configuration

1. Confirm that:

    - Override records are correctly saved.
    - Updated target values are accurate.
    - Applicable storage planning calculations reflect overrides.

2. Storage target overrides are ready for operational use.

---

## Key points

- Supports controlled month-specific storage adjustments.
- Does not modify underlying contract configuration.
- Impacts storage planning and forecasting calculations.
- Restricted to authorized users for audit integrity.
- Overrides improve operational flexibility.

---

## Summary

The **Override Storage Target** screen enables you to apply controlled storage target exceptions within **nGenue**.

By configuring and maintaining override percentages, you ensure accurate storage planning, improved operational responsiveness, and consistent alignment with real-world business and contractual requirements.

---