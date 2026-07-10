# View daily pool point allocation

This guide explains how to allocate volumes, recalculate MDQs, switch delivery locations, and manage daily pool records using the **Daily Pool Point Allocation** screen in **nGenue**.

This screen provides a consolidated operational interface for distributing pool volumes to pipeline delivery points. It enables operations and scheduling teams to align pool nominations with delivery requirements, maintain MDQ compliance, and ensure accurate downstream settlement.

---

## Prerequisites

Before reviewing daily pool point allocation, ensure that:

- You have permission to add or modify records in the **Daily pool point allocation** screen.
- The [LDC](../ldcs_configure.md) and [pool](../pool_management/configure_pool_management.md) are configured and active.
- [Pipelines](../../getting_started/configure_pipeline.md#step-2-create-a-pipeline-record), [pipeline locations](../../getting_started/configure_pipeline.md#step-4-create-a-pipeline-location), and delivery points are configured.
- Pool volumes and MDQ values exist for the selected date range.
- Required master data (nominations, delivery points, and pool rules) is available.
- User permissions are setup, [**User type**](../../system_configuration/security_group/user_types.md), [**Security user**](../../system_configuration/security_group/security_user_configuration.md), [**Security group**](../../system_configuration/security_group/security_group_configuration.md), [**Security assign user**](../../system_configuration/security_group/security_group_assign_users.md), and [**Security assign permissions**](../../system_configuration/security_group/security_group_assign_permissions.md) in respective screens.

---

## Procedure to view daily pool point allocation

### Step 1: Access the Daily pool point allocation screen

1. Log in to **nGenue**.
2. Click the `Search` icon.
3. Enter *Daily pool point allocation* in the search bar.
4. Select `Daily pool point allocation` from the results.

     ![daily_pool_point_allocation_nav](../pool_management/images/daily_pool_allocation_nav.png)

5. The **Daily pool point allocation** screen opens.
6. The screen contains two main sections:

    - **Daily pool point allocation query**: Defines filters for retrieving allocation data.
    - **Daily pool point allocation results**: Displays allocation records and management actions.

         ![daily_pool_point_allocation_screen](../pool_management/images/daily_pool_allocation_screen.png)

---

### Step 2: View and manage daily pool point allocation

The following table lists the icons available on the **Daily pool point allocation results** section and their respective functions:
 
| Icons | Icon name | Description |
| ------ | ----------- | ------------ |
| ![Allocate volumes to delivery point](../pool_management/images/allocate_vol_del_icon.png) | Allocate volumes to delivery point | Creates a new daily pool allocation record for the selected criteria. |
| ![Recalculate new MDQs](../pool_management/images/recal_new_mdq.png) | Recalculate new MDQs | Recalculates totals to ensure allocations align with pool volume and new MDQ values. |
| ![Switch pool location](../pool_management/images/switch_location_icon.png) | Switch pool location | Allows to move allocated volumes from one delivery point or pipeline location to another. |
| ![Add daily pool](../../getting_started/images/icons/add_record_icon.png) | Add daily pool | Creates a new daily pool allocation record for the selected criteria. |
| ![Edit daily pool](../../getting_started/images/icons/edit_record_icon.png) | Edit daily pool | Allows modification of the selected pool allocation values. |
| ![Save](../../getting_started/images/icons/save_icon.png) | Save daily pool | Commits changes made to pool allocation records. |
| ![Cancel](../../getting_started/images/icons/edit_current_icon.png) | Cancel daily pool | Discards unsaved changes to the allocation record. |
| ![Delete](../../getting_started/images/icons/delete_icon.png) | Delete daily pool | Permanently removes the selected allocation record. |

---

### Step 3: Configure allocation query filters

1. In the **Daily Pool Point Allocation Query** section, enter required criteria.

    | Field  | Description |
    |------------|------------|
    | LDC | Selects the LDC whose pool allocations are being reviewed and to determine which pools and delivery points are available. |
    | Pool | Select the pool associated with specific LDC for which daily allocations need to be displayed. |
    | Pipeline | Select the pipeline to filter allocation data to delivery points associated with the selected pipeline. |
    | Pipeline location | Select the pipeline to restrict results to a specific pipeline delivery location used for nominations and scheduling. |
    | Delivery point (legacy) | Specifies the source where the activity logged from.  |
    | Date range | It is a unique identifier for the activity record. |
    
2. Click `Load data` to retrieve the daily pool point allocation results.
3. Daily pool point allocation records are loaded based on selected criteria.

     ![daily_pool_point_allocation_screen](../pool_management/images/load_allocation_data.png)

---

### Step 4: Review allocation results

1. In the **Daily Pool Point Allocation Results** section, review loaded records.
2. Validate that:

     - Allocations align with pool volumes.  
     - Delivery points are correctly assigned.  
     - Keep allocations within MDQ limits.

3. Allocation data is reviewed and validated successfully.

---

#### Step 4.1 : Allocate volumes to delivery point

1. Select a record or query result.
2. Click the **Allocate Volumes to Delivery Points** option.
3. Enter or adjust allocation details.
4. Click `Accept` to confirm.

     ![daily_pool_point_allocation_screen](../pool_management/images/allocate_vol_del.png)

---

#### Step 4.2: Recalculate MDQ allocations

1. Click the **Recalculate for new MDQs** option.
2. The system recalculates totals based on updated MDQ values.
3. Allocations are updated to reflect current MDQ constraints.

---

#### Step 4.3: Switch pool location

1. Select the allocation record.
2. Click the **Switch Pooling Locations** option.
3. Select the new pipeline location or delivery point.
4. Click `Accept`.

---

#### Step 4.4: Manage daily pool records

1. Use the available actions to manage allocation records:

    - **Add daily pool**
    - **Edit daily pool** 
    - **Save daily pool**
    - **Cancel daily pool**
    - **Delete daily pool**

2. Ensure all changes are saved before exiting.

---

### Step 5: Verify the configuration

- Pool volumes are distributed across delivery points.
- Allocations are validated against MDQ constraints.
- Delivery point assignments reflect operational requirements.
- Recalculations ensure alignment with updated pool and MDQ values.
- Changes support accurate nominations and downstream settlement.

---

## Key points

- The **LDC selection is mandatory** to retrieve allocation data.
- Allocation ensures pool volumes align with delivery point requirements.
- MDQ recalculation maintains compliance with contractual limits.
- Location switching supports operational flexibility.
- Accurate allocations are critical for nomination accuracy and settlement.

---

## Summary

The **Daily Pool Point Allocation** screen provides a centralized tool for managing how pool volumes are distributed across delivery points.

By enabling allocation adjustments, MDQ recalculations, and location changes, it ensures accurate nominations, operational flexibility, and alignment with delivery and settlement requirements within **nGenue**.

---



