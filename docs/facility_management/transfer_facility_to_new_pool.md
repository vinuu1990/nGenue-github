# Transfer a facility to a pool

Facilities in natural gas operations do not always remain associated with the same pool throughout their operational lifecycle. Changes such as customer restructures, marketer transitions, operational balancing adjustments, contract updates, billing corrections, or regulatory requirements may require facilities to be reassigned to a different pool. 

If pool realignment is not managed accurately and within the correct effective period, it may lead to incorrect volume allocations, nomination mismatches, imbalance calculations, billing discrepancies, and settlement issues.

The **Transfer Facility to New Pool** screen in nGenue is designed to manage these pool changes in a controlled, effective-dated, and auditable manner. The screen allows users to transfer facilities from one pool to another while preserving historical accuracy and ensuring that only the intended operational period is impacted. 

By supporting effective dates and inheritance-based pool updates, the feature helps ensure that downstream processes such as nominations, billing, settlements, volume balancing, and reporting continue to operate accurately and consistently across operational workflows.

---

## Business benefits

* Supports controlled and auditable facility pool transfers.  
* Preserves historical pool and operational data accuracy.  
* Reduces nomination, balancing, and billing discrepancies.  
* Supports operational restructuring and marketer transitions.  
* Enables effective-dated pool assignment management.  
* Improves consistency between facility and end-user pool relationships.  
* Supports accurate downstream volume-management and settlement workflows.  

---

## Prerequisites

Before transferring a facility to a new pool, ensure that:

* You have permission to add or modify records in the **Transfer Facility to New Pool** screen.  
* Required [security user](../system_configuration/security_group/security_user_configuration.md), [security group](../system_configuration/security_group/security_group_configuration.md), and [permission configurations](../system_configuration/security_group/security_group_assign_permissions.md) are completed.  
* The [LDC](../ldcs/ldcs_overview.md) is configured and active.  
* Both the current and target pools are configured and active.  
* The [end user](../getting_started/end_users/create_end_user.md) and [facility](./add_facility.md) exist and are active.  
* Operational and billing impacts associated with the transfer are reviewed before processing.  

---

## Procedure to transfer a facility to a new pool

### Step 1: Access the Transfer Facility to New Pool screen

1. Log in to the **nGenue** application.  

2. Click the `Search` icon and enter *Transfer Facility* in the search bar.  

3. Select `Transfer Facility to New Pool` from the results.  

     ![transfer_facility_to_new_pool_1](./images/transfer_facility_to_new_pool_1.png)

4. The **Transfer Facility to New Pool** screen opens.  

5. Review the **Switch Pool** section displayed on the screen. This section is used to configure the source pool, destination pool, and effective transfer details.  

     ![transfer_facility_to_new_pool_2](./images/transfer_facility_to_new_pool_2.png)

---

### Step 2: Select the entity to transfer

The **Select Entity to Switch** section is used to identify the facilities and end users affected by the pool transfer.

Complete the following fields:

| Field | Description |
|------|-------------|
| LDC | Identifies the Local Distribution Company associated with the facility and pool relationship. The selected LDC controls available pool configurations. |
| Pool | Displays the current pool from which the facility will be transferred. This represents the facility’s existing operational pool assignment. |
| Filter by End Users (Active Only) | Allows users to filter and select a specific active end user associated with the transfer request. |
| Facilities Will Inherit from End User | When enabled, all facilities associated with the selected end user inherit the updated pool assignment automatically. |
| Filter by Facility (Active Only) | Allows users to select a specific facility for transfer when the change applies only to a single location. This field is disabled when inheritance from the end user is enabled. |

---

### Step 3: Configure the new pool information

The **Select New Pool Information** section is used to define the new operational pool assignment and the applicable effective dates.

Complete the following fields:

| Field | Description |
|------|-------------|
| Current Pool | Displays the facility’s currently assigned operational pool. This field is read-only and displayed for reference purposes. |
| Effective | Defines the effective start and end dates associated with the new pool assignment. The transfer applies only within the specified effective period. |
| Latest Date | Applies the transfer using the system’s latest applicable effective-date logic, typically used for future operational changes. |
| New Pool for Effective Range | Defines the new operational pool assigned to the facility during the selected effective date range. |
| New Default Pool at Facility | Updates the facility’s default operational pool for future transactions and operational workflows. |
| Update End User’s Default Pool | Updates the end user’s default pool configuration to match the new facility pool assignment. This helps maintain consistency across future inherited facility relationships. |

---

### Step 4: Apply the pool transfer

1. Review the following transfer information carefully:

     * LDC  
     * Current pool  
     * New pool  
     * End user  
     * Facility  
     * Effective date range  

2. Confirm that the transfer aligns with operational, nomination, and billing timelines.  

3. Click `Accept` to apply the transfer.  

     ![transfer_facility_to_new_pool_3](./images/transfer_facility_to_new_pool_3.png)

5. Once accepted, the system applies the updated pool assignment based on the selected effective dates.  

---

## Key points

* Pool transfers directly impact nominations, balancing, billing, and settlement workflows.  
* Effective dates ensure historical operational data remains unchanged outside the transfer period.  
* Facilities can be transferred individually or inherited through the end-user relationship.  
* Updating default pools helps maintain operational consistency for future transactions.  
* Pool transfers should be coordinated carefully with operational and billing cycles.  
* Incorrect pool assignments may result in billing discrepancies and operational imbalances.  
* Effective-dated pool management helps maintain accurate historical and future operational records.  

---

## Summary

The **Transfer Facility to New Pool** screen in nGenue provides a controlled and auditable process for reassigning facilities between operational pools.

By supporting effective-dated transfers, end-user inheritance logic, and default pool updates, the screen helps organizations maintain accurate operational relationships, improve volume-allocation accuracy, support nomination and balancing workflows, and reduce billing inconsistencies throughout facility lifecycle changes.

---