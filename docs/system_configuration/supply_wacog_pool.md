# Configure supply WACOG pool

The **Supply WACOG pool** in **nGenue** represents a consolidated pool used to calculate the **Weighted Average Cost of Gas (WACOG)** across multiple supply sources, Local Distribution Company (LDC) pools, and supply regions. It enables marketers and administrators to manage gas cost allocation, track pool associations, and ensure accurate cost reconciliation between supply and consumption. 

A supply WACOG pool groups multiple gas supply sources under a single cost pool. This structure allows the system to calculate a weighted average cost that reflects all supply inputs within the pool. The calculated WACOG value is then applied consistently across LDC pools and supply regions for billing, reconciliation, settlement, and reporting workflows. 

Proper supply WACOG pool configuration helps organizations improve gas-cost allocation accuracy, maintain consistent costing methodologies, streamline reconciliation processes, and support transparent financial reporting across supply operations.

---

## Business benefits

* Supports centralized weighted average gas-cost calculations.  
* Improves gas-cost allocation accuracy across supply operations.  
* Enables consistent WACOG application across LDC pools and supply regions.  
* Supports operational reconciliation and financial transparency.  
* Improves reporting consistency across gas-supply workflows.  
* Streamlines supply-cost tracking and regional gas-cost management.  

---

## Prerequisites

Before configuring supply WACOG pools, ensure that:

* You have permission to add or modify records in the **Supply WACOG Pool** screen.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* [LDC](../ldcs/ldcs_configure.md) configurations are completed.  
* [LDC pool](../ldcs/pool_management/configure_pool_management.md) configurations are completed.  
* [Supply region](../getting_started/configure_supply_region.md) configurations are completed.  
* Gas supply allocation and WACOG costing requirements are reviewed before setup.  

---

## Procedure to configure supply WACOG pool

### Step 1: Access the Supply WACOG Pool screen

1. Log in to the **nGenue** application.  
2. Click the `Search` icon and enter *Supply WACOG Pool* in the search bar.  
3. Select `Supply WACOG Pool` from the results.  

     ![supply WACOG pool](../getting_started/images/supply_wacog_pool.png)

4. The **Supply WACOG Pool** screen opens.  

5. Review the available sections on the screen:

     * **Supply WACOG Pool Selection**: Displays all configured supply WACOG pool records available within the application. This section is used to search, review, and select pool records for modification or review.  

     * **Supply WACOG Pool Configuration**: Displays detailed configuration information associated with the selected supply WACOG pool and is used to create, update, or manage WACOG pool records.  

6. Review the available tabs within the **Supply WACOG Pool Configuration** section:

     * **Configuration**: Used to configure supply WACOG pool information and costing details.  

     * **LDC Pools**: Displays LDC pools associated with the selected supply WACOG pool.  

     * **Supply Regions**: Displays supply regions associated with the selected supply WACOG pool.  

        ![supply_wacog_pool_screen](../getting_started/images/supply_wacog_pool_1.png)

---

### Step 2: Create a supply WACOG pool

1. In the **Configuration** tab, click the `Add a Supply WACOG Pool Record` icon.  

     ![add_a_supply_wacog_pool](../getting_started/images/supply_wacog_pool_2.png)

2. Complete the following fields:

     | Field | Description |
     |------|-------------|
     | WACOG Pool ID | Displays the system-generated unique identifier associated with the supply WACOG pool record. This identifier is referenced throughout operational and costing workflows. |
     | WACOG Pool Name | Enter the descriptive name associated with the supply WACOG pool. This name is displayed throughout reports, dropdown selections, reconciliation workflows, and operational configurations. |
     | Pool Valid | Select the effective start and end dates associated with the supply WACOG pool. The system uses this date range to determine when WACOG calculations and allocations should apply. |
     | Alternate Buy Back / Cash Out (option) | Select the appropriate alternate buy back or cash out option associated with surplus or deficit gas-management workflows. This configuration controls how reconciliation adjustments are handled during WACOG processing. |

3. Click the `Save Changes to Current Supply WACOG Pool` icon to store the configuration.  

     ![save_supply_wacog_pool](../getting_started/images/supply_wacog_pool_3.png)

4. The system creates and stores the new supply WACOG pool record.  

---

### Step 3: Review associated LDC pools

1. Open the **LDC Pools** tab.  

     ![ldc_pools_tab](../getting_started/images/supply_wacog_pool_4.png)

2. Review the LDC pools associated with the selected supply WACOG pool.  

3. LDC pool relationships are configured from the **LDC Pool Configuration** screen using the `Default WACOG Costing Pool` selection field.  

4. Once linked, the associated LDC pools appear within this tab for operational review and validation.  

     ![ldc_pools_screen](../getting_started/images/supply_wacog_pool_5.png)

5. These associations ensure that WACOG calculations from the selected supply pool are automatically applied to gas transactions associated with the linked LDC pools.  

---

### Step 4: Review associated supply regions

1. Open the **Supply Regions** tab.  

     ![supply_regions_tab](../getting_started/images/supply_wacog_pool_6.png)

2. Review the supply regions associated with the selected supply WACOG pool.  

3. Supply-region relationships are configured from the **Supply Region** configuration screen using the `Supply WACOG Pool` selection field.  

4. Once linked, the associated supply regions appear within this tab for operational review and validation.  

     ![supply_regions_screen](../getting_started/images/supply_wacog_pool_6.png)

5. These relationships help ensure that WACOG costs are accurately tracked and allocated across operational supply regions.  

---

### Step 5: Edit a supply WACOG pool (optional)

1. In the **Supply WACOG Pool Selection** section, select the required supply WACOG pool record.  

2. Click the `Edit Current Supply WACOG Pool` icon.  

3. Update the required fields such as:

     * WACOG pool name  
     * Pool validity dates  
     * Buy back and cash out options  
     * Cost-allocation configurations  

4. Click the `Save Changes to Current Supply WACOG Pool` icon to apply the updates.  

5. The system updates the selected supply WACOG pool record.  

---

### Step 6: Delete a supply WACOG pool (optional)

1. In the **Supply WACOG Pool Selection** section, select the required supply WACOG pool record.  

2. Click the `Delete Current Supply WACOG Pool Record` icon.  

3. Confirm the deletion request.  

4. The system permanently removes the selected supply WACOG pool record.  

     !!!note "Note"
     Supply WACOG pools currently associated with LDC pools, supply regions, settlements, or operational costing workflows may not be eligible for deletion.

---

## Supply WACOG pool screen elements

The **Supply WACOG Pool** screen contains toolbar icons used to manage supply WACOG pool records.

| Icon | Icon Name | Description |
|------|-------------|-------------|
| ![Add Record](../getting_started/images/icons/add_record_icon.png) | Add a Supply WACOG Pool Record | Creates a new supply WACOG pool record within the application. |
| ![Edit Record](../getting_started/images/icons/edit_record_icon.png) | Edit Current Supply WACOG Pool | Opens the selected supply WACOG pool record for modification. |
| ![Save](../getting_started/images/icons/save_icon.png) | Save Changes to Current Supply WACOG Pool | Saves newly created or modified supply WACOG pool records. |
| ![Cancel](../getting_started/images/icons/edit_current_icon.png) | Cancel Changes to Supply WACOG Pool Record | Discards unsaved changes associated with the current supply WACOG pool record. |
| ![Delete](../getting_started/images/icons/delete_icon.png) | Delete Current Supply WACOG Pool Record | Permanently removes the selected supply WACOG pool record from the application. |
| ![Print](../getting_started/images/icons/printer.png) | Print Supply Positions | Prints supply-position details associated with the selected WACOG pool. |
| ![wacog](../getting_started/images/icons/wacog.png) | View Monthly WACOG Pool Calculations | Displays monthly WACOG calculation details associated with the selected supply pool. |

---

## Key points

* Supply WACOG pools consolidate multiple supply sources into a centralized weighted average costing structure.  
* WACOG calculations support accurate gas-cost allocation across operational workflows.  
* LDC pools and supply regions can be associated with supply WACOG pools for operational costing consistency.  
* Pool-validity dates control when WACOG calculations are applied.  
* Buy back and cash out configurations support reconciliation and gas-balancing workflows.  
* Review WACOG pool relationships regularly to maintain costing and reconciliation accuracy.  
* Avoid deleting WACOG pools currently associated with operational or settlement workflows.  

---

## Summary

The **Supply WACOG Pool** screen is used to create, manage, and maintain weighted average gas-costing configurations within **nGenue**.

By configuring supply WACOG pools, associating LDC pools and supply regions, and maintaining accurate costing relationships, organizations can improve gas-cost allocation accuracy, streamline reconciliation workflows, support transparent financial reporting, and ensure consistent weighted average cost calculations across supply operations.

---