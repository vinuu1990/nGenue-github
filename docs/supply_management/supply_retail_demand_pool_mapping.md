# Configure supply retail demand pool mapping

Supply retail demand pool mapping helps organizations associate LDC pools with the appropriate supply retail demand pools used in forecasting, balancing, nominations, scheduling, and supply aggregation workflows. This mapping determines how usage, nominations, allocations, and forecasting quantities from each LDC pool flow into the corresponding supply retail demand pool during downstream supply-management processing.

Accurate mapping is important because supply calculations, balancing activities, pool-level forecasting, and scheduling processes rely on these relationships to aggregate retail demand correctly. If mappings are missing or configured incorrectly, the system may post usage or nomination quantities to the wrong supply pool, resulting in inaccurate balancing, forecasting, and operational reporting.

In **nGenue**, the **Supply Retail Demand Pool Mapping** screen allows users to retrieve LDC pool mappings, assign supply retail demand pools to LDC pools, review effective-dated mappings, and maintain historical mapping records.

---

## Business benefits

* Helps associate LDC pools with the correct supply retail demand pools.
* Supports forecasting, balancing, scheduling, and nomination workflows.
* Ensures usage and nomination quantities flow to the appropriate supply pools.
* Improves accuracy of supply aggregation and pool-level calculations.
* Supports operational visibility into active and historical mapping relationships.
* Helps prevent incorrect or incomplete supply calculations caused by missing mappings.
* Supports downstream supply-management and deal-management processes.

---

## Prerequisites

Before configuring a supply retail demand pool mapping, ensure that:

* You have permission to add or modify records in the **Supply Retail Demand Pool Mapping** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [end user](../getting_started/end_users/create_end_user.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [retail demand pool](../supply_management/retail_demand_pool.md) configurations are completed before mapping the LDC pools.

---

## Procedure to configure supply retail demand pool mapping

### Step 1: Access the Supply Retail Demand Pool Mapping screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Supply Retail Demand Pool Mapping* in the search bar.
4. Select `Supply Retail Demand Pool Mapping` from the search results.

     ![retail_demand_pool](../supply_management/images/supply_retail_demand_nav.png)

5. The **Supply Retail Demand Pool Mapping** screen opens.

6. Review the available screen sections:

     * **Mapping Criteria**: Allows users to define filters used to retrieve retail demand pool mapping records.
     * **Map LDC Pools to Retail Supply Demand Pools**: Allows users to assign LDC pools to supply retail demand pools.

7. Review the available tabs in the **Map LDC Pools to Retail Supply Demand Pools** section:

    * **Mapping As Of**: Displays mapping records effective for the selected date.
    * **Raw Data/All Mappings**: Displays all active and historical mapping records based on the selected query criteria.

         ![retail_demand_pool](../supply_management/images/supply_retail_demand_screen.png)

---

### Step 2: Load supply retail demand pool mappings

1. In the **Mapping Criteria** section, enter the required details.

     * `LDC`: Select the LDC whose pools should be retrieved for retail demand pool mapping.
     * `As Of Date`: Select the effective date used to retrieve mapping records valid for the selected date.

2. Click `Load Mappings` to retrieve the applicable pool mapping records.

3. Verify that the system loads the LDC pools associated with the selected LDC.

---

### Step 3: Assign LDC pools to supply retail demand pools

1. Navigate to the **Mapping As Of** tab.

2. Review the list of LDC pools displayed for the selected LDC.

3. Select the supply retail demand pool that should be associated with each LDC pool.

4. Verify that the correct retail demand pool is assigned to the corresponding LDC pool.

5. Click `Save Retail Demand Pool Records` to apply the mapping configuration.

6. Verify that the system stores the mapping using the selected effective date.

---

### Step 4: Review mapping records

1. Open the **Raw Data/All Mappings** tab.

2. Review the active and historical mapping records.

3. Verify the effective-dated mapping relationships between the LDC pools and supply retail demand pools.

4. Confirm that the saved mappings appear correctly in the mapping records list.

---

## Key points

* Supply retail demand pool mapping determines how LDC pool usage and nominations flow into supply retail demand pools.
* Mapping relationships are used in forecasting, balancing, scheduling, and nomination workflows.
* Effective dates control when mappings become active within supply-management processing.
* The **Mapping As Of** tab displays mappings valid for the selected date.
* The **Raw Data/All Mappings** tab displays both active and historical mapping records.
* Incorrect or missing mappings can result in incomplete or inaccurate supply calculations.

---

## Summary

Supply retail demand pool mapping helps organizations connect LDC pools with the correct supply retail demand pools used throughout forecasting, balancing, scheduling, and supply-management workflows.

By assigning effective-dated mapping relationships and validating active mappings, users can ensure that usage, nomination, and allocation quantities flow into the correct supply pools, improving operational accuracy and supporting downstream supply-management processes within nGenue.

---