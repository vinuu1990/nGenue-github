# Manage retail demand pool

Retail demand pool management helps organizations monitor, reconcile, and manage how retail customer demand is grouped and linked to supply sources throughout supply-management workflows. By managing retail demand pools, users can verify whether retail demand volumes align correctly with supply allocations, pipeline locations, and associated supply deals.

Retail demand pools are used to aggregate customer demand by LDC, pool, and supply characteristics so that forecasting, balancing, nominations, scheduling, and reconciliation activities can be managed more efficiently. Proper retail demand pool management helps ensure that supply planning processes use accurate demand information and that retail volumes remain aligned with upstream supply allocations.

In nGenue, the **Retail Demand Pool Manager** screen allows users to review retail-to-supply relationships, analyze volume reconciliation details, validate supply mappings, identify imbalances, and review configuration warnings associated with retail demand pools.

---

## Business benefits

* Helps organizations monitor retail demand allocation across supply pools.
* Supports reconciliation between retail demand volumes and supply volumes.
* Improves visibility into retail-to-supply relationships.
* Helps identify imbalances between retail demand and supply allocations.
* Supports balancing, scheduling, forecasting, and nomination workflows.
* Helps validate retail demand pool and supply deal relationships.
* Improves operational visibility into pool-level supply management activities.
* Helps identify configuration issues through warning and validation analysis.

---

## Prerequisites

Before managing a retail demand pool, ensure that:

* You have permission to view records in the **Retail Demand Pool Manager** screen.
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.
* Required [Local Distribution Company (LDC)](../ldcs/ldcs_configure.md) configurations are completed.
* Required [facility](../facility_management/add_facility.md) configurations are completed.
* Required [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.
* Required [retail demand pool](../supply_management/retail_demand_pool.md) configurations are completed.
* Required [supply retail demand pool mapping](../supply_management/supply_retail_demand_pool_mapping.md) configurations are completed before reviewing retail demand pool management data.

---

## Procedure to manage retail demand pool

### Step 1: Access the Retail Demand Pool Manager screen

1. Log in to the **nGenue** application.
2. Click the `Search` icon.
3. Enter *Retail Demand Pool Manager* in the search bar.
4. Select `Retail Demand Pool Manager` from the search results.

     ![retail_demand_pool_management](../supply_management/images/retail_demand_manage_nav.png)

5. The **Retail Demand Pool Manager** screen opens.

6. Review the available screen sections:

     * **Retail Demand Pool Manager**: Allows users to define query criteria and retrieve retail demand pool information.
     * **Retail to Supply Volume Overview**: Displays retail demand reconciliation, supply relationships, and warning details associated with the selected retail demand pool.

7. Review the available tabs in the **Retail to Supply Volume Overview** section:

     * **Volume Reconciliation**: Displays retail demand, supply volume, and imbalance information.
     * **Retail/Supply Links**: Displays the relationship between retail pools and supply delivery points.
     * **Warnings**: Displays configuration warnings, validation issues, and related reconciliation concerns.

---

### Step 2: Load retail demand pool records

1. In the **Retail Demand Pool Manager** section, enter the required details.

    | Field | Description |
    |------|-------------|
    | From/To | Select the date range used to retrieve retail demand pool records. |
    | Retail Demand Pool | Select the retail demand pool whose reconciliation and supply information should be reviewed. |
    | LDC | Select the LDC associated with the retail demand pool records. |
    | LDC Pool | Select the LDC pool associated with the retail demand pool. |
    | Pipeline | Select the pipeline associated with the supply allocation records. |

2. Click `Load Data` to retrieve the retail demand pool records.

     ![retail_demand_pool](../supply_management/images/retail_demand_load.png)

3. Verify that the system loads the matching retail demand pool information.

---

### Step 3: Review volume reconciliation details

1. Go to the **Volume Reconciliation** tab.
2. Select the required **Pipeline Location**.
3. Optionally enable the following filters:
     * **Hide Balanced Volumes**
     * **Hide Inactive Pools**
     
         ![retail_demand_pool](../supply_management/images/retail_demand_volume_rec.png)

4. Review the reconciliation records displayed in the grid.

5. Review the available reconciliation fields.

    | Field | Description |
    |------|-------------|
    | LDC | Displays the LDC associated with the retail demand. |
    | LDC Pool | Displays the pool assigned to the retail demand. |
    | Pipe | Displays the pipeline used to deliver the supply. |
    | Pipeline Location | Displays the pipeline location associated with the supply allocation. |
    | Retail Demand Pool Name | Displays the retail demand pool receiving the supply volume. |
    | Pool Date | Displays the effective date associated with the pool volume. |
    | MDQ | Displays the Maximum Daily Quantity associated with the pool. |
    | Priority | Displays the allocation priority assigned to the supply mapping. |
    | Retail Volume | Displays the retail demand volume for the selected date. |
    | Supply Volume | Displays the supply volume assigned to cover the retail demand. |
    | Imbalance | Displays the difference between retail demand volume and supply volume. |
    | Deal ID | Displays the identifier associated with the linked supply deal. |
    | Retail Supply Deal Name | Displays the name of the supply deal providing the volume allocation. |
    | Supply Retail Demand Pool ID | Displays the identifier associated with the linked supply retail demand pool. |
    | Supply Retail Demand Pool Source ID | Displays the identifier associated with the retail demand pool source. |
    | LDC ID | Displays the internal identifier associated with the LDC. |
    | LDC Pooling ID | Displays the internal identifier associated with the LDC pool. |
    | Delivery Point ID | Displays the identifier associated with the pool-level delivery point. |
    | Pipeline Location ID | Displays the identifier associated with the pipeline location. |
    | Pipeline ID | Displays the identifier associated with the pipeline. |
    | Meter ID | Displays the identifier associated with the delivery meter. |

---

### Step 4: Review retail and supply links

1. Open the **Retail/Supply Links** tab.

2. Review the relationship between retail pools and supply delivery points.

3. Verify that the retail demand pools are linked correctly to the supply demand pools and supply deal locations.

4. Review the available retail and supply link fields.

    | Field | Description |
    |------|-------------|
    | LDC Name | Displays the name of the associated LDC. |
    | LDC | Displays the internal identifier associated with the LDC. |
    | LDC Pool | Displays the LDC pool associated with the retail demand. |
    | Pool Account | Displays the account associated with the pool. |
    | Pool State | Displays the current state or status of the pool. |
    | Pool Date | Displays the effective date associated with the pool record. |
    | Pool Delivery Point | Displays the retail delivery point associated with the demand pool. |
    | Supply Delivery Point | Displays the linked supply delivery point. |
    | Supply Demand Pool | Displays the associated supply demand pool. |
    | Demand Deal # | Displays the linked supply deal number. |
    | Demand Deal Location | Displays the location associated with the linked supply deal. |

     ![retail_demand_pool](../supply_management/images/retail_demand_retail_link.png)

---

### Step 5: Review warning details

1. Open the **Warnings** tab.

2. Review the displayed configuration warnings and reconciliation issues.

3. Verify any missing mappings, supply inconsistencies, or imbalance conditions identified by the system.

4. Use the warning information to correct retail demand pool or supply relationship issues.

     ![retail_demand_pool](../supply_management/images/retail_demand_warnings.png)

---

## Key points

* Retail demand pool management helps reconcile retail demand volumes against supply allocations.
* Volume reconciliation identifies differences between retail demand and assigned supply volumes.
* Retail-to-supply links define how retail demand pools connect to supply delivery points and supply deals.
* The **Warnings** tab highlights configuration or reconciliation issues that may affect balancing or forecasting workflows.
* Imbalance values help identify over-supplied or under-supplied retail demand pools.
* Retail demand pool management supports balancing, nominations, forecasting, and operational reconciliation activities.

---

## Summary

Retail demand pool management helps organizations monitor, validate, and reconcile how retail demand volumes are linked to supply sources across operational workflows.

By reviewing retail-to-supply relationships, analyzing imbalance values, validating supply mappings, and monitoring warning conditions, users can improve supply accuracy, support balancing activities, and maintain reliable forecasting and reconciliation processes within nGenue.

---