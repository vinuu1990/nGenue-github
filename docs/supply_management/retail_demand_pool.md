# Configure retail demand pool

Retail demand pooling helps organizations group retail customer demand into a centralized structure for forecasting, balancing, supply planning, nominations, and cashout calculations. Instead of managing demand individually for each retail customer or facility, the system aggregates demand into retail demand pools so that operational and supply-management activities can be performed more efficiently at the pool level.

Retail demand pools are used throughout supply-management workflows to organize retail load, associate retail demand with LDC pools, support balancing analysis, validate pool relationships, and improve visibility into supply allocation across customer portfolios. Once configured, the retail demand pool becomes available in downstream supply-management and deal-management processes.

In **nGenue**, the **Retail Demand Pool** screen allows users to create and manage retail demand pools, associate linked retail pools, validate pool integrity, and review pool configuration relationships used in forecasting and nomination workflows.

---

## Business benefits


* Helps aggregate retail customer demand into centralized supply-management pools.
* Supports forecasting, balancing, and nomination workflows.
* Improves visibility into retail demand allocation across LDC pools.
* Helps manage retail demand collectively instead of individually.
* Supports cashout calculations and supply-planning activities.
* Validates retail pool relationships and configuration integrity.
* Improves operational consistency across supply-management workflows.
* Supports downstream deal-management and balancing processes.

---

## Prerequisites

Before configuring a retail demand pool, ensure that:

* You have permission to add or modify records in the **Retail Demand Pool** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required LDC pool records are active so they can be linked to retail demand pools.

---

## Procedure to configure retail demand pool

### Step 1: Access the Retail Demand Pool screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Retail Demand Pool* in the search bar.
4. Select `Retail Demand Pool` from the search results.

     ![retail_demand_pool](../supply_management/images/retail_demand_nav.png)

5. The **Retail Demand Pool** screen opens.

6. Review the available screen sections:

     * **Demand Pool Selection**: Displays the list of existing retail demand pools and allows users to select pools for review or modification.
     * **Demand Pool Configuration**: Allows users to configure, link, validate, edit, and manage retail demand pool records.

7. Review the available tabs in the **Demand Pool Configuration** section:

    * **Linked Retail Pools**: Allows users to review and maintain retail pool link details.
    * **Global Demand Pool Configuration Check**: Allows users to validate retail pool relationships and configuration integrity.

         ![retail_demand_pool](../supply_management/images/retail_demand_screen.png)

---

### Step 2: Add a retail demand pool

1. In the **Demand Pool Configuration** section, click the `Add a Supply Retail Demand Pool Record` icon.

2. Enter the required details:
     * **Code**: Enter the reference code used for forecasting, balancing, and supply-management processes.
     * **Retail Demand Pool Name**: Enter the descriptive name used to identify the retail demand pool throughout supply-management workflows.

3. Click the `Save Changes to Current Supply Retail Demand Pool` icon to create the retail demand pool record.

     ![retail_demand_pool](../supply_management/images/retail_demand_add.png)

---

### Step 3: Validate retail demand pool integrity

1. Open the **Global Demand Pool Configuration Check** tab.

2. Select the required month and year in the **Check Integrity or View Links Effective** field.

3. Click `Validate`.

4. Review the validation results and integrity details displayed by the system.

5. Review the available integrity-check fields.

    | Field | Description |
    |------|-------------|
    | Retail Group Name | Displays the retail group associated with the demand pool. |
    | LDC | Displays the LDC associated with the retail pool. |
    | LDC Pool | Displays the LDC pool linked to the retail demand pool. |
    | Warning Type | Displays the type of configuration issue identified during validation. |
    | Warning | Displays the configuration warning or validation message. |
    | Warning_ID | Displays the unique identifier associated with the validation warning. |
    | Supply Retail Demand Pool ID | Displays the unique identifier associated with the retail demand pool. |
    | LDC_ID | Displays the internal identifier associated with the LDC record. |
    | LDC_Pooling_ID | Displays the internal identifier associated with the linked LDC pooling record. |

     ![retail_demand_pool](../supply_management/images/integrity_check.png)

---

### Step 4: Edit a retail demand pool (Optional)

1. Select the required retail demand pool from the **Demand Pool Selection** section.

2. Click the `Edit Current Supply Retail Demand Pool` icon.

3. Update the required details.

4. Click `Save` icon to apply the changes.

---

### Step 5: Delete a retail demand pool (Optional)

1. Select the required retail demand pool from the **Demand Pool Selection** section.

2. Click the `Delete Current Supply Retail Demand Pool Record` icon.

3. Confirm the deletion when prompted.

4. Verify that the retail demand pool record is removed from the list.

---

## Key points

* Retail demand pools aggregate retail customer demand into centralized supply-management structures.
* Retail demand pools are used in forecasting, balancing, nominations, and cashout calculations.
* Retail demand pools can be linked to configured LDC pools.
* The **Global Demand Pool Configuration Check** tab validates pool relationships and configuration integrity.
* Validation results display warnings and configuration issues associated with retail pool relationships.
* Retail demand pools become available in downstream supply-management and deal-management workflows after configuration.

---

## Summary

Retail demand pool configuration helps organizations group and manage retail customer demand for forecasting, balancing, nominations, and supply-planning workflows.

By creating retail demand pools, validating pool relationships, and linking retail demand with LDC pooling structures, users can improve operational visibility, support supply-management activities, and maintain accurate retail demand allocation throughout nGenue.

---